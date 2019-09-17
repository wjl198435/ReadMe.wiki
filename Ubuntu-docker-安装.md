## 1.获取最新版本的 Docker 安装包
     wget -qO- https://get.docker.com/ | sh
## 2.允许非root 用户使用：
     sudo usermod -aG docker <jack>

## 3.启动docker 后台服务
     sudo service docker start

## 4.测试运行hello-world
    docker run hello-world

## 5.镜像加速
    /etc/docker/daemon.json:
   ``` 
   {
      "registry-mirrors": ["http://hub-mirror.c.163.com"]
   }
  ```