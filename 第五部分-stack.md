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
3、重新运行 docker




https://docs.docker.com/get-started/part5/