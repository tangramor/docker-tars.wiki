# 基于 Docker 容器的服务端开发

本教程假定你已经安装了 Docker。拉取最新的 TARS 容器（Java版）：

```
docker pull tarscloud/tars:java
```

此容器的 JDK 版本为 **10.0.2**，Maven 版本为 **3.5.4**。所以如果你需要更高或更低 JDK 版本的容器，可以基于 https://github.com/TarsDocker/docker-tars/tree/java 的 `Dockerfile` 来修改和构建自己的容器镜像（ `install.sh` 内容也要做相应修改 ）。

执行下面的命令来启动 TARS：

```
 docker run -d --name mysql \
    -e MYSQL_ROOT_PASSWORD=password -p 3306:3306 \
    -v /c/Users/tangramor/mysql_data:/var/lib/mysql \
    mysql:5.6 --innodb_use_native_aio=0
  
  docker run -d -it --name tars_java \
    --link mysql \
    --env DBIP=mysql \
    --env DBPort=3306 \
    --env DBUser=root \
    --env DBPassword=password \
    -p 3000:3000 \
    -v /c/Users/tangramor/tars_data:/data \
    tarscloud/tars:java
```






