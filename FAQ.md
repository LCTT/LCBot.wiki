### 如何让机器人持久化运行
参看 [如何让机器人持久化运行](https://github.com/LCTT/LCBot/wiki/Daemon)

### 如何让机器人在后台运行？
使用`screen`或`tmux`来使命令运行在后台。

### 二维码扫描不了怎么办？
如果你是本地调试，将 https://github.com/LCTT/LCBot/blob/master/bot.py#L11 的 True 改为 False
如果是服务端调试，换用 xshell putty 等工具

### Xshell 下二维码都是特殊字符，无法扫描怎么办？
去掉Xshell 设置中 终端中的 ** 韩中日语言中的不确定字符处理为宽字符 ** 的勾选
也可以使用如下命令`sudo localectl set-locale LANG=en_US.UTF-8`修改console的输出语言

### 执行 `python3 bot.py` ，提示 `IndexError: list index out of range` 怎么办？

这个报错是说你要查找的对象没有在list中，说明你设置的puid不对。

一般情况下是没有修改或修改的不对 [admins](https://github.com/LCTT/LCBot/blob/master/bot.py#L34) 和[groups](https://github.com/LCTT/LCBot/blob/master/bot.py#L43)

### 为什么没有成功邀请好友？
邀请好友需要被邀请者是你的好友，所以你需要设置你的微信加好友的策略为，需要验证加好友。当然，无论他的验证信息是什么，都会被同意的。

### 初始化会删除用户信息？
不会的，初始化是为了下载用户的信息和群信息，方便后续的索引查找