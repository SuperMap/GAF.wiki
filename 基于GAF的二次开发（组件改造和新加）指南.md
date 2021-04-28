# 二次开发流程

本地拉取GAF代码、本地开发、远程构建docker镜像、远程部署GAF
（放在《代码工程部分》）

## 环境准备
### 服务端

- Linux系统-系统要求Centos7.5

- Docker环境[[下载安装]](https://www.runoob.com/docker/centos-docker-install.html)-必须开启Docker远程访问

- Docker开启TCP管理端口[[设置说明]](#Docker开启TCP管理端口)-用于客户端远程构建镜像

- docker-compose命令[[下载安装]](https://docs.docker.com/compose/install/)-用于部署镜像

### 客户端

- IDEA-使用此IDE编写代码(可选)

- Git-[[下载安装]](https://git-scm.com/downloads)OSX和Linux机器通常已经安装了此功能。

- Maven-[[下载安装]](https://archive.apache.org/dist/maven/maven-3/3.5.4/binaries/)构建工具

- Maven配置文件设置[[设置说明]](#Maven配置文件设置)-加入dockerfile-maven-plugin

- Maven的环境变量配置[[设置说明]](https://www.runoob.com/maven/maven-setup.html)-用于命令行构建镜像

- Node.js环境、yarn命令[[设置说明]](#前端应用构建说明)-用于构建打包前端项目

- 系统环境变量配置[[设置说明]](#系统环境变量设置)

## 2.客户端构建镜像

### 2.1.打开终端

- Windows：PowerShell、命令提示符

- OS X：Terminal.app

- Linux：自带

### 2.2.克隆代码

`git clone <本代码仓库>`

### 2.3.变量准备

- <镜像名前缀>:镜像名前缀一般如由镜像仓库+项目路径组成，如registry/gaf/,必须以`/`结尾

- <镜像标签>:示例:latest

- <应用相对路径>:示例:gaf-cloud/gaf-biz/gaf-gis/gaf-analysis/gaf-analysis-app

### 2.4.构建单个后端应用镜像

- 进入代码工程根目录

```
mvn clean package dockerfile:build \
                  -Ddockerfile.build.skip \
                  -Dmaven.test.skip=true \
                  -DCUSTOM_REGISTRY=<镜像名前缀> \
                  -DCUSTOM_TAG=<镜像标签> \
                  -pl <应用相对路径> -am
```
示例：`mvn clean package dockerfile:build -Ddockerfile.build.skip -Dmaven.test.skip=true -DCUSTOM_REGISTRY=harbor.gaf.net.cn/aprdc/gaf/ -DCUSTOM_TAG=dev -pl gaf-cloud/gaf-ops/gaf-sys-mgt/gaf-sys-mgt-app -am
`
### 2.5.构建单个前端应用镜像

- 1.在构建前端镜像前，需要对前端进行构建打包。[[前端构建打包说明]](#前端应用构建说明)

- 2.跟构建单个后端应用镜像相同，进行镜像的构建。[[构建单个后端应用镜像]](#构建单个后端应用镜像)

### 2.6.构建所有GAF应用镜像

- 1.构建所有应用镜像前，需要对前端应用进行打包，[[前端构建打包说明]](#前端应用构建说明)

- 2.进入代码工程根目录

```
mvn clean package dockerfile:build \
                  -Ddockerfile.build.skip \
                  -Dmaven.test.skip=true \
                  -DCUSTOM_REGISTRY=<镜像名前缀> \
                  -DCUSTOM_TAG=<镜像标签>
```

### 2.7.构建结果验证

- 构建完成后，在服务端使用`docker images`,可以看到对应构建的镜像

### 2.8.如何推送到镜像仓库?

- 需要额外做一些工作，如下

- 1.需要在maven的settings文件加上

```xml
        <server>
          <id>harbor.gaf.net.cn</id>
          <username><账号></username>
          <password><密码></password>
          <configuration>
            <email>gaf@supermap.com</email>
          </configuration>
        </server>
```

- 2.要求CUSTOM_REGISTRY=harbor.gaf.net.cn/aprdc/gaf/

- 3.在maven的构建命令额外加上

```
dockerfile:push
-Ddockerfile.push.skip
```

## 3.服务端部署或重启服务

。。



## 帮助

### 系统环境变量设置

`DOCKER_HOST=tcp://<远程服务器IP>:2375`

示例:`DOCKER_HOST=tcp://192.168.11.118:2375`

### Docker开启TCP管理端口

- 服务端开启docker端口

编辑文件/usr/lib/systemd/system/docker.service,找到ExecStart=所在的那一行,在之后添加:

`-H unix:///var/run/docker.sock -H tcp://0.0.0.0:2375`

- 服务端重启docker服务

```
$ systemctl daemon-reload
$ systemctl restart docker
```

- 客户端验证是否开启docker远程访问

浏览器访问`http://<远程服务器IP>:2375/info`

### Maven配置文件设置

- 编辑Maven的根目录的conf/settings.xml,在pluginGroups标签进行添加修改

```xml
<pluginGroups>
  <pluginGroup>com.spotify</pluginGroup>  
</pluginGroups>
```

### 前端应用构建说明

- 安装node 10.16.2，或者高版本，建议10.16.2下载地址：https://nodejs.org/zh-cn/download/releases/。

- 安装yarn

node安装成功后，首先配置npm淘宝镜像，在任意目录下的终端下执行命令:
npm config set registry https://registry.npm.taobao.org。 
然后全局安装yarn 执行 npm install -g yarn 即可

- 在代码工程根目录的gaf-web/common-gaf、gaf-web/common-webapp、gaf-web/common-mapapp目录下执行命令

```
yarn install --update-checksums
yarn link
```

- 在代码工程根目录的gaf-web/gaf-webapp、gaf-web/gaf-mapapp目录下执行命令

```
yarn install --update-checksums
yarn link common-gaf
yarn link common-webbase
yarn link common-mapapp
yarn generate
```
