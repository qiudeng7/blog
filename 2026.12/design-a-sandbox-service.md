# 设计一个沙箱服务

最近在设计一个沙箱服务，neon 给我的设计图如下

![](./assets/design-a-sandbox-service/system-architecture.svg)

可以明显的看出这个 sandbox 属于 control-plane/worker 架构，control-plane 负责调度协调，worker 负责执行。这让我们很容易联想到 k8s ，但是实际上是有不同的需求，实现思路会有根本差异，我们会在后续讨论到。

撰写之前，我预期本文会讨论这些问题：调度、虚拟化、现在的 agent sandbox（尤其是 vm 领域） 的情况，以及一个沙箱服务到底需要提供哪些能力，但是在此之前让我们先聊聊起因。

## 起因

我们的内部系统使用过两代沙箱服务，在实践中发现都不满足需求。

第一代直接使用阿里开源的 [opensandbox](https://github.com/opensandbox-group/OpenSandbox)，我们通过它在 k8s 中创建 pod 作为 sandbox，选择它是因为我并没有太多经验，而这是我为数不多用过的沙箱服务。

但是有三个问题让我感觉用起来很难受：如果你想使用内存数据卷，只能在 sandbox 启动之后在 sandbox 内手动挂载；如果你想创建特权沙箱，只能自己在 k8s 中写全局模板让 opensandbox 创建的容器全都是特权沙箱，而不是让上层决定哪些是特权沙箱；它的 snapshot 容器 tag 也是写死的，无法复用基础镜像仓库。

最重要的是这个中间层的价值太低了，我们在 OpenSandbox 上真正用到的就三件事：增删改查 pod；Exec/传文件；调 containerd 把容器打成镜像。为了这三件事，既要忍受它屏蔽 K8s 原生能力（tmpfs、按需特权），又要多运维它一整套 server。

于是有了第二代，我自己写了几百行代码直接对接 k8s，这样我们就得到了 K8s 层的全部控制权。但是第二代，我们遇到了容器范式本身的天花板：

我们的业务要求在 sandbox 里跑真正的 Docker（DinD），只要我们的 sandbox 还是容器，就只有两条路：要么直接开 privileged 特权容器，把宿主机内核暴露给不可信代码；要么换用 Sysbox 这类非标 OCI Runtime，靠 User Namespace 映射加上虚拟化 /proc、/sys 来“骗过” dockerd。前者不安全，而后者的复杂度和维护难度可想而知。

于是我们决定从 container 转向 vm。那么有没有一种 vm 既能够享受到 vm 的安全性，又能享受到 container 的启动速度？aws 抱着和我一样的问题开发了 firecracker。

Firecracker 由 AWS 于 2018 年以 Apache 2.0 协议开源（可商用，保留版权声明即可），使用 Rust 编写。它的核心思路是做一个极简的 VMM（微虚拟机监视器）：砍掉 BIOS 和几乎所有传统模拟硬件，只面向 Linux 内核。以牺牲泛用性为代价，换来了极小的攻击面、单实例几 MB 的内存开销，以及媲美容器的启动速度——冷启动在 125ms 左右（快照恢复更是毫秒级）。虽然最初是为 AWS Lambda 这类多租户 Serverless 打造的，但天然就是为 sandbox 而生。

## 虚拟化

firecracker 基于 kvm 开发，要了解 firecracker 的设计，就需要先谈 kvm 提供了什么。我们就不谈 kvm 内部设计了，我们只看 kvm 给了什么，以及 firecracker 自身的设计。

### kvm

用几段话简单讲一下 kvm 是什么。kvm（Kernel-based Virtual Machine） 是 Linux 的一个内核模块，能够让 Linux 内核本身变成一个虚拟机 Hypervisor ，Hypervisor 干的事情就是把一套物理硬件“抽象”成多套虚拟硬件给虚拟机用。

你可以想象像 Hypervisor 这样的工具如果和硬件之间还隔着一层厚重的操作系统的话，运行效率是十分糟糕的。所以 Hypervisor 也以此分成一类和二类 Hypervisor，一类就是能直接访问硬件的，二类就是隔着操作系统的。kvm 是直接嵌入在 Linux 内核里，而 Windows 更极端一点，windows 平台也提供了一个叫做 hyper-v 的 Hypervisor，他的变态之处在于启动了 hyper-v 之后连整个 windows 都寄生在这个 hyper-v 上，基于此的 wsl2 和 windows 是并列的操作系统。

接下来让 AI 写一段代码带我们看看 kvm 是如何使用的：

```c
// 1. 打开 /dev/kvm，创建一台空 VM
int kvm = open("/dev/kvm", O_RDWR);
int vm  = ioctl(kvm, KVM_CREATE_VM, 0);

// 2. 给虚拟机划一块内存（比如 4KB），把机器码拷进去
//    这段机器码做的事：算 2+2，把结果写到 I/O 端口 0x3f8（串口），然后 HLT 停机
void *mem = mmap(NULL, 4096, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0);
memcpy(mem, "\xba\xf8\x03\xb0\x02\x04\x02\x04\x30\xee\xf4", 11);

//    告诉 KVM：把宿主机这块 mem 映射成虚拟机的物理地址 0x1000
struct kvm_userspace_memory_region region = {
    .guest_phys_addr = 0x1000,
    .memory_size     = 4096,
    .userspace_addr  = (uint64_t)mem,
};
ioctl(vm, KVM_SET_USER_MEMORY_REGION, &region);

// 3. 创建一颗 vCPU，把指令指针 RIP 指向 0x1000
int vcpu = ioctl(vm, KVM_CREATE_VCPU, 0);
struct kvm_regs regs = { .rip = 0x1000 };
ioctl(vcpu, KVM_SET_REGS, &regs);

// 4. 映射一块共享结构体 kvm_run，用来看虚拟机为什么退出来
struct kvm_run *run = mmap(NULL, mmap_size, PROT_READ|PROT_WRITE, MAP_SHARED, vcpu, 0);

// 5. 核心事件循环：让 vCPU 跑，遇到 I/O 就退出来交给用户态处理
while (1) {
    ioctl(vcpu, KVM_RUN, 0);  // CPU 切入 Non-Root 模式，直接硬件执行机器码！

    switch (run->exit_reason) {
    case KVM_EXIT_IO:         // 虚拟机往端口 0x3f8 写了个字符 '4'
        putchar(*((char *)run + run->io.data_offset));
        break;
    case KVM_EXIT_HLT:        // 虚拟机执行了 HLT，结束
        return 0;
    }
}
```

既然 kvm 已经是一个 hypervisor 了，那还要 firecracker 或者 qemu 干什么？

因为 kvm 只负责虚拟化 CPU 和内存，不管任何 IO 设备 —— 它不提供硬盘、网卡、显卡，甚至不负责把操作系统加载进内存, 这减轻了 kvm 的工作量，也给其他应用程序提供了发挥空间。这个在用户态里“给 KVM 填内存、接管 VM-Exit、模拟外设”的程序，就是 VMM（Virtual Machine Monitor）。

QEMU 是全能型 VMM：在 switch 里模拟了主板、BIOS、显卡、USB、传统网卡，什么系统都能装，但代码重、启动慢、攻击面大。

Firecracker 是极简型 VMM：只接管跑 Linux 沙箱必需的几样 I/O，走轻量路线。

#### 附：kvm 接口边界

KVM 的全部能力都通过 `/dev/kvm` 暴露为 3 层文件描述符与一组 `ioctl`，核心归为 5 类：

| 层次              | 代表 `ioctl`                                            | 职责                                                 |
| --------------- | ----------------------------------------------------- | -------------------------------------------------- |
| 系统级（`/dev/kvm`） | `KVM_CHECK_EXTENSION`、`KVM_CREATE_VM`                 | 查询宿主机虚拟化能力、创建空 VM                                  |
| VM 级（内存与脏页）     | `KVM_SET_USER_MEMORY_REGION`、`KVM_GET_DIRTY_LOG`      | 为虚拟机划分物理内存、追踪内存脏页（供快照/迁移使用）                        |
| VM 级（中断与事件）     | `KVM_CREATE_IRQCHIP`、`KVM_IOEVENTFD`、`KVM_IRQFD`      | 内核态模拟中断控制器与时钟、给 virtio 提供低开销事件/中断通道                |
| vCPU 级（状态控制）    | `KVM_CREATE_VCPU`、`KVM_GET/SET_REGS`、`KVM_SET_CPUID2` | 创建虚拟核、读写寄存器状态、定制暴露给 Guest 的 CPU 特性                 |
| 执行循环（`vcpu_fd`） | `KVM_RUN`                                             | 切入 Non-Root 模式原生执行指令；遇到敏感操作或外设访问触发 `VM-Exit` 交回用户态 |

**能力边界**：

- **负责**：CPU 硬件虚拟化、二维页表内存虚拟化、中断/时钟加速、内存脏页追踪。
- **不负责**：内核加载、磁盘/网卡/串口等任何外设模拟、镜像格式、网络转发、进程级安全隔离（seccomp/jailer）以及快照文件的落盘与恢复逻辑。

### firecracker

在看内部设计之前，先看一眼 Firecracker 是怎么用的。它没有图形界面，也没有 `fc run ubuntu` 这种命令行，而是**起一个空进程，通过本地 Unix Socket 发 HTTP 请求把虚拟机拼装起来并启动**。

只需要准备 3 个东西：`firecracker` 二进制、未压缩的 Linux 内核（`vmlinux`）和一个 ext4 根文件系统裸盘（`rootfs.ext4`）。

终端 1 启动一个空壳进程（开机后它会直接变成虚拟机的控制台）：

```bash
rm -f /tmp/fc.sock
firecracker --api-sock /tmp/fc.sock
```

终端 2 通过 `curl` 完成配置并启动：

```shell
# 1. 配置 CPU 与内存
curl --unix-socket /tmp/fc.sock -X PUT http://localhost/machine-config \
  -H 'Content-Type: application/json' \
  -d '{"vcpu_count": 2, "mem_size_mib": 512}'

# 2. 指定内核与启动参数（控制台输出到串口 ttyS0）
curl --unix-socket /tmp/fc.sock -X PUT http://localhost/boot-source \
  -H 'Content-Type: application/json' \
  -d '{"kernel_image_path": "./vmlinux", "boot_args": "console=ttyS0 reboot=k panic=1 pci=off"}'

# 3. 挂载根文件系统裸盘
curl --unix-socket /tmp/fc.sock -X PUT http://localhost/drives/rootfs \
  -H 'Content-Type: application/json' \
  -d '{"drive_id": "rootfs", "path_on_host": "./rootfs.ext4", "is_root_device": true, "is_read_only": false}'

# 4. 启动虚拟机
curl --unix-socket /tmp/fc.sock -X PUT http://localhost/actions \
  -H 'Content-Type: application/json' \
  -d '{"action_type": "InstanceStart"}'
```

第 4 条命令发出后，切回终端 1，百毫秒级就会刷出内核启动日志并进入 `login:`。如果需要联网、挂载宿主机直连管道（`vsock`）或者暂停拍内存快照，也同样是往这个 socket 发 `PUT /network-interfaces/...`、`PUT /vsock`、`PUT /snapshot/create`。

看得出 firecracker 天生就不是给人手动敲命令的，而是给上层编排程序调用的底层零件。

接下来看 firecracker 是怎么设计的，[仓库文档](https://github.com/firecracker-microvm/firecracker/blob/main/CHARTER.md)里就有设计原则：

> 1. **Built-In Security**: We provide compute security barriers that enable
>    multi-tenant workloads, and cannot be mistakenly disabled by customers.
>    Customer workloads are simultaneously considered sacred (shall not be
>    touched) and malicious (shall be defended against). We continuously invest in
>    defense in depth and maintain mechanisms that ensure security best practices.
> 2. **Light-Weight Virtualization**: We prioritize measuring Firecracker's
>    hardware overhead in the dimensions that are important for our customers, and
>    we strive to make this overhead negligible.
> 3. **Minimalist in Features**: If it's not clearly required for our mission, we
>    won't build it. We maintain a single implementation per capability, and
>    deprecate obsolete implementations; resolving exceptions is a high priority
>    issue.
> 4. **Compute Oversubscription**: All of the hardware compute resources exposed
>    by Firecracker to guests can be securely oversubscribed.

译文如下

> 1. **内置安全**：我们提供计算安全屏障，使多租户工作负载成为可能，并且客户无法误将其禁用。客户工作负载同时被视为神圣不可侵犯的（不得触碰）和恶意的（必须防御）。我们持续投入纵深防御，并维护确保安全最佳实践的机制。
> 2. **轻量级虚拟化**：我们优先衡量 Firecracker 在客户所关注的维度上的硬件开销，并努力使该开销可忽略不计。
> 3. **功能极简**：如果某项功能并非明确为我们的使命所必需，我们就不会构建它。每项能力只维护单一实现，并弃用陈旧实现；处理例外情况是高优先级事项。
> 4. **计算资源超额订阅**：Firecracker 向客户机暴露的所有硬件计算资源均可被安全地超额订阅。

AI 画的架构图如下（firecracker 的文档里实在没找到比较好看的架构图）

![Firecracker 内部架构与隔离边界](./assets/design-a-sandbox-service/firecracker-architecture.svg)

从最中心开始说，firecracker 的线程模型是 1+1+n：有一个 API 线程负责处理控制面 HTTP 请求，单独拆开是为了避免影响 vmm 核心逻辑的效率；第二个是 vmm 线程，内部跑着一个基于 epoll 的事件循环，负责 firecracker 的核心逻辑，具体结构待会展开说明；第三类是 vcpu 线程，每一个 vcpu 线程就是虚拟机中的一核虚拟 CPU。

vmm 主要负责三件事：

第一件是引导 Linux 内核：传统虚拟机需要先模拟 BIOS/UEFI 再走 bootloader，而 Firecracker 由 VMM 直接把未压缩的 `vmlinux` 内核和启动参数加载进 Guest 物理内存，再把 vCPU 指令指针指到内核入口开跑（Direct Kernel Boot），省掉了整段固件自检，这是冷启动快的核心原因。

第二件是托管 IO 设备，VMM 把显卡、USB、声卡等桌面外设全砍了，只维护沙箱必需的 4 样设备 —— 对应了我们前面说 kvm 是不关心 io 设备的。四个设备分别是：

1. virtio-blk：把宿主机上的裸盘文件（rootfs.ext4）映射成虚拟机里的硬盘；
2. virtio-net：把宿主机上的 TAP 虚拟网卡接进虚拟机当 eth0；
3. virtio-vsock：宿主机和虚拟机之间的通信管道（宿主机侧是一个普通 Unix Socket），不走 IP、不受防火墙影响，专门给 guest-agent 执行命令和传文件；
4. ttyS0：串口控制台，用来吐启动日志（生产环境可关掉防泄露）。

第三件是管理生命周期与内存快照。在暂停时，VMM 停掉所有 vCPU 和设备调度，整台 VM 几乎不占 CPU。在拍摄快照的时候，冻住所有 vCPU，调 KVM 把寄存器和设备状态导出成 vmstate（几十 KB），再把 Guest 内存写盘成 mem（开启脏页追踪可只导增量）；恢复时直接 mmap 映射 mem 文件，靠操作系统按需分页（用到哪页读哪页），几十毫秒就能还原暂停前的进程现场。

对 io 设备的管理另有两个特殊机制，virtio 和双令牌桶。

**virtio** 是 Linux 虚拟化生态常用的虚拟 IO 手法，并非 Firecracker 独创（但 Firecracker 不常见之处在于彻底放弃了传统硬件模拟，只保留了 virtio）。传统虚拟机为了让 Guest 无感知，会在宿主机里假装出一块真实的 Intel 网卡或磁盘控制器，这虽然足够仿真，但是 Guest 每读写一次模拟寄存器，都会触发一次昂贵的 VM-Exit，这导致发一次包可能要 CPU 从虚拟机切回宿主机来回十几次，宿主机还得维护一整套笨重的硬件模拟状态机。virtio 干脆直接不演了，Guest 内核知道自己跑在虚拟机里，直接把要跑的 IO 成批发到一块内存，最后只通知一次宿主机处理这些 IO 指令。

**双令牌桶**则是用来做多租户 I/O 隔离的限速机制。一台宿主机跑几百个沙箱时，最怕某一个“吵闹邻居”把整台机器的磁盘或网卡打满。Firecracker 给每个 virtio-blk 和 virtio-net 设备都内置了两个独立的令牌桶——一个限 IOPS（每秒操作次数），一个限带宽（每秒字节数）。系统按固定速率往桶里补充令牌，每次 I/O 请求必须同时从两个桶里扣够令牌才能放行，扣空了就暂时排队等待补充。

然后我们往外说 seccomp 和 jailer 机制，这两个体现出了 firecracker 的“纵深防御”。

seccomp 是 Linux 内核自带的过滤 systemcall 的机制，用于给进程设置一个白名单，一旦调用白名单之外的 syscall 就直接杀死进程；而 firecracker 将其进一步精细化到了线程，API 线程、VMM 线程、vCPU 线程各自有不同的白名单，以此来保证恶意代码不会影响宿主机。

jailer 是官方配套的一个 firecracker 启动器，它通过 chroot、namespace 和 cgroup 让 firecracker 进程只能看到运行必须的文件、看不见其他进程、以及从内核层面锁死 firecracker 进程的 CPU/内存 配额，最后切到低权限 uid/gid，全部布置完之后，jailer 通过 execve 原地替换成 firecracker 进程自身——所以 jailer 不会常驻后台，运行时零额外开销。

#### 附：firecracker 接口边界

Firecracker 把底层 KVM `ioctl` 与极简外设封装成了一套本地 Unix Socket HTTP API，核心接口同样分为 5 类：

| 类别     | 代表 HTTP API                                                    | 职责                                                                                 |
| ------ | -------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 算力与启动  | `PUT /machine-config`、`PUT /cpu-config`、`PUT /boot-source`     | 配置 vCPU/内存、CPU 模板、直接加载 `vmlinux` 内核与启动参数                                           |
| 极简外设   | `PUT /drives/{id}`、`PUT /network-interfaces/{id}`、`PUT /vsock` | 挂载裸盘（`virtio-blk`）、绑定宿主机 TAP 网卡（`virtio-net`）、开放直连管道（`virtio-vsock`），支持双令牌桶 I/O 限速 |
| 生命周期   | `PUT /actions`、`PATCH /vm`                                     | 点火开机（`InstanceStart`）、暂停/恢复（`Paused` / `Resumed`）                                  |
| 内存快照   | `PUT /snapshot/create`、`PUT /snapshot/load`                    | 导出/加载 `vmstate`（寄存器与设备状态）和 `mem`（全量或增量内存镜像，靠 `mmap` 按需分页恢复）                        |
| 元数据与观测 | `PUT /mmds`、`PUT /logger`、`PUT /metrics`、`PUT /balloon`        | 注入只读元数据、通过命名管道输出日志与指标、动态回收空闲内存                                                     |

**能力边界**：

- **负责**：单个 Linux microVM 的启停、资源硬限制与 I/O 限速、内存快照、进程内逐线程 `seccomp`（配合 `jailer` 做宿主机防逃逸）。
- **不负责**（需要上层沙箱服务自行补齐）：
  1. **不认容器镜像**：只认 `vmlinux` 与 `rootfs.ext4` 裸盘（OCI 镜像转换需自行处理）。
  2. **不能直接 exec / 传文件**：Firecracker 看不到 VM 内部状态，需在 VM 内运行 `guest-agent` 通过 `vsock` 通信。
  3. **不管硬盘快照**：只导出 CPU 与内存状态，磁盘的 COW 克隆与增量同步需靠宿主机文件系统（ZFS/Btrfs）与对象存储。
  4. **不做网络过滤与路由**：所有出站流量默认不可信，TAP 组网、IP 分配、白名单与 NAT 均需宿主机 `nftables` 实现。
  5. **不管多机集群与调度**：本身只是单机单进程，节点注册、调度选机、并发防双开（单写锁）和空闲休眠都属于控制面职责。

### cloud hypervisor

选择 vm 路线但不代表一定要选 firecracker，cloud hypervisor 和 firecracker 同属于 rust vmm 生态，但是没有那么极致的轻量化，它在性能和功能性的取舍尺度上夹在了 firecracker 和 qemu 中间，如下表所示。

| 维度                        | Firecracker                            | Cloud Hypervisor                                          | QEMU (KVM)                                                                    |
| :------------------------ | :------------------------------------- | :-------------------------------------------------------- | :---------------------------------------------------------------------------- |
| **定位**                    | 极简微虚拟机（Serverless / AI 沙箱）             | 轻量通用云 VM（QEMU 的现代替代）                                      | 全功能传统 VMM 与硬件模拟器（PVE / OpenStack / 通用 VM 底座）                                  |
| **Guest OS**              | **仅 Linux**（直接加载 `vmlinux`）            | Linux 为主，**也支持 Windows**（UEFI 引导）                         | **几乎全部系统**（Linux / Windows / BSD / 老旧系统，支持 BIOS 与 UEFI，且可跨架构仿真）               |
| **共享目录（**`virtio-fs`**）** | **不支持**（只能挂块设备 `virtio-blk`）           | **原生支持**（通过 `vhost-user` / `virtio-fs` 挂载宿主机目录）           | **完整支持**（支持 `virtio-fs`、`virtio-9p` 等多种目录共享方案）                                |
| **硬件直通（GPU / VFIO）**      | **不支持**                                | **支持**（可直通 GPU、NVMe、SR-IOV 网卡等 PCI 设备）                    | **最完善支持**（支持 VFIO GPU / NVMe / USB / PCIe 直通，以及海量传统外设模拟）                      |
| **资源热插拔**                 | **不支持**（仅支持 balloon 回收内存，规格开机定死）       | **支持**（vCPU、内存、磁盘、网卡在线热插拔 + 热迁移）                          | **最成熟支持**（vCPU、内存、磁盘、网卡、PCI 设备在线热插拔 + 成熟热迁移）                                  |
| **内存快照与秒级 Fork**          | **王牌强项**（全量/增量脏页快照 + 按需分页/UFFD 生态成熟）   | 支持基础快照恢复与热迁移，但微沙箱高频 Fork 生态远不如 Firecracker                | 支持传统 VM 快照（`savevm` / `qcow2` / 外部快照），但体积重、恢复慢，**不适合高密度毫秒级 Fork**             |
| **安全隔离配套**                | 自带官方 `jailer` + 逐线程 `seccomp`          | 有逐线程 `seccomp`，**无内置 jailer**（交给上层如 Kata/systemd 做隔离）     | 支持可选 `seccomp`，**无内置 jailer**（通常依赖 libvirt / SELinux / AppArmor / Kata 做外层隔离） |
| **开销与攻击面**                | 极限最小（\~125ms 冷启、几 MB 底噪、Rust 编写、极窄攻击面） | 远轻于 QEMU，Rust 编写；因带完整 PCI/ACPI/更多设备，底噪和攻击面略大于 Firecracker | **最重**（C 语言数百万行代码，通常秒级冷启、几十\~上百 MB 底噪，历史漏洞与攻击面远大于前两者）                         |

cloud hypervisor 看起来未尝不是一个极佳的方案，尤其是当你需要访问 GPU 或者支持 windows 的时候，我们前面提到的 firecracker 的 IO 设备里面并没有 GPU；但是 cloud hypervisor 的上层开源产品稀缺一些，主要是微软和 GitHub 内部在用。

我们很容易想到一个 cloud hypervisor 和 firecracker 的混合架构，默认使用 firecracker 做 sandbox，但是需要 gpu 等能力时就采用 ch sandbox。

### 虚拟化总结

总结一下我们的探索，我们开篇说过 sandbox 就两样东西，调度和虚拟化，而虚拟化领域就算不做 sandbox，他按照隔离层级也就分成那几类，让我们来看一下整个谱面：

| 层级             | 代表技术                                        | 隔离边界靠什么                                      | 共享了什么                        | 启动速度 / 内存底噪                             | 典型场景                                 |
| :------------- | :------------------------------------------ | :------------------------------------------- | :--------------------------- | :-------------------------------------- | :----------------------------------- |
| **1. 线程**      | OS Thread / Goroutine                       | 无安全边界（仅独立栈与寄存器）                              | 进程地址空间、文件描述符、内核              | 微秒级 / KB 级                              | 程序内部并发（**不可用于安全隔离**）                 |
| **2. 语言运行时隔离** | **V8 Isolate**（Cloudflare Workers / Deno）   | JS 引擎垃圾回收堆 + 沙箱上下文                           | 同一个进程 + 同一个 V8 引擎 + 宿主机内核    | **< 5ms** / 几 MB                        | 边缘无服务器函数（只跑 JS/TS）                   |
| **3. 字节码沙箱**   | **Wasm + WASI**（Wasmtime / Wasmer / Fastly） | 编译期内存边界检查（线性内存）+ 能力模型（默认零权限）                 | 宿主机进程 + Wasm 运行时 + 宿主机内核     | **微秒\~毫秒级** / 几百 KB\~几 MB               | 多语言插件、边缘计算（不能直接跑常规 Linux 生态）         |
| **4. 进程**      | OS Process（Linux `fork/exec` + `seccomp`）   | **硬件 MMU 虚拟地址空间**（页表隔离）                      | 宿主机内核、文件系统视图、网络栈、PID 树       | 几毫秒 / 几 MB                              | 操作系统最基本的故障与内存隔离单元                    |
| **5. 容器**      | Docker / containerd / `runc`                | `Namespace`（视图隔离）+ `cgroup`（资源限额）+ `seccomp` | **宿主机 Linux 内核**（直接发系统调用）    | 百毫秒级 / 几\~几十 MB                         | 常规微服务、可信代码交付                         |
| **6. 用户态内核**   | **gVisor（Sentry）**                          | 在容器和宿主机之间插一层 Go 写的**用户态内核**拦截 syscall        | 宿主机硬件 + 极少量宿主机 syscall（约几十个） | 百毫秒\~亚秒级 / 几十 MB                        | 云上多租户不可信容器（如 GKE Sandbox / Modal 早期） |
| **7. 虚拟机（VM）** | **Firecracker / Cloud Hypervisor / QEMU**   | **CPU 硬件虚拟化（KVM）** + 独立 Guest 内核             | 仅共享物理硬件与极薄的 KVM/VMM 层        | 125ms（MicroVM）\~ 秒级（QEMU） / 几 MB\~上百 MB | 强隔离多租户 AI 沙箱、安全跑 DinD、任意 Linux 软件    |

当然由于我们目前的具体业务需求，以及 Agent 对 Linux bash 环境的熟悉，本文重点讨论的是 vm 这一层，我们的实践和业务需求拒绝了容器和 gVisor，而在 vm 层我们看到了 firecracker、cloud hypervisor、qemu 这些不同性能/功能取舍的代表性项目。

### 一篇参考文章

撰写本文时，我读到一篇自称 infra 开发者写的文章，内容不可全信，但也有可取之处。

> <https://zhuanlan.zhihu.com/p/2013129657785010104>

## 可参考的开源项目

聊到这里，我们来看看目前有哪些开箱即用的、基于 firecracker 和 cloud hypervisor 的开源 vm sandbox 项目。挑四个值得看的聊聊：E2B、Perplexity SPACE、OpenSandbox（加上 Fast Sandbox）和 Kata Containers。

### E2B Embed

[E2B](https://github.com/e2b-dev/runtime) 是最近比较火的一个 sandbox 方案，Go 写的，Apache-2.0 开源，比较成熟的一个方案，但有两个致命问题：首先跑起来太重了，需要 Postgres、Redis、ClickHouse，其次只支持单机创建 sandbox，多机自托管需要付钱。

不过他倒是有一个值得借鉴的思路，启动沙箱默认不是冷启，而是从预热好的模板快照恢复。

### Perplexity SPACE

[SPACE](https://github.com/perplexityai/SPACE) 是 Perplexity 在 2026 年 10 月开源的 Firecracker 沙箱平台，Rust 写的，Apache-2.0。

这个项目比较像我一开始预想的架构，调度上它默认跑在 K8s 里，一个沙箱就是一个 Pod，由 `kube-scheduler` 选机器，节点上靠自定义的 `containerd-shim-space-v2` 把 Pod 劫持成 Firecracker microVM；不想走 K8s 也可选 Direct 模式，直接按节点注册表往裸机发；兼容 e2b 接口。

个人认为 k8s 调度其实是相对较慢的，你启动个 sandbox 总不能调度比启动慢吧。下面的 fastsandbox 在这方面的处理倒还可以，其实换做是我会考虑彻底放弃 k8s。

这个项目主要问题在于太新了，我看了下仓库最近的提交：

1. 连一个正式的 Release / Tag 都没发
2. 资源准入与限额的功能前两天才刚 merge
3. 一些恶性 bug 还没修

还有很多其他类似的“居然还在解决这种问题”，几乎是没办法上生产的。

### OpenSandbox + Fast Sandbox

阿里的 [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) 有一个额外的 [Fast Sandbox](https://github.com/opensandbox-group/fast-sandbox)，专门给它加上了 Firecracker 后端，运行时结构有点重，大概如下：

```text
应用 → OpenSandbox API / SDK → opensandbox-server → Fast Sandbox (Fast-Path gRPC) → Fastlet Pod → Firecracker microVM
```

对这个方案我唯一不满意的点主要在于仍然在用 opensandbox 的接口设计，这套接口设计对底层组件的控制力非常有限，这样的接口设计水平我是不满意的。

### Kata Containers

[Kata Containers](https://github.com/kata-containers/kata-containers) 是另一条路。它不是专门给 AI Agent 做的沙箱平台，而是标准的 K8s 安全容器运行时，目标就是让 Pod 跑在轻量虚拟机里，用起来还跟普通容器一样。

Kata 最大的好处是同时支持 Firecracker（`kata-fc`）、Cloud Hypervisor（`kata-clh`）和 QEMU（`kata-qemu`）。前面提过 Firecracker 和 Cloud Hypervisor 混合部署的想法，在 Kata 里其实开箱就能做到：同一个 K8s 集群配两个 `RuntimeClass`，普通沙箱调度到 Firecracker，需要挂载共享目录或者直通 GPU 的调度到 Cloud Hypervisor，而且 Kata 经过这么多年（包括 Azure AKS 生产在用），稳定性和 K8s 生态融合度都没得说，跑 DinD 也自然安全。

但它的问题也很明显：受制于 OCI / CRI 协议和 K8s Pod 模型本身，底层 VMM 的很多能力压根没有被暴露出来。CRI 接口里就没有内存快照和 Fork 这类语义，如果只是给 K8s 容器做安全加固，Kata 确实很称职；但放到我们需要 snapshot、跨机恢复甚至分叉的沙箱场景下，它就严重不符合需求了。

## 调度

我们通过对比 k8s 的方式来初步思考一个沙箱的调度应该是什么样的：K8s 是为长生命周期微服务设计的，要解拓扑容灾、反亲和性、PVC 绑定、滚动升级，链路是 `API Server → etcd → Scheduler → Kubelet → CRI → containerd` 的多层异步状态机。而 Sandbox 是 **短命、高频、单机自包含、延迟敏感** 的 —— Firecracker 自己冷启动只要百毫秒，调度如果走多层异步队列耗掉几百毫秒，MicroVM 的速度优势就白费了。

既然决定自己写调度而不是套 K8s，我们就得先想清楚，一个沙箱调度器到底要解决哪些问题。不过我对调度系统了解的很少，本文也是一边学一边写，上半虚拟化部分在落笔之前我已经有一定的虚拟化知识基础，调度系统没有。

### 过滤与打分

调度系统要解决的最基本的问题就是“沙箱要部署在哪个节点”，如何判断呢？首先不能是已经下线的节点，其次能力要匹配、不能处于摘流状态。能力匹配是指，比如需要检查节点剩余内存和存储是否充足，或者更复杂一些的能力匹配，比如我们想创建一个能使用 GPU 的沙箱，但是某节点只部署了 firecracker 没有 cloud hypervisor，那么调度器就可以直接 pass 这个节点；**摘流（Draining）** 是调度器常见的一个功能，某个节点可能需要维护，那么管理员可以设置它进入摘流状态，此时它已有的工作可以继续，但不会接收到新的任务。

上面这些判断都是“硬性的”，或者说 “排除绝对不可能部署的节点”，这样的判断规则是很简单的，真正的战场在于剩下可用节点里怎么选。我们先看下面三组具体的集群状态和可能的选择策略

![](./assets/design-a-sandbox-service/scheduling-strategies.svg)

看 **A 组**，A1负载高，A2 、A3 几乎空闲，如果这三台是你自建的固定物理机，反正 24 小时开着，我们当然希望把压力摊薄、减少沙箱之间的邻居干扰，这时就应该走**均衡打散（Spread）**，选 A2；但如果你的节点池跑在按量计费的云主机上，或者想把空闲机器关机省电，那反过来应该走**集中装箱（Bin-packing）**，继续往 A1 里塞，直到 A1 逼近水位阈值再去唤醒 A2。

看 **B 组**，B1 CPU占用高，B2 内存占用高，这怎么分？取决于你要调度的沙箱是什么样的任务类型，如果里面跑的是一个harness，那就是一个不怎么占CPU的沙箱，可以派给B1；如果你是想做一些比如CICD的编译任务，那就是更吃CPU —— 当然内存和IO 也比较吃，可以考虑给 B3。

看 **C组**，快照缓存对 sandbox 至关重要，因为快照体积可能非常大，有无缓存的启动效率会相差几百倍，此时又要综合考虑缓存和资源占用，以及这个任务到底是否是延迟敏感的，如果追求启动速度，那就选C1，如果追求运行稳定，那就选C2或C3。

经过上述的讨论，我们可以得到一个简单的结论：即使是上述 ABC 这样固定的场景，我们也会有不同的选择倾向，更别说我们无法考虑所有的情况，**所以理想的调度策略必然是可以被用户动态调整的**。

> 同时我再提出另一个问题：**既然我们无法得到一个最优的调度策略，那我们能否开发出一个系统，在运行时进行判断，或者辅助管理员判断，管理员配置出的调度策略是否是当前场景最优的？** 这个问题十分宏大，我们暂时按下不表。

上面的软性和硬性两个问题通常在经典的调度系统中通过**过滤（Filtering）** 与**打分（Scoring）** 来实现，前者用硬约束排除绝对不能部署的节点，后者用可配置的策略从候选节点里挑出最合适的那一台，我们刚刚所说的希望调度策略可以被管理员调整，其实就是让管理员可以自行配置过滤规则和打分维度。

但这套模型其实建立在几个非常理想化的假设之上：一次只来一个请求、节点状态实时准确、集群永远放得下、沙箱建完就不再变动，而且硬件和网络永远不出错。后文我们会逐一打破这些假设，看看一个真实可用的调度器还会长出哪些模块。目前先看一下过滤与打分的实现思路。

#### 实现思路

简单的接口如下：

```ts
type FilterResult = { ok: true } | { ok: false; reason: string }

interface Filter {
  name: string
  check(req: ScheduleRequest, node: Node): FilterResult
}

interface Scorer {
  name: string
  // 必须归一化到 0 ~ 100
  score(req: ScheduleRequest, node: Node): number
}

interface ScheduleProfile {
  filters: string[]
  scorers: Array<{ name: string; weight: number }>
}

function selectNode(
  req: ScheduleRequest,
  nodes: Node[],
  profile: ScheduleProfile,
  registry: { filters: Map<string, Filter>; scorers: Map<string, Scorer> },
): Node | null {
  const filters = profile.filters.map((name) => registry.filters.get(name)!)
  const scorers = profile.scorers.map(({ name, weight }) => ({
    scorer: registry.scorers.get(name)!,
    weight,
  }))

  // 1. 过滤：硬约束淘汰不合格的节点
  const candidates = nodes.filter((node) =>
    filters.every((f) => f.check(req, node).ok),
  )
  if (candidates.length === 0) return null

  // 2. 打分：各维度归一化分数加权求和
  let bestNode = candidates[0]
  let bestScore = -Infinity

  for (const node of candidates) {
    const total = scorers.reduce(
      (sum, { scorer, weight }) => sum + scorer.score(req, node) * weight,
      0,
    )
    if (total > bestScore) {
      bestScore = total
      bestNode = node
    }
  }

  return bestNode
}
```

这里有两个容易被忽略的细节：

第一，`Filter` 返回的不是一个简单的 `boolean`，而是带淘汰原因的结果。当所有节点都被刷掉、调度失败时，直接能告诉管理员“3 台内存不足，1 台在摘流，1 台不支持 Cloud Hypervisor”，排错体验会好很多。执行时也可以把便宜、容易淘汰的规则放前面（先查在线和摘流，再查 VMM 能力，最后算资源余量），尽早短路。

第二，所有 `Scorer` 必须把分数**归一化到同一个区间（比如&#x20;**`0 ~ 100`**）**。这是整个打分模块能不能“可配置”的前提：如果内存打分器返回的是 `0 ~ 1` 的小数，而缓存命中打分器直接返回 `50`，那管理员调权重的时候根本没法直观理解每个数字的含义。

有了这层抽象，前面图里 A、B、C 三组的策略分歧就都不需要改代码了，直接变成几份可以存进数据库、随时热更新的策略模板（Profile）：

```ts
const profiles: Record<string, ScheduleProfile> = {
  // 自建物理机默认策略：偏打散 + 保内存 + 兼顾缓存
  default: {
    filters: ['node-ready', 'not-draining', 'vmm-capable', 'resource-fit'],
    scorers: [
      { name: 'free-memory', weight: 50 },
      { name: 'free-cpu', weight: 20 },
      { name: 'cache-locality', weight: 30 },
    ],
  },

  // 云主机缩容场景（A 组选 A1）：集中装箱
  'cost-saving': {
    filters: ['node-ready', 'not-draining', 'vmm-capable', 'resource-fit'],
    scorers: [
      { name: 'most-allocated', weight: 80 },
      { name: 'cache-locality', weight: 20 },
    ],
  },

  // 重算力编译场景（B 组选 B2/B3、C 组选 C2）：算力与余量优先
  'ci-build': {
    filters: ['node-ready', 'not-draining', 'vmm-capable', 'resource-fit'],
    scorers: [
      { name: 'free-cpu', weight: 50 },
      { name: 'free-memory', weight: 40 },
      { name: 'cache-locality', weight: 10 },
    ],
  },
}
```

这里顺带解决了一个很现实的问题：同一个集群里往往同时跑着“等 LLM 吐字的 harness 沙箱”和“重编译的 CI 沙箱”，全局只有一份权重并不够用。做成多套 `Profile`，管理员在后台配好策略模板，业务方创建沙箱时只管声明自己要哪个模板（不传就走 `default`），既灵活，也不会把底层调度细节暴露给调用方。

另外实际实现的时候我们还要注意，控制面决定分配给某个节点之后，就真的可以分配吗？其实并不一定，这就涉及到心跳滞后问题。

#### 插入：亲和性与污点

过滤和打分这两个概念背后，还有两组经典调度术语很值得顺带讲一下，它们正好都能直接塞进我们上面写的 `Filter` 和 `Scorer` 接口里。

第一组是**亲和性与反亲和性（Affinity / Anti-Affinity）**。所谓亲和，就是“尽量往某类节点凑”。前面 C 组里我们为了跳过拉盘、优先选已经缓存了基础盘或快照的机器，在调度领域就叫**数据/缓存亲和性（Data Locality / Cache Affinity）**，落到代码里就是一个 `Scorer`（命中缓存打 100 分，没命中打 0 分）；如果业务要求必须命中才准启动，也可以把它升级成一个 `Filter`。反过来，\*\*反亲和性（Anti-Affinity）\*\*就是“尽量别凑在一块”——比如同一个用户的多个沙箱，或者某组需要互相隔离的评测任务，最好分散到不同物理机上，避免某台机器一挂全军覆没，或者几个重 IO 沙箱挤在一块盘上互相拖慢。

第二组是**污点与容忍（Taints & Tolerations）**。如果说亲和性是从“沙箱”的视角去挑节点，污点就是反过来——由“节点”主动声明“普通任务别往我这儿放”。前面提过的**摘流（Draining）**，本质上就是给节点打了一个不接新任务的污点。它的延伸用法很实用：比如集群里有一两台插了昂贵 GPU 卡的节点，平时如果放任普通 CPU 沙箱调度上去，很快就会把内存占满，真需要 GPU 的沙箱来了反而没位置。给这台机器打上 `gpu-only` 污点，再在 `Filter` 里加一条规则——只放行明确声明“容忍这个污点”的 GPU 沙箱，就能把稀缺硬件干净地保护起来。

### 更复杂的问题

说实话，我也很想在这里一口气把这些问题讲清楚，但是碍于能力做不到，下面的问题许多是分布式领域的，我对此零接触，所以这一节基本上可以当做视野拓展和科普。

> 读完这一节会发现 **「调度系统」本质上是由两门完全不同的问题拼在一起的**：**资源分配和分布式。**
>
> 资源分配方面，过滤、打分、打散 vs 装箱、公平性、抢占、资源碎片、预热池，哪怕只有一台单机，操作系统内核也要解这些问题。
>
> 分布式方面，心跳滞后、惊群、乐观并发、CAS 单写锁、`epoch` 防过期指令、双向对账，换去写一个分布式数据库、任务队列或者支付系统，会遇到一模一样的套路。

#### 并发与心跳滞后

我们来打破第一个假设，真实情况下，节点状态不是实时同步的，请求也会并发。

在 control-plane / worker 架构里，控制面对节点的资源占用的了解，依靠节点每隔几秒发送心跳获取。如果在两次心跳的空档里，瞬间涌进来 20 个创建沙箱的请求，控制面看到的还是同一份旧余量，打分结果一模一样，20 个请求会全部砸向分数最高的那一台机器。如果再加上上一节提到的“同分默认选第一个”，哪怕有几台完全空闲的机器，流量也会瞬间把其中一台打爆。

> **惊群现象**：一个事件的发生，导致大量等待者被同时唤醒，但最终只有一个能成功处理该事件，其余被唤醒者白白消耗了系统资源后，又被迫重新休眠。

解决思路有三个方向：

1. 控制面不完全依赖心跳，让控制面可以预估每一个沙箱大约会占用多少资源。
2. 打散热点，打分选机没必要死盯第一名，可以在分数最高的几个候选里面选几个top-K，把负载在 K 个得分最高的节点里面打散
3. 节点拒绝，这是 Google 经典调度论文 *Omega* 里的思路，其实我们如果是单控制面的情况的话不太用得上，但如果有多个控制面呢？那么可以直接让控制面乐观认为 “我预估该节点可以承受负载，就可以直接下发，不需要考虑其他控制面是否发送新的负载”，然后让节点自己决定能否接受该负载，如果不能就重新调度 —— 更形象一点我们可以说调剂。

#### 过载、配额与回收

接下来打破第二个假设：集群不是无限大的，总有所有节点都被 Filter 刷掉、实在放不下的时候。

需求大于供给时，调度器面临的第一个选择是**直接拒绝还是排队**。如果选择直接拒绝（反压），上游业务立刻就能收到明确的容量不足错误，决定要不要重试或切降级路径；如果选择排队，简单的先来后到（FIFO）很快会撞上两个经典问题：一个是**队头阻塞（Head-of-Line Blocking）**，排在最前面的大规格沙箱放不下，把后面一堆明明能立刻跑起来的小沙箱全堵死了；另一个是**公平性**，A 用户一口气塞进来几百个请求，B 用户只建一个沙箱也得排到天荒地老。所以在多租户沙箱服务里，**租户配额（Quota）** 通常是硬门槛——在进调度器之前就先按租户限制并发上限和总内存，防止一个用户把整片集群吃光。

还有一个思路，集群满了之后能不能“清理垃圾”？在传统调度领域，这里有两个对应的动作：**抢占（Preemption）** 是指新来一个高优先级任务，调度器主动把低优先级任务停掉让位；**驱逐（Eviction）** 是指某台节点自己快撑不住了（比如内存逼近 OOM、磁盘快满），节点主动把部分实例踢出去自保。对普通微服务来说，抢占和驱逐都十分粗暴，基本等于直接杀进程；但 VM 沙箱在这里有个天然优势——**拍快照休眠**。一个闲置了一段时间的沙箱，或者低优先级的沙箱，并不需要真的销毁，调度器可以把它冻住，拍个快照再关机，事后再择机恢复 —— 择什么时候的机呢？ 调度问题的复杂性就在于此了。

再往深一层看，集群跑久了还会遇到**资源碎片（Fragmentation）** 问题：比如 4 台机器每台只剩 2G 内存，整个集群加起来还有 8G 余量，但新来一个要 4G 内存的沙箱却一台都塞不进去。传统容器一旦落到某台机器上就很难搬家，而支持快照跨机恢复（甚至热迁移）的 VM 沙箱，理论上可以通过**重调度（Descheduling）** 把零散的小沙箱休眠并集中恢复到同一台机器上，把碎片整理出来。

而如果连回收闲置沙箱都腾不出空间，那就和前面 A 组提到的装箱策略闭环了：持续高水位时触发扩容开新机，低水位时靠装箱把任务收拢、把空出来的机器摘流下线。

#### 生命周期、故障与对账

再打破最后两个假设：沙箱不是创建完就不管的，而且网络会超时、机器会宕机。

考虑一个情况，后台的闲置回收任务刚刚判定某个沙箱超时、准备给它拍快照休眠，就在同一秒，用户发来一条 exec 命令要唤醒它；或者创建请求因为网络抖动超时了，调用方发起重试，结果同一个沙箱在两台不同的机器上各启动了一遍，这种异常轻则状态不一致，重则**脑裂**。

> “脑裂”本身源于分布式系统。它描述的是一个集群因为网络分区或节点故障，分裂成两个或多个独立部分，每个部分都认为自己是“正统”，并同时对外提供服务的状态。这种状态会导致数据不一致、资源冲突等问题。

解决这个问题，核心就靠两个数字和一个后台机制。

第一个数字是**状态版本号（**`rev`**）**，用来在控制面做**单写锁**。所有生命周期变更不能先去调节点、完事再改数据库，而是必须先在数据库里用条件更新（CAS）抢占过渡态，比如把状态从 `suspended` 改成 `resuming` 时，SQL 同时校验旧状态和旧版本号：

```sql
UPDATE sandboxes
SET state = 'resuming', rev = rev + 1, epoch = epoch + 1
WHERE id = $1 AND state = 'suspended' AND rev = $2
```

谁更新成功，谁就拿到了这次操作的唯一执行权，才有资格去调节点；并发进来的第二个请求拿着旧的 `rev` 去改，影响行数为 0，直接退出，从源头上杜绝了同时休眠又唤醒的竞争。

第二个数字是**实例代际号（**`epoch`**）**，在分布式系统里常叫 **Fencing Token**。在原节点上做热暂停、热唤醒时，底层还是同一个 VM 进程，`epoch` 不变；但只要经历冷休眠重新选机恢复，或者进入销毁流程，`epoch` 就会加一。控制面每次调节点都带上当前 `epoch`，节点侧按沙箱 ID 串行处理请求并校验这个号——哪怕一条在网络里堵了半分钟的旧删除请求突然迟到了，节点一看它的 `epoch` 比当前实例小，直接拒绝，绝不会误杀刚恢复出来的新 VM。

光靠请求链路还不够，因为节点本身可能突然断电、重启，或者网络在“节点已经启动成功、但回包丢了”的那一刻断开，导致控制面数据库里的记录和节点上实际跑着的 VM 对不上账。所以最后还需要**双向对账（Reconciliation）**，直接复用节点的心跳就能完成：

节点每次发心跳时，顺手把自己本地正在跑的沙箱 ID 和 `epoch` 清单报上来。控制面拿着这份清单和数据库比对两个方向：如果节点报上来一台数据库里已经销毁、或者 `epoch` 已经过期的 VM（孤儿实例），控制面就在心跳响应里把它放进清理列表，让节点核对后销毁；反过来，如果数据库里记着某台沙箱是 `running`，但对应节点连续发回的新鲜心跳清单里都没有它，说明这台 VM 已经悄无声息地挂了，控制面就把它标成异常，避免后续流量继续打过去。

#### 预热

写到这里，调度器已经能选机、抗并发、防过载、扛故障了。但如果再往前逼一步，打破默认思维——“请求来了，再走一遍选机、克隆盘、开机的流程”——还能怎么优化？

前面聊 E2B 的时候提过一个很聪明的做法：启动沙箱默认不是冷启，而是从预热好的模板快照恢复。顺着这个思路，调度层其实可以把**调度的时机前移**，在各节点上按常用模板维护一个**预热池（Warm Pool）** —— 其实就是做读取缓存了，那是另一个话题，这里只是点出来提供一个思路。

## 从第一性原理看分布式

上面的一些分布式问题我自己读完都感觉无从下手，我们从根本去理解分布式系统的问题是如何产生的，本质是因为分布式系统同样打破了单机编程的假设前提：

| 我们习以为常的单机前提                                                     | 分布式系统会有什么问题                                                                             | 分布式理论支柱                                   |
| :-------------------------------------------------------------- | :-------------------------------------------------------------------------------------- | :---------------------------------------- |
| **1. 结果确定** 单机里调一个函数，要么成功返回，要么抛异常；要么整台机器断电大家一起死。                | 控制面活着，`worker` 挂了；或者两边都活着，但网线抖了一下。调用超时时，你进入了一种单机里不存在的第三状态：**未知**，既不知道对方收到消息没有，又不知道结果如何。 | **支柱一：不确定性与终态收敛** （幂等重试、状态对账）             |
| **2. 时间顺序确定** 同一个进程里，第 10 行一定在第 11 行之前执行，拿同一个内存地址看到的先后顺序是绝对一致的。 | 两台机器的系统时钟会漂移；网络包可能后发先至；某个进程可能因为 GC 或内核调度突然卡住 10 秒再醒来继续发包。                               | **支柱二：逻辑时间与顺序门禁** （逻辑时钟、租约、Fencing Token） |
| **3. 上锁和通信成本低** 所有线程读的是同一块内存，想防并发冲突，加一把 `mutex` 纳秒级就搞定了。        | 控制面和 `worker` 各自守着自己的内存，信息只能靠发消息同步（所以视图必然滞后）；而且跨网络加锁既慢又怕持锁者突然失联。                        | **支柱三：状态归属与并发控制** （共识/强一致存储、CAS、乐观并发）     |

### 结果不确定

考虑这个情况：控制面调 `worker` 创建沙箱，5 秒后超时了。此时你分不清是“请求丢在半路”、“`worker` 刚建完盘断电了” 还是 “其实 sandbox 创建成功了，只是响应包丢失”。

简单的解决办法是重试+唯一id保证**幂等**，通过唯一id，即使对方重复收到消息，也知道这是同一请求的重试，不会重复创建 sandbox。

> **幂等（Idempotent）** 的核心意思是：**同一个操作执行一次，和执行多次，产生的最终效果相同**。多执行几次不会让结果“叠加”或“变坏”。

k8s 给出的参考答案是声明期望状态 + reconcile，调用方只管把“我想要一个沙箱”写进数据库，后台循环不断比对“账本里想要的”和“节点上实际跑的”，对不上就修，直到两边一致（类似这种循环的思想都可以叫做 reconcile，并非 k8s 独有）。

但是 reconcile 正是 k8s 调度慢的原因，如果盲目适用就很容易出现我们之前说的调度比 firecracker 启动还慢的情况。不过也不是完全不可取，我们可以正常请求走幂等重试，在后台通过 reconcile 代替心跳来维护状态一致。

### **时间顺序不确定**

考虑这个例子：控制面先后发了两条指令：先“销毁沙箱”（旧请求），10 秒后又“恢复沙箱”（新请求）。但第一条请求在网络里卡住了，晚到了一步。

这里我们可以比较容易的想到简单解法：逻辑时钟。多机物理时钟会漂移，所以时间戳并不能可靠的判断顺序，所以对于同一控制面发出的请求，只需要它自己打个顺序标记即可。

但是如果有多个控制面呢？一个最简单的解法就是，由一个强一致的中心来发号，当然它很容易成为性能瓶颈，因此这个中心尽可能只负责发号。如果这个中心挂了呢？那就重新选举 —— 我们重新发明了大名鼎鼎的 Raft：

1. 只有 leader 节点能发号，每个 leader 都有“第几任”的标记 `term`
2. 集群内同一时间只有一个 leader
3. 某个普通节点发现 Leader 失联，把自己的 `term` 加一并发起投票
4. 如果普通节点重新收到了旧 leader 的信号，通知旧 leader 退位

如果中心性能瓶颈了呢？那就**分片**：我们把整个集群分成 n 片，每一片内都有奇数个控制面，防止控制面挂掉+方便 raft 选举，这样发号压力就分散到了每一个分片。

> 还有一种更变态的，连中心都不要，则退化到完全去中心化的 Lamport Clock / 向量时钟，不过那通常用在分布式存储里，脱离了 control-plane/worker 架构了。

### 上锁和通信成本高

最后打破第三条单机编程的物理前提：单机里所有线程共享同一块内存，想防并发冲突，加一把 `mutex` 纳秒级就完事了；但在分布式里，控制面和 `worker` 各自守着自己的内存，跨网络加锁既慢，又容易出事。

考虑一个场景：多个无状态控制面实例同时收到请求（或者后台闲置回收和用户唤醒同时触发），两边都读到同一个沙箱正处于 `suspended`。

如果照搬单机思维，很自然会想到加一把悲观锁——比如在数据库里开个事务 `SELECT ... FOR UPDATE` 锁住这行，或者去 Redis 抢一把分布式锁，握着锁去调 `worker`，等几百毫秒 VM 起来之后再解锁。但这套做法在分布式里有两个硬伤：一是跨网络调用期间一直占着数据库连接和行锁，很容易把连接池拖垮；二是如果持锁的控制面调到一半崩了，或者锁超时过期，第二个控制面抢到锁开始干活，原来的请求却还在半路上，照样会撞车。

前人的解法是把思路反过来：**不跨网络持长锁，而是走共享状态 + 乐观并发**。具体就是前面「生命周期」里那两步的组合：

- **短事务 CAS 抢过渡态**：用 `UPDATE ... WHERE id = $1 AND state = 'suspended' AND rev = $2` 在毫秒级把状态改成 `resuming`，事务立刻提交释放数据库锁；之后慢慢去调 `worker`，哪怕别的请求并发进来，看到状态已经是 `resuming` 也会直接退出。
- **执行端兜底 + 失败重选**：如果是多控制面并发选机撞车（心跳视图滞后），也不在控制面加全局大锁，而是乐观下发，由 `worker` 本地加锁做原子准入，放不下就拒绝、控制面重选次优节点（Google *Omega* 调度论文的核心思路）。

## 最后

了解了这些分布式问题之后再重新看上面调度的问题看起来就没有那么难了，碍于个人精力和能力，调度和分布式部分有很多地方逻辑不连贯，讲的不清不楚，内容其实可以整合起来讲的更好一些。