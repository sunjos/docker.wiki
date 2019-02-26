## 开始，第五部分 stacks<br>
### 预备知识<br>
* 安装docker1.13或者更新的版本
* 获取docker compose 在第三部分介绍
* 获取docker machine 在第四部分介绍
* 通读第一部分介绍
* 学习如何创建容器 第二部介绍
* 确保你已经发布了friendlyhello 镜像你通过发布它到注册中心创建的。我们这里使用分享的镜像。
* 确保你的镜像可以作为部署的容器工作。运行这个命令，提到你的信息到 username 、repo 和tag：<br>
`docker run -p 80:80 username/repo:tag`然后访问`http://localhost/`.<br>
* 很容易的从第三部分拷贝你的docker-compose.yml文件
* 确保你在第四部分创建的机器运行中且正常。运行docker-machine ls 去验证这些。如果机器是停止的，运行docker-machine start myvm1 去启动管理者，紧接着通过docker-machine start myvm2启动工作着。<br>
* 确保你在第四部分创建的swarm运行并且正常。运行docker-machine ssh myvm1 "docker node ls" 去验证这些。如果swarm启动了，每个节点汇报ready 状态。如果没有，重新初始化swarm并且加入工作者--参考设置你的swarm中描述的
### 介绍<br>
&emsp;&emsp;在第四部分，你学习了如何设置swarm，一个运行docker的集群，并且对它部署了一个应用，通过正确运行在多个服务器的容器。<br>
现在是第五部分，你到达了分布式应用层级的最顶层：stack。一个stack是一组相关的服务共享依赖，并且可以被一起编排和扩展。一个stack是整个应用功能的定义和协调（因此非常复杂的应用会需要多个stack）。<br>
一些好的信息是，从技术角度从第三部分你已经开始用stacks了，当你创建一个组合文件并且使用docker stack deploy的时候。但是那是一个单一的服务stack运行在单个机器上，通常不会在生产上使用。这里，你可以获取你想学习的，创作多个互相关联的服务，并且运行他们在多个机器。你正在做很棒的，这是冲刺阶段<br>
#### 添加新的服务并且重新部署<br>
很容易增加服务器到我们 docker-compose.yml问价。首先，增加一个空闲的虚拟服务，让我们观察我们的swarm如何安安排容器<br>
1、 打开 docker-compose.yml在编辑器中，并且用下面的内容替代。确保替代 username/repo：tag 为你的镜像细节；<br>
```
version: "3"
services:
  web:
    # replace username/repo:tag with your name and image details
    image: username/repo:tag
    deploy:
      replicas: 5
      restart_policy:
        condition: on-failure
      resources:
        limits:
          cpus: "0.1"
          memory: 50M
    ports:
      - "80:80"
    networks:
      - webnet
  visualizer:
    image: dockersamples/visualizer:stable
    ports:
      - "8080:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
    deploy:
      placement:
        constraints: [node.role == manager]
    networks:
      - webnet
networks:
  webnet:
```
这里唯一新增的是web的对等服务，命名为虚拟化`visualizer`. 注意这里的两个新东西：volumes 关键字，提供通过系统套接字问价虚拟化访问docker，另一个placement关键字，确保服务永远仅运行在swarm管理者上，而不是工作者上。因为容器（从docker创建的开源项目构建），图形化显示docker服务运行在swarm。<br>
我们稍后谈论更多关于部署约束和卷组的问题；<br>
2、确保你的shell被配置了可以和myvm1通信（所有的例子在这里）<br>
* 运行docker-machine ls 列出服务器并且确认你连接到了myvm1，通过挨着他的型号指示出来；<br>
* 如果需要，重新运行docker-machine env myvm1，然后运行提供的命令配置shell；<br>
  在Mac或者linux，命令是：<br>
  `eval $(docker-machine env myvm1)`<br>
  在windows命令是：
  `& "C:\Program Files\Docker\Docker\Resources\bin\docker-machine.exe" env myvm1 | Invoke-Expression`<br>
3、重新运行 docker stack deploy 命令在管理者，无论什么需要升级的都会被升级；<br>
```
$ docker stack deploy -c docker-compose.yml getstartedlab
Updating service getstartedlab_web (id: angi1bf5e4to03qu9f93trnxm)
Creating service getstartedlab_visualizer (id: l9mnwkeq2jiononb5ihz9u7a4)
```
4、查看虚拟化<br>
你看到编排文件中的虚拟化visualizer 运行在8080端口。获取你节点的IP地址通过运行docker machine ls 。访问其中一个ip地址的8080端口，你可以看到虚拟化运行:<br>
![visualizer](https://docs.docker.com/get-started/images/get-started-visualizer1.png)<br>
单副本的虚拟化运行在你期望的虚拟化上，并且WEB的5个实例横跨swarm。你可以证实这个虚拟化通过运行docker stack ps <stack> <br>
`docker stack ps getstartedlab`<br>
虚拟化是一个独立的服务，可以运行在任何stack的应用中。不依赖任何其他的。现在让我们创建一个服务---又一个依赖：redis服务提供访问计数<br>
### 持久化数据<br>
1、保存这个新的docker-compose.yml文件--最终增加一个redis服务。确保替换 username/repo：tag 用你的镜像细节<br>
```
version: "3"
services:
  web:
    # replace username/repo:tag with your name and image details
    image: username/repo:tag
    deploy:
      replicas: 5
      restart_policy:
        condition: on-failure
      resources:
        limits:
          cpus: "0.1"
          memory: 50M
    ports:
      - "80:80"
    networks:
      - webnet
  visualizer:
    image: dockersamples/visualizer:stable
    ports:
      - "8080:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
    deploy:
      placement:
        constraints: [node.role == manager]
    networks:
      - webnet
  redis:
    image: redis
    ports:
      - "6379:6379"
    volumes:
      - "/home/docker/data:/data"
    deploy:
      placement:
        constraints: [node.role == manager]
    command: redis-server --appendonly yes
    networks:
      - webnet
networks:
  webnet:
```
Redis 有一个官方进行在docker库并且已经被授权很简短的镜像名字redis，因此这里没有username/repo标记文件。Redis端口，6379，已经被redis预配置从容器暴露给机器，并且我们的编排文件我们开放它从机器到全球，因此实际上你可以输入任何你节点的IP到redis桌面管理这，并且管理redis实例，如果你这么选择的话；<br>
更重要的是，有几个东西在redis规格中关于创建数据持久化在这个stack的部署之间；
* Redis 总是运行在管理者，因此它总是使用相同的文件系统；<br>
* redis 访问容器内部主机文件系统下的任意的文件夹，例如 /data ，这里存储redis数据；<br>
同时，这创建了redis的数据源在你的主机物理文件系统。没有这个，redis将存储他的数据在容器文件系统/data下，这些数据将会被清理，如果容器重新部署的时候。<br>
这个数据源有两部分：<br>
* 你部署的redis服务的部署约束，确保他总是使用相同的机器；
* 你创建的卷组，允许容器访问./data（主机上）和/data（redis容器总）一样。当容器来来走走，存储在./data上的文件是持久的，连续的；<br>
你现在已经准备好部署你新的redis使用的软件栈stack了。<br>
2、创建 ./data 文件夹在管理者上<br>
`docker-machine ssh myvm1 "mkdir ./data"`<br>
3、确保你的shell被配置和myvm1通信（全部的例子在这里）<br>
* 运行docker-machine ls 列出服务器并且确保你被连接到myvm1--那个被型号挨着的。<br>
* 如果需要，重新运行docker-machine env myvm1，然后运行提供的命令去配置shell。<br>
在Mac或者linux上命令如下：<br>
`eval $(docker-machine env myvm1)`<br>

在Windows上，命令如下：<br>
`& "C:\Program Files\Docker\Docker\Resources\bin\docker-machine.exe" env myvm1 | Invoke-Expression`<br>
4、运行 docker stack deploy 多次：<br>
`$ docker stack deploy -c docker-compose.yml getstartedlab`<br>
5、运行Docker service ls 去验证三个服务如期望的运行<br>
```
$ docker service ls
ID                  NAME                       MODE                REPLICAS            IMAGE                             PORTS
x7uij6xb4foj        getstartedlab_redis        replicated          1/1                 redis:latest                      *:6379->6379/tcp
n5rvhm52ykq7        getstartedlab_visualizer   replicated          1/1                 dockersamples/visualizer:stable   *:8080->8080/tcp
mifd433bti1d        getstartedlab_web          replicated          5/5                 gordon/getstarted:latest    *:80->80/tcp
```
6、检查你一个节点的网页，例如http://192.168.99.101 ，并且检查访问计数的结果，现在存活并且在redis上存储信息<br>
![web](https://docs.docker.com/get-started/images/app-in-browser-redis.png)<br>
同样的，检查虚拟化在8080端口在任何一个节点IP上。并且留意查看redis服务和web及虚拟化一起运行<br>
![虚拟化](https://docs.docker.com/get-started/images/visualizer-with-redis.png)<br>

#### 总结扼要：<br>
你学习了sack是内部关联的服务协调运行，并且--惊喜的---你已经使用了stacks自从第三部分。你学习了添加更多服务给你的stack，你拆入他们在你的编排文件。最终，你学习了通过使用综合的部署约束和卷组，你可以创建持计划的数据持久化家目录，因此你的应用数据在容器销毁和部署的时候得意保存。<br>
