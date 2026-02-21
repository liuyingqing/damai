# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此代码库中工作时提供指导。

## 项目概述

**Damai** 是一个高并发、基于微服务的在线票务预订系统（大麦网风格），旨在学习企业级 Java 开发和真实生产环境模式。该系统处理演唱会、话剧、体育赛事和家庭演出的票务预订。

**核心特点：**
- Spring Cloud + Spring Cloud Alibaba 微服务架构
- 专为处理高并发流量场景（热门票务抢购）而设计
- 专注于真实生产环境模式，而非简单的 CRUD 操作
- 大量使用设计模式和基于 Spring Boot 自动装配的组件化架构

## 技术栈

**核心：**
- Java 17、Spring Boot 3.3.0、Spring Cloud 2023.0.2、Spring Cloud Alibaba 2023.0.1.0
- Maven 多模块结构

**微服务：**
- Nacos（服务注册中心）、Sentinel（熔断降级）、Spring Cloud Gateway（API 网关）

**数据与缓存：**
- MySQL + MyBatis-Plus、ShardingSphere（分库分表）、Redis、Redisson、Elasticsearch
- 针对高并发的多级缓存策略

**消息队列：**
- Kafka、Redis Stream

**监控：**
- Spring Boot Admin、Prometheus 指标、Log4j2、ELK 技术栈（Elasticsearch、LogStash、Kibana）

**其他：**
- AJ-Captcha（图形验证码）、支付宝 SDK、XXL-Job（分布式定时任务）、Docker、Jenkins

## 常用命令

### 后端 (Java/Maven)

```bash
# 从根目录构建整个项目
mvn clean install

# 构建特定模块
mvn clean install -pl damai-server/damai-user-service

# 运行特定服务（构建后）
java -jar damai-server/damai-gateway-service/target/damai-gateway-service-0.0.1-SNAPSHOT.jar
# 或在 IDE 中使用各服务的 *Application.java 主类运行
```

### 前端 (Vue3)

```bash
cd vue3
npm install
npm run dev      # 启动开发服务器
npm run build    # 构建生产版本
```

## 项目结构

项目遵循清晰关注点分离的多模块 Maven 结构：

```
damai/
├── damai-common/                          # 共享工具、枚举、异常处理、JWT、AES/RSA 工具
├── damai-server/                          # 所有微服务
│   ├── damai-gateway-service/            # API 网关 (端口 6085)
│   ├── damai-user-service/                # 用户服务 (端口 6082) - 启用分库分表
│   ├── damai-order-service/               # 订单服务 (端口 6083)
│   ├── damai-pay-service/                 # 支付服务 (端口 6084)
│   ├── damai-program-service/             # 节目/活动服务 (端口 6086)
│   ├── damai-base-data-service/           # 基础数据服务
│   ├── damai-admin-service/               # 管理后台服务
│   ├── damai-customize-service/           # 自定义/测试服务
│   └── damai-mybatis-plus-service/        # MyBatis Plus 配置服务
├── damai-server-client/                   # 服务间 Feign 调用客户端接口
├── damai-spring-cloud-framework/          # Spring Cloud 组件
│   ├── damai-service-component/           # 核心组件 (Feign、Nacos、Actuator、metrics)
│   ├── damai-service-common/              # 通用 Cloud 配置
│   ├── damai-service-initialize/           # 初始化框架
│   └── damai-service-gray-transition-framework/  # 灰度发布支持
├── damai-redis-tool-framework/            # Redis 工具
│   ├── damai-redis-common-framework/      # Redis 通用工具
│   ├── damai-redis-framework/             # Redis 配置
│   └── damai-redis-stream-framework/      # Redis Stream 消息队列
├── damai-redisson-framework/              # Redisson 分布式功能
│   ├── damai-redisson-service-framework/  # Redisson 服务框架
│   │   ├── damai-bloom-filter-framework/  # 布隆过滤器（防止缓存穿透）
│   │   ├── damai-redisson-common-framework/
│   │   ├── damai-repeat-execute-limit-framework/  # 防重复执行
│   │   └── damai-service-lock-framework/   # 分布式锁
│   └── damai-service-delay-queue-framework/     # 分布式延迟队列
├── damai-elasticsearch-framework/          # Elasticsearch 集成
├── damai-id-generator-framework/          # 分布式 ID 生成
├── damai-thread-pool-framework/           # 自定义线程池框架
├── damai-captcha-manage-framework/        # 验证码 (AJ-Captcha) 集成
│   ├── damai-captcha-framework/           # 验证码自动配置
│   └── damai-base-captcha/                # 基础验证码服务
└── vue3/                                   # Vue 3 前端
```

## 高层架构

### 服务通信

所有服务使用 **Spring Cloud OpenFeign** 进行服务间通信。客户端接口定义在 `damai-server-client/` 模块中，遵循以下模式：
- `damai-user-client/` - 用户服务客户端
- `damai-order-client/` - 订单服务客户端
- 等等

### 组件自动装配

项目广泛使用 **Spring Boot 自动装配** 来实现可重用组件。每个框架模块包含：
1. 一个 AutoConfiguration 配置类
2. `AutoConfiguration.imports` 文件，位于 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`

这种模式使得组件作为依赖添加后可以自动配置，无需手动配置。

### 关键高并发特性

**1. 多级缓存：**
- 本地缓存 (Caffeine) + Redis 缓存
- 设计用于防止缓存雪崩、缓存击穿、缓存穿透

**2. 分布式锁：**
- 基于 Redisson 的分布式锁，优化锁粒度
- 支持锁策略和事务考虑

**3. 分库分表策略：**
- 用户服务使用 ShardingSphere 进行数据库分片
- 订单服务分片设计避免读扩散问题

**4. 订单流程演进：**
- 项目包含 4 个版本的订单生成，展示渐进式优化过程
- 处理高并发抢票场景和库存一致性

**5. 延迟任务：**
- 基于 Redis 的延迟队列处理订单超时
- 替代传统消息队列延迟的方案

### 数据流

```
客户端 → 网关服务 (端口 6085)
       ↓
    [灰度发布 / 限流 / Sentinel]
       ↓
    目标服务 (通过 Nacos 服务发现)
       ↓
    [Redis 缓存] → 数据库 (ShardingSphere)
```

### 配置环境

每个服务支持多环境配置：
- `application-local.yml` - 本地开发环境
- `application-pro.yml` - 生产环境

激活环境通过各服务 `application.yml` 中的 `spring.profiles.active` 控制。

网关可以运行在：
- 微服务模式 (`active: pro`) - 使用 Nacos 服务发现
- 单服务模式 (`active: single`) - 直接调用

### 加密与安全

- **Jasypt** 用于加密敏感属性（密码等）
- `damai-common` 中提供 RSA/AES 工具用于请求/响应加密
- 基于 JWT 的认证，使用 `TokenUtil` 工具类

## 重要说明

### 服务启动顺序

本地开发时，服务通常需要按以下顺序启动：
1. 网关服务 (Gateway Service)
2. 基础数据服务 (Base Data Service，如果需要)
3. 用户服务 (User Service)
4. 节目服务 (Program Service)
5. 订单服务 (Order Service)
6. 支付服务 (Pay Service)

### 数据库分库分表

用户服务使用 ShardingSphere，配置在 `shardingsphere-user-local.yaml` 和 `shardingsphere-user-pro.yaml` 中。连接 URL 引用这些配置：`jdbc:shardingsphere:classpath:shardingsphere-user-${spring.profiles.active}.yaml`

### 灰度发布

项目包含完整的灰度发布（金丝雀发布）框架，支持：
- 网关层路由（gray 元数据）
- WebMVC 层路由
- 服务层路由

服务通过 Nacos 元数据标识状态：`metadata.gray: true/false`

### 布隆过滤器

用于用户注册时防止缓存穿透：
- 通过用户服务中的 `bloom-filter` 属性配置
- 预期插入量：1000，误判率：0.01

### API 文档

每个服务暴露 Swagger/Knife4j 文档：
- 网关通过 Knife4j 网关发现聚合所有服务文档
- 单个服务可通过 `/swagger-ui.html` 访问
