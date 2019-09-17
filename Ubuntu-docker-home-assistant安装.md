## https://blog.csdn.net/yuanziwoxin/article/details/92828577(Ubuntu如何安装和卸载Docker)



## 0、Ubuntu14 安装Docker(测试可行能上网)(https://blog.csdn.net/chszs/article/details/47122005)
      一旦以上需求都满足了，就可以开始安装Docker。
      Docker最早只支持Ubuntu，后来有了CentOS和其它RedHat相关的发布包。安装很简单，执行命令：
      #apt-get -y install docker.io

## 0.1、创建链接
    创建软链接

      #ln -sf /usr/bin/docker.io /usr/local/bin/docker
      #sed -i '$acomplete -F _docker docker' /etc/bash_completion.d/docker

## 1.获取最新版本的 Docker 安装包(安装后不能上网)
    docker安装:
          0.由于apt官方库里的docker版本可能比较旧，所以先卸载可能存在的旧版本：
            sudo apt-get remove docker docker-engine docker-ce docker.io
          1. 更新apt包索引：
            sudo apt-get update
          2.安装以下包以使apt可以通过HTTPS使用存储库（repository）：
            sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common
          3. 添加Docker官方的GPG密钥：
            curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
          4.使用下面的命令来设置stable存储库：
            sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
          5.再更新一下apt包索引：
             sudo apt-get update  
          6.安装最新版本的Docker CE：
             sudo apt-get install -y docker-ce
          7.验证
             sudo docker run hello-world
##    docker-compose安装: 
       sudo curl -L "https://github.com/docker/compose/releases/download/1.6.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
       sudo chmod +x /usr/local/bin/docker-compose
      卸载
        sudo rm /usr/local/bin/docker-compose
     
      基础命令
        需要在 docker-compose.yml 所在文件夹中执行命令
        使用 docker-compose 部署项目的简单步骤
        停止现有 docker-compose 中的容器：docker-compose down
        重新拉取镜像：docker-compose pull
        后台启动 docker-compose 中的容器：docker-compose up -d

      
sudo rm /usr/local/bin/docker-compose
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

## 6.下载docker镜像
      docker run --init -d --name="home-assistant" -e "TZ=America/New_York" -v /home/jack/Work/homeassistant/conf:/config --net=host homeassistant/home-assistant:stable