### 获取Centos的社区版本Docker<br>
开始在Centos上开始使用社区版docker，确保你满足要求。然后安装docker。<br>
#### 要求<br>
**Dcoker 企业用户**<br>
为了安装docker企业版，参考[获取Centos支持的Docker企业版](https://docs.docker.com/install/linux/docker-ee/centos/)替代这个主题。<br>
学习更多关于Docker企业版，参考[docker 企业版](https://www.docker.com/enterprise-edition/)<br>
**操作系统需求**<br>
为了安装Docker社区版，你需要维持Centos7的版本。归档的版本不支持或者没有测试过的<br>
centos-extras 仓库需要开启。这个仓库默认开启，但是如果你已经禁止了它。你需要去开启它。<br>
overlay2存储驱动推荐使用。<br>
**卸载老的版本**<br>
老的Docker版本较docker或者docker-engine。如果已经安装，卸载他们，连同相关联的依赖。<br>
`$ sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine`<br>
如果yum报告没有任何包被安装，那就OK了。<br>
/var/lib/docker/的内容，包括镜像、容器、卷组和网络是保留的。Docker社区版包现在叫做 docker-ce。<br>
#### 安装Docker 社区版<br>
你可以安装Docker社区版通过不通的方式，按照你的需要：<br>
 * 大部分用户设置docker仓库，然后从那里安装，更容易安装和更新任务。这个是推荐的方法。<br>
 * 一些用户下载RPM包，并且手动的安装，管理和升级完全手动。在不能访问互联网的隔离系统中安装docker这是有用的解决方式。<br>
 * 在测试和开发环境，一些用户选择使用自动的方便的脚本去安装docker。<br>
**使用仓库安装**<br> 
在你在一个新机器上安装docker社区版之前，你需要设置docker仓库。以后，你就可以从这个仓库更新和安装docker了。<br>
**设置仓库**<br>
 * 1. 安装需要的包。yum-utils 提供yum-config-manager组件，并且device-mapper-persistent-data 和lvm2 是devicemapper存储引擎需要的。<br>
   `$ sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2`<br>
 * 2.使用下面的命令去设置稳定的仓库。你总是需要稳定的仓库，甚至如果你想从边缘版或者测试版本安装和构建，也需要仓库。<br>
   `$ sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo`<br>
 * 3.可选的：开启边缘和测试仓库。这些仓库被包含在Dcoker.repo文件，但是默认是关闭的。你可以在稳定仓库旁边也开启他们<br>
   `$ sudo yum-config-manager --enable docker-ce-edge`<br>
   `$ sudo yum-config-manager --enable docker-ce-test`<br>
   你可以关闭edge或者测试仓库，通过运行yum-config-manager命令使用--disable标记。开启它，使用--enable标记。下面的命令关闭edge仓库。<br>
  `$ sudo yum-config-manager --disable docker-ce-edge`<br>
  注意：从docker17.06版本以后，稳定版本也会推送到edge和测试仓库。<br>
**安装Docker社区版**<br>

1. 安装最新的Dcoker社区版本，或者跳过下一步，安装指定的版本<br>
`$ sudo yum install docker-ce`<br>
 如果提示接收GPG密钥，验证密钥匹配060A 61C5 1B55 8A7F 742B 77AA C52F EB6B 621E 9F35 ，如果这样，接受他。<br>
 多个Dcoker仓库<br>
 如果你有多个Dcoker仓库，如果升级和安装没有指定特定的版本，使用yum install 或者yum update 将会尽可能的安装最新的版本，但是这个版本不一定是最合适你稳定性要求的版本。<br>
 Docker 被安装但是没有启动。Docker组被创建，但是没有用户被添加到组中。<br>
2. 安装特定的Dcoker社区版本，列出仓库中可用的版本，然后选择和安装：<br>
  a. 排序列出Docker社区版的可用版本，例子中使用版本号进行排序，从高到底，并且被缩短了：<br>
`$ yum list docker-ce --showduplicates | sort -r

docker-ce.x86_64            18.09.0.ce-1.el7.centos             docker-ce-stable`<br>
 列表的返回依赖于那个仓库是开启的，并且对于你的CentOS版本也是特定的（这个例子中使用.e17前缀表示）<br>
 b. 安装特定版本通过它完整的名字，是版本名字加上版本字符练到第一个连字符，使用-连字符分隔。例如，docker-ce-18.03.0.ce<br>
 `$ sudo yum install docker-ce-<VERSION STRING>`<br>
 Docker 被安装但是没有启动。Docker组被创建，但是没有用户被加到组里。<br>
3. 启动Docker。<br>
 `$ sudo systemctl start docker`<br>
4. 使用hello-world镜像验证docker被正确的安装<br>
 `$ sudo docker run hello-world`<br>
 这个命令下载一个测试镜像，并且运行在容器中。当容器运行，它打印一个通知消息并且退出。<br>
Docker 社区版本被安装且运行。你需要使用sudo 去执行Docker命令。继续使用 linux postinstall 去允许非特权用户去执行docker命令和其他可选的配置步骤。<br>
**升级Docker社区版**<br>
 升级Dcoker社区版，跟着安装指示，选择你想安装的最新版本。<br>
#### 从包安装<br>
如果你不能使用Docker仓库安装Docker，你可以下载你想要的版本的.rpm 文件并且手动安装它。每次升级Docker，你需要下载新的文件。<br>
 1. 去[https://download.docker.com/linux/centos/7/x86_64/stable/Packages/ ](https://download.docker.com/linux/centos/7/x86_64/stable/Packages/ )并且你想要安装的Docker文件的.rpm文件。<br>
 注意：安装边缘包，改变上面url中的stable为edge。[学习关于稳定和边缘版本的通道](https://docs.docker.com/install/)<br>
 2. 安装Dcoker社区版本，把下面的路径改成你下载的docker包所在的路径<br>
`$ sudo yum install /path/to/package.rpm`<br>
 Docker 被安装但是没有启动。Docker组被创建，但是没有用户添加到这个组。<br>
 3. 启动Docker<br>
 `$ sudo systemctl start docker`<br>
 4. 验证Docker被正确的安装，通过运行hello-world镜像<br>
 `$ sudo docker run hello-world`<br>
 这个命令下载测试镜像并且在容器中运行它。对于linux继续使用post-install 步骤去允许非特权用户去执行Docker命令和其他可选的配置步骤。<br>
**升级Dcoker社区版本**<br>
升级docker社区版本，下载最新的包文件并且重复安装步骤，使用yum -y upgrad 代替yum -y install ，并且指向新文件。<br>

#### 使用便利的脚本安装<br>
Docker 提供便利的安装脚本在[get.docker.com](https://get.docker.com/)和[ test.docker.com ](https://test.docker.com/)用来非交互式的快速的安装Docker社区版的边缘版本和测试版本。脚本的源码在[docker-install](https://github.com/docker/docker-install)仓库。生产环境使用这些脚本是不被推荐的。用他们的时候，你需要了解潜在的风险：<br>
 * 脚本需要root或者sudo权限运行。因此运行他们之前你需要细心的检查和审计他们。
 * 脚本试图检查你的linux系统发布版本并且配置你的包管理系统，此外脚本不允许你定义任何安装参数。这可能导致不支持的配置，要么Docker的观点要么你自己组织的标准或者参考。<br>
 * 脚本安装所有的依赖和推荐的包管理工具不需要获得你的同意。这可能安装大量的包，这依赖当前你机器的配置。<br>
 * 脚本不提供选项去选择那个docker版本会被安装，并且安装的是边缘渠道的最新版本。<br>
 * 如够你的机器已经使用了另一种方法安装了docker，那么不要使用脚本安装。<br>

这个例子使用了get.docker.com 上的脚本安装最新的Docker社区版本。安装最新的测试版本，使用test.docker.com 上的脚本。在下面的每一个命令，用test替换每一个出现的get。<br>
 *警告：
  从公网下载的脚本在运行前务必检查；<br>
`$ curl -fsSL https://get.docker.com -o get-docker.sh
$ sudo sh get-docker.sh

<output truncated>`<br>
如够你想使用非root的用户管理docker，你可以考虑把你的用户添加到Docker 组中，如下：<br>
` sudo usermod -aG docker your-user`<br>
注意这个如果想生效，需要登出在登陆；<br>
 * 警告：把一个用户添加到docker组授权他们运行容器，他们可以在服务器上获取root权限。参考[ Docker Daemon Attack Surface](https://docs.docker.com/engine/security/security/#docker-daemon-attack-surface) 获取更多信息；<br>
Docker安装后。在DEB分之，他是自动启动的。在rpm分之，你需要手动的启动他使用恰当的systemctl或者service命令。如消息提示，非root用户不能默认不能运行docker命令。<br>
**使用便利脚本后的升级docker**<br>
如果你使用便利脚本安装docker，你需要直接使用包管理工具升级。使用重新运行便利的脚本去升级没有好处，并且可能导致问题，如够他重新添加已经在服务器上添加过的仓库；<br>
### 卸载docker社区版<br>
 * 1. 卸载Docker安装包<br>
   `$ sudo yum remove docker-ce`<br>
 * 2. 镜像、容器、卷组或者你机器上的自定义配置文件是不会自动的移除。删除所有的镜像、容器和卷组：<br>
   `$ sudo rm -rf /var/lib/docker`<br>
你必须编辑或者删除配置文件手动的进行。<br>
### 下一步<br>
下一步直接跳过其他非常用系统安装介绍，直接介绍MACOS 上的docker安装；




