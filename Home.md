Welcome to the vms wiki!

0.修改机器名和用户名
***

1.第一步就是更新源
* http://mirrors.aliyun.com/repo/ubuntu1404-lts.list
* /etc/apt/sources.list

1. su
1. cd /etc/apt
1. wget http://mirrors.163.com/.help/sources.list.lucid
1. mv sources.list sources.list.backup
1. mv sources.list.lucid sources.list
1. apt-get update
1. apt-get dist-upgrade

***

2.安装git
apt-get install git
不要配置git config --local user.name user.email
***

3.安装nvm，安装node6.9.1，更新npm源，安装n
https://github.com/creationix/nvm.git
nvm install 6.9.1 lts
~/.npmrc registry = https://registry.npm.taobao.org
npm install -g n
sudo n 6.9.1
***

4.处理全局的权限问题
chmod  -R 777 vagrant: d
***

5.安装fis3，webpack，grunt，gulp，以及各种软件
npm i -g ...
***

6.配置开机自起fis3，配置fis3的调试目录到.debug目录下
#!/bin/sh
if [ ! -d "/vagrant/debug/.fis3-tmp/www" ]; then
  mkdir -p /vagrant/debug/.fis3-tmp/www
fi
if [ ! -f "/vagrant/debug/.fis3-tmp/www/server.log" ]; then
  touch /vagrant/debug/.fis3-tmp/www/server.log
fi
sudo fis3 server start -p 80 --root /vagrant/debug/.fis3-tmp/www

***

7...
 安装docker 共享文件夹bug
vagrant plugin install vagrant-vbguest

8...
 sudo groupadd docker
sudo gpasswd -a ${USER} docker
sudo service docker restart


9...安装docker


curl -sSL http://acs-public-mirror.oss-cn-hangzhou.aliyuncs.com/docker-engine/internet | sh -

echo "DOCKER_OPTS=\"\$DOCKER_OPTS --registry-mirror=https://byx416zv.mirror.aliyuncs.com\"" | sudo tee -a /etc/default/docker

sudo service docker restart


10...更新npm源
编辑 ~/.npmrc 加入下面内容

registry = https://registry.npm.taobao.org

11...提交版本
docker commit -a="wanghongxin" -m="add fis3 gulp grunt webpack git cnpm n" node html/div:fis3


12...同步仓库
  $ sudo docker login --username=@aliyun.com registry.cn-hangzhou.aliyuncs.com
  $ sudo docker tag [ImageId] registry.cn-hangzhou.aliyuncs.com/html/div:[镜像版本号]
  $ sudo docker push registry.cn-hangzhou.aliyuncs.com/html/div:[镜像版本号]


13...拉取版本
$ sudo docker pull registry.cn-hangzhou.aliyuncs.com/html/div:[镜像版本号]

14...登录仓库
sudo docker login --username=@aliyun.com registry.cn-hangzhou.aliyuncs.com

15...本地访问页面
docker run --name some-nginx -d -p 8080:80 some-content-nginx
