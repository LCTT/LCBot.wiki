### 如何让机器人持久化运行
参看 [如何让机器人持久化运行](https://github.com/bestony/LCBot/wiki/Daemon)

### 二维码扫描不了怎么办？
如果你是本地调试，将 https://github.com/LCTT/LCBot/blob/master/bot.py#L11 的 True 改为 False
如果是服务端调试，换用 xshell putty 等工具

### 执行 `python3 bot.py` ，提示 `IndexError: list index out of range` 怎么办？

这个报错是说你要查找的对象没有在list中，说明你设置的puid不对。

一般情况下是没有修改或修改的不对 [admins](https://github.com/LCTT/LCBot/blob/master/bot.py#L34) 和[groups](https://github.com/LCTT/LCBot/blob/master/bot.py#L43)