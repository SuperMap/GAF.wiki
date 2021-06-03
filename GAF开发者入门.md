# GAF开发者入门

## 一、GAF后端开发指南 

### 1. 后端技术
* 基础框架：Java8 & Spring Boot & Spring Cloud & Maven
* 数据库：Postgresql 10.0+ & Mysql 8.0+等
* 鉴权框架：Spring Security Shiro
* 服务注册及配置中心：Spring Cloud Euraka & Spring Cloud Config
* 缓存框架：Redis
* GIS基础软件：SuperMap GIS 10.1
### 2. 代码拉取
- 2.1 直接拉取
使用本地仓库，只使用远程仓库最新代码在本地运行和修改，所做修改不提交到远程开源仓库。
```
https://gitee.com/supermapgaf/GAF，
特别提示：GAF有两个代码仓库，
主代码仓库地址：https://gitee.com/supermapgaf/GAF，
镜像仓库地址：https://github.com/SuperMap/GAF，
若您要拉取代码(pull)、提交问题(new issue)和贡献代码（pull request），请到主代码仓库中操作，谢谢。
```
- 2.2 Fork拉取
 fork可提交远程开源仓库。
 使用自己的github账号登陆并访问：https://gitee.com/supermapgaf/GAF
 点击fork。跳转到自己的fork后的仓库
 本地开发环境拉取代码，注意本地和远程都是dev分支，使用命令git clone -b dev <你的仓库地址>
 添加GAF仓库的remote，用于拉取最新代码，执行命令git remote add supermap https://gitee.com/supermapgaf/GAF.git
- 2.3项目结构介绍请前往首页查看GAF工程readme  https://gitee.com/supermapgaf/GAF 
### 3. 编译打包
```
mvn clean
mvn install -Dmaven.test.skip=true
```
### 4. 运行组件
* 启动顺序为 注册中心->配置中心->其他
* 配置中心配置访问格式：
```
${spring.cloud.config.url}/${spring.application,name}-${spring.cloud.config.profile}.yml
例：
http://192.168.11.118:30131/service-map-prod.yml
```
* 环境变量参数参考[Docker File](./gaf-cloud/gaf-biz/gaf-gis/gaf-map/gaf-map-app/src/main/k8s/Dockerfile)
(注：本地使用local,使用配置中心时使用dev，或者用prod)
#### 4.1 Jar包运行
* 进入每个组件target目录，执行命令
```
java -jar xxx.jar  --xxxx=xx
```
例:
```
java -jar gaf-map-app-2.1.0-SNAPSHOT.jar  --spring.profiles.active=local
```
#### 4.2 Maven运行
* 跳转组件根目录(pom.xml同级)，设置环境变量运行

```
mvn spring-boot:run -Dspring-boot.run.profiles=xxx
```
#### 4.3 IDEA运行
* 进入每个组件，找到Application启动类,修改启动配置
![start](https://raw.githubusercontent.com/yangwei258/gaf-images/main/developerGuide/activeProfiles.png)
#### 4.4 可能遇到的问题
* liquibase报错
![liquibaseError](https://raw.githubusercontent.com/yangwei258/gaf-images/main/developerGuide/liquibaseError.png)
* 解决办法（新增环境变量）
```
spring.liquibase.enabled=false
```
![liquibase](https://raw.githubusercontent.com/yangwei258/gaf-images/main/developerGuide/liquibase.png)
* shorten command line启动类名字太长问题
![shortenCommandLineError](https://raw.githubusercontent.com/yangwei258/gaf-images/main/developerGuide/shortenCommandLineError.png)
* 解决办法（修改启动配置中shorten command line）
![shortenCommandLine](https://raw.githubusercontent.com/yangwei258/gaf-images/main/developerGuide/shortenCommandLine.png)

### 5. 制作docker image镜像
* 将服务下target中Jar文件和k8s中DockerFile 放到文件夹中,执行docker build命令

（注：文件结构参考Docker File中ADD,也可自行修改）
```
$ docker build -t xxxx(自定义镜像名称)
```

### 6. docker容器运行
* 运行镜像

```
$ docker run -p 8080:8080 -d xxx(制作镜像定义的镜像名)
```

* 环境变量参数参考组件下[Docker File](./gaf-cloud/gaf-biz/gaf-gis/gaf-map/gaf-map-app/src/main/k8s/Dockerfile)

### 7. 代码更新、提交

* 提交前先拉取仓库最新代码
```
git pull <仓库名> <主分支名> --rebase
```
* 拉取fork仓库最新代码
```
git pull supermap dev --rebase
```
* 本地新建一个local分支
```
git checkout -b local
```
* 在local分支上进行你所需要的代码开发并本地提交
* 本地提交完成后，<主分支>拉取最新的代码
```
git pull <仓库名> <远程主分支名>:<本地主分支名>
```
* 将local分支本地提交与<主分支>进行合并
```
git rebase <主分支名>
```
注：此时可能需要解决冲突，解决完成后，使用git add .``git rebase --continue
* 切换到主分支
```
git checkout <主分支名>
```
* 主分支与local分支合并
```
git merge local
```
* 推送到远程仓库
```
git push <仓库名> <主分支名>
```

## 二、GAF前端开发指南
### 前端技术
* Vue, Vuex, Vue-Router
* Node.js 推荐10.16.2+
* Nuxt.js
* Ant Design
* SuperMap iClient
* SuperMap iClient3D for WebGL
* ...
### 前端介绍与运行
1. 前端结构介绍
```
├── gaf-web
|   ├── common-webapp -- 通用前端：权限授权与认证、微服务治理、资源监控、数据管理服务管理、地图应用管理、文件存储
|   ├── common-gaf  -- gaf平台前端：门户订制管理
|   ├── common-mapapp -- 地图应用前端
|   ├── gaf-mapapp -- 地图应用前端配置+单独启动入口
|   └── gaf-webapp -- 通用前端+gaf平台前端+启动入口，也可在里边合入地图应用前端（地图应用不单独启动时）
```
- 项目结构前往 https://gitee.com/supermapgaf/GAF
2. 安装Node
安装node 10.16.2，或者高版本，建议10.16.2下载地址：https://nodejs.org/zh-cn/download/releases/
3. 查看当前镜像源
```
npm config get registry
```
4. 设置国内镜像源
```
npm config set registry http://registry.npm.taobao.org/
```
5. 安装yarn
```
npm install yarn
```
- 设置镜像源
```
yarn config set registry https://registry.npm.taobao.org
```
6. 下载依赖
```
yarn install
```
7. 页面路由配置
- 因为使用的nuxt.js框架，所以在pages下新建文件夹时nuxt会自动添加路由，直接根据文件夹名、以及文件名访问页面即可
- nuxt.js 中文官网地址 https://www.nuxtjs.cn/
8. 代理配置
- 进入gaf-webapp/project.config.json修改
![proxy](https://raw.githubusercontent.com/yangwei258/gaf-images/main/developerGuide/proxy.png)
9. 引入组件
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
9. 进入gaf-webapp或者gaf-mapapp目录下启动
```
yarn dev
```
- 访问http://localhost:9000/viewer/#/
- 端口修改在 nuxt.config.js 中
10. 打包
```
yarn build
```