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
![AWS控制台](https://docs.docker.com/docker-for-aws/img/autoscale_update.png)
**云平台更新**<br>
到云平台管理页面，点击你想更新的复选框。然后点击上面的action，并且选择“update stack”。<br>
![云平台更新](https://docs.docker.com/docker-for-aws/img/cloudformation_update.png)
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
![示例](https://docs.docker.com/docker-for-aws/img/managers.png)

#### 通过ssh连接<br>
**管理节点**<br>
收集上面提到的公共IP和端口，并且用提供的ssh密钥开始管理你的swarm：<br>
`$ ssh -i <path-to-ssh-key> docker@<ssh-host>
Welcome to Docker!` <br>
一旦你登陆到容器内部，你可以在SWARM上运行Dcoker命令：<br>
`$ docker info
$ docker node ls` <br>
你也可以使用ssh隧道连接docker socket 远程执行命令（需要openss 6.7 版本以后）<br>
`$ ssh -i <path-to-ssh-key> -NL localhost:2374:/var/run/docker.sock docker@<ssh-host> &
$ docker -H localhost:2374 info` <br>
如果你不想输入-H  当使用隧道的时候，你可以配置DOCKER_HOST 环境变量去指定隧道打开的服务器。<br>
#### 工作节点<br>
Beta 13版本，工作节点也可以通过管理节点登陆。从公网通过ssh访问worker节点是不允许的。访问worker节点，你需要首先连接到一个管理节点（参考上面介绍）。<br>
在管理节点，你可以ssh到工作节点--通过私网。确保你开启了ssh客户端（参考下面介绍）。如果你运行docker node ls 命令，你可以看到全部的node节点清单。然后你可以 ssh docker@<worker-host> 去访问节点。<br>
**AWS** <br>
直接使用 docker node ls命令输出的HOSTNAME。<br>
` $ docker node ls
ID                           HOSTNAME                                     STATUS  AVAILABILITY  MANAGER STATUS
a3d4vdn9b277p7bszd0lz8grp *  ip-172-31-31-40.us-east-2.compute.internal   Ready   Active        Reachable
...

$ ssh docker@ip-172-31-31-40.us-east-2.compute.internal` <br>
**使用SSH客户端转发**<br>
SSH 客户端战法允许转发你的ssh密钥从一个节点到另一个节点。减少了安装你的私钥在所有节点你想连接的。你可以使用这个特性去ssh到工作节点从一个管理几点不用安装私钥在管理节点上。<br>

如果你没有增加你到ssh私钥到ssh-agent，你需要先做了。<br>
查看agent的私钥，运行：ssh-add -L<br>
如果你没有看到你的私钥，像这样增加它：<br>
`$ ssh-add ~/.ssh/your_key` <br>
在MACOS，ssh-agent 在重启的时候忘记这个私钥。但是你可以倒入你的ssh私钥到你的密钥链，以便重启的时候保存下你的私钥。<br>
`$ ssh-add -K ~/.ssh/your_key`<br>
你可以开启使用-A标记打开ssh 转发。连接到管理者：<br>
`$ ssh -A docker@<manager ip>` <br>
为了总是自动打开它对于一个服务器，你可以编辑ssh config文件去增加ForwardAgent yes 选项。<br>
配置案例：<br>
`Host manager0
  HostName <manager ip>
  ForwardAgent yes` <br>
SSH到管理者通过通过上面到设置：<br>
`$ ssh docker@manager0` <br>
#### 运行 应用<br>
你可以开始创建容器和服务。<br>
`$ docker run hello-world` <br>
你也可以运行网站。端口暴露使用--publish参数自动的通过平台负载均衡暴漏：<br>
`$ docker service create --name nginx --publish published=80,target=80 nginx` <br>
一旦启动，找到DefaultDNSTarget 输出在AWS或者Azure网站去访问这个站点。<br>
#### 执行docker命令在所有的swarm节点<br>
有一种情况（例如安装一个插件）需要在集群中的所有节点执行docker命令。你可以使用swarm-exec 工具去完成。<br>
使用 ：`swarm-exec {Docker command}` <br>
下面的命令安装一个测试插件在集群中的所有节点。<br>
例如：`swarm-exec docker plugin install --grant-all-permissions mavenugo/test-docker-netplugin`<br>
这个工具内部的利用docker全局服务器去在集群中的每个节点运行任务。这个任务依次执行你的docker命令。这个全局模式服务也保证了当一个你的节点添加到集群或者升级的时候，一个新的任务也会在这个节点上执行并且所以这个docker命令也会被自动的执行。<br>
#### Docker软件部署<br>
为了部署复杂的多个容器的应用。你可以使用docker stack deploy 命令。你也可以通过ssh隧道部署一批在你的机器，或者复制docker-compose.yml文件到一个管理节点，ssh到管理节点并且然后运行docker stack deploy（如果你有多个管理者，确保你的会话是那个有stack文件的管理者）<br>
例如：<br>
`docker stack deploy -f docker-compose.yml myapp`<br>
一个好的样板应用去测试软件部署是Docker voting app。<br>
默认的，应用程序部署没有公共的端口暴露。更新端口映射，docker自动链接底层负载均衡平台：<br>
`docker service update --publish-add published=80,target=80 <example-service>` <br>
#### 私有仓库镜像管理<br>
创建swarm服务使用私有仓库的镜像，首先确保你被认证允许访问私有仓库，然后创建服务，使用--with-registry-auth 标记（下面的例子假设你使用docker HUb）:<br>
`docker login
...
docker service create --with-registry-auth user/private-repo
...`<br>
这导致当创建服务当容器时，swarm缓存并且使用缓存的注册证书。
### AWSdocker 数据持久化<br>
**什么是云存储**<br>
云存储是docker构建的卷组插件。它来自在docker swarm中通过aws-docker预安装和预配置的。Dcoker swarm 安全模式和常规docke容器可以使用卷组---用云存储创建区挂载一个永久数据卷组。在ASW的docker，云存储有2个支持选项：<br>
* 重新更换数据卷组的位置--被EBS支持<br>
* 分享数据卷组---被EFS支持<br>
当你使用Dcoker命令行区创建一个swarm服务和持久化卷组（服务任务使用的）。你可以创建3个不同类型的持久化卷组：<br>
* 唯一 可更换位置 云存储卷组被swarm服务器的每个任务挂载。<br>
* 全局 共享 云存储卷组被swarm服务中所有任务挂载<br>
* 唯一 共享 云存储卷组被swarm服务中的每个任务挂载<br>
每种卷组的例子如下面描述:<br>
**可插拔云存储卷组**<br>
负载运行在一个需要低延迟/高iops的持久化存储的Docker服务，例如数据库引擎，可以使用 可插拔云存储卷组--EBS支持的。当你创建这个卷组，你可以恰当的指定EBS卷组类型为负载（例如 gp2，io1，st1，sc1）。每个 可插拔云存储卷组使用一个EBS卷组支持。<br>
如果一个swarm任务使用一个可插拔 云存储卷组去重新挂载给另一个在同一个可用区节点用作任务运行的原始节点。云存储检车支持的EBS卷组从源节点并且连接它到一个新的目标节点自动的。<br>
如果swarm任务从新安排到不通可用区的节点，云存储转发后台EBS支持的内容到目的可用区使用快照，并且清理源可用区的EBS卷组。为了最小化创建快照在不同可用区传递数据的必要时间，云存储定期的对EBS卷组做快照以便保证永远没有大量的写被传输--作为最后一个快照的一部分（当传输EBS卷组在不通的可用区）<br>
典型的基于快照的穿出进行跨可用区传输通常花费2-5分钟，除非负载是写很重的。对于极端写很重的负载几分钟就产生几GB的数据，那么转发可能要花费大于5分钟的时间。当最后一个快照的间隔产生了超过20GB的数据，那么传输需要的时间明显的增长远远超过10分钟。一个swarm任务是不会启动的直到它挂载的卷组是可用的。<br>
共享/挂载相同的云存储卷组EBS支持的在不通的任务间是不允许的，并且导致数据丢失。如果你需要云存储卷组去在任务间共享数据，选择恰当的EFS支持的共享卷组选项。使用一个 可插拔 EBS支持的云存储卷组在所有支持EBS的aws区域都支持。默认的支持选项是 relocatable （如果在设置和安装过程中EFS没有被选择或者如果EFS在这个区域没有支持）。<br>
**共享的云存储卷组**<br>
当多个swarm 服务任务需要共享数据在持久化存储卷组，你可以使用 shared efs支持的云储存卷组。这样的卷组和他的内容可以被挂载到多个swarm服务任务上而不会导致数据丢失，因为EFS通过NFS保证所有的swarm节点可以使用数据。<br>
当swarm任务使用共享的云存储卷组从一个节点重新安排到另一个节点在相同的或者不同的可用区，EFS支持的持久化数据总是可用的。共享 云存储仅仅工作在哪些aws 支持EFS的区域。如果设置和安装的时候EFS支持被选择，那么云存储卷组的默认的支持选项被设置成共享的，因此默认使用EFS。<br>
EFS支持的共享云存储最好不要用在需要很低的延迟和很高的iops情况下。对于EFS支持共享云存储的详细性能，参考aws 性能参考。<br>
**使用云存储**<br>
使用aws-docker后，使用ssh连接到任何swam管理者。验证云存储插件已经安装并且配置给了软件栈或者资源组：<br>
`
$ docker plugin ls

ID                  NAME                        DESCRIPTION                       ENABLED
f416c95c0dcc        cloudstor:aws               cloud storage plugin for Docker   true
`
下面的例子告诉你如何创建需要数据持久化的swarm服务使用--mount 标签，并且指定云存储作为卷组驱动。<br>
**使用EFS在不同的任务间共享相同的卷组**<br>
在这些EFS支持和开启的区域部署云平台模版的时候，你可以使用 共享 云存储卷组去分享接入持久化存储横跨所有在多个节点运行的swarm服务的所有任务，如下面的例子：<br>
`
$ docker service create \
  --replicas 5 \
  --name ping1 \
  --mount type=volume,volume-driver=cloudstor:aws,source=sharedvol1,destination=/shareddata \
  alpine ping docker.com
`<br>
所有ping1服务的副本或者任务共享相同的持久化卷组 sharedvol1--挂载在容器中的/shareddata  路径上。Docker维护和云存储插件的交互去保证EFS被挂载到所有的服务任务被安排在的swarm节点上。你的应用需要被设计去确保任务不要并发的同时去写相同文件，去确保数据文件不损坏。<br>

你可以验证，相同的卷组被共享到所有任务上---通过登陆其中一个任务容器，写一个文件在/shareddata/，并且登录到另一个任务容器去检查这个文件已经存在。<br>
EFS唯一的选项是perfmode。你可以设置perfmode为maxio用于高的io吞吐：<br>
`$ docker service create \
  --replicas 5 \
  --name ping3 \
  --mount type=volume,volume-driver=cloudstor:aws,source={{.Service.Name}}-{{.Task.Slot}}-vol5,destination=/mydata,volume-opt=perfmode=maxio \
  alpine ping docker.com
`<br>
你也可以创建共享的云存储卷组使用 docker volume create 命令行：<br>
` $ docker volume create -d "cloudstor:aws" --opt backing=shared mysharedvol1`<br>
**每一个任务一个EBS支持的唯一卷组**<br>
如果EBS是支持和开启的，你可以使用模版话的符号 docker service create 命令行去创建和挂载唯一的 可插拔的 EBS类型的云存储卷组 给每一个swarm中的任务。新的EBS卷组一般需要几分钟被创建。此外，backing=relocatable，下面的卷组选项是支持的：<br>

|option| Description|
|:------:|:------:|
|size|定义EBS卷组创建的大小，单位GB|
|ebstype|定义EBS卷组创建的可选类型（gp2，io1，st1，sc1），默认 ebstype是标准的/有吸引性的。进一步详情参考EBS卷组类型文档|
|iops|如果ebstype定义为io1，开启预分配IOPS。需要被设置成恰当的EBS需求的范围。|

例子如下：<br>
`$ docker service create \
  --replicas 5 \
  --name ping3 \
  --mount type=volume,volume-driver=cloudstor:aws,source={{.Service.Name}}-{{.Task.Slot}}-vol,destination=/mydata,volume-opt=backing=relocatable,volume-opt=size=25,volume-opt=ebstype=gp2 \
  alpine ping docker.com`<br>
上面的例子创建并且挂载一个独特的gp2类型的25GB的EBS类型的云存储卷组给每一个ping3 服务的任务。每一个任务挂载他自己的卷组在 /mydata/ 并且所有挂载点下的文件是唯一的对于挂载到这个卷组的任务。<br>
极力推荐你使用.Task.Slot 模版去保证任务N总是可以访问卷组N，不管它执行在那个节点上。EBS卷组在swarm的总数应该被保持在12*（任何时候期望存在的最小节点数量） 去保证在一个节点失败的时候，EC2可以适当的连接EBS卷组到另一个节点。使用EBS卷组仅仅用于哪些严格要求低延迟和高IOPS的负载。<br>
你也可以创建EBS支持的卷组使用 docker volume create 命令行：<br>
`
$ docker volume create \
  -d "cloudstor:aws" \
  --opt ebstype=io1 \
  --opt size=25 \
  --opt iops=1000 \
  --opt backing=relocatable \
  mylocalvol1`
<br>
共享相同的 可插拔 云存储卷组横跨一个服务的多个任务或者横跨多个独立的容器不被支持的当 backing=relocatable指定时。如果尝试这么多，报IOerror。<br>
**每个任务使用一个EFS支持的卷组**<br>
如果EFS支持并开启，你可以使用模版化符号去创建和瓜子啊一个唯一的EFS卷组到一个服务的每个任务上。如果你有太多EBS卷组或者想降低来自转发卷组数据在不通可用区的挂载次数，这个是很有用的。<br>
`
$ docker service create \
  --replicas 5 \
  --name ping2 \
  --mount type=volume,volume-driver=cloudstor:aws,source={{.Service.Name}}-{{.Task.Slot}}-vol,destination=/mydata \
  alpine ping docker.com`<br>
这里，每个任务都挂载了他自己的卷组在/mydata/ 并且挂载点下面的文件对于任务来说是唯一的。<br>
当一个仅仅挂载了 shared EFS卷组的任务被重新安排到不同的节点，Dcoker和云存储插件交互去创建和挂载相应的卷组给任务被重新安排到的那个节点上的任务上。因此EFS上的数据是可用的对于所有swarm节点并且可以被快速挂载和访问，对于使用EFS支持的卷组的任务被重新安排，一般仅需要几秒，同样的使用EBD需要几分钟。<br>
**列出或者删除云存储创建的卷组**<br>
你可以使用docker volume ls 在任何节点去列举所有被云存储跨swarm创建的卷组。<br>
你可以使用 docker volume rm 【volume name】 去移除存储卷组从任何节点。如果你移除一个卷组从一个节点，确保他没有被另一个活跃的节点使用，否则哪些另一个节点的任务/容器 会丢失他们的数据。<br>
删除Docker4AWS 软件栈通过云平台之前，你应高移除所有的可插拔 云存储卷组，通过docker volume rm 在软件栈内部。和可插拔卷组相应的EBS卷组不会作为云平台软件栈的一部分被自动的删除。列出任何可插拔 云存储卷组并且在删除卷组创建的dcoker4aws后删除这些卷组，到aws门户或者命令行通过设置stackid标签去过滤，并且标签值为云平台软件栈ID的md5.（一般格式：arn:aws:cloudformation:us-west-2:ID:stack/swarmname/GUID）。<br>
### 负载均衡<br>



https://docs.docker.com/docker-for-aws/load-balancer/
