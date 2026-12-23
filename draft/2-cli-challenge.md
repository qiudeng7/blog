# CLI 挑战

我计划给自己设置一些挑战，按照使用场景的频率由高到低，
让我的日常开发活动从 GUI 完全迁移到 CLI。

zsh、git、chezmoi、vim 这些工具的基础操作我原本就已经会用一些了，
这个挑战我将在这些基础上继续，但是可能仍然会进行一些更高级的配置。

## 原因

我发现我给 agent 添加的 tools 我自己都没办法用，
有时候我不想干扰 ai 工作又想自己简单查看某些情况，
但是这些比如 阿里云cli、github-cli、gitea-cli、搜索文件命和文件内容、检查服务器资源占用，
这些操作我都不太会在 cli 中进行，那么我只能在多个 GUI 中穿越，
真的非常麻烦，尤其是很多国产应用的 GUI 做的非常糟糕。

我一开始的逻辑是想让所有我的 Agent 能接触到的工具，
都必须同时提供 gui 和 cli 两种访问方式 —— 但是这可行性太低了，我宁愿自己去学cli。

## 终端、窗口复用和编辑器入门

终端、窗口管理、文本编辑，这三类是最基础的需求。

终端我暂时在 windows 下用 windows terminal，mac 下用 iterm，
未来如果我变得很极客会需要其他的终端，但是目前这两位够我用了。

窗口管理用 zellij, 比 tmux 更新手友好.

编辑器用micro, 原因同理, 我会一些vim, 但是并不能像 vscode 那样得心应手.



### zellij

学习 zellij 不太需要大脑思考，它自带快捷键提示，只需要练习直到肌肉记忆即可，熟练之后可以关闭快捷减提示。想看官方文档可以读 https://zellij.dev/documentation/introduction.html

第一步，配个主题，`.config/zellij/config.kdl` 搜索theme，改成 `theme "xxxx"`，我选 nord，可用主题列表： https://zellij.dev/documentation/theme-list.html

第二步，理解 zellij 资源抽象和操作

```text
zellij-server           理论上可以在windows连接linux上的server，但是没什么用
└─ session              每个 session 一个后台进程，detach 后继续跑
   ├─ client            attach 上来的终端连接，一个 session 可以多人共享
   ├─ tab               tab，每个都有 index + name
   │  └─ pane           pane的标识是 terminal_<n> / plugin_<n>
   ├─ floating panes    浮层，不属于 grid 布局，按需显示
   └─ swap layout       保存每个tab采用的布局方案
```

第三步，配置 zshrc 自动进入 zellij 的某个session（除非在 vscode 终端下）:

```bash
# Zellij auto-start, except in vscode terminal
if [[ "$TERM_PROGRAM" != vscode && -z "$VSCODE_SHELL_INTEGRATION" && -z "$ZELLIJ" ]]; then
  zellij attach -c main
fi
```

剩下的就是等逐渐熟练 cli 和快捷键操作之后，可以开启 `default_layout "compact"`，
这会合并上下两个 bar，不会显示太多的信息。

### micro

micro 的退出键是 ctrl+q ,会跟 zellij 的退出 session 键冲突, 有两个解决思路，
一个是给 zellij 配了 autolock 插件，并且把 lock 键改成 `ctrl + ]` ，
这样 zellij 会自动在进入 micro 的时候锁定快捷键，
避免和 micro 快捷键冲突，按下 `ctrl+]` 就可以解锁 zellij 快捷键。

micro 的基本操作和 windows 上的软件习惯一致, 可以打开 micro 之后按 alt+g 查看快捷键提示; ctrl+e打开命令面板; 
ctrl+g 打开帮助文档 ---- 也是唯一的帮助文档

我给 micro 只配了一个跟随终端默认主题, 以及 ctrl+backspace 删除整个单词, 体验上基本就没什么问题了, 适应软件本身的快捷键即可。



## 挑战一：窗口管理、shell和编辑器

一个很常见的场景是，我们需要一边编辑文件（或者和ai聊天），然后切换到另一个屏幕执行一些命令（比如git提交，或者翻阅ai编辑后的项目结构）之类的。

练习之后我发现从micro切到另一个tab非常繁琐，先`ctrl + ]`解锁zellij, 再`ctrl + t` 进入zellij tab模式，再按右方向切屏，这个过程有三个问题：
1. 这会是一个很频繁的切屏操作，步骤却这么多
2. `ctrl + t`很不好按
3. 右手从 `]` 到小键盘也很不好按  




## 挑战二：zellij 滚动模式




## 挑战三：micro高效率阅读 


屏幕滚动和查询
