mac使用vnc远程登录ubuntu16.04桌面

1.安装
在Ubuntu上安装x11vnc，如下：

sudo apt-get install x11vnc

2.配置vnc密码

x11vnc -storepasswd

3.启动vnc服务
x11vnc -forever -shared -rfbauth ~/.vnc/passwd
最好后台执行

4.在mac上安装vnc viewer，安装好后，在File菜单里New connection，填上ip，然后点击OK即可
