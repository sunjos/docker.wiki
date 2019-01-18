### 开始使用Docker在MAC上<br>
欢迎来到Mac的Docker 桌面。Docker 是一个完整的开发平台用来创建容器应用，并且mac的docker桌面版是最好的方式去开始mac版Docker。<br>
 * 参考[Install Docker Desktop for Mac](https://docs.docker.com/docker-for-mac/install/) 获取更多关于系统需求和稳定及边缘渠道。<br>
#### 检查版本<br>
确保你的Docker版本，Docker-compose和Docker-machine 是最新的切和Docker.app兼容。如果你运行的不通版本，你的输出可能不同。<br>
`$ docker --version
Docker version 18.09, build c97c6d6

$ docker-compose --version
docker-compose version 1.23.2, build 8dd22a9

$ docker-machine --version
docker-machine version 0.16.0, build 9ba6da9`<br>
#### 探索应用<br>
 1. 打开命令行终端工具并且测试你的安装工作，通过运行检点的docker镜像，Hello-world：<br>
  `$ docker run hello-world

Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
ca4f61b1923c: Pull complete
Digest: sha256:ca0eeb6fb05351dfc8759c20733c91def84cb8007aa89a5bf606bc8b315b9fc7
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
...`<br>
 2. 启动Docker化的网站服务器。例如上面的hello-world镜像，如果镜像在本地没有被找到，Docker从Docker中心下载。<br>
 `$ docker run --detach --publish=80:80 --name=webserver nginx`
 3. 在网页浏览器，访问http://localhost/ 查看nginx主页。因为我们指定了默认的http端口，因此不必要增加：80端口在url的结尾<br>
![nginx](https://docs.docker.com/docker-for-mac/images/hello-world-nginx.png)
  早期的版本使用docker作为主机名构建url。现在，端口被暴露在虚拟机的私有地址上，并且转发到localhost 没有其他的主机名。<br>
 4. 查看你的网页服务器运行的容器的细节（使用 docker container ls或者docker ps）<br>
 `$ docker container ls
CONTAINER ID   IMAGE   COMMAND                  CREATED              STATUS              PORTS                         NAMES
56f433965490   nginx   "nginx -g 'daemon off"   About a minute ago   Up About a minute   0.0.0.0:80->80/tcp, 443/tcp   webserver`<br>
 5. 停止并且移除容器和镜像使用下面的命令。使用 all 标记（--all 或者-a）去查看停止的容器。<br>
  `$ docker container ls
$ docker container stop webserver
$ docker container ls -a
$ docker container rm webserver
$ docker image ls
$ docker image rm nginx`<br>
#### 预设置菜单<br>
选择 docker preferences 从菜单栏，并且配置下面的运行选项<br>
![preferences](https://docs.docker.com/docker-for-mac/images/menu/prefs.png) <br>
![general](https://docs.docker.com/docker-for-mac/images/menu/prefs-general.png)<br>
通用设置：<br>
 * 当你登陆的时候启动docker：当你打开你的会话的时候如果不想Docker启动，不要选这个选项。<br>
 * 自动检查更新在新更新可用的时候通知你。点击OK 去接受并且安装更新（或者取消保持当前版本）。如果你禁止这个选项，你仍然通过手动选择dock er--check for updates 来发现更新。<br>
 * 及时的机器备份包含VM，备份mac虚拟机的docker桌面（默认关闭）<br>
 * 安全的存储docker登陆信息在macos 钥匙链-存储你的docker认证信息（默认开启）<br>
 * 发送使用统计 -- 发送诊断、崩溃报告和使用数据给docker。这个信息帮助Docker改进应用并且获取更多解决问题的内容。（默认开启）<br>
#### 文件共享<br>
选择本地文件夹去共享你的容器。文件共享对于卷组股灾是需要的，如果项目在/users目录外面。那种情况下，共享docker文件和卷组所在的驱动，否则你获取文件没有找到或者不能启动服务的错误在运行时。<br>
![file sharing](https://docs.docker.com/docker-for-mac/images/menu/prefs-fileshare.png)<br>
文件共享设置：<br>
 * 增加目录： 点击+ 导航到你想添加的文件夹。<br>
 * 应用&重启 使这个目录对于容器来说可用（使用docker 绑定命令-v的特性）<br>
   在那些可以被共享的文件夹上有一些限制：<br>
    * 不能是一个已经共享的文件夹的子文件夹<br>
    * 不能是Docker中存在的<br>
更多信息，参考：<br>
 * 命名空间 擦考[ osxfs file system sharing.](https://docs.docker.com/docker-for-mac/osxfs/)<br>
 * 对于其他项目文件夹在/Users 外面的，卷组挂载需要文件共享的需求。
#### 高级<br>
在高级选项，你可以限制Docker可用的资源<br>
![高级](https://docs.docker.com/docker-for-mac/images/menu/prefs-advanced.png)<br>
高级设置：<br>
CPUS: 默认，mac的docker桌面版被设置使用服务器主机的一半可用核数。为了增加能力，设置更高的数字，降低能力，减小这数字。<br>
内存：默认，mac的docker桌面版使用2GB内存，从你mac上的总的可用内存分配。增加内存，设置更高的数字。降低内存，减小这个数字。<br>
交换分区：配置需要的交换分区空间，默认1GB。<br>
#### 磁盘<br>
在linux卷组，定义磁盘镜像的位置--- 镜像和容器存储的。<br>
你也可以改变磁盘镜像的位置。如果你尝试去移动磁盘镜像到已经有一个镜像的位置，你获取一个提示，问是否使用已经存在的镜像或者替换他。<br>
![disk](https://docs.docker.com/docker-for-mac/images/menu/prefs-disk.png)<br>
#### PROXIES<br>
mac的docker桌面版从macos检查HTTP/HTTPS代理设置并自动的传给docker和你的容器。例如，如果你设置代理为http://proxy.example.com，当拉取容器的时候Docker使用这个代理。<br>
![proxyies](https://docs.docker.com/docker-for-mac/images/menu/prefs-proxies.png)<br>
![network](https://docs.docker.com/docker-for-mac/images/proxy-settings.png)<br>
当你启动一个容器的时候，你的代理设置传递到容器中。例如：<br>
`$ docker run -it alpine env
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
HOSTNAME=b7edf988b2b5
TERM=xterm
HOME=/root
HTTP_PROXY=http://proxy.example.com:3128
http_proxy=http://proxy.example.com:3128
no_proxy=*.local, 169.254/16`<br>
你从上面的可以看到HTTP_PROXY，http_proxy和no_proxy环境变量被设置。当你的代理配置改变，Docker自动重启去获取新的设置。如果想你的容器保持运行穿过重启，你应考虑重启策略。<br>
#### 守护进程<br>
你可以配置Docker进行选项，决定如何运行你的docker容器。<br>
选择基础使用交互模式设置，或者选择高级直接编辑json文件。<br>
![daemon](https://docs.docker.com/docker-for-mac/images/menu/prefs-daemon-basic.png)<br>
#### 实验特征<br>
 Mac桌面版本的稳定版或者边缘版都在docker引擎上开启了实验特性，正如[Docker实验特性说明书中描述](https://github.com/docker/docker-ce/blob/master/components/cli/experimental/README.md).如果你不选择实验模式，Mac桌面版本使用当前一般可用的Docker引擎。<br>
  * 在生产环境不要开启实验特性<br>
  实验室特性不适合生产环境或者负载。这意味着新特性的沙箱测试。一些实验特性可能合并到即将到来的稳定版本，但是其他的可能被修改或者去掉从接下来的边缘版本，并且永远不会用于稳定版本。<br>
你可以查看你是用运行了实验版本通过命令行。如果Experimental 是 真，那么Docker运行在实验室模式，如这里展示。（如果 假，实验室模式是关闭的）<br>
`$ docker version -f {{.Server.Experimental}}
true`<br>
#### 不安全的注册<br>
你可以设置一个自定义的不安全的注册去存储你公共的或者私有的镜像（代替使用Docker中心或者Docker信任的机构）。为你的不安全注册添加url并且注册镜像到这里去管理你的镜像。<br>
也可以参考:<br>
 * [如何添加自定义的CA证书？](How do I add custom CA certificates?)<br>
 * [如何添加客户端证书](https://docs.docker.com/docker-for-mac/faqs/#how-do-i-client-certificates)<br>
#### 守护进程配置文件<br>
点击高级去配置守护进程从json文件。关于选项的全部列表，参考Docker引擎[Docker命令参考](https://docs.docker.com/engine/reference/commandline/dockerd/)<br>
点击 应用&重启 去保存你的设置并且重启Docker。或者，取消变更，当请求确认的时候，点击另一个设置表单，然后选择放弃或者不应用变更。<br>
[高级设置](https://docs.docker.com/docker-for-mac/images/menu/prefs-daemon-adv.png)<br>
#### kubernetes <br>
在mac桌面版17.12边缘版本或者以后，或者18.06稳定版本或者以后，在你的mac上独立运行一个kubernets服务，因此你可以测试部署你的Docker负载在Kubernetes。<br>
Kubernetes命令行，kubectl，被包含并且配置去连接到本地的kubernetes服务。如果kubectl已经安装并且指向一些其他环境，例如nimikube或者GKE集群，确保更改内容确保kubectl 指向docker-for-desktop。<br>
 `$ kubectl config get-contexts
$ kubectl config use-context docker-for-desktop`<br>

如够你使用homebrew安装kubectl。或者通过一些其他方法，并且经历冲突，移除/usr/local/bin/kubectl.<br>
 * 开启kubernetes支持并且安装独立的kubernetes实例像docker容器一样运行，选择开启kubernetes，选择默认编排并且点击应用按钮。<br>
![kubernetes](https://docs.docker.com/docker-for-mac/images/menu/prefs-kubernetes.png)<br>
 公网连接是需要的。kubernetes服务运行需要的镜像下载并且实例化为容器，并且/usr/local/bin/kubectl命令被安装到你的Mac上。<br>
当kubernetes开启并且运行，附加的状态按钮显示在Docker桌面底层有面的部分--在mac属性配置对话中。<br>
[kubernetes](https://docs.docker.com/docker-for-mac/images/kubernetes/kubernetes-install-complete.png)<br>
kubernetes状态按钮展示在Docker菜单并且内容指向docker-for-desktop。<br>
![kerbernetes-status](https://docs.docker.com/docker-for-mac/images/menu/kube-context.png)<br>
 * 默认的，kubernetes容器是隐藏的。在执行类似docker service ls 命令时候，因为手动的管理他们是不支持的。像看到他们，show system containers（高级）并且点击应用和重启。大多数用户不需要这个选项。<br>
 * 随时可以关闭kubernetes，取消选择enable kubernetes。kubernetes容器被停止并且删除，并且/usr/local/bin/kubectl命令也移除掉了。<br>
 更多使用kubernetes和macdocker桌面版集成。参考[ Deploy on Kubernetes](https://docs.docker.com/docker-for-mac/kubernetes/)<br>
#### 重置<br>
从菜篮栏，选择 docker--属性，然后点击重置去重置到默认工厂模式，重启Docker守护进程或者卸载。<br>
![reset](https://docs.docker.com/docker-for-mac/images/menu/prefs-reset.png)<br>
重置设置：<br>
 * 重启 -- 选择重启到Docker守护进程。<br>
 * 移除所有数据 - 这个选项移除重置所有的Docker数据，并没有重置为工厂模式（将导致你丢失设置）<br>
 * 重置到默认工厂模式 - 选择这个选项去重置所有到Mac-docker桌面到它的初始状态，就和第一次安装一样。<br>
   * 卸载 -- 选择这个选项从你的系统移除Mac-docker桌面版。<br>
 * 卸载Mac 桌面版通过命令行<br>
 卸载Mac-docker通过终端，运行：<dockerformacpath> --uninstall.如果你的实例安装在默认的位置，这个命令提供卸载清除。<br>
  `$ /Applications/Docker.app/Contents/MacOS/Docker --uninstall
Docker is running, exiting...
Docker uninstalled successfully. You can move the Docker application to the trash.`<br>
 如果你想使用命令行卸载，例如，你发现app是没有用的，并且你不能把它从菜单栏卸载掉。<br>
#### 添加TLS证书<br>
你可以增加信任证书认证（Cas）（用来验证注册服务证书）和客户端证书到你到docker守护进程。<br>
**添加自定义证书认证【服务器一侧】**<br>
所有信任到证书（根或者中间的）是被支持的。mac-docker桌面版创建一个绑定所有用户信任的证书基于Mac密钥链，并且增加他到Moby信任到证书。因此如果一个企业ssl证书被这个机器上的用户信任，他也被mac-docker桌面版信任。<br>
手动的添加一个自定义的，自签约的证书，从他被添加到macos证书链开始，就被mac-docker桌面版收录了。这里是例子：<br>
`$ sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ca.crt`<br>
或者，如果你更喜欢添加证书到你最到本地密钥链（而不是所有的用户），运行下面的命令：<br>
`$ security add-trusted-cert -d -r trustRoot -k ~/Library/Keychains/login.keychain ca.crt`<br>
 也可以参考，[证书的目录结构](https://docs.docker.com/docker-for-mac/#directory-structures-for-certificates)<br>
  * 注意：你需要重启Docker桌面版，在对钥匙链做了任何变更后，或者对～/.docker/certs.d文件夹 以便使你的变更生效。<br>
完整说明这个如何工作，可以参考博客[为docker或者docker-mac版添加自签名证书](http://container-solutions.com/adding-self-signed-registry-certs-docker-mac/)<br>
**添加客户端认证**<br>
你可以把你的客户端证书放在`~/.docker/certs.d/<MyRegistry>:<Port>/client.cert`和`~/.docker/certs.d/<MyRegistry>:<Port>/client.key`<br>
当mac-docker桌面版启动时候，它拷贝你Mac上的～/.docker/certs.d文件夹到/etc/docker/certs.d文件夹在moby（mac xhyve虚拟机的docker）<br>
 * 你需要重启你的Mac-docker桌面版 在对密钥链或者～/.docker/certs.d文件夹做了任何变更切需要他们生效的时候。
 * 注册表不能作为不安全的注册被列出来。Mac-docker桌面版忽略不安全认证的证书列表，并且不发送客户端证书。docker run一样的尝试去从注册拉取会产生错误信息在命令行，同样也会在注册表上产生。<br>
**证书的目录结果**<br>
如果你有这个目录结构，你不需要手动添加ca证书到你的Mac操作系统：<br>
`/Users/<user>/.docker/certs.d/
└── <MyRegistry>:<Port>
   ├── ca.crt
   ├── client.cert
   └── client.key`<br>
下面进一步介绍和解释自定义证书的配置：<br>
`/etc/docker/certs.d/        <-- Certificate directory
└── localhost:5000          <-- Hostname:port
   ├── client.cert          <-- Client certificate
   ├── client.key           <-- Client key
   └── ca.crt               <-- Certificate authority that signed
                                the registry certificate`<br>

只要ca证书在你的密钥链上，你也有这个目录结构<br>
`/Users/<user>/.docker/certs.d/
└── <MyRegistry>:<Port>
    ├── client.cert
    └── client.key`<br>
学些更多关于如何安装CA证书给注册表和如何设置客户端TLS证书验证，参考[通过证书验证仓库客户端](https://docs.docker.com/engine/security/certificates/)在Docker引擎章节<br>
#### 安装Shell完成<br>
Mac Docker桌面版发布脚本去开启实现docker docker-machine和docker-compose命令。这个实现脚本可能在docker.app里面被发现，在contents/resources/etc目录并且可以在bash或者zsh下安装。<br>
**Bash**<br>
Bash 有内置支持激活完备的Docker命令。这些文件需要被复制或者软连到你的bash_completion.d目录下。例如，如果你安装bash通过homebrew：<br>
`etc=/Applications/Docker.app/Contents/Resources/etc
ln -s $etc/docker.bash-completion $(brew --prefix)/etc/bash_completion.d/docker
ln -s $etc/docker-machine.bash-completion $(brew --prefix)/etc/bash_completion.d/docker-machine
ln -s $etc/docker-compose.bash-completion $(brew --prefix)/etc/bash_completion.d/docker-compose`<br>
增加下面到你的～/.bash_profile:<br>
`[ -f /usr/local/etc/bash_completion ] && . /usr/local/etc/bash_completion`<br>
或者<br>
`if [ -f $(brew --prefix)/etc/bash_completion ]; then
. $(brew --prefix)/etc/bash_completion
fi`<br>
**Zsh**<br>
在Zsh,补全系统负责的事情。激活docker命令行的补全，这些文件需要拷贝或者连接到你的zsh site-functions/目录。例如，如果你安装zsh通过homebrew：<br>
`etc=/Applications/Docker.app/Contents/Resources/etc
ln -s $etc/docker.zsh-completion /usr/local/share/zsh/site-functions/_docker
ln -s $etc/docker-machine.zsh-completion /usr/local/share/zsh/site-functions/_docker-machine
ln -s $etc/docker-compose.zsh-completion /usr/local/share/zsh/site-functions/_docker-compose`<br>
#### 回馈和获取帮助<br>
为了从社区获取帮忙，回顾当前用户主题，加入或者开始一个论坛，登陆到我们的[MAC-docker桌面版论坛](https://forums.docker.com/c/docker-for-mac)<br>
报告bug或者问题，登录到[github上的Mac-docker桌面版问题部分](https://github.com/docker/for-mac/issues)哪里你可以恢复论坛报告的问题，并且添加新的问题。参考[日志和问题跟踪](https://docs.docker.com/docker-for-mac/troubleshoot/)获取更多信息<br>
给我们反馈在文档中或者你自己更新它，使用在每个文档页面地步的反馈选项。<br>
#### Dcoker中心<br>
你可以访问你的Docker-id账户在你的mac-docker桌面版内部<br>
![docker-inside](https://docs.docker.com/docker-for-mac/images/docker-cloud.png)<br>
从Mac-docker桌面版菜单，登陆到docker中心使用你的docker-id或者创建一个。<br>
![docker-login](https://docs.docker.com/docker-for-mac/images/menu/sign-in.png)
然后使用Mac-docker桌面版创建，查看或者直接导航到你到云资源，包括组织，仓库和swarms。<br>
检查这些[Docker中心主题](https://docs.docker.com/docker-hub/)获取更多信息：<br>
 * 组织和团队在Docker中心的<br>
 * 构建<br>
#### 接下来去哪里？<br>
 * 尝试直接到[开始](https://docs.docker.com/get-started/)<br>
 * 深入理解[docker实验班](https://github.com/docker/labs/)通过源码<br>
 * 对于Docker命令行接口命令集合，参考[Docker 命令行参考](https://docs.docker.com/engine/api/)<br>
 * 检查博客帖子[Docker17.06社区版本到洗特性](https://blog.docker.com/2017/07/whats-new-docker-17-06-community-edition-ce/)<br>







https://docs.docker.com/docker-for-mac/