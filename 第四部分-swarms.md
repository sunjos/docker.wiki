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
swarm 由多个节点组成，既可以是物理机也可以是虚拟机。基本概念足够简单：运行 docker swarm init 开启swarm模式并且创建你当前的机器作为swarm管理者，然后运行 docker swarm join 在其他机器以便他们加入swarm作为工作者。选择下面的选项查看在不同环境如何运行。我们使用虚拟机快速创建一个2个机器的集群并且转化为swarm。<br>
##### 创建一个集群<br>
**本地虚拟机（mac、linux、window7/8）**<br>
虚拟机在你本地机器（mac、linux、window7/8）<br>
你需要一个超级管理程序，创建虚拟机。因此安装oracle 虚拟盒子给你的服务器系统；<br>
> note: 如果你在window系统--已经安装了hyper-v，例如window10，不需要安装虚拟盒子，你可以使用hyper-v代替。查看hyper-v系统的指令请点击上面hpyer-v标签。如果你正使用 docker toolbox，你应该已经安装了虚拟盒子作为他的一部分，因此你已经准备好了开始。<br>
现在，创建一对虚拟机使用docker-machine，使用虚拟盒子驱动：<br>
```
docker-machine create --driver virtualbox myvm1
docker-machine create --driver virtualbox myvm2
```

**列出虚拟机并且获取他们的ip地址**<br>
你现在由2个虚拟机被创建，名字是 myvm1和myvm2.<br>
使用这个命令列出机器并且获取他们的ip地址<br>
`docker-machine ls`<br>
下面是这个命令输出的例子<br>
```
$ docker-machine ls
NAME    ACTIVE   DRIVER       STATE     URL                         SWARM   DOCKER        ERRORS
myvm1   -        virtualbox   Running   tcp://192.168.99.100:2376           v17.06.2-ce
myvm2   -        virtualbox   Running   tcp://192.168.99.101:2376           v17.06.2-ce
```
#### 初始化swarm并且增加节点<br>
第一个机器扮演管理者，执行管理命令和授权工作者加入swarm，第二个是工作者；<br>
你可以发送命令给你的虚拟机使用docker-machine ssh 。命令myvm1 变成swarm管理者通过docker swarm init并且寻超类似这样的输出：<br>
```
$ docker-machine ssh myvm1 "docker swarm init --advertise-addr <myvm1 ip>"
Swarm initialized: current node <node ID> is now a manager.

To add a worker to this swarm, run the following command:

  docker swarm join \
  --token <token> \
  <myvm ip>:<port>

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```
> 端口2377和2376
> 常常运行docker swarm init和docker swarm join 带上2377端口（swarm管理端口），或者根本没有端口让他取默认端口<br>
> 服务器IP地址返回通过docker-machine ls 包含2376端口，这是docker程序端口。不使用这个端口你可能遇到错误。<br>

> 使用ssh遇到麻烦？ 试着用--本地ssh标记<br>
> Docker机器提供选项让你使用你系统的ssh，如果因为一些原因你不能发送命令给你的swarm管理者。只需要添加 --native-ssh 标记 唤起ssh命令：<br>
`docker-machine --native-ssh ssh myvm1 ...`<br>

正如你看到的，docker swarm init的返回包含一个预先配置的docker swarm join 命令当你运行在你想添加的节点上。复制这个命令，并且发送他给myvm2通过docker-machine ssh 让myvm2加入你新的swarm作为工作者：<br>
```
$ docker-machine ssh myvm2 "docker swarm join \
--token <token> \
<ip>:2377"

This node joined a swarm as a worker.
```
恭喜你，你已经创建了你第一个swarm；<br>
运行docker node ls 在管理者取查看swarm包含的节点：<br>
```
$ docker-machine ssh myvm1 "docker node ls"
ID                            HOSTNAME            STATUS              AVAILABILITY        MANAGER STATUS
brtu9urxwfd5j0zrmkubhpkbd     myvm2               Ready               Active
rihwohkh3ph38fhillhhb84sk *   myvm1               Ready               Active              Leader
```

> 离开swarm
> 如果你想从新开始，你可以运行docker swarm leave 从每个节点 <br>

#### 部署你的应用在swarm 集群上<br>
困难的部分已经结束。现在你只需要重复你在第三部分用到的步骤取部署在你新的swarm。仅仅记住的是swarm管理者例如myvm1 执行docker命令；工作者仅仅为了性能。<br>
##### 配置docker-machine的shell 给swarm管理者<br>
目前位置，你已经被包含在docker-machine ssh中的docker命令去和虚拟机通信。另一个选项是运行docker-machine env <machine> 去获取并且运行配置你当前shell的命令去和虚拟机中的docker进程交流。这个方法有利于下一步因为他允许你使用你本地的docker-compose.yml文件去远程的部署应用而不用到处拷贝它。<br>
打印 docker-machine env myvm1，然后复制粘贴并且运行命令作为输出的最后一行去配置你的shell和myvm1交流，即swarm管理者；<br>
配置你shell的命令各不相同，是依赖于你是mac、linux或者windows，每一个在下面的标签展示<br>
**mac/linux**<br>
**Docker服务器shell环境在mac或者linux**
运行 docker-machine env myvm1 获取命令去配置你的shell 和myvm1沟通<br>
```
$ docker-machine env myvm1
export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://192.168.99.100:2376"
export DOCKER_CERT_PATH="/Users/sam/.docker/machine/machines/myvm1"
export DOCKER_MACHINE_NAME="myvm1"
# Run this command to configure your shell:
# eval $(docker-machine env myvm1)
```
运行提供的命令去配置你的shell和myvm1 交流<br>
```
eval $(docker-machine env myvm1)
```
运行docker-machine ls 去验证myvm1现在是活跃的机器，旁边型号指示的那个<br>
```
$ docker-machine ls
NAME    ACTIVE   DRIVER       STATE     URL                         SWARM   DOCKER        ERRORS
myvm1   *        virtualbox   Running   tcp://192.168.99.100:2376           v17.06.2-ce
myvm2   -        virtualbox   Running   tcp://192.168.99.101:2376           v17.06.2-ce
```
#### 部署应用在swarm 管理机<br>
现在你已经有了myvm1，你可以使用它的能力作为一个swarm管理机去部署你的应用通过使用相同 docker stack deploy 命令--你在第三部分对myvm1用到的，和你本立的docker-compost.yml副本。这个命令会话费几秒完成并且部署花费一些时间才会可用。使用docker service ps <service_name> 命令在swarm管理机去验证所有的服务已经重新部署。<br>
你通过docker-machine shell配置被连接到myvm1，并且你仍然可以访问你本机的文件。确保你在和之前相同的目录，这个目录包含docker-compose.yml文件---你在第三部分创建的<br>.
同之前以信仰，运行下面的命令去部署应用在myvm1上<br>
```
docker stack deploy -c docker-compose.yml getstartedab
```
就这些，应用被部署在swarm集群了。<br>
> 注意： 如果你的镜像被存储在私有的注册中心而不是docker hub，你需要使用docker login <your-registry> 登录，并且然后你需要去增加--with-registry-auth 在上面的命令后面。例如：<br>
```
docker login registry.example.com
docker stack deploy --with-registry-auth -c docker-compost.yml getstartedlab
```
> 这会传递你的登录认证从你本地客户端到swarm节点（服务被部署的那个节点），使用加密啊的WAL（write-ahead logging日志。有了这些信息，节点才能登录到注册中心并且获取镜像。<br>
现在你可以使用和你在第三部分相同的命令。只是这次通知服务（和相关的容器）已经被分发到myvm1和myvm2的。<br>
```
$ docker stack ps getstartedlab
ID            NAME                  IMAGE                   NODE   DESIRED STATE
jq2g3qp8nzwx  getstartedlab_web.1   gordon/get-started:part2  myvm1  Running
88wgshobzoxl  getstartedlab_web.2   gordon/get-started:part2  myvm2  Running
vbb1qbkb0o2z  getstartedlab_web.3   gordon/get-started:part2  myvm2  Running
ghii74p9budx  getstartedlab_web.4   gordon/get-started:part2  myvm1  Running
0prmarhavs87  getstartedlab_web.5   gordon/get-started:part2  myvm2  Running
```
> 连接到虚拟机使用docker-machine env和docker-machine ssh
    * 设置你的shell 和不通的服务器如myvm2通信，简单的重新运行 docker-machine env 在相同或者不通的shell， 然后运行提供的命令去指向myvm2.这些都是针对当前的这个特定的shell。如果你改变到一个没有配置的shell或者开启一个新的，你需要去重新运行命令。使用docker-machine ls 去列出服务器，查看他们在什么状态，获取ip地址，如果有的话，并且找出哪一个，你正连接到的。学习更多，参考到[Docker Machine getting started topics.](https://docs.docker.com/machine/get-started/#create-a-machine)<br>
    * 备选的，你可以包装docker命令用这种形式 docker-machine ssh <machine> "<command>"，这样直接记录日志到虚拟机，但是在你本地机器上，不会立刻让你访问这些文件。<br>
    * 在mac和linux，你可以使用docker-machine scp <file> <machine>:~ 去复制文件在不同的虚拟机，但是window用户需要linux终端仿真器例如git bash 来处理这些工作。<br>
> 这些指导演示了 docker-machine ssh 和docker-machine env，因为他们在所有平台通过docker-machine cli都是可用的。<br>
#### 访问你的集群<br>
你可以访问你的应用通过myvm1或者myvm2的ip地址<br>
你创建的网络被分享在他们之间并且负载均衡。运行docker-machine ls 去获取你的虚拟机IP地址并且通过浏览器访问他们，点击刷新（或者curl他们）<br>
![hello world](https://docs.docker.com/get-started/images/app-in-browser-swarm.png)<br>
 
这里有5个可用的容器IDs 随机轮询，演示负载均衡。<br>
所有IP地址工作的原因是swarm的节点参与了路由网的入口。这确保一个在你的swarm中服务部署在一个确定的端口总是把那个端口留给自己，无论那个节点是激活运行状态。这里有个图解关于路由网如何服务一个叫做my-web的发布在8080端口的3节点应用：<br>
![ingress network](https://docs.docker.com/engine/swarm/images/ingress-routing-mesh.png)<br>
> 存在连通性方面的问题？
> 记住在swarm中使用入口网络，你需要有下面的端口开启在swarm节点之间--在你开启swarm模式之前：<br>
    * 端口 7946 TCP/UDP 用于容器网络发现
    * 端口 4789 TCP/UDP 用于容器入口网络
#### 重复和扩展你的应用<br>
从这里开始，你可以做任何你在第二部分和第三部分学到东西<br>
扩展应用通过改变docker-compose.yml文件。<br>
改变应用行为通过编辑代码，然后重新编译，并且推送新的镜像。（做这些，跟随你之前的相同步骤，并且发布镜像）<br>
不论何种情况，简单的运行 docker stack deploy 部署这些改变<br>
你可以加入任何集群，物理机或者虚拟机到swarm，使用 docker swarm join 命令你在myvm2上用的，并且能力被增加到你的集群。然后仅仅运行docker stack deploy，并且你的应用可以获取新资源的优势<br>
#### 清理和重启<br>
##### 软件栈和swarms<br>
你可以拆卸软件栈使用 docker stack rm命令，例如：
`docker stack rm getstartedlab`<br>
> 保留swarm或者移除它？
> 日后某些时候，你可以移除swarm使用docker-machine ssh myvm2 "docker swarm leave" 在工作节点上，或者docker-machine ssh myvm1 "docker swarm leave --force" 在管理节点上，但是你在第五部分需要swarm，因此现在先保留。<br>

##### 取消docker-machine shell的变量设置<br>
你可以取消docker-machine环境变量的设置在你当前的shell中通过以下提供的命令<br>
在Mac 或者LInux系统，命令是：<br>
```
  eval $(docker-machine env -u)
```
在window系统，命令是：<br>
```
  & "C:\Program Files\Docker\Docker\Resources\bin\docker-machine.exe" env -u | Invoke-Expression
```
这会从docker-mahine创建的虚拟机上断开shell连接，并且允许你汲取工作在相同的shell，现在使用本地的docker 命令（例如，在docker的mac桌面版本或者windows版本）。学习更多，参考[machine topic on unsetting environment variables](https://docs.docker.com/machine/get-started/#unset-environment-variables-in-the-current-shell)
##### 重启docker机器<br>
如果你关闭你本机，Docker服务器停止运行。你可以检查服务器的状态通过运行 docker-machine ls命令<br>
```
$ docker-machine ls
NAME    ACTIVE   DRIVER       STATE     URL   SWARM   DOCKER    ERRORS
myvm1   -        virtualbox   Stopped                 Unknown
myvm2   -        virtualbox   Stopped                 Unknown
```
重启停止的机器，运行：<br>
```
docker-machine start <machine-name>
```
例如：<br>
```
$ docker-machine start myvm1
Starting "myvm1"...
(myvm1) Check network to re-create if needed...
(myvm1) Waiting for an IP...
Machine "myvm1" was started.
Waiting for SSH to be available...
Detecting the provisioner...
Started machines may have new IP addresses. You may need to re-run the `docker-machine env` command.

$ docker-machine start myvm2
Starting "myvm2"...
(myvm2) Check network to re-create if needed...
(myvm2) Waiting for an IP...
Machine "myvm2" was started.
Waiting for SSH to be available...
Detecting the provisioner...
Started machines may have new IP addresses. You may need to re-run the `docker-machine env` command.
```
在第四部分，你学习了swarm是什么，在swarm中如何称为manager或者worker，创建swarm，并且部署一个应用。你看到了核心docker命令同第三章没有变化，他们仅仅必须被运行在主swarm上。你也看到了docker 网络行为的能力，它保持负载均衡需求在不同的容器件，即使他们运行在不同的机器上。最终，你学习了在集群中如何迭代和扩展你的应用。<br>
这里有一些命令，你可能会运行来和你的swarm或者虚拟机进行交互：<br>
```
docker-machine create --driver virtualbox myvm1 # Create a VM (Mac, Win7, Linux)
docker-machine create -d hyperv --hyperv-virtual-switch "myswitch" myvm1 # Win10
docker-machine env myvm1                # View basic information about your node
docker-machine ssh myvm1 "docker node ls"         # List the nodes in your swarm
docker-machine ssh myvm1 "docker node inspect <node ID>"        # Inspect a node
docker-machine ssh myvm1 "docker swarm join-token -q worker"   # View join token
docker-machine ssh myvm1   # Open an SSH session with the VM; type "exit" to end
docker node ls                # View nodes in swarm (while logged on to manager)
docker-machine ssh myvm2 "docker swarm leave"  # Make the worker leave the swarm
docker-machine ssh myvm1 "docker swarm leave -f" # Make master leave, kill swarm
docker-machine ls # list VMs, asterisk shows which VM this shell is talking to
docker-machine start myvm1            # Start a VM that is currently not running
docker-machine env myvm1      # show environment variables and command for myvm1
eval $(docker-machine env myvm1)         # Mac command to connect shell to myvm1
& "C:\Program Files\Docker\Docker\Resources\bin\docker-machine.exe" env myvm1 | Invoke-Expression   # Windows command to connect shell to myvm1
docker stack deploy -c <file> <app>  # Deploy an app; command shell must be set to talk to manager (myvm1), uses local Compose file
docker-machine scp docker-compose.yml myvm1:~ # Copy file to node's home dir (only required if you use ssh to connect to manager and deploy the app)
docker-machine ssh myvm1 "docker stack deploy -c <file> <app>"   # Deploy an app using ssh (you must have first copied the Compose file to myvm1)
eval $(docker-machine env -u)     # Disconnect shell from VMs, use native docker
docker-machine stop $(docker-machine ls -q)               # Stop all running VMs
docker-machine rm $(docker-machine ls -q) # Delete all VMs and their disk images
```

https://docs.docker.com/get-started/part4/











