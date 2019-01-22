### 开始，第一部分：介绍和设置<br>
欢迎，我们非常高兴你想学习docker。Dcoker开始指导教你如何去：<br>
1. 设置你的Docker环境（在这页）<br>
2. 构建一个镜像并且作为一个容器运行他<br>
3. 弹性扩展你的应用运行在多个容器中<br>
4. 分布你的应用横跨集群<br>
5. 累积服务通过增加后台数据库<br>
6. 部署你的应用到生产环境<br>
#### Docker概念<br>
Docker是一个给开发者和系统管理员使用的开发、部署和在容器中运行应用的平台。使用linux容器部署应用被称为集装箱化。容器不是新事物，但是他们用于很容易的部署应用。<br>
容器化越来越收到欢迎是因为容器有以下特性：<br>
 * 灵活的：甚至最复杂的应用可以被容器化<br>
 * 轻量的：容器利用和共享内核。<br>
 * 可替换性：您可以在运行用替部署升级和更新<br>
 * 便携的：你可以本地构建，部署到云端并且在任何地方运行<br>
 * 弹性的：你可以增加或者自动分配容器副本<br>
 * 堆叠的：你可以纵向堆叠服务，不间断的<br>
![container](https://docs.docker.com/get-started/images/laurel-docker-containers.png)
#### 镜像和容器<br>
容器发布通过运行一个镜像。一个镜像是一个可执行的包--包含所有运行一个应用需要的代码、软件库、环境变量和配置文件<br>
一个容器是镜像的实时实例--镜像变成内存当执行的时候。你可以看到你运行容器的列表通过命令行，docker ps，就像你在linux上运行一样。<br>
#### 容器和虚拟机<br>
容器天然运行在linux上并且分享机器内核与其他容器。他运行独立的程序，与其他运行程序相比不需要更多的内存，他是轻量的。<br>
对比来说，虚拟机运行一个完整的“访客”操作系统通过虚拟的访问服务器资源通过超级监控程序。通常虚拟机提供提供了多余应用需要的资源。<br>
![容器](https://docs.docker.com/images/Container%402x.png)![虚拟机](https://docs.docker.com/images/VM%402x.png)<br>
#### 准备你的Docker环境<br>
安装一个主流的Dcoker社区版本或者平台支持的企业版本<br>
 * 对于全部kubernetes集成
   * kubernetes基于mac-docker版从17.12边缘版或者17.12稳定版以后支持<br>
   * kubernetes基于windows-docker版本从18.02或者更高的边缘版本支持。<br>
#### 安装Docker<br>
**检查docker版本**<br>
 1. 运行 docker --version 确保你用的是被支持的docker版本<br>
  `docker --version

Docker version 17.12.0-ce, build c97c6d6`<br>
 2. 运行Docker info 或者docker version 没有-- 去查看更多关于你docker安装的信息<br>
  `docker info

Containers: 0
 Running: 0
 Paused: 0
 Stopped: 0
Images: 0
Server Version: 17.12.0-ce
Storage Driver: overlay2
...`<br>
 避免权限错误，把你的用户加到docker组<br>
**测试Docker安装**<br>
 1. 通过运行简单的docker镜像检查你的安装工作，[hello_world](https://hub.docker.com/_/hello-world/)<br>
 `docker run hello-world

Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
ca4f61b1923c: Pull complete
Digest: sha256:ca0eeb6fb05351dfc8759c20733c91def84cb8007aa89a5bf606bc8b315b9fc7
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
...`<br>
 2. 列出被下载到你机器上的hello-world镜像<br>
 `docker image ls`<br>
 3. 列出已经存在的hello-world容器通过显示他们的信息。如果它仍然运行中。可以不需要使用--all 选项<br>
 `docker container ls --all

CONTAINER ID     IMAGE           COMMAND      CREATED            STATUS
54f4984ed6a8     hello-world     "/hello"     20 seconds ago     Exited (0) 19 seconds ago`<br>

**概要和备忘单**<br>
`## List Docker CLI commands
docker
docker container --help

## Display Docker version and info
docker --version
docker version
docker info

## Execute Docker image
docker run hello-world

## List Docker images
docker image ls

## List Docker containers (running, all, all in quiet mode)
docker container ls
docker container ls --all
docker container ls -aq`<br>

**第一部分结论**<br>
docker化使得集成/发布 无缝化。例如：<br>
 * 应用不依赖系统<br>
 * 更新可以被推送到分布应用的任何部分<br>
 * 资源密度可以被优化<br>
通过docker，扩展应用就是扩展新可执行文件的问题，不用运行很重的虚拟机器。<br>




https://docs.docker.com/get-started/



