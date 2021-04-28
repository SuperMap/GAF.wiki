```

SuperMap GAF
├── gaf-bom -- 依赖版本控制
├── gaf-boot -- springboot单工程版
├── gaf-cloud -- springcloud微服务版
|   ├── gaf-commons -- 常用工具封装包
|   |   ├── gaf-common-auth -- 权限控制
|   |   ├── gaf-common-auth-starter -- 权限控制starter
|   |   ├── gaf-common-boot -- 单包公共包
|   |   ├── gaf-common-cache -- 缓存处理
|   |   ├── gaf-common-cloud -- 微服务工程公共包
|   |   ├── gaf-common-base-data -- 初始化基础数据
|   |   ├── gaf-common-log -- 日志处理
|   |   ├── gaf-common-rest -- jersey rest api公共包
|   |   ├── gaf-common-storage -- minIO对象存储处理 
|   |   ├── gaf-common-api-scanner -- swaggar api注解扫描和入库处理
|   |   ├── gaf-common-data-access -- 通用数据访问处理
|   |   └── gaf-common-utils -- 日期、网络传输、验证、异常等处理
|   ├── gaf-ops -- 运维中心
|   |   ├── gaf-auth -- 权限中心
|   |   |   ├── gaf-authority -- 权限管理和授权
|   |   |   └── gaf-authentication -- 认证中心
|   |   ├── gaf-microservice
|   |   |   ├── gaf-microservice-api -- Api文档读取
|   |   |   ├── gaf-microservice-conf -- 配置中心
|   |   |   ├── gaf-microservice-gateway -- 统一网关
|   |   |   ├── gaf-microservice-governance -- 微服务治理
|   |   |   └── gaf-microservice-rigister -- 注册中心
|   |   ├── gaf-monitor -- 资源监控中心
|   |   ├── gaf-storage -- 文件存储服务
|   |   └── gaf-portal --个人门户
|   ├── gaf-biz -- 业务模块
|   |   └── gaf-gis -- GIS应用
|   |       ├── gaf-data-mgt -- 数据管理
|   |       ├── gaf-idesktopx-plugin -- 桌面插件
|   |       └── gaf-map -- GIS应用管理
├── gaf-web -- 前端工程
|   ├── common-webapp -- 通用前端：权限授权与认证、微服务治理、资源监控、数据管理服务管理、地图应用管理、文件存储
|   ├── common-gaf  -- gaf平台前端：门户订制管理
|   ├── common-mapapp -- 地图应用前端
|   ├── gaf-mapapp -- 地图应用前端配置+单独启动入口
|   └── gaf-webapp -- 通用前端+gaf平台前端+启动入口，也可在里边合入地图应用前端（地图应用不单独启动时）

```