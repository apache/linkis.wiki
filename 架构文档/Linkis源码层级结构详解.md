> Linkis层级目录结构解释，如果您想详细Linkis，请查看Linkis的相关架构设计文档


├─assembly

├─bin

├─conf

├─core  &ensp;&ensp;&ensp;核心抽象，里面放有所有的公用模块

│  ├─cloudModule   &ensp;&ensp;&ensp;微服务必须引入的模块，内嵌Jetty + WebSocket + SpringBoot + Jersey

│  ├─cloudMybatis    &ensp;&ensp;&ensp;SpringCloud的Mybatis模块

│  ├─cloudProtocol    &ensp;&ensp;&ensp;通用协议，如Entrance与Engine的RPC通信

│  ├─cloudRPC   &ensp;&ensp;&ensp;RPC模块，基于Feign实现的复杂双向通信

│  ├─common   &ensp;&ensp;&ensp;通用模块，内置很多通用工具类

│  ├─httpclient    &ensp;&ensp;&ensp;Java SDK顶层接口

│  └─scheduler    &ensp;&ensp;&ensp;通用调度模块

├─db    &ensp;&ensp;&ensp;数据库信息

├─docs    &ensp;&ensp;&ensp;所有文档

├─eurekaServer     &ensp;&ensp;&ensp;Eureka模块

├─extensions     &ensp;&ensp;&ensp;插件

│  └─spark-excel     &ensp;&ensp;&ensp;spark支持excel转DF/DF导成excel的插件

├─gateway    &ensp;&ensp;&ensp;网关模块

│  ├─core    &ensp;&ensp;&ensp;网关核心实现，包括前端接口的鉴权/解析/路由

│  ├─gateway-httpclient-support    &ensp;&ensp;&ensp;gateway对Java SDK的支持

│  ├─gateway-ujes-support    &ensp;&ensp;&ensp;对UJES接口的解析和路由支持

│  └─springcloudgateway    &ensp;&ensp;&ensp;引入spring cloud gateway，前端请求都从这里拦截

├─publicService    &ensp;&ensp;&ensp;公共服务

│  ├─application    &ensp;&ensp;&ensp;应用模块

│  ├─bin

│  ├─conf

│  ├─configuration    &ensp;&ensp;&ensp;参数模块，各引擎参数从这里获取

│  ├─database    &ensp;&ensp;&ensp;提供Hive元数据查询服务

│  ├─query    &ensp;&ensp;&ensp;提供Job Manager和Job History

│  ├─udf    &ensp;&ensp;&ensp;UDF模块

│  ├─variable    &ensp;&ensp;&ensp;用户自定义变量模块

│  └─workspace    &ensp;&ensp;&ensp;工作空间模块，管理用户脚本

├─resourceManager    &ensp;&ensp;&ensp;资源管理服务

│  ├─resourcemanagerclient    &ensp;&ensp;&ensp;资源管理客户端

│  ├─resourcemanagercommon    &ensp;&ensp;&ensp;通用模块

│  └─resourcemanagerserver    &ensp;&ensp;&ensp;资源管理服务端

├─storage  &ensp;&ensp;&ensp;统一存储服务

│  ├─pesIO  &ensp;&ensp;&ensp;远程存储服务

│  │  ├─io-engine    &ensp;&ensp;&ensp;远程存储的engine端，实际访问底层存储端

│  │  ├─io-enginemanager    &ensp;&ensp;&ensp;远程存储的engineManger

│  │  └─io-entrance   &ensp;&ensp;&ensp;远程存储的请求入口

│  └─storage    &ensp;&ensp;&ensp;统一存储的对外统一接口

└─ujes    &ensp;&ensp;&ensp;统一作业执行服务

│  ├─client    &ensp;&ensp;&ensp;Java SDK，用户通过Client可直接访问Linkis
    
│  ├─definedEngines    &ensp;&ensp;&ensp;已经实现的引擎
    
│  │  ├─hive    &ensp;&ensp;&ensp;Hive引擎

│  │  │  ├─engine    &ensp;&ensp;&ensp;实际对接底层Hive的engine执行端

│  │  │  ├─enginemanager

│  │  │  └─entrance
    
│  │  ├─pipeline    &ensp;&ensp;&ensp;导入导出引擎，用于存储系统之间互导

│  │  │  ├─engine

│  │  │  ├─enginemanager

│  │  │  └─entrance

│  │  ├─python    &ensp;&ensp;&ensp;单机版Python引擎

│  │  │  ├─engine    &ensp;&ensp;&ensp;实际对接底层Python的engine执行端

│  │  │  ├─enginemanager

│  │  │  └─entrance

│  │  ├─spark    &ensp;&ensp;&ensp;spark引擎

│  │  │  ├─engine    &ensp;&ensp;&ensp;实际对接底层Spark的engine执行端

│  │  │  ├─enginemanager
    
│  │  │  └─entrance
    
│  │  └─tispark    &ensp;&ensp;&ensp;TiSpark引擎，实际对接TiSpark的engine端

│  ├─engine    &ensp;&ensp;&ensp;通用底层engine模块
    
│  ├─enginemanager    &ensp;&ensp;&ensp;通用底层enginemanager模块
    
│  ├─entrance    &ensp;&ensp;&ensp;通用底层entrance模块
    
│  └─entranceclient    &ensp;&ensp;&ensp;简化版的entrance