# 社区版Docker介绍
## 关于社区版本
docker社区版对于开发者和小团队寻求docker入门和基础的容器应用开发经验已经很好。Docker社区版有3中更新渠道，稳定、测试和每天；
* **稳定版** 给你最新的通用版本
* **测试** 提供已经准备好测试的在通用版本发布之前的
* **每夜的** 提供你最新构建的正在为下一个主要版本开发过程中的

更多关于社区版docke参考https://www.docker.com/products/docker-engine
## 发布
对于Docker社区引擎，开放的仓库https://github.com/docker/engine和https://github.com/docker/cli提供
通用版本的docker引擎和docker客户端发布，使用三个点进行版本定义。三个点的组成是YY.mm.<patch>，YY.mm表示某年某月发布。版本数字格式用来阐明节奏和不保证版本控制，但是符合通用版本的要求。版本号可能有额外的信息，例如beta和release候选资格。这些release被认为是预发布。

年月发布的节奏是每6个月以18.09为开头，对于一个年月版本的补丁发布是按照它支持的生命周期按需解决bug修复的。

Docker发布的社区文件在download.docker.com对于支持的操作系统。Docker企业版文件在Docker Hub上，对于支持的操作系统。发布渠道对于每个年月版本是可用的，并且允许用户去锁定年月版本根据需求。发布渠道也接受补丁发布当他们变得可用。

## 每日构建
每日构建每天从master分支创建一次。每日构建版本采用一下格式：0.0.0-YYYYmmddHHMMSS-abcdefabcdef

提交时间使用UTC并且结尾后缀是代码提交哈希的前缀，例如0.0.0-20180720214833-f61e0f7 

这些构建允许从主分支最新的代码测试。每日构架，没有资格和担保。

发布渠道叫nightly

## 预发布
一个新的年月发布的准备，当Docker到底一个功能开发完全成的里程碑时候一个分支被创建从祝分支，使用格式YY.mm。预发布比如betas和发布候选从相应的发布版本中执行。

预发布被用来辅助稳定进程，不保证被提供。

构建预发布的文件在测试通道是可用的对于目标年月版本，使用test-yy.mm，例如 test-18.09。

## 通常可用
年月版本从一个发布的版本创建从主分支。这个分支被创建用格式<year>.<month>，例如 18.09 。年月命名表示最早可能的月份--期望发布为一般可用。所有特性的补丁发布从那个版本被执行。例如，一旦v18.09.0 被发布，所有后续的补丁从18.09分支构建。

从这个版本构建是可用的在稳定渠道stable-yy.mm，例如stable-18.09，和测试渠道一样。

## 社区版本和企业版本代码关联
对于给定的年月版本，docker发布社区版和企业版同时的。企业版代码在社区版交付的超集合。Docker维护公共的可见的仓库对于社区代码也像企业版私有仓库一样的。自动化被用来保持社区版和企业版分支同步，在特性和修复被合并到各种社区仓库的和企业仓库以保持同步。Docker和他的合作伙伴创造每一个努力去最小的合并冲突在社区版和企业版之间，偶尔发生的，并且docker将努力工作去解决他们及时的。

## 下一个发布
即将到来的年月版本，在仓库的里程碑中被跟踪 

## 支持
Docker 社区版本的年月发布在第一个年月通用办法发布的7个月内补丁支持。Docker企业版 从第一个年月版本发布的24个月内支持。

这意味着bug报告和移植到发布版本一直到生命结束被支持。
在年月分支到达生命后期，分支会被从仓库删除；

## 报告安全问题
Docker维护者把控安全风险。如果你发现一个安全问题，请立刻放到他们关注的地方。
请不要放到公共问题；隐私的发送你的报告到security@docker.com。

安全报告是不胜感激到。并且docker将公开到感谢你。docker也经常送礼物---如果你对礼物感兴趣，让我们知道。docker当前没有提供规格安全奖金程序，但是不排除未来不会有。

## 支持的平台

Docker 社区版在多个平台可用。使用下面的表格去选择最好的安全路径。
### 桌面
|平台   |X86_64|
|------|------|
|Docker for Mac (macOS)|yes|
|Docker for Windows (Microsoft Windows 10)|yes|
## 服务器
| 平台| x86_64/amd64|ARM|ARM64/AARCH64|IBM Power(ppc64le)|IBM Z(s390x)|
|------|------|------|------|------|-----|
|centos|yes|  | yes|   |  |
|Debian|yes|yes| yes|  |  |
|Fedora|yes| | | ||
|ubuntu|yes|yes|yes|yes|yes|

## 移植
移植到docker产品优先通过docker公司。一个docker从业人员或者仓库维护者将尽力确保敏感bug修复把它纳入活跃分支。

如果有重要的修复需要考虑移植到活跃的发布分支。保证高亮显示在PR描述或者增加到PR的备注中。

## 升级路径
补丁发布总是滞后于兼容他的年月版本

## 不包括
作为通用规则，任何没有在这个文档提及的都可能在任何发布中变更

## 免责
免责是为了安全补丁。如果一个破坏在发布的产品或者产品需要的功能，他将被清楚的告知，并且解决方案也将被认为是应对全部影响的。

## 开始
在设置docker后，你可以学习基本内容通过Docker入门。


# 云
## Docker 亚马逊
### 为什么有亚马逊Docker？
亚马逊Docker项目创建并且被积极的开发去保证Docker用户可以更好的体验ASW开箱经验。现在普遍可用并且可以被到处使用。
作为被通知的用户，你可能好奇想知道这个项目在你的开发环境、预发环境或者生产负载。
#### 原生Docker
亚马逊Docker提供了Docker原生的解决方案，避免复杂操作和增加不需要的API给Docker协议。
亚马逊Docker允许你去和Docker直接的交互（包括本地docker编排），不需要你花费额外的在Docker之上的管控。你可以聚焦最关心的事情：跑你的负载。这帮助你和你的团队去交付更有价值的对于快速商业，讲一种语言，并且立刻有更少的细节在你的脑海。

这个技巧你和你的团队已经学习，并且继续学习，使用Docker在桌面或者其他，自动的迁移到使用ASW-docker。额外的一致性云也帮助确保迁移或者如果需要，在未来可以使多云战略更简单的完成。
#### 跳过引用和维护工作
AWS docker 当使用的时候自动的引导推荐的基础架构。你不需要担心定制你的实例，安全组、或者负载当在AWS上使用docker。同样的，设置和使用Dockerswarm的容器编排功能贯穿集群的生命周期--当你使用aws的docker。Docker已经协调好各种自动化粘合你将要在Docker swarm模式平台使用的各种功能。当集群完成启动，你可以即时投入和开始使用docker service命令。
我们也提供规范的升级路径，帮助用户在不同的Docker版本间升级，平滑的自动的。你思考你未来的升级软件的指责，替代“维护噩梦“的是你可以轻松的升级到新的版本--一旦他们被发布。
#### 最小化，docker聚焦的基础
aws使用的Docker定制的linux发行版本被精心发布并且配置很好的运行docker。任何来自kernel的关于网络堆叠的配置被定制以便于使它更适合跑docker。例如，我们确认kernel版本和最新的最多docker功能兼容，例如overlay2 存储驱动。

和通用操作系统交易不同的是，Docker定制linxu发型版本聚焦于一个事情：提供最好的Docker使用经验为你和你的团队。

#### 自动清洗和自动治疗
甚至最尽责的管理员也会措手不及当面对非预期的入侵记录或者linux的内核杀死内存饿死进程。在aws的docker上，你的集群默认是弹性的对于这些问题。
日志在本机滚动存储为你自动配置，因此绘画日志不会用光你的磁盘空间。同样的系统修剪选项允许你去确保没用的docker资源例如老的镜像被自动清理。节点的生命周期使用自动伸缩集群或者相似架构，因此如果一个节点进入非健康的状态因为一些无法预料的原因。节点会被自动的隔离出负载均衡，并且或者自动替换，所有这些容器任务被重新安排。
这些自动清理和自动修复属性默认开启，不需要配置，因此作为宕机风险的降低你可以更好的工作。

#### 日志从本地到平台
集中的日志是很多现代基础架构的关键项目。确保日志索引并且可搜索在定位应用故障和系统问题是无价的。跳出盒子，AWS Docker 转发日志从容器到本地的云供应者提取（云监控）

#### 下一代Dockerbug报告工具
开源软件问题报告的痛点是如何有效的沟通当前你基础架构的状态和你看到的上游的问题。在aws-docker中，你收到新的工具去沟通任何你经历的问题，快速的安全的。Docker-aws抱恨一个docker-诊断脚本，应你的要求，传输详细的诊断信息给docker支持人员去降低传统的“请贴出这个命令”并且反复频繁的在bug报告里。
#### 马上开始吧
### 设置和预备
#### Aws docker设置和需求
**AWS-Docker企业版**
部署是完全成熟和经过测试的，并且发布全新的asw docker企业版。
这个发布被维护和获取安全的并且关键bug修复一年内
**Docker社区版本**
快速开始
如果你的账户有适当的权限，你可以使用蓝色按钮，从稳定的或者边缘通道去引导docker使用云平台。更多关于稳定和边缘通道，看FAQ。
**稳定通道**
部署是成熟的并且被测试过的，并且发布在最新的社区版docker。
如果你想要一个可靠的平台，这个是最好的选择
稳定版本每季度发布一次，并且对于哪些想要一个更加容易保持的发布速度；
**边缘通道**
部署切断社区版本docker的边缘特性，并且伴随着实验特性的开启，描述在Docker实验特性说明中在github。
如果你想体验开发中的特性，这个是最好的选择，并且可以经受不稳定的bugs。边缘提供给哪些每个月想要部分最新和最棒的特性的用户。
我们全面的收集在边缘版本的使用数据
#### 部署选项
有两个渠道部署Docker-aws
* 使用预先存在的VPC
* 使用Docker创建的一个新的VPC
我们推荐允许AWS的Docker去创建VPC自动它允许Dcoker去优化环境。在一个已经存在VPC上安装需要更多的工作。

**创建一个新的VPC**
创建一个新的VPC的途径，子网、网关，和其他任何需要在aws上跑的东西。这是很容易的方式开始，并且需要最少的工作量。
所有你需要做的是运行云平台模版，会大一些问题，并且就可以很好的开始了。

**安装在一个个存在的VPC**
如果你需要安装AWSdokcer在一个存在的VPC上，你需要做一些准备步骤。查看推荐的vpc和网络设置获取更多细节：

 1、选一个你想用的VPC在一个region中

 2、确保选择的VPC配置了internet网关，子网和路由表

 3、你需要有三个不同的子网，理想的是每个在他们自己的可用区。如果你运行在一个可用区仅仅有2个可用区，你需要增加不止一个子网到一个可用区。对于产品部署，我们仅仅推荐部署在有三个或者更多的可用区上<br>
 4、当你运行Docker给aws云平台的软件，确保使用一个存在vpc。这个模版提示你对于vpc和子网你想要的东西。

**先决条件**

*使用授权的aws账号使用云平台并且创建下面的项目<br>
1. EC2实例+自动伸缩集群<br>
2. 身份和访问控制管理文件<br>
3. DynamoDB Tables<br>
4. SQS Queue<br>
5. VPC+子网+安全域
6. ELB（Elastic Load Balancing）<br>
7. 云监控日志分组<br>
*在aws上你想部署的区域的ssh账号（需要在docker安装的全程访问）<br>
*支持EC2的awsVPC账号<br>
更多关于增加sshkey给你账户的信息请参考 Amazon EC2 Key Pairs docs.<br>
中国和美国的政府区域暂时不支持<br>
####配置<br>
Aws docker安装通过云平台模版的，在swarm模式下配置docker并且跑在依赖用户AMIS平台的实例上。有2种方式你可以部署aws的docker。你可以使用aws的管理控制台，或者使用aws的命令提示界面。两个都有下面的配置选项：<br>
*配置选项<br>
**密钥名字**<br>
选择当你使用ssh登陆管控节点时候用到的ssh密钥<br>
**实例类型**<br>
用户你工作节点的EC2实例<br>
**管理实例类型**<br>
你管理节点使用EC2实例类型。你的swarm越大，你应该用越大的实例规格。<br>
**集群大小**<br>
在你swarm中你想使用的worker数量（0-1000）<br>
**管理规格**<br>
在你swarm中的管理数量。在docker的社区版，你可以选择1、3、5个管理者。在测试或者开发环境中，推荐1个管理者。一个管理者没有故障迁移保证，如果单个管理者失败的时候swarm也失败了。另外，升级单个管理者的swarm不保证一定成功。<br>
在docker企业版，推荐3个或者5个管理者；<br>
我们推荐3个管理者，如果你有更多的worker，那么你应该使用5个管理者。<br>
**开启系统修剪**<br>
如果你想aws的docker自动清理无用的空间在你的swarm节点，那么开启。<br>
当开启后，Docker 系统修剪每天交错运行，在凌晨1:42分开时在所有的worker和管理者上。修剪时间稍微错开，因此不是所有节点在同一时间修剪。这在swarm上限制了资源峰值。<br>
修剪会移除下面的：<br>
*所有停止的容器<br>
*当前容器没有用到的物理卷<br>
*所有无用的images；<br>
*所有无用的网络；<br>
**开启云日志监控**<br>
如果你想docker把你的日志发到云监控（yes，no）那么开启，默认yes开启；<br>
**worker的磁盘大小**<br>
Worker临时存储大小GiB （20--1024）<br>
Worker磁盘类型<br>
Worker临时存储卷类型（标准，gp2）<br>
管理磁盘大小<br>
管理程序临时存储卷大小GiB （20--1024）<br>
管理磁盘类型<br>
临时管理存储卷组类型（standard，gp2）<br>
**使用AWS管理控制台安装**<br>
最简单的方式使用模版就是使用快速开启选项通过云平台在aws管理控制台上。<br>
**使用命令行安装**
你也可以为aws云平台模版调用docker通过aws的命令行：<br>
这里有个例子如何使用命令行。确保你填充所有的参数和他们的值通过上面的列表：<br>
 $aws cloudformation create-stack --stack-name teststack --template-url <templateurl> --parameters ParameterKey=<keyname>,ParameterValue=<keyvalue> ParameterKey = InstanceType,ParameterValue=t2.micro ParameterKey=ManagerInstanceType,ParameterValue=t2.micro ParameterKey=ClusterSize,ParameterValue=1 .... --capabilities CAPABILITY_IAM<br>
完全自动化那幢，你可以使用 AWS 云平台api。
#### 它怎么工作<br>
Aws-docker 通过云平台模版可以从头帮你创建一切。仅仅需要一些上面提到的准备知识。<br>
云平台模版首先创建一个新的VPC连同子网和安全组。在网络设置完成后，两个自动缩放集群被创建，一个提供给manager，一个提供给worker，并且配置能力设置已经开启。管理者首先启动并且创建一个群体使用的漂流筏，然后workers启动并且立刻加入swarm。这时，swarm由X个管理者和Y个工作者组成，并且你可以部署你的应用。参考部署说明书用于下一步骤。<br>
* 登陆到你的节点使用SSH，使用docker 用户而不是 root或者ec2-user用户。<br>
如果你增加实例的数量在你的worker自动扩展群组（通过aws 控制台，或者更新云平台配置），新的节点启动后，自动的加入swarm。<br>
ELB 被设置去帮助路由到你的swarm。<br>
### 日志<br>
AWS-Docker 自动的配置日志到云监控。一个日志群组被创建给每个aws安装的docker和每个容器的日志流。<br>
docker logs 和docker service logs 命令在AWS-docker上不支持---当使用了日志云监控。代替的，检查容器日志在云监控上。<br>
### 系统容器<br>
每个节点有一些系统容器在跑，以便帮助跑你的swarm集群。为了一切运行的平滑，保持这些容器运行，并且不要做任何改变。如果你做了改变，Aws-doker会工作异常。<br>
### 卸载或者移除Docker<br>
去卸载AWS的Docker，登陆到AWS控制台，导航到管理工具--云平台--动作--删除软件栈，并且选择你想删除的docker软件栈。<br>
软件栈删除不会删除EBS和EFS卷组--通过云存储系统插件创建的或者和DTR（docker trust register）关联的S3（Simple Storage Service ）桶。这些资源必须被手动删除。参考云存储系统文档指示移除卷组。<br>
### AWS-docker身份访问管理权限<br>
使用AWS-docker 下面的身份访问管理授权被需要<br>
在你部署AWS-Docker之前，你账户需要这些权限用于正确部署软件栈。如果你创建和使用一个身份访问滚利角色用于创建软件栈，云平台使用这个角色权限而不是你自己的，那么请使用AWS云平台服务器角色功能。<br>
这些特性叫做AWS 云平台服务角色，参考下面查看更多信息：<br>
`{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Stmt1481924239005",
            "Effect": "Allow",
            "Action": [
                "cloudformation:CancelUpdateStack",
                "cloudformation:ContinueUpdateRollback",
                "cloudformation:CreateChangeSet",
                "cloudformation:CreateStack",
                "cloudformation:CreateUploadBucket",
                "cloudformation:DeleteStack",
                "cloudformation:DescribeAccountLimits",
                "cloudformation:DescribeChangeSet",
                "cloudformation:DescribeStackEvents",
                "cloudformation:DescribeStackResource",
                "cloudformation:DescribeStackResources",
                "cloudformation:DescribeStacks",
                "cloudformation:EstimateTemplateCost",
                "cloudformation:ExecuteChangeSet",
                "cloudformation:GetStackPolicy",
                "cloudformation:GetTemplate",
                "cloudformation:GetTemplateSummary",
                "cloudformation:ListChangeSets",
                "cloudformation:ListStackResources",
                "cloudformation:ListStacks",
                "cloudformation:PreviewStackUpdate",
                "cloudformation:SetStackPolicy",
                "cloudformation:SignalResource",
                "cloudformation:UpdateStack",
                "cloudformation:ValidateTemplate"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Sid": "Stmt1481924344000",
            "Effect": "Allow",
            "Action": [
                "ec2:AllocateHosts",
                "ec2:AssignPrivateIpAddresses",
                "ec2:AssociateRouteTable",
                "ec2:AttachInternetGateway",
                "ec2:AttachNetworkInterface",
                "ec2:AttachVolume",
                "ec2:AuthorizeSecurityGroupEgress",
                "ec2:AuthorizeSecurityGroupIngress",
                "ec2:CreateInternetGateway",
                "ec2:CreateNatGateway",
                "ec2:CreateNetworkAcl",
                "ec2:CreateNetworkAclEntry",
                "ec2:CreateNetworkInterface",
                "ec2:CreateRoute",
                "ec2:CreateRouteTable",
                "ec2:CreateSecurityGroup",
                "ec2:CreateSubnet",
                "ec2:CreateTags",
                "ec2:CreateVolume",
                "ec2:CreateVpc",
                "ec2:DeleteInternetGateway",
                "ec2:DeleteNatGateway",
                "ec2:DeleteNetworkAcl",
                "ec2:DeleteNetworkAclEntry",
                "ec2:DeleteNetworkInterface",
                "ec2:DeleteRoute",
                "ec2:DeleteRouteTable",
                "ec2:DeleteSecurityGroup",
                "ec2:DeleteSubnet",
                "ec2:DeleteTags",
                "ec2:DeleteVolume",
                "ec2:DeleteVpc",
                "ec2:DescribeAccountAttributes",
                "ec2:DescribeAvailabilityZones",
                "ec2:DescribeHosts",
                "ec2:DescribeImageAttribute",
                "ec2:DescribeImages",
                "ec2:DescribeInstanceStatus",
                "ec2:DescribeInstances",
                "ec2:DescribeInternetGateways",
                "ec2:DescribeKeyPairs",
                "ec2:DescribeNetworkInterfaces",
                "ec2:DescribeRegions",
                "ec2:DescribeRouteTables",
                "ec2:DescribeSecurityGroups",
                "ec2:DescribeSubnets",
                "ec2:DescribeTags",
                "ec2:DescribeVolumeAttribute",
                "ec2:DescribeVolumeStatus",
                "ec2:DescribeVolumes",
                "ec2:DescribeVpcAttribute",
                "ec2:DescribeVpcs",
                "ec2:DetachInternetGateway",
                "ec2:DetachNetworkInterface",
                "ec2:DetachVolume",
                "ec2:DisassociateAddress",
                "ec2:DisassociateRouteTable",
                "ec2:GetConsoleOutput",
                "ec2:GetConsoleScreenshot",
                "ec2:ImportKeyPair",
                "ec2:ModifyNetworkInterfaceAttribute",
                "ec2:ModifyVpcAttribute",
                "ec2:ModifySubnetAttribute",
                "ec2:RebootInstances",
                "ec2:ReleaseAddress",
                "ec2:ReleaseHosts",
                "ec2:RevokeSecurityGroupEgress",
                "ec2:RevokeSecurityGroupIngress",
                "ec2:RunInstances",
                "ec2:StartInstances",
                "ec2:StopInstances",
                "ec2:TerminateInstances"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Sid": "Stmt1481924651000",
            "Effect": "Allow",
            "Action": [
                "autoscaling:AttachInstances",
                "autoscaling:AttachLoadBalancers",
                "autoscaling:CompleteLifecycleAction",
                "autoscaling:CreateAutoScalingGroup",
                "autoscaling:CreateLaunchConfiguration",
                "autoscaling:CreateOrUpdateTags",
                "autoscaling:DeleteAutoScalingGroup",
                "autoscaling:DeleteLaunchConfiguration",
                "autoscaling:DeleteLifecycleHook",
                "autoscaling:DeleteNotificationConfiguration",
                "autoscaling:DeletePolicy",
                "autoscaling:DeleteScheduledAction",
                "autoscaling:DeleteTags",
                "autoscaling:DescribeAccountLimits",
                "autoscaling:DescribeAutoScalingGroups",
                "autoscaling:DescribeAutoScalingInstances",
                "autoscaling:DescribeAutoScalingNotificationTypes",
                "autoscaling:DescribeLaunchConfigurations",
                "autoscaling:DescribeLifecycleHookTypes",
                "autoscaling:DescribeLifecycleHooks",
                "autoscaling:DescribeLoadBalancers",
                "autoscaling:DescribeScalingActivities",
                "autoscaling:DescribeScheduledActions",
                "autoscaling:DescribeTags",
                "autoscaling:DetachInstances",
                "autoscaling:DetachLoadBalancers",
                "autoscaling:DisableMetricsCollection",
                "autoscaling:EnableMetricsCollection",
                "autoscaling:EnterStandby",
                "autoscaling:ExecutePolicy",
                "autoscaling:ExitStandby",
                "autoscaling:PutLifecycleHook",
                "autoscaling:PutNotificationConfiguration",
                "autoscaling:PutScalingPolicy",
                "autoscaling:PutScheduledUpdateGroupAction",
                "autoscaling:RecordLifecycleActionHeartbeat",
                "autoscaling:ResumeProcesses",
                "autoscaling:SetDesiredCapacity",
                "autoscaling:SetInstanceHealth",
                "autoscaling:SetInstanceProtection",
                "autoscaling:SuspendProcesses",
                "autoscaling:TerminateInstanceInAutoScalingGroup",
                "autoscaling:UpdateAutoScalingGroup"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Sid": "Stmt1481924759004",
            "Effect": "Allow",
            "Action": [
                "dynamodb:CreateTable",
                "dynamodb:DeleteItem",
                "dynamodb:DeleteTable",
                "dynamodb:DescribeTable",
                "dynamodb:GetItem",
                "dynamodb:ListTables",
                "dynamodb:PutItem",
                "dynamodb:Query",
                "dynamodb:UpdateItem",
                "dynamodb:UpdateTable"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Sid": "Stmt1481924854000",
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:DeleteLogGroup",
                "logs:DeleteLogStream",
                "logs:DescribeLogGroups",
                "logs:GetLogEvents",
                "logs:PutLogEvents",
                "logs:PutRetentionPolicy"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Sid": "Stmt1481924989003",
            "Effect": "Allow",
            "Action": [
                "sqs:ChangeMessageVisibility",
                "sqs:CreateQueue",
                "sqs:DeleteMessage",
                "sqs:DeleteQueue",
                "sqs:GetQueueAttributes",
                "sqs:GetQueueUrl",
                "sqs:ListQueues",
                "sqs:ReceiveMessage",
                "sqs:SendMessage",
                "sqs:SetQueueAttributes"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Sid": "Stmt1481924989002",
            "Effect": "Allow",
            "Action": [
                "iam:AddRoleToInstanceProfile",
                "iam:CreateInstanceProfile",
                "iam:CreateRole",
                "iam:DeleteInstanceProfile",
                "iam:DeleteRole",
                "iam:DeleteRolePolicy",
                "iam:GetRole",
                "iam:PassRole",
                "iam:PutRolePolicy",
                "iam:RemoveRoleFromInstanceProfile"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Sid": "Stmt1481924989001",
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:AddTags",
                "elasticloadbalancing:ApplySecurityGroupsToLoadBalancer",
                "elasticloadbalancing:AttachLoadBalancerToSubnets",
                "elasticloadbalancing:ConfigureHealthCheck",
                "elasticloadbalancing:CreateListener",
                "elasticloadbalancing:CreateLoadBalancer",
                "elasticloadbalancing:CreateLoadBalancerListeners",
                "elasticloadbalancing:CreateLoadBalancerPolicy",
                "elasticloadbalancing:CreateRule",
                "elasticloadbalancing:CreateTargetGroup",
                "elasticloadbalancing:DeleteListener",
                "elasticloadbalancing:DeleteLoadBalancer",
                "elasticloadbalancing:DeleteLoadBalancerListeners",
                "elasticloadbalancing:DeleteLoadBalancerPolicy",
                "elasticloadbalancing:DeleteRule",
                "elasticloadbalancing:DeleteTargetGroup",
                "elasticloadbalancing:DeregisterInstancesFromLoadBalancer",
                "elasticloadbalancing:DeregisterTargets",
                "elasticloadbalancing:DescribeInstanceHealth",
                "elasticloadbalancing:DescribeListeners",
                "elasticloadbalancing:DescribeLoadBalancerAttributes",
                "elasticloadbalancing:DescribeLoadBalancerPolicyTypes",
                "elasticloadbalancing:DescribeLoadBalancerPolicies",
                "elasticloadbalancing:DescribeLoadBalancers",
                "elasticloadbalancing:DescribeRules",
                "elasticloadbalancing:DescribeSSLPolicies",
                "elasticloadbalancing:DescribeTags",
                "elasticloadbalancing:DescribeTargetGroupAttributes",
                "elasticloadbalancing:DescribeTargetGroups",
                "elasticloadbalancing:DescribeTargetHealth",
                "elasticloadbalancing:DetachLoadBalancerFromSubnets",
                "elasticloadbalancing:DisableAvailabilityZonesForLoadBalancer",
                "elasticloadbalancing:EnableAvailabilityZonesForLoadBalancer",
                "elasticloadbalancing:ModifyListener",
                "elasticloadbalancing:ModifyLoadBalancerAttributes",
                "elasticloadbalancing:ModifyRule",
                "elasticloadbalancing:ModifyTargetGroup",
                "elasticloadbalancing:ModifyTargetGroupAttributes",
                "elasticloadbalancing:RegisterTargets",
                "elasticloadbalancing:RegisterInstancesWithLoadBalancer",
                "elasticloadbalancing:RemoveTags",
                "elasticloadbalancing:SetLoadBalancerListenerSSLCertificate",
                "elasticloadbalancing:SetLoadBalancerPoliciesForBackendServer",
                "elasticloadbalancing:SetLoadBalancerPoliciesOfListener",
                "elasticloadbalancing:SetRulePriorities",
                "elasticloadbalancing:SetSecurityGroups",
                "elasticloadbalancing:SetSubnets"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Sid": "Stmt1487169681000",
            "Effect": "Allow",
            "Action": [
                "elasticfilesystem:*"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Sid": "Stmt1487169681009",
            "Effect": "Allow",
            "Action": [
                "lambda:CreateFunction",
                "lambda:DeleteFunction",
                "lambda:GetFunctionConfiguration",
                "lambda:InvokeFunction",
                "lambda:UpdateFunctionCode",
                "lambda:UpdateFunctionConfiguration"
            ],
            "Resource": [
                "*"
            ]
        }
    ]
}`

#### 修改安装在aws上的docker<br>
**缩放工作**<br>
你可以缩放工作者的数量，使用aws自动缩放组。Docker自动连接和移除新的实例到swarm。<br>
当前有2种方式去缩放你的工作组。你可以更新你的软件，并且改变工作者的数量通过云平台模版参数，或者你可以手动的更新自动缩放组通过给EC2提供自动缩放组的aws控制台<br>
变更管理者数量目前不支持。<br>
**AWS 控制台**
登陆到AWS控制台，到EC2仪表盘。在较低的左手边选择“自动缩放组”连接。<br>
寻找自动缩放组，他的名字看起来像$STACK_NAME-NodeASG-* 。$STACK_NAME就是你创建的软件栈--通过填写云平台模版。点击勾选框，接着点击名字。然后点击EDIT按钮在下面的详细窗口。<br>
https://docs.docker.com/docker-for-aws/img/autoscale_update.png
**云平台更新**<br>
到云平台管理页面，点击你想更新的复选框。然后点击上面的action，并且选择“update stack”。<br>
https://docs.docker.com/docker-for-aws/img/cloudformation_update.png
选择“使用当前模版”，并且然后选择下一步。填写完整你以前指定的相同参数，但是这次，改变你的工作数量到新的数量，点击下一步。回答剩下的表单问题。云平台展示你变更的预览。回顾变更并且如果他们看起来很好，点击更新。云平台改变worker池子大小到新的值，它会花费几分钟（如果增加或者减少的节点很多，时间更长），但是当完成的时候，swarm会有新的工作池规格。<br>
**aws docker升级**<br>
升级，应用新版本的AWS云平台模版。依赖下一个版本的变更，升级包括：<br>
*变更AMI（亚马逊虚拟机镜像）后台管理和工作节点<br>
*更新服务容器<br>
*改变AWS的主机Docker在 VPC的资源设置<br>
**预备知识**<br>
*我们推荐至少要有3个管控节点的才可以升级。1个管理节点的swarm不能维护法定人数在升级的过程中。<br>
*你仅可以一次升级一个版本。跳过版本更新是不允许的。降级也不允许。<br>
**升级**
新的发布会在发布公告上展示<br>
使用AWS控制台或者AWS命令行开始软件栈更新。使用S3（simple storage service）连接用于新的发布并完成更新向导。这会对Docker群组进行滚动升级，并且服务的状态是维护模式在升级期间和升级之后。在升级工作中，恰当的缩放服务不应该宕机。<br>
单个容积启动使用 docker run -d 在升级过程中不再提供。因为他们不是docker swarm项目，仅仅被认为是独立的docker引擎。<br>
**改变实例贵和和其他模版参数**<br>
为了升级Dcoekr-AWS 从一个版本到另一个，你也可以使用AWS升级软件栈功能去改变模版参数，例如工作这数量和实例类型。改变管理者数量不被允许。<br>
#### 部署你的应用<br>
**连接到你的管理节点**<br>
这部分指引你连接到你安装和部署的应用。指令包含AWS和Azure，引起需要确认跟对你选择的平台的相关指令<br>
首先，你获得管理节点的公网ip地址。任何管理节点可以被用于管理swarm集群。<br>
**管理AWS上的公网ip**
一旦你已经部署了docker在aws上，到云平台软件栈的outputs 标签页<br>
管理者 输出是URL，你可以看到swarm中的可用管理节点。一旦登陆到这个页面，你可以看到每个管理节点的“公网IP”在这个表格或者描述说明标签，如果你选中这个实例。<br>
https://docs.docker.com/docker-for-aws/img/managers.png

**通过ssh连接**


https://docs.docker.com/docker-for-aws/deploy/

## Docker Azure

# linux

# MacOS

# 微软

# Dcoker社区半边缘发布