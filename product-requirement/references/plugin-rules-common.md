# 通用插件划分规则

本文档定义通用的插件划分原则和规则，用于指导系统模块化设计。

## 核心原则

### 1. 单一职责原则 (SRP)
每个插件只负责一个核心功能领域。

**判断标准：**
- 能用一句话清晰描述插件职责
- 修改该功能只需修改一个插件
- 插件内代码高度相关

**反例：**
- "用户和订单管理插件" - 职责过多
- "系统插件" - 职责不明确

**正例：**
- "用户认证插件" - 职责明确
- "订单处理插件" - 职责单一

### 2. 高内聚低耦合
插件内部紧密关联，插件间松散依赖。

**高内聚：**
- 相关功能集中在一个插件
- 共享的数据和逻辑在插件内部
- 插件内部的类/模块有强关联

**低耦合：**
- 插件间通过接口通信
- 避免直接依赖其他插件内部实现
- 使用事件/消息解耦异步操作

### 3. 可插拔性
插件可独立部署、升级、替换。

**要求：**
- 清晰的接口定义
- 配置化的依赖注入
- 数据迁移方案
- 版本兼容策略

### 4. 接口隔离
通过明确定义的接口进行插件间通信。

**规范：**
- 接口最小化
- 接口稳定
- 版本管理
- 文档完善

---

## 插件分类

### 按功能层次分类

| 层次 | 类型 | 说明 | 示例 |
|------|------|------|------|
| 基础层 | 基础设施插件 | 提供基础能力 | 存储插件、缓存插件、日志插件 |
| 核心层 | 核心业务插件 | 实现核心业务 | 用户插件、订单插件、商品插件 |
| 支撑层 | 支撑功能插件 | 提供支撑功能 | 认证插件、权限插件、通知插件 |
| 扩展层 | 扩展功能插件 | 可选扩展能力 | 支付插件、报表插件、第三方集成插件 |

### 按依赖关系分类

| 类型 | 特点 | 示例 |
|------|------|------|
| 独立插件 | 无依赖其他业务插件 | 文件存储插件、日志插件 |
| 依赖插件 | 依赖其他插件提供的能力 | 权限插件依赖用户插件 |
| 聚合插件 | 整合多个插件能力 | 工作流插件 |

---

## 插件划分步骤

### Step 1: 识别核心领域

从需求中识别核心业务领域：

1. **名词分析法**：提取需求中的核心名词
   - 用户、商品、订单、支付、库存...

2. **动词分析法**：提取核心业务动作
   - 下单、支付、发货、退款...

3. **事件分析法**：识别业务事件
   - 订单创建、支付完成、库存扣减...

### Step 2: 定义插件边界

基于领域确定插件边界：

```
[核心领域] → [插件名称] → [职责定义]

用户 → 用户插件 → 用户信息管理
认证 → 认证插件 → 登录/注册/Token管理
权限 → 权限插件 → 角色权限控制
商品 → 商品插件 → 商品/SKU管理
订单 → 订单插件 → 订单流程管理
库存 → 库存插件 → 库存管理
支付 → 支付插件 → 支付渠道集成
```

### Step 3: 分析依赖关系

确定插件间的依赖：

1. **数据依赖**：需要访问其他插件的数据
2. **功能依赖**：需要调用其他插件的功能
3. **事件依赖**：需要监听其他插件的事件

### Step 4: 定义接口

为每个插件定义：
- **提供的能力**：对外暴露的服务/接口
- **依赖的能力**：需要其他插件提供的服务
- **发布的事件**：插件产生的业务事件
- **订阅的事件**：插件关心的业务事件

---

## 常见插件模板

### 1. 用户管理插件

```yaml
插件名称: user-plugin
职责: 用户账号信息管理
提供的能力:
  - 用户CRUD操作
  - 用户信息查询
  - 用户状态管理
依赖的能力: 无
发布的事件:
  - user.created
  - user.updated
  - user.deleted
订阅的事件: 无
核心实体:
  - User
  - UserProfile
```

### 2. 认证插件

```yaml
插件名称: auth-plugin
职责: 用户认证和会话管理
提供的能力:
  - 登录认证
  - Token管理
  - 会话管理
依赖的能力:
  - 用户查询（来自user-plugin）
发布的事件:
  - auth.login
  - auth.logout
  - auth.token_refresh
订阅的事件:
  - user.deleted (清理会话)
核心实体:
  - Session
  - Token
```

### 3. 权限插件

```yaml
插件名称: permission-plugin
职责: 角色和权限控制
提供的能力:
  - 角色管理
  - 权限分配
  - 权限校验
依赖的能力:
  - 用户查询（来自user-plugin）
发布的事件:
  - role.created
  - permission.granted
订阅的事件:
  - user.deleted (清理权限)
核心实体:
  - Role
  - Permission
  - UserRole
  - RolePermission
```

### 4. 商品插件

```yaml
插件名称: product-plugin
职责: 商品和SKU管理
提供的能力:
  - 商品CRUD
  - SKU管理
  - 分类管理
  - 商品搜索
依赖的能力: 无
发布的事件:
  - product.created
  - product.updated
  - product.status_changed
订阅的事件: 无
核心实体:
  - Product
  - SKU
  - Category
```

### 5. 订单插件

```yaml
插件名称: order-plugin
职责: 订单全流程管理
提供的能力:
  - 订单创建
  - 订单状态流转
  - 订单查询
依赖的能力:
  - 商品查询（来自product-plugin）
  - 用户查询（来自user-plugin）
  - 库存操作（来自inventory-plugin）
发布的事件:
  - order.created
  - order.paid
  - order.shipped
  - order.completed
  - order.cancelled
订阅的事件:
  - payment.completed (更新订单状态)
核心实体:
  - Order
  - OrderItem
```

### 6. 支付插件

```yaml
插件名称: payment-plugin
职责: 支付渠道集成和支付流程
提供的能力:
  - 支付渠道接入
  - 支付创建
  - 支付回调处理
  - 退款处理
依赖的能力:
  - 订单查询（来自order-plugin）
发布的事件:
  - payment.created
  - payment.completed
  - payment.failed
  - refund.completed
订阅的事件:
  - order.created (发起支付)
核心实体:
  - Payment
  - Refund
  - PaymentChannel
```

### 7. 库存插件

```yaml
插件名称: inventory-plugin
职责: 库存管理和库存预警
提供的能力:
  - 库存查询
  - 库存扣减/回滚
  - 库存预警
依赖的能力: 无
发布的事件:
  - inventory.deducted
  - inventory.low_stock
订阅的事件:
  - order.created (预扣库存)
  - order.cancelled (回滚库存)
核心实体:
  - Inventory
  - InventoryLog
```

### 8. 通知插件

```yaml
插件名称: notification-plugin
职责: 消息通知发送
提供的能力:
  - 站内信
  - 邮件发送
  - 短信发送
  - 推送通知
依赖的能力:
  - 用户查询（来自user-plugin）
发布的事件: 无
订阅的事件:
  - order.created (通知商家)
  - order.shipped (通知用户)
  - payment.completed (通知用户)
核心实体:
  - Notification
  - NotificationTemplate
```

---

## 插件依赖关系图示例

```mermaid
graph TD
    subgraph 基础层
        A[存储插件]
        B[缓存插件]
        C[日志插件]
    end

    subgraph 核心层
        D[用户插件]
        E[商品插件]
        F[订单插件]
        G[库存插件]
    end

    subgraph 支撑层
        H[认证插件]
        I[权限插件]
        J[通知插件]
    end

    subgraph 扩展层
        K[支付插件]
        L[搜索插件]
    end

    H --> D
    I --> D
    F --> D
    F --> E
    F --> G
    K --> F
    J --> D
    F --> K
```

---

## 插件通信规范

### 同步通信（API调用）

适用于需要立即获取结果的场景：

```typescript
// 插件A调用插件B的服务
interface UserService {
  getUserById(id: string): Promise<User>;
  getUserList(query: UserQuery): Promise<User[]>;
}

// 通过依赖注入获取服务
class OrderService {
  constructor(private userService: UserService) {}

  async createOrder(userId: string, items: OrderItem[]) {
    const user = await this.userService.getUserById(userId);
    // ...
  }
}
```

### 异步通信（事件/消息）

适用于解耦和异步处理的场景：

```typescript
// 发布事件
eventBus.emit('order.created', {
  orderId: '123',
  userId: '456',
  items: [...]
});

// 订阅事件
eventBus.on('order.created', async (event) => {
  await notificationService.sendOrderNotification(event);
});
```

### 事件命名规范

```
{领域}.{动作}

示例:
- user.created
- user.updated
- order.paid
- payment.completed
- inventory.low_stock
```

---

## 插件清单模板

| 插件名称 | 职责 | 依赖 | 优先级 | 状态 |
|----------|------|------|--------|------|
| user-plugin | 用户管理 | - | P0 | 必须 |
| auth-plugin | 认证服务 | user-plugin | P0 | 必须 |
| permission-plugin | 权限控制 | user-plugin | P0 | 必须 |
| product-plugin | 商品管理 | - | P0 | 必须 |
| inventory-plugin | 库存管理 | - | P0 | 必须 |
| order-plugin | 订单管理 | user-plugin, product-plugin, inventory-plugin | P0 | 必须 |
| payment-plugin | 支付服务 | order-plugin | P1 | 必须 |
| notification-plugin | 通知服务 | user-plugin | P2 | 可选 |
| search-plugin | 搜索服务 | product-plugin | P2 | 可选 |

---

## 决策指南

### 何时拆分新插件？

1. 功能相对独立，有明确的业务边界
2. 可能需要独立部署或扩展
3. 有不同的开发周期或团队负责
4. 需要被多个其他插件复用

### 何时合并插件？

1. 插件间高度耦合，难以独立工作
2. 插件职责过小，管理成本高
3. 总是一起修改和部署

### 插件粒度如何把握？

**原则：** 按业务领域划分，而非技术层次

**合适粒度：**
- 一个插件对应一个业务领域
- 插件代码量适中（便于理解和维护）
- 插件数量适中（避免过度拆分）