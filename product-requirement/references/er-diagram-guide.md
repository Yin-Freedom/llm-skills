# Mermaid ER图绘制指南

本文档介绍如何使用Mermaid语法绘制实体关系(ER)图。

## 基础语法

### 实体定义

```
erDiagram
    ENTITY_NAME {
        type attribute_name KEY
        type attribute_name
    }
```

### 属性类型

| 类型 | 说明 | 示例 |
|------|------|------|
| `bigint` | 长整型 | ID字段 |
| `int` | 整型 | 数量、状态 |
| `string` | 字符串 | 名称、描述 |
| `text` | 长文本 | 文章内容 |
| `decimal` | 精确小数 | 金额 |
| `float` | 浮点数 | 百分比 |
| `boolean` | 布尔值 | 是否标记 |
| `datetime` | 日期时间 | 创建时间 |
| `date` | 日期 | 出生日期 |
| `json` | JSON对象 | 扩展字段 |

### 键标识

| 标识 | 说明 |
|------|------|
| `PK` | 主键 (Primary Key) |
| `FK` | 外键 (Foreign Key) |
| `UK` | 唯一键 (Unique Key) |

## 关系语法

### 关系类型符号

| 符号 | 含义 | 示例 |
|------|------|------|
| `\|\|--\|\|` | 一对一 | 用户-用户详情 |
| `\|\|--o{` | 一对多 | 用户-订单 |
| `}o--o{` | 多对多 | 学生-课程 |
| `\|\|--o\|` | 一对零或一 | 员工-部门经理 |

### 关系语法详解

```
ENTITY_A ||--o{ ENTITY_B : "关系描述"
```

- `||` 表示"一个"
- `o{` 表示"多个（圆圈表示可选）"
- `}|` 表示"多个（必选）"

## 完整示例

### 电商系统ER图

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER {
        bigint id PK
        string username UK
        string email UK
        string password_hash
        string phone
        int status "0:禁用 1:正常"
        datetime created_at
        datetime updated_at
    }

    USER ||--o{ ADDRESS : has
    ADDRESS {
        bigint id PK
        bigint user_id FK
        string receiver_name
        string phone
        string province
        string city
        string district
        string detail_address
        boolean is_default
    }

    ORDER ||--|{ ORDER_ITEM : contains
    ORDER {
        bigint id PK
        string order_no UK
        bigint user_id FK
        bigint address_id FK
        decimal total_amount
        decimal discount_amount
        decimal pay_amount
        int status "0:待支付 1:已支付 2:已发货 3:已完成 4:已取消"
        datetime paid_at
        datetime shipped_at
        datetime created_at
    }

    ORDER_ITEM }|--|| PRODUCT : includes
    ORDER_ITEM {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        string product_name
        string sku_name
        int quantity
        decimal unit_price
        decimal total_price
    }

    PRODUCT ||--o{ SKU : has
    PRODUCT {
        bigint id PK
        string name
        string description
        bigint category_id FK
        decimal price
        int stock
        string main_image
        int status "0:下架 1:上架"
        datetime created_at
    }

    SKU {
        bigint id PK
        bigint product_id FK
        string name
        string spec_values "JSON格式"
        decimal price
        int stock
        string image
    }

    PRODUCT }o--|| CATEGORY : belongs_to
    CATEGORY {
        bigint id PK
        string name
        bigint parent_id FK
        int sort_order
    }

    CART ||--o{ CART_ITEM : contains
    CART {
        bigint id PK
        bigint user_id FK
        datetime created_at
    }

    CART_ITEM {
        bigint id PK
        bigint cart_id FK
        bigint product_id FK
        bigint sku_id FK
        int quantity
    }
```

### 博客系统ER图

```mermaid
erDiagram
    USER ||--o{ POST : writes
    USER {
        bigint id PK
        string username UK
        string email UK
        string password_hash
        string avatar_url
        string bio
        datetime created_at
    }

    USER ||--o{ COMMENT : writes
    POST ||--o{ COMMENT : has
    POST {
        bigint id PK
        string title
        string slug UK
        text content
        bigint author_id FK
        int status "0:草稿 1:发布"
        int view_count
        datetime published_at
        datetime created_at
    }

    COMMENT {
        bigint id PK
        bigint post_id FK
        bigint author_id FK
        bigint parent_id FK "回复的评论ID"
        text content
        int status "0:待审核 1:已发布"
        datetime created_at
    }

    POST }o--o{ TAG : has
    TAG {
        bigint id PK
        string name UK
        string slug UK
        int post_count
    }

    POST_TAG {
        bigint id PK
        bigint post_id FK
        bigint tag_id FK
    }
```

## 最佳实践

### 1. 命名规范
- 实体名使用大写蛇形：`USER`, `ORDER_ITEM`
- 属性名使用小写蛇形：`created_at`, `user_id`
- 保持命名一致性

### 2. 完整性
- 每个实体必须有主键（通常是`id`）
- 包含`created_at`和`updated_at`时间戳
- 外键关系明确标注

### 3. 可读性
- 添加属性注释说明状态值含义
- 相关实体放在一起
- 使用有意义的关系描述

### 4. 关系处理
- 一对多：外键放在"多"的一方
- 多对多：创建中间关联表
- 一对一：可合并或在"子"表加外键

## 常见模式

### 树形结构
```
CATEGORY ||--o{ CATEGORY : "parent-child"
```

### 软删除
```
deleted_at datetime "NULL表示未删除"
```

### 审计字段
```
created_by bigint FK
updated_by bigint FK
created_at datetime
updated_at datetime
```

### 状态枚举
```
status int "0:待处理 1:处理中 2:已完成 3:已取消"
```