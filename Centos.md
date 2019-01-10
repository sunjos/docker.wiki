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
https://docs.docker.com/install/linux/docker-ce/centos/