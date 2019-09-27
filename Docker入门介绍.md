docker:
1/ 虚拟机就是虚拟出整台计算机硬件，各自使用单独的OS；但是容器就是仅包括应用和所依赖的包，和其他容器共享计算机硬件资源。创建容器也可以看成是创建命名空间，命名空间的相互隔离带来了进程和资源的隔离。
2/ docker是一个容器管理软件。负责创建删除和启动容器。docker会起一个守护线程监听客户端的请求，如果有run请求，会去找对应的镜像（感觉跟maven差不多），然后创建出一个容器。
3/ 每一个仓库装的是同一个软件的不同版本的镜像，而标签对应的是各个软件的各个版本。docker.io/library/hello-world:latest 对应的是 服务器/用户名/仓库名：标签。
4/ 主要有四个概念：镜像（build pull push）,容器(run镜像),仓库(存放镜像)，服务注册(当官网上注册一个自己帐号就可以使用了)
5/ 数据卷创建是独立于容器的，单独的内存区域。也可以挂在一个主机目录作为数据卷。数据卷绑定一个容器的某一个目录。数据卷容器即是一个正常的容器，专门提供数据卷供其他容器挂载，实现容器间共享数据卷。
6/ 网络模式：Docker默认创建三个网络：host,bridge,null。运行容器的时候默认把容器连接到bridge(docker0)网络上。也可以在运行容器的时候使用--network设置将容器连接到指定的网络上。使用--net设置容器的网络模式。
-->host模式：容器将不会虚拟出自己的网卡，配置自己的IP等，而是使用宿主机的IP和端口;null模式：该模式关闭了容器的网络功能;bridge模式：此模式会为每一个容器分配、设置IP等，所有容器都会连接到docker0网桥（相当于交换机负责转发）上与宿主机通信。
-->创建用户自定义的桥接网络：docker network create --driver bridge 网络名字
7/ skopeo是一个镜像操作的工具，负责将镜像从一个仓库复制到另一个仓库中。
8/常用命令集合：
-->docker安装卸载:参考官网，反正开发肯定不常使用
-->运行镜像：docker run -d(后台运行) 镜像名字
-->拉取镜像：docker pull 镜像
-->删除镜像：docker rmi 镜像ID
-->搜索官方所有基本镜像：docker search
-->查看本地镜像：docker images
-->上传镜像：可以先到docker官网上新建一个属于自己的帐号，然后从本地仓上传到自己用户的仓库中 docker push 仓库
-->启动停止容器：docker start/stop contentId/contentName
-->列出所有容器：docker ps -a
-->删除容器：docker rm -f contentId/contentName
-->镜像创建方法：使用dockerFIle定制镜像或者在已有的容器中修改然后commit成一个新的镜像
-->进入一个容器：docker exec -it 775c7c9ee1e1 /bin/bash
-->提交一个容器成镜像：docker commit [选项] <容器ID或容器名> [<仓库名>[:<标签>]]
-->端口映射，访问一个镜像里的服务：docker run -d -it -p 8080（外部端口）:80（内部端口） 镜像名字
-->端口暴露：docker run -d -it -expose 8080 镜像名字 （仅仅是将容器使用的端口声明暴露，并不对外暴露）
-->查看容器状态：docker stats/top/inspect 容器ID/容器名字
-->给一个容器创建数据卷（相当于挂载吧我理解）：docker run -it -name 取的容器名字 -v 宿主机绝对路径:容器内目录:权限  镜像名
-->创建并挂载一个容器卷（数据卷容器的使用不一定要启动容器）：
---->先是创建一个数据卷容器：docker run -d -v 宿主机绝对路径 --name 容器名字 镜像名字
---->用已有的容器挂载数据卷容器：docker run -d --volumes-from 数据卷容器的容器名 --name 该容器的名字 要使用的镜像名字
-->DockerFile的创建以及常用命令：docker build -t 镜像名字:标签 . -f ./Dockerfile 
---->常用命令可以百度，这里就不记了hhhhhhh
-->列出所有网络信息：docker network ls  
-->查看容器网络情况：docker inspect 容器ID（在这里会看到桥接模式给容器分配的IP地址）或者 docker network inspect 网络名字
-->创建自定义的桥接网络：docker network create --driver bridge 网络名字
-->连接到自定义的桥接网络：docker run --network=网络名字 -itd --name=容器名字 镜像名字



基本概念  基本操作  网络模式  DockerFile创建镜像 几个方面去写wiki