## 写Dockerfile的最佳实践<br>
这个文档覆盖推荐的最佳实践和方法用来构建高效的镜像。
Docker自动构建镜像通过从dockerfile中读取指令---一个文本文件包含所有的命令，顺序的，构建镜像需要的。Dockerfile 遵守指定的格式和一系列指令--你可以在dockerfile推荐中找到；<br>
Docker镜像由只读层组成--每一个表示docker文件指令。这些层级是堆叠的并且每一个是来自上一层的一系列变化。思考这个docker文件：<br>
```
FROM ubuntu:18.04
COPY . /app
RUN make /app
CMD python /app/app.py
```
每一个命令创建一层：<br>
* FROM 从Ubuntu：18.04 docker镜像，创建一层<br>
* COPY 增加文件来自你docker客户端的当前目录<br>
* RUN 构建你的应用使用make .<br>
* CMD 定义容器内执行什么命令<br>
当你运行一个镜像并且生成一个容器，你增加了一个新的可写的层级（容器层）在下面层级的顶部。所有对这个运行容器的变更，例如写一个新文件，修改存在的文件，和删除文件，都被写到这个瘦的可写的容器层。<br>
对于更多关于镜像层（docker如何构建和存储镜像），参考[About storage drivers.](https://docs.docker.com/storage/storagedriver/)<br>
### 通用的指导方针和推荐<br>
#### 创建临时的容器<br>
你dockerfile定义的镜像应该生成尽可能短暂的容器。短暂的，我们的意思是容器可以被停止和销毁，然后可以使用绝对最低的设置和配置重建或者替代。<br>
参考 the twelve-factor app方法去获取在无状态方式运行容器的动机。<br>
#### 理解构建内容<br>
当你发布docker构建命令，当前工作目录被称为构建内容。默认的，dockerfile假设位于这里，但是你可以指定不通的位置使用文件标记-f。无论dockerfile 实际在哪里，所有的当前目录递归的目录和文件都被送到Docker守护进程作为构建内容。<br>
> 构建内容例子<br>
> 创建一个目录用来构建内容并且cd到里面，写hello到一个叫做hello的文本文件，并且创建dockerfile运行cat在上面。在当前文件夹构建镜像。<br>
```
mkdir myproject && cd myproject
echo "hello" > hello
echo -e "FROM busybox\nCOPY /hello /\nRUN cat /hello" > Dockerfile
docker build -t helloapp:v1 .
```
> 移动docker文件和hello 到独立的目录，并且构建第二个镜像版本（没有依赖上一个构建的缓存）。使用-f 去指定docker文件和指定的构建内容的目录。<br>
```
mkdir -p dockerfiles context
mv Dockerfile dockerfiles && mv hello context
docker build --no-cache -t helloapp:v2 -f dockerfiles/Dockerfile context
```
非故意的包含一些没有用的文件来构建镜像，结果是很大的构建内容和很大的镜像包。这会增加构建镜像的时间，增加发布和获取的时间，并且增大容器运行的规格。去看你构建的内容有多大，查找一个消息如下，当你构建你的dockerfile:<br>
```
Sending build context to Docker daemon  187.8MB
```
#### 通过标准输入管道dockerfile<br>
Docker 可以通过来自标准输入的管道dockerfile 来构建镜像。通过标准输入管道dockerfile是非常有用的用来执行一次性的构建而不用写docker文件到磁盘，或者在那些docker文件生成了但是不需要持久化保存的情况。<br>
> 这里的例子因为方便使用了文档，但是任何方法提供docker到标准输入都是可以的；<br>
> 例如，下面的命令是等效的<br>
```
echo -e 'FROM busybox\nRUN echo "hello world"' | docker build -
docker build -<<EOF
FROM busybox
RUN echo "hello world"
EOF
```
>  你可以用你之前的方法替换这个例子，或者最适合你的方法<br>
#### 构建镜像使用标准输入的docker文件，没有发送构建内容<br>
通过来自标准输入的dockerfile，使用这个预发构建镜像，没有发送附加的文件作为构建内容。连字符- 替换PATH的位置，并且指使docker去读取构建内容（仅仅包含dockerfile）标准输入代替目录<br>
```
docker build [OPTIONS] -
```
下面的例子构建镜像使用dockerfile，通过stdin获取的。没有文件作为构建内容给守护进程。<br>
```
docker build -t myimage:latest -<<EOF
FROM busybox
RUN echo "hello world"
EOF
```
省略构建内容在这些情况下更有有，当你的dockerfile不需要复制到镜像中，并且改进构建速度--没有文件被发送到守护进程。<br>
如果你想改进构建速度通过执行一些来自构建内容的文件，参考执行docker忽略。<br>
```
# create a directory to work in
mkdir example
cd example

# create an example file
touch somefile.txt

docker build -t myimage:latest -<<EOF
FROM busybox
COPY somefile.txt .
RUN cat /somefile.txt
EOF

# observe that the build fails
...
Step 2/3 : COPY somefile.txt .
COPY failed: stat /var/lib/docker/tmp/docker-builder249218248/somefile.txt: no such file or directory
```
#### 从本地构建内容构建，使用来自标准输入的dockerfile<br>
使用这个方法构建一个使用你本地文件i 痛的镜像，但是使用来自标准输入的dockerfile。预发使用-f 或者--file 选项指定使用的dockerfile，使用连接线- 作为文件名去指导docker读取dockerfile从标准输入：
```
docker build [OPTIONS] -f- PATH

```
下面的例子使用当前文件夹 .  作为构建内容，并且构建一个使用dockerfile的镜像通过标准输入---用这里的文档：<br>
```
# create a directory to work in
mkdir example
cd example

# create an example file
touch somefile.txt

# build and image using the current directory as context, and a Dockerfile passed through stdin
docker build -t myimage:latest -f- . <<EOF
FROM busybox
COPY somefile.txt .
RUN cat /somefile.txt
EOF
```
#### 从远程的构建内容构建，使用来自标准输入的dockerfile<br>
使用这个方法构建一个镜像使用来自远程git仓库的文件，使用来自标准输入的dockerfile。预发使用-f 或者 --file 选项去指定使用的dockerfile，使用连字符- 作为文件名去指导docker读取来自标准输入的dockerfile：
```
docker build [OPTIONS] -f- PATH
```
这个方法在你想从一个不包含dockerfile的仓库或和你想使用自定义的dockerfile构建镜像时很有帮助，不用维护你自己的分支仓库。<br>
下面的例子构建一个了镜像使用来自标准输入的dockerfile，来自'hello-world'的github仓库并且增加readme.md文件。<br>
```
docker build -t myimage:latest -f- https://github.com/docker-library/hello-world.git <<EOF
FROM busybox
COPY README.md .
EOF
```
> under the hood
  当使用远程git仓库作为构建内容构建镜像时候，docker执行了git clone 在本机上，并且发送这些文件作为构建内容到守护进程。这个特性需要git 被安装在你运行docker build 命令的机器上。<br>
### 使用 .dockerignore排除<br>
为了排除不相关的文件构建（无需调整你的源仓库）通过使用.dockerignore文件。这个文件支持的排除模式和.gitignore文件相似。创建一个可以参考 [.dockerignore file](https://docs.docker.com/engine/reference/builder/#dockerignore-file)<br>

### 使用多阶段构建<br>
多阶段构建允许你彻底降低你最终镜像的大小。而不用斗争去降低中间层的数量和文件。<br>
因为一个镜像构建在构建程序的最终阶段，你可以最小化镜像层级通过杠杆构建缓存<br>
例如，如果你构建容器多个层级，你可以排序，从最少频率改变（确保构建缓存可以重复利用）到越来越多的频率改变。<br>
* 安装你需要构建你应用的工具<br>
* 安装或者更新依赖的库；<br>
* 生成你的应用<br>
Go 应用的Dockerfile可能看起来如下：<br>
```
FROM golang:1.11-alpine AS build

# Install tools required for project
# Run `docker build --no-cache .` to update dependencies
RUN apk add --no-cache git
RUN go get github.com/golang/dep/cmd/dep

# List project dependencies with Gopkg.toml and Gopkg.lock
# These layers are only re-built when Gopkg files are updated
COPY Gopkg.lock Gopkg.toml /go/src/project/
WORKDIR /go/src/project/
# Install library dependencies
RUN dep ensure -vendor-only

# Copy the entire project and build it
# This layer is rebuilt when a file changes in the project directory
COPY . /go/src/project/
RUN go build -o /bin/project

# This results in a single layer image
FROM scratch
COPY --from=build /bin/project /bin/project
ENTRYPOINT ["/bin/project"]
CMD ["--help"]
```
### 不要安装不需要的包
为了降低复杂度，依赖关系，文件大小和构建时间，避免安装额外或者非必要的包--尤其那些他们可能是最好要有的。例如，你不应该在数据库镜像中包好文本编辑器。<br>

### 应用去耦合 <br>
每个容器应当仅仅关注一个事情。应用去耦合在多个容器使它更容易水瓶扩展和重复利用。例如，web应用软件栈可能由三个独立的容器组成，每个有他自己独特的镜像，管理web应用，数据库和常驻内存的缓存 。<br>
限制每个容器一个进程是很好的经验法则，但是他不是影星规则。例如，不仅容器可以通过init进程复制，一些程序也可以复制附加的进程。例如，Celery可以复制多个进程，apache可以给每个请求创建一个进程。<br>
用你最好的判断去保持容器尽可能干净和模块化。如果容器彼此依赖，你可以使用Docker 容器网络去确保容器可以通信。<br>
### 最小化层级数量<br>
老版本的docker，你最小化你的镜像层级是很重要的去保证他们的性能。下面特性被增加以便降低这些限制<br>
* 仅仅指令RUN、COPY、ADD创建层级。其他的指令创建临时中间镜像，并且不会增加构建的大小。<br>
* 尽可能的，使用多阶段构建，并且仅仅复制最原始你需要的到最终的镜像。这允许你去包含工具和调试信息到你的中间构建阶段而不用增加最终的镜像大小。<br>

### 排序多行参数<br>
无论何时，尽可能的，对多个参数变量进行字母排序。这帮助去避免重复的包，并且使这个列表更容器更新。这也使得人们更容易读和回顾。在反斜线\ 后增加一个空格也是很有帮助的<br>
这里有一个赖在构建包依赖镜像的例子 <br>
```
RUN apt-get update && apt-get install -y \
  bzr \
  cvs \
  git \
  mercurial \
  subversion
```
### 利用构建缓存<br>
当构建镜像，Docker 的步骤通过你dockerfile的指示，执行每一个按照指定的顺序。作为每个指令被检验。Docker寻找在它缓存存在的镜像，他们可以重复使用，而不是创建一个新的重复的镜像。如果你根本不想用这个镜像，你可以使用--no-cache=true 选项在docker build的命令。但是，如果你让docker使用它的缓存，什么时候他可以用什么时候不可以用是很重要的需要理解的，发现一个匹配的镜像。Docker遵守的基本规则概述如下：<br>
* 使用父镜像启动一个已经在缓存的镜像，下一个指令是和所有的从基本镜像得到的子镜像去看是否他们中的一个构建是使用完全相同的指令。如果没有，缓存不能使用。<br>
* 大多数情况，简单的对比dockerfile的指令和一个子镜像是充分的。但是特定的指令需要更多的检查和说明<br>
* 对于ADD和COPY指令，镜像文件的内容被检查并且校验每个文件。最后修改和最后访问时间不会包含在这些校验中。在缓存检查中，这个校验值和存在的镜像的校验值进行对比。如果文件发生任何变更，例如内容和元数据，那么缓存就是无效的。<br>
* 抛开ADD和COPY命令，缓存检查不会检查容器中的文件去决定缓存匹配。例如，当执行run apt-get -y update 命令。容器中更新的文件不会去检查来决定是否缓存命令。这种情况仅仅命令行本身用来匹配。<br>
一旦缓存不可用，所有的随后的dockerfile命令生成新的镜像并且缓存不可用。<br>
### Dockerfile 指令<br>
这些推荐的命令用来帮助你高效创建和维护dockerfile；<br>
#### From <br>
Dockerfile FROM指令的参考<br>
无论什么时候尽可能的，使用当前的官方镜像作为你的基础镜像。我们推荐Alpine 镜像，它被严格控制并且很小（小于5MB），也仍让是一个全量的linux分布。<br>
#### LABEL<br>
理解项目标签<br>
你可以添加标签给你的镜像去帮助根据项目组织镜像，记录许可信息，帮助自动化，或者其他原因。对于每个标签，增加一行LABEL开头的，附带一个或者多个键值对。下面的例子展示不通的可接受的格式。备注解释也包含在一行中。<br>
> 字符带有空格一定是被引用的，也要用空格结束。内部引用字符（"）,也必须引号结束<br>
```
# Set one or more individual labels
LABEL com.example.version="0.0.1-beta"
LABEL vendor1="ACME Incorporated"
LABEL vendor2=ZENITH\ Incorporated
LABEL com.example.release-date="2015-02-12"
LABEL com.example.version.is-production=""
```
镜像可以有多个标签。docker1.10之前，被推荐去联合所有的标签到单个的标签指令，阻止额外的层级被创建。现在已经不是必须的，但是联合的标签仍然支持。<br>
```
# Set multiple labels on one line
LABEL com.example.version="0.0.1-beta" com.example.release-date="2015-02-12"
```
上面的也可以如下编写：<br>
```
# Set multiple labels at once, using line-continuation characters to break long lines
LABEL vendor=ACME\ Incorporated \
      com.example.is-beta= \
      com.example.is-production="" \
      com.example.version="0.0.1-beta" \
      com.example.release-date="2015-02-12"
```
参考理解项目标签来指导接受标签的键和值。更多关于请求的标签，参考和过滤相关的项目[管理标签](https://docs.docker.com/config/labels-custom-metadata/#managing-labels-on-objects)。也可以在docker的引用中打标签。<br>
#### RUN<br>
[Dockerfile参考RUN命令](https://docs.docker.com/engine/reference/builder/#run)<br>
分割唱的复杂的RUN声明在多行使用反斜线分割，以便使你的Dockerfile更易读，理解和维护。<br>
##### ATP-GET<br>
可能最通用的RUN使用情况是apt-get应用。因为他安装包，运行apt-get 命令有多个可能性。<br>
避免 运行apt-get upgrade 和dist-upgrade。很多必要的来自父镜像的包不能在非私有的容器中升级。如果一个包包含在父镜像已经过期，联系他的维护者。如果你指导又一个特定的包，foo，需要被更新，使用apt-get install -y foo 去自动的更新。<br>
经常的连接RUN apt-get update 带上 apt-get install 在相同的RUN声明。例如<br>
```
RUN apt-get update && apt-get install -y \
    package-bar \
    package-baz \
    package-foo
```






https://docs.docker.com/develop/develop-images/dockerfile_best-practices/