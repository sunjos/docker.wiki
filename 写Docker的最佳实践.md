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














https://docs.docker.com/develop/develop-images/dockerfile_best-practices/