### 如何让机器人持久化运行
参看 [如何让机器人持久化运行](https://github.com/bestony/LCBot/wiki/Daemon)

### 二维码扫描不了怎么办？
如果你是本地调试，将 https://github.com/LCTT/LCBot/blob/master/bot.py#L11 的 True 改为 False
如果是服务端调试，换用 xshell putty 等工具

### 执行 `python3 bot.py` ，提示 `list index out of range` 怎么办？
多半是没有修改 [admins](https://github.com/LCTT/LCBot/blob/master/bot.py#L34) 和[groups](https://github.com/LCTT/LCBot/blob/master/bot.py#L43)
