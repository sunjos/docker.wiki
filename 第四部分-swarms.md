### 开始第四部分 swarms

#### 预备知识
* 安装docker 1.13或者更高版本
* 获取docker 组合（在第三部分描述的）
* 获取docker机器，已经预装mac版本docker煮面和windows docker桌面，但是在linux系统，你需要直接安装它。在windows10 系统以前的系统上没有hyper-v，想windows 10 home版本一样，使用Docker 工具箱。
* 阅读第一部分 orientation
* 学习如何创建容器在第二部分
* 确保你已经发布friendlyhello镜像（你通过推送到注册中心创建的）。我们这里使用共享的镜像
* 确保你的镜像作为部署的容器工作。运行这个命令，替代你的信息给 username repo 和tag：<br>
  `docker run -p 80:80 username/repo:tag`，然后访问http://localhost/.
* 有一个从第三部分获取的docker-compose.yml文件的副本
#### 介绍
在第三部分，你使用了在第二部分写的应用，并且通过转化他到服务的方式定义了它应该如何在生产环境运行，在进程中扩展它到5倍能力。<br>
在第四部分，你将部署应用到集群，运行它在多个服务器。多个容器，多个服务器的应用可能性通过联合多个服务器到docker化的集群称为swarm。<br>
#### 理解swarm集群
Swarm是一组运行docker并且集合到集群到一组机器。一旦完成，你可以继续运行你平时使用docker命令，但是现在他们被执行在通过swarm管理的集群中。在swarm中的机器可以是物理机也可以是虚拟机。加入swarm后，他们被称为节点。<br>
swarm管理起可以使用多种策略去运行容器，例如“空节点”--将尽量填充docker到最少使用率的服务器。或者“global”，确保每个机器恰好一个指定容器的实例。你指导swarm管理器通过组合文件使用这些策略，就像一以前已经使用的那样。<br>
swarm管理器是swarm中唯一可以执行你命令的机器，或者授权其他机器加入swarm作为工作者。工作者就是提供能力并且没有权限告诉任何其他机器什么可以做什么不可以做。<br>
直到现在，你已经在你本地机器使用过单机模式的docker。但是docker也可以被切换到swarm模式，并且允许使用swarm。开启swarm模式立即创建当前机器所谓swarm管理者。然后，docker在你管理的swarm上运行命令，就相当于在当前的机器上。<br>
#### 设置你的swarm<br>










https://docs.docker.com/get-started/part4/
