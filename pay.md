# 支付模块架构设计文档

## 1. 概述

支付模块（damai-pay-service）是 Damai 大麦网票务系统的核心支付服务，负责处理用户订单的支付、退款、支付状态查询等功能。该服务采用策略模式实现多渠道支付能力，目前支持支付宝支付，并预留了微信支付的扩展接口。

### 1.1 技术特点

- **策略模式**：支持多种支付渠道的灵活扩展
- **分布式锁**：使用 Redisson 分布式锁防止重复支付
- **异步回调**：通过支付渠道异步通知实现支付状态更新
- **幂等性设计**：确保支付操作的安全性和一致性

### 1.2 核心功能

| 功能 | 描述 |
|------|------|
| 支付发起 | 调用第三方支付渠道发起支付 |
| 支付回调 | 接收并处理第三方支付渠道的异步通知 |
| 支付状态查询 | 主动查询支付渠道的支付状态 |
| 退款处理 | 处理订单退款请求 |
| 账单详情查询 | 查询支付账单的详细信息 |

---

## 2. 架构设计

### 2.1 模块结构

```
damai-pay-service/
├── controller/          # 控制层
│   └── PayController   # 支付接口控制器
├── service/            # 服务层
│   ├── PayService      # 支付核心服务
│   ├── PayBillService  # 支付账单服务
│   └── RefundBillService # 退款账单服务
├── entity/             # 实体层
│   ├── PayBill         # 支付账单实体
│   └── RefundBill      # 退款账单实体
├── mapper/             # 数据访问层
│   ├── PayBillMapper   # 支付账单 Mapper
│   └── RefundBillMapper # 退款账单 Mapper
├── pay/                # 支付策略包
│   ├── PayStrategyHandler       # 支付策略接口
│   ├── PayStrategyContext       # 支付策略上下文
│   ├── PayStrategyInitHandler   # 支付策略初始化器
│   ├── PayResult                # 支付结果
│   ├── TradeResult              # 交易查询结果
│   ├── RefundResult             # 退款结果
│   ├── PayAutoConfig            # 支付自动配置
│   └── alipay/                  # 支付宝实现
│       ├── AlipayStrategyHandler    # 支付宝策略实现
│       └── config/
│           └── AlipayProperties     # 支付宝配置
```

### 2.2 核心类图

```
┌─────────────────────────────────────────────────────────────────┐
│                         PayController                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ commonPay()  │  │   notify()   │  │   refund()   │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                          PayService                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ commonPay()  │  │   notify()   │  │   refund()   │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│  ┌──────────────┐  ┌──────────────┐                             │
│  │ tradeCheck() │  │   detail()   │                             │
│  └──────────────┘  └──────────────┘                             │
└─────────────────────────────────────────────────────────────────┘
                            │
                            │ 使用
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     PayStrategyContext                          │
│  ┌─────────────────────────────────────────────────────┐      │
│  │ Map<String, PayStrategyHandler> payStrategyHandlerMap│      │
│  └─────────────────────────────────────────────────────┘      │
│  ┌──────────────┐  ┌──────────────┐                          │
│  │ put()        │  │    get()     │                          │
│  └──────────────┘  └──────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
                            ▲
                            │ 实现
                            │
         ┌──────────────────┼──────────────────┐
         │                  │                  │
┌────────┴────────┐  ┌───────┴───────┐  ┌───────┴───────┐
│PayStrategyHandler│  │PayStrategyHandler│  │PayStrategyHandler│
│   (Interface)   │  │   (Interface)   │  │   (Interface)   │
└─────────────────┘  └─────────────────┘  └─────────────────┘
         │                  │                  │
         │ 实现             │ 实现             │ 实现
         ▼                  ▼                  ▼
┌──────────────────────────────────────────────────────────────┐
│              AlipayStrategyHandler                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │    pay()     │  │ signVerify() │  │   refund()   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────┐  ┌──────────────┐                        │
│  │ dataVerify() │  │ queryTrade() │                        │
│  └──────────────┘  └──────────────┘                        │
└──────────────────────────────────────────────────────────────┘
```

### 2.3 设计模式

#### 2.3.1 策略模式 (Strategy Pattern)

**目的**：实现多渠道支付的灵活扩展

**参与者**：
- `PayStrategyHandler`：支付策略接口，定义支付相关操作
- `AlipayStrategyHandler`：支付宝支付策略具体实现
- `PayStrategyContext`：策略上下文，管理和获取支付策略
- `PayStrategyInitHandler`：策略初始化器，自动注册所有策略

**类图**：

```
┌─────────────────────────────┐
│    PayStrategyHandler       │
│      <<Interface>>          │
├─────────────────────────────┤
│ + pay(...)                 │
│ + signVerify(...)          │
│ + dataVerify(...)          │
│ + queryTrade(...)          │
│ + refund(...)              │
│ + getChannel()             │
└─────────────────────────────┘
           ▲
           │
           │ implements
           │
┌─────────────────────────────┐
│  AlipayStrategyHandler     │
├─────────────────────────────┤
│ - alipayClient: AlipayClient│
│ - aliPayProperties         │
├─────────────────────────────┤
│ + pay(...)                 │
│ + signVerify(...)          │
│ + dataVerify(...)          │
│ + queryTrade(...)          │
│ + refund(...)              │
│ + getChannel()             │
└─────────────────────────────┘
```

---

## 3. 支付流程

### 3.1 支付发起流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Order as 订单服务
    participant Gateway as 网关服务
    participant Pay as 支付服务
    participant Alipay as 支付宝
    participant DB as 数据库

    User->>Order: 发起支付请求
    Order->>Gateway: 调用支付接口
    Gateway->>Pay: POST /pay/common/pay

    Note over Pay: @ServiceLock 加锁
    Pay->>DB: 查询支付账单
    DB-->>Pay: 返回账单信息

    alt 账单不存在或状态为未支付
        Pay->>Pay: 获取支付策略(支付宝)
        Pay->>Alipay: 调用支付宝支付接口
        Alipay-->>Pay: 返回支付表单URL
        Pay->>DB: 创建/更新支付账单(未支付)
        Pay-->>Gateway: 返回支付表单
    else 账单已支付/取消/退单
        Pay-->>Gateway: 抛出异常
    end

    Gateway-->>Order: 返回结果
    Order-->>User: 重定向到支付宝页面
    User->>Alipay: 完成支付
```

### 3.2 支付回调流程

```mermaid
sequenceDiagram
    participant Alipay as 支付宝
    participant Pay as 支付服务
    participant Strategy as 支付策略
    participant DB as 数据库
    participant Order as 订单服务

    Alipay->>Pay: POST /pay/notify (异步通知)

    Note over Pay: 签名验证
    Pay->>Strategy: signVerify(params)
    Strategy-->>Pay: 验签结果

    alt 签名验证失败
        Pay-->>Alipay: 返回失败
    end

    Pay->>DB: 查询支付账单
    DB-->>Pay: 返回账单信息

    alt 账单不存在
        Pay-->>Alipay: 返回失败
    else 账单已支付/取消/退单
        Pay-->>Alipay: 返回成功(幂等处理)
    end

    Note over Pay: 数据验证
    Pay->>Strategy: dataVerify(params, payBill)
    Strategy-->>Pay: 验证结果

    alt 数据验证通过
        Pay->>DB: 更新账单状态为已支付
        Pay->>Order: 更新订单状态
        Pay-->>Alipay: 返回成功
    else 数据验证失败
        Pay-->>Alipay: 返回失败
    end
```

### 3.3 支付状态查询流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Order as 订单服务
    participant Pay as 支付服务
    participant Alipay as 支付宝
    participant DB as 数据库

    User->>Order: 查询支付状态
    Order->>Pay: POST /pay/trade/check

    Note over Pay: @ServiceLock 加锁
    Pay->>Alipay: 查询支付宝交易状态
    Alipay-->>Pay: 返回交易信息

    alt 查询成功
        Pay->>DB: 查询本地账单
        DB-->>Pay: 返回账单信息

        alt 金额一致
            alt 状态不一致
                Pay->>DB: 更新本地账单状态
            end
            Pay-->>Order: 返回查询结果
        else 金额不一致
            Pay-->>Order: 返回错误(金额不匹配)
        end
    else 查询失败
        Pay-->>Order: 返回查询失败
    end

    Order-->>User: 返回支付状态
```

### 3.4 退款流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Order as 订单服务
    participant Pay as 支付服务
    participant Alipay as 支付宝
    participant DB as 数据库

    User->>Order: 申请退款
    Order->>Pay: POST /pay/refund

    Pay->>DB: 查询支付账单
    DB-->>Pay: 返回账单信息

    alt 账单存在且状态为已支付
        alt 退款金额 ≤ 支付金额
            Pay->>Alipay: 调用支付宝退款接口
            Alipay-->>Pay: 返回退款结果

            alt 退款成功
                Pay->>DB: 更新账单状态为已退单
                Pay->>DB: 创建退款账单
                Pay-->>Order: 返回退款订单号
            else 退款失败
                Pay-->>Order: 返回失败
            end
        else 退款金额 > 支付金额
            Pay-->>Order: 返回错误(金额超限)
        end
    else 账单不存在或状态不是已支付
        Pay-->>Order: 返回错误
    end

    Order-->>User: 返回退款结果
```

---

## 4. 状态转换图

### 4.1 支付账单状态 (PayBillStatus)

```mermaid
stateDiagram-v2
    [*] --> NO_PAY: 创建账单
    NO_PAY --> PAY: 支付成功回调
    NO_PAY --> CANCEL: 支付超时/取消
    PAY --> REFUND: 申请退款
    REFUND --> [*]
    CANCEL --> [*]

    note right of NO_PAY
        未支付状态
        等待用户完成支付
    end note

    note right of PAY
        已支付状态
        订单支付成功
    end note

    note right of REFUND
        已退单状态
        订单已退款
    end note

    note right of CANCEL
        已取消状态
        支付超时或用户取消
    end note
```

### 4.2 支付宝交易状态映射

| 支付宝状态 | 本地账单状态 | 说明 |
|-----------|-------------|------|
| WAIT_BUYER_PAY | NO_PAY (1) | 交易创建，等待买家付款 |
| TRADE_CLOSED | CANCEL (2) | 未付款交易超时关闭 |
| TRADE_SUCCESS | PAY (3) | 交易支付成功 |
| TRADE_FINISHED | PAY (3) | 交易结束，不可退款 |

### 4.3 退款状态

| 状态码 | 说明 |
|-------|------|
| 1 | 未退款 |
| 2 | 已退款 |

### 4.4 状态转换规则

```mermaid
graph TD
    A[NO_PAY 未支付] -->|支付回调成功| B[PAY 已支付]
    A -->|超时未支付| C[CANCEL 已取消]
    A -->|主动取消| C
    B -->|申请退款| D[REFUND 已退单]
    C --> E[结束]
    B --> E
    D --> E

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#9f9,stroke:#333,stroke-width:2px
    style C fill:#ff9,stroke:#333,stroke-width:2px
    style D fill:#99f,stroke:#333,stroke-width:2px
```

---

## 5. 数据库设计

### 5.1 支付账单表 (d_pay_bill)

| 字段名 | 类型 | 说明 |
|-------|------|------|
| id | Long | 主键ID |
| pay_number | String | 支付流水号 |
| out_order_no | String | 商户订单号 |
| pay_channel | String | 支付渠道 (alipay/wx) |
| pay_scene | String | 支付环境 (生产/沙箱) |
| subject | String | 订单标题 |
| trade_number | String | 三方交易凭证号 |
| pay_amount | BigDecimal | 支付金额 |
| pay_bill_type | Integer | 支付种类 |
| pay_bill_status | Integer | 支付状态 (1:未支付 2:已取消 3:已支付 4:已退单) |
| pay_time | Date | 支付时间 |

### 5.2 退款账单表 (d_refund_bill)

| 字段名 | 类型 | 说明 |
|-------|------|------|
| id | Long | 主键ID |
| out_order_no | String | 商户订单号 |
| pay_bill_id | Long | 支付账单ID |
| refund_amount | BigDecimal | 退款金额 |
| refund_status | Integer | 账单退款状态 (1:未退款 2:已退款) |
| refund_time | Date | 退款时间 |
| reason | String | 退款原因 |

### 5.3 ER图

```
┌───────────────────────┐         ┌───────────────────────┐
│     d_pay_bill        │         │    d_refund_bill      │
├───────────────────────┤         ├───────────────────────┤
│ PK id                │         │ PK id                │
│     pay_number       │         │     out_order_no     │
│     out_order_no     │◄────────│     pay_bill_id      │
│     pay_channel      │         │     refund_amount     │
│     pay_scene        │         │     refund_status     │
│     subject          │         │     refund_time       │
│     trade_number     │         │     reason            │
│     pay_amount       │         └───────────────────────┘
│     pay_bill_type    │
│     pay_bill_status  │
│     pay_time         │
└───────────────────────┘
```

---

## 6. API 接口设计

### 6.1 支付接口

| 接口 | 方法 | 路径 | 描述 |
|------|------|------|------|
| 通用支付 | POST | /pay/common/pay | 发起支付（Feign内部调用） |
| 支付回调 | POST | /pay/notify | 接收支付渠道异步通知 |
| 交易查询 | POST | /pay/trade/check | 查询支付状态 |
| 退款 | POST | /pay/refund | 发起退款 |
| 账单详情 | POST | /pay/detail | 查询账单详情 |

### 6.2 核心接口参数

#### 6.2.1 支付接口 (PayDto)

```json
{
  "orderNumber": "订单号",
  "price": "支付金额",
  "subject": "订单标题",
  "channel": "支付渠道 (alipay/wx)",
  "notifyUrl": "异步回调地址",
  "returnUrl": "同步返回地址",
  "payBillType": "支付类型"
}
```

#### 6.2.2 支付回调 (NotifyDto)

```json
{
  "channel": "支付渠道",
  "params": {
    "out_trade_no": "商户订单号",
    "trade_no": "支付宝交易号",
    "total_amount": "支付金额",
    "trade_status": "交易状态"
  }
}
```

#### 6.2.3 退款接口 (RefundDto)

```json
{
  "orderNumber": "订单号",
  "amount": "退款金额",
  "channel": "支付渠道",
  "reason": "退款原因"
}
```

---

## 7. DFX 设计方案

### 7.1 DFX 概述

DFX 是 Design for X 的缩写，代表"面向X的设计"，其中 X 可以是可靠性、可维护性、扩展性、性能、安全性等。本模块在以下几个方面进行了设计：

### 7.2 可靠性设计 (Reliability)

#### 7.2.1 分布式锁防重复支付

**实现位置**: [PayService.commonPay()](damai-server/damai-pay-service/src/main/java/com/damai/service/PayService.java#L69-L101)

```java
@ServiceLock(name = COMMON_PAY, keys = {"#payDto.orderNumber"})
public String commonPay(PayDto payDto) {
    // 使用订单号作为锁的 key，防止同一订单重复支付
    // 即使第三方支付回调重复，也能保证只处理一次
}
```

**设计要点**:
- 基于 Redisson 实现分布式锁
- 使用订单号作为锁的键，确保同一订单的支付请求串行执行
- 不依赖第三方支付渠道的幂等性，自身实现幂等控制

#### 7.2.2 回调幂等性处理

**实现位置**: [PayService.notify()](damai-server/damai-pay-service/src/main/java/com/damai/service/PayService.java#L104-L155)

```java
public NotifyVo notify(NotifyDto notifyDto) {
    // 先查询账单状态
    if (Objects.equals(payBill.getPayBillStatus(), PayBillStatus.PAY.getCode())) {
        // 已支付状态直接返回成功（幂等处理）
        return notifyVo;
    }
    // 未支付则更新状态
}
```

**设计要点**:
- 先查询数据库中的账单状态
- 如果已处于支付成功/取消/退单状态，直接返回成功
- 避免重复处理同一笔支付回调

#### 7.2.3 数据一致性保证

```java
@Transactional(rollbackFor = Exception.class)
public String refund(RefundDto refundDto) {
    // 1. 更新支付账单状态
    // 2. 创建退款账单
    // 事务确保两个操作原子性
}
```

### 7.3 可扩展性设计 (Extensibility)

#### 7.3.1 策略模式支持多支付渠道

**设计思想**: 通过策略模式，新增加支付渠道只需实现 `PayStrategyHandler` 接口，无需修改现有代码

**扩展示例**：

```java
// 新增微信支付
@Component
public class WxpayStrategyHandler implements PayStrategyHandler {
    @Override
    public PayResult pay(String outTradeNo, BigDecimal price, String subject,
                        String notifyUrl, String returnUrl) {
        // 调用微信支付API
    }

    @Override
    public String getChannel() {
        return PayChannel.WX.getValue();
    }
    // ... 其他方法实现
}
```

**自动注册机制**: [PayStrategyInitHandler](damai-server/damai-pay-service/src/main/java/com/damai/pay/PayStrategyInitHandler.java)

```java
@Override
public void executeInit(ConfigurableApplicationContext context) {
    Map<String, PayStrategyHandler> payStrategyHandlerMap =
        context.getBeansOfType(PayStrategyHandler.class);
    for (Entry<String, PayStrategyHandler> entry : payStrategyHandlerMap.entrySet()) {
        PayStrategyHandler payStrategyHandler = entry.getValue();
        // 自动将所有 PayStrategyHandler Bean 注册到上下文中
        payStrategyContext.put(payStrategyHandler.getChannel(), payStrategyHandler);
    }
}
```

#### 7.3.2 配置化支付渠道参数

[AlipayProperties](damai-server/damai-pay-service/src/main/java/com/damai/pay/alipay/config/AlipayProperties.java) 通过 Spring Boot 配置机制管理支付渠道参数，支持环境切换

### 7.4 可维护性设计 (Maintainability)

#### 7.4.1 清晰的分层架构

```
Controller (接口层) → Service (业务逻辑层) → Strategy (策略层) → 第三方SDK
```

每层职责清晰，便于理解和维护

#### 7.4.2 统一异常处理

使用自定义异常 `DaMaiFrameException` 和错误码 `BaseCode` 进行统一的异常管理

#### 7.4.3 日志记录

关键节点使用 `log.info()` 和 `log.error()` 记录执行日志，便于问题追踪

### 7.5 安全性设计 (Security)

#### 7.5.1 签名验证

**实现位置**: [AlipayStrategyHandler.signVerify()](damai-server/damai-pay-service/src/main/java/com/damai/pay/alipay/AlipayStrategyHandler.java#L80-L93)

```java
@Override
public boolean signVerify(final Map<String, String> params) {
    return AlipaySignature.rsaCheckV1(
        params,
        aliPayProperties.getAlipayPublicKey(),
        AlipayConstants.CHARSET_UTF8,
        AlipayConstants.SIGN_TYPE_RSA2
    );
}
```

**设计要点**:
- 使用支付宝公钥验证回调签名
- 防止伪造的支付回调请求

#### 7.5.2 数据验证

**实现位置**: [AlipayStrategyHandler.dataVerify()](damai-server/damai-pay-service/src/main/java/com/ddamai/pay/alipay/AlipayStrategyHandler.java#L96-L125)

```java
@Override
public boolean dataVerify(final Map<String, String> params, PayBill payBill) {
    // 1. 验证支付金额
    // 2. 验证商户ID
    // 3. 验证AppID
    // 4. 验证交易状态
}
```

**设计要点**:
- 多重验证确保回调数据的真实性
- 防止金额篡改
- 防止跨商户攻击

#### 7.5.3 敏感信息加密

使用 Jasypt 对配置文件中的敏感信息（如密钥）进行加密存储

### 7.6 性能设计 (Performance)

#### 7.6.1 数据库查询优化

```java
// 使用索引字段进行查询
Wrappers.lambdaQuery(PayBill.class).eq(PayBill::getOutOrderNo, payDto.getOrderNumber())
```

#### 7.6.2 异步回调处理

支付渠道采用异步回调机制，不阻塞用户操作流程

#### 7.6.3 缓存考虑

虽然当前实现未使用缓存，但设计上预留了扩展空间，未来可以缓存账单信息减少数据库查询

### 7.7 可观测性设计 (Observability)

#### 7.7.1 Prometheus 监控

配置了 Prometheus 指标导出：

```yaml
management:
  metrics:
    tags:
      application: pay-service
  prometheus:
    metrics:
      export:
        enabled: true
```

#### 7.7.2 健康检查

```yaml
management:
  health:
    show-details: always
  endpoints:
    web:
      exposure:
        include: '*'
```

#### 7.7.3 日志追踪

使用 Spring Boot Actuator 进行应用监控和日志收集

### 7.8 DFX 总结

| 维度 | 设计方案 | 实现位置 |
|------|---------|---------|
| 可靠性 | 分布式锁防重复支付 | PayService.commonPay() |
| 可靠性 | 回调幂等性处理 | PayService.notify() |
| 可靠性 | 事务保证数据一致性 | @Transactional 注解 |
| 可扩展性 | 策略模式支持多渠道 | PayStrategyHandler 接口 |
| 可扩展性 | 自动注册机制 | PayStrategyInitHandler |
| 可维护性 | 清晰的分层架构 | Controller → Service → Strategy |
| 可维护性 | 统一异常处理 | DaMaiFrameException |
| 安全性 | 签名验证 | AlipayStrategyHandler.signVerify() |
| 安全性 | 数据验证 | AlipayStrategyHandler.dataVerify() |
| 安全性 | 敏感信息加密 | Jasypt 配置 |
| 性能 | 索引优化查询 | LambdaQueryWrapper |
| 性能 | 异步回调处理 | 支付渠道异步通知 |
| 可观测性 | Prometheus 监控 | management.metrics |
| 可观测性 | 健康检查 | management.health |
| 可观测性 | 日志追踪 | Log4j2 + Actuator |

---

## 8. 配置说明

### 8.1 支付宝配置

```yaml
alipay:
  appId: "支付宝应用ID"
  sellerId: "支付宝卖家ID"
  gatewayUrl: "支付宝网关地址"
  merchantPrivateKey: "商户私钥"
  alipayPublicKey: "支付宝公钥"
  contentKey: "内容加密密钥"
```

### 8.2 数据库配置

使用 ShardingSphere 进行数据库分片配置：

```yaml
spring:
  datasource:
    driver-class-name: org.apache.shardingsphere.driver.ShardingSphereDriver
    url: jdbc:shardingsphere:classpath:shardingsphere-pay-${spring.profiles.active}.yaml
```

### 8.3 服务发现配置

```yaml
spring:
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        username: nacos
        password: nacos
```

---

## 9. 异常处理

### 9.1 异常类型

| 异常类型 | 错误码 | 说明 |
|---------|-------|------|
| DaMaiFrameException | PAY_STRATEGY_NOT_EXIST | 支付策略不存在 |
| DaMaiFrameException | PAY_BILL_IS_NOT_NO_PAY | 账单不是未支付状态 |
| DaMaiFrameException | PAY_BILL_NOT_EXIST | 支付账单不存在 |
| DaMaiFrameException | PAY_BILL_IS_NOT_PAY_STATUS | 账单不是已支付状态 |
| DaMaiFrameException | REFUND_AMOUNT_GREATER_THAN_PAY_AMOUNT | 退款金额大于支付金额 |
| DaMaiFrameException | PAY_ERROR | 支付错误 |
| DaMaiFrameException | REFUND_ERROR | 退款错误 |

### 9.2 异常处理流程

```mermaid
graph TD
    A[业务异常] --> B{异常类型}
    B -->|支付策略不存在| C[返回策略不存在错误]
    B -->|账单状态异常| D[返回状态错误]
    B -->|金额异常| E[返回金额错误]
    B -->|第三方支付异常| F[返回支付错误]
    C --> G[记录日志]
    D --> G
    E --> G
    F --> G
    G --> H[返回统一错误响应]
```

---

## 10. 扩展指南

### 10.1 新增支付渠道

1. 创建新的策略类实现 `PayStrategyHandler` 接口
2. 实现 `getChannel()` 方法返回渠道标识
3. 实现支付、验签、退款等方法
4. 添加对应的配置类和属性
5. 在 `PayChannel` 枚举中添加新渠道

### 10.2 新增支付类型

1. 在 PayBillDto 中添加新的支付类型字段
2. 在业务逻辑中根据类型进行特殊处理
3. 在数据库中记录支付类型

---

## 11. 参考资料

- 支付宝开放平台文档: https://opendocs.alipay.com/
- Spring Boot 官方文档: https://spring.io/projects/spring-boot
- MyBatis-Plus 官方文档: https://baomidou.com/
- Redisson 官方文档: https://redisson.org/

---

## 12. 附录

### 12.1 术语表

| 术语 | 解释 |
|------|------|
| 商户订单号 (out_order_no) | 大麦系统生成的订单号 |
| 支付流水号 (pay_number) | 支付服务生成的支付流水号 |
| 三方交易凭证号 (trade_number) | 第三方支付渠道返回的交易号 |
| 异步回调 (notify) | 支付渠道主动推送的支付结果通知 |
| 同步返回 (return) | 用户支付后浏览器跳转的地址 |

### 12.2 版本历史

| 版本 | 日期 | 修改内容 |
|------|------|---------|
| 1.0 | 2026-02-21 | 初始版本 |
