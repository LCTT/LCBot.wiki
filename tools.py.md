# tools.py 使用指南

下载 `tools.py` ，执行命令 `python3 tools.py`进入到控制台界面

![](https://postimg.aliavv.com/mbp/2d79q.png)

### 根据用户的puid 查询用户
在控制台界面，执行
`search_user_puid(用户的PUID)`

当该用户查询后提示查无此人，请检查puid，返回为一个 Friend对象则为正确的puid

![](https://postimg.aliavv.com/mbp/o9be5.png)

### 根据群的puid 查询群
在控制台界面，执行
`search_group_puid(群的PUID)`

当该用户查询后提示查无此群，请检查puid，返回为一个 Group 对象则为正确的 PUID

![](https://postimg.aliavv.com/mbp/h53dz.png)