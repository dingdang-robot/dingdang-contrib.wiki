小冰插件配置说明：

先上配置例子：

XIAOICE:<br />
    &nbsp;&nbsp;&nbsp;&nbsp;get_cookie:""<br />
    &nbsp;&nbsp;&nbsp;&nbsp;send_cookie:""<br />
首先微博必须关注小冰，并与其进行聊天<br />
其中get_cookie为登录微博后的cookie，send_cookie为登录微博后访问https://m.weibo.cn/msg/messages?uid=5175429989&page=1该网址的cookie。<br />
cookie查看方法：<br />
在页面中右键-检查-NETWORK，在Requests-Headers一栏中可看到浏览该网页的cookie![cookie查看方法](http://api.musiiot.top/img/img.png)