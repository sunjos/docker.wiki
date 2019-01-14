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

https://docs.docker.com/install/linux/docker-ce/centos/




https://docs.docker.com/install/linux/docker-ce/centos/