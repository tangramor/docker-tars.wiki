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

待容器启动完毕，访问 http://192.168.99.100:3000 (Windows) 或 http://127.0.0.1:3000 (Mac or Linux) 能够看到所有进程当前状态都 Active。

我们运行 `docker exec -it tars_java bash` 进入TARS容器，`cd /data` 进入工作目录，然后执行下面的命令即可创建一个新的 Maven Web 项目：

```
mvn archetype:generate -DgroupId=com.tangramor -DartifactId=TestApp -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false
```

![创建项目](./docs/images/TarsJava000.png)


可以将 TarsCloud/TarsJava 的[例子代码](https://github.com/TarsCloud/TarsJava/tree/master/examples/quickstart-server)拷贝过来，或者参考“[框架快速入门](https://github.com/TarsCloud/TarsJava/blob/master/docs/tars_java_quickstart.md)”文档。最后运行 `mvn package` 命令生成可以部署的 war 包。


然后点击“运维管理”，添加**服务部署**：

![服务部署](./docs/images/TarsJava001.png)


回到“服务管理”页面，刷新之后，新的部署显示出来：

![服务页面](./docs/images/TarsJava002.png)


然后点击“发布管理”，选中刚刚添加的部署，点击“发布选中节点”：

![开始发布](./docs/images/TarsJava003.png)


把我们打包好的 webapp.war 选中，上传，它会生成一个发布版本，

![上传](./docs/images/TarsJava004.png)


选中这个版本，点击“发布”按钮：

![发布](./docs/images/TarsJava005.png)


等待一会，状态显示发布成功：

![发布](./docs/images/TarsJava006.png)


可以看到当前状态变成了 **Active**：

![激活](./docs/images/TarsJava007.png)















