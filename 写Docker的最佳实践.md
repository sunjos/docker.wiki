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









https://docs.docker.com/develop/develop-images/dockerfile_best-practices/