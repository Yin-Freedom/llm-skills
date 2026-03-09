# API接口文档模板

> 本模板采用**渐进式指导**风格，帮助你系统地设计 RESTful API 接口。

## 目录

1. [设计方法论](#1-设计方法论)
2. [模块化接口设计](#2-模块化接口设计)
3. [通用规范](#3-通用规范)
4. [OpenAPI模板](#4-openapi模板)

---

## 1. 设计方法论

### 1.1 为什么需要系统化的接口设计

API 接口是前后端协作的契约。良好的接口设计能：
- **减少沟通成本**：清晰的文档让开发者快速理解
- **提高开发效率**：规范的格式便于代码生成和自动化测试
- **降低维护成本**：一致的命名和结构易于扩展

### 1.2 功能点分析方法

> **核心理念**：先理解业务，再设计接口

设计 API 接口时，按以下步骤分析：

```
Step 1: 识别实体 → 从 ER 图中提取核心数据实体
Step 2: 分析操作 → 确定每个实体需要的 CRUD 操作
Step 3: 识别流程 → 发现业务流程中的特殊操作
Step 4: 定义接口 → 规划 HTTP 方法和路径
Step 5: 设计数据 → 编写请求体和响应体
```

#### Step 1: 识别实体

从 ER 图中识别实体，按模块分组：

| 模块 | 实体 |
|------|------|
| 用户权限 | User, Role, Department, ServiceOrganization, FA |
| 客户管理 | Customer, FamilyMember, Guarantor, CustomerCreditRecord, Blacklist |
| 贷款管理 | LoanApplication, LoanParameter, LoanParameterOption, ElectronicContract, DebtPackage, RiskWarning, CollectionRecord |
| 金融机构 | FinancialInstitution, FinancialProduct |
| 内容管理 | Announcement, ContentCategory, Content |
| 系统支撑 | OperationLog, PaymentOrder |

#### Step 2: 分析操作

对每个实体，分析需要的操作类型：

| 操作类型 | HTTP方法 | 说明 |
|----------|----------|------|
| 创建 (Create) | POST | 新增一条记录 |
| 列表查询 (List) | GET | 分页查询多条记录 |
| 详情查询 (Detail) | GET | 查询单条记录详情 |
| 更新 (Update) | PUT/PATCH | 修改记录内容 |
| 删除 (Delete) | DELETE | 删除记录 |
| 业务操作 (Action) | POST | 特殊业务逻辑（如审批、发布） |

#### Step 3: 识别业务流程

从需求中识别核心业务流程，这些流程往往需要特殊的接口：

```
贷款申请流程：
  申请提交 → 待分配 → 初审 → 尽调 → 复审 → 授信 → 放款
                              ↓
                            拒绝
```

每个流程节点可能对应一个业务操作接口。

#### Step 4: 定义接口

遵循 RESTful 命名规范：

```
# 标准 CRUD
POST   /{resources}           # 创建
GET    /{resources}           # 列表
GET    /{resources}/{id}      # 详情
PUT    /{resources}/{id}      # 更新
DELETE /{resources}/{id}      # 删除

# 业务操作
POST   /{resources}/{id}/{action}  # 执行操作
```

#### Step 5: 设计数据结构

**请求体设计原则**：
- 使用 `snake_case` 命名
- 明确标记必填字段
- 提供字段验证规则

**响应体设计原则**：
- 统一的三段式结构：`code`, `message`, `data`
- 分页响应包含 `pagination` 元数据
- 时间格式统一使用 ISO 8601

---

## 2. 模块化接口设计

> 本节按业务模块组织接口，每个模块包含：功能点分析 → 接口清单 → 详细设计

---

### 2.1 用户权限模块

**实体清单**：User, Role, Department, ServiceOrganization, FA

#### 2.1.1 功能点分析

| 功能 | 实体 | 操作类型 | 说明 |
|------|------|----------|------|
| 用户登录 | User | 认证 | 获取访问令牌 |
| 用户登出 | User | 认证 | 使令牌失效 |
| 用户管理 | User | CRUD | 后台用户的增删改查 |
| 角色管理 | Role | CRUD | 角色的增删改查 |
| 部门管理 | Department | CRUD | 部门的增删改查 |
| 机构管理 | ServiceOrganization | CRUD | 服务机构的增删改查 |
| FA管理 | FA | CRUD | 贷款合作商的增删改查 |
| 权限验证 | Role | 业务 | 验证用户权限 |

#### 2.1.2 接口清单

```
# 认证接口
POST   /auth/login                    # 用户登录
POST   /auth/logout                   # 用户登出
POST   /auth/refresh                  # 刷新令牌
GET    /auth/me                       # 当前用户信息

# 用户管理
GET    /users                         # 用户列表
POST   /users                         # 创建用户
GET    /users/{id}                    # 用户详情
PUT    /users/{id}                    # 更新用户
DELETE /users/{id}                    # 删除用户
PUT    /users/{id}/password           # 修改密码
PUT    /users/{id}/status             # 启用/禁用用户

# 角色管理
GET    /roles                         # 角色列表
POST   /roles                         # 创建角色
GET    /roles/{id}                    # 角色详情
PUT    /roles/{id}                    # 更新角色
DELETE /roles/{id}                    # 删除角色

# 部门管理
GET    /departments                   # 部门列表
POST   /departments                   # 创建部门
GET    /departments/{id}              # 部门详情
PUT    /departments/{id}              # 更新部门
DELETE /departments/{id}              # 删除部门

# 服务机构管理
GET    /organizations                 # 机构列表
POST   /organizations                 # 创建机构
GET    /organizations/{id}            # 机构详情
PUT    /organizations/{id}            # 更新机构
DELETE /organizations/{id}            # 删除机构

# FA（贷款合作商）管理
GET    /fa                            # FA列表
POST   /fa                            # 创建FA
GET    /fa/{id}                       # FA详情
PUT    /fa/{id}                       # 更新FA
DELETE /fa/{id}                       # 删除FA
PUT    /fa/{id}/status                # 启用/禁用FA
```

#### 2.1.3 接口详细设计

##### POST /auth/login - 用户登录

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 | 验证规则 |
|--------|------|------|------|------|----------|
| username | body | string | 是 | 用户名/邮箱/手机号 | 非空 |
| password | body | string | 是 | 密码 | 6-20字符 |
| remember_me | body | boolean | 否 | 记住登录 | 默认 false |

**请求示例**
```json
{
  "username": "admin@example.com",
  "password": "password123",
  "remember_me": true
}
```

**响应参数**

| 参数名 | 类型 | 说明 |
|--------|------|------|
| access_token | string | 访问令牌 |
| refresh_token | string | 刷新令牌 |
| expires_in | int | 过期时间（秒） |
| user_info | object | 用户基本信息 |

**响应示例**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "expires_in": 7200,
    "user_info": {
      "id": 1,
      "username": "admin",
      "name": "管理员",
      "email": "admin@example.com",
      "role": {
        "id": 1,
        "name": "超级管理员"
      },
      "department": {
        "id": 1,
        "name": "技术部"
      },
      "organization": {
        "id": 1,
        "name": "总公司"
      }
    }
  }
}
```

---

##### GET /users - 用户列表

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| keyword | query | string | 否 | 搜索关键词（用户名/姓名/手机号/邮箱） |
| status | query | int | 否 | 状态筛选：0禁用 1正常 |
| role_id | query | int | 否 | 角色ID筛选 |
| department_id | query | int | 否 | 部门ID筛选 |
| organization_id | query | int | 否 | 机构ID筛选 |
| page | query | int | 否 | 页码，默认1 |
| page_size | query | int | 否 | 每页数量，默认20，最大100 |
| sort_by | query | string | 否 | 排序字段 |
| sort_order | query | string | 否 | 排序方向：asc/desc |

**响应示例**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "username": "admin",
        "name": "管理员",
        "phone": "13800138000",
        "email": "admin@example.com",
        "status": 1,
        "role": {
          "id": 1,
          "name": "超级管理员"
        },
        "department": {
          "id": 1,
          "name": "技术部"
        },
        "organization": {
          "id": 1,
          "name": "总公司"
        },
        "created_at": "2024-01-01T00:00:00Z",
        "last_login_at": "2024-01-15T08:30:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total": 100,
      "total_pages": 5
    }
  }
}
```

---

##### POST /users - 创建用户

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 | 验证规则 |
|--------|------|------|------|------|----------|
| username | body | string | 是 | 用户名 | 4-20字符，唯一 |
| name | body | string | 是 | 姓名 | 2-20字符 |
| phone | body | string | 是 | 手机号 | 11位手机号格式 |
| email | body | string | 是 | 邮箱 | 邮箱格式，唯一 |
| password | body | string | 是 | 密码 | 6-20字符 |
| role_id | body | int | 是 | 角色ID | 关联已存在角色 |
| department_id | body | int | 是 | 部门ID | 关联已存在部门 |
| organization_id | body | int | 是 | 机构ID | 关联已存在机构 |

**请求示例**
```json
{
  "username": "zhangsan",
  "name": "张三",
  "phone": "13900139000",
  "email": "zhangsan@example.com",
  "password": "password123",
  "role_id": 2,
  "department_id": 1,
  "organization_id": 1
}
```

**响应示例**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 10,
    "username": "zhangsan",
    "name": "张三",
    "phone": "13900139000",
    "email": "zhangsan@example.com"
  }
}
```

---

##### POST /fa - 创建FA（贷款合作商）

> FA 是一线业务人员，需要详细地址信息用于客户对接

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 | 验证规则 |
|--------|------|------|------|------|----------|
| username | body | string | 是 | 用户名 | 唯一 |
| name | body | string | 是 | 姓名 | |
| phone | body | string | 是 | 手机号 | 手机号格式 |
| email | body | string | 是 | 邮箱 | 邮箱格式 |
| organization_id | body | int | 是 | 所属机构ID | 不能为空 |
| department_id | body | int | 是 | 所属部门ID | 不能为空 |
| role_id | body | int | 是 | 所属角色ID | 不能为空 |
| province | body | string | 是 | 省 | 五级联动 |
| city | body | string | 是 | 市 | |
| district | body | string | 是 | 区 | |
| town | body | string | 否 | 镇 | |
| village | body | string | 否 | 村 | |
| detail_address | body | string | 否 | 详细地址 | |

**请求示例**
```json
{
  "username": "fa001",
  "name": "李四",
  "phone": "13800138001",
  "email": "lisi@example.com",
  "organization_id": 1,
  "department_id": 2,
  "role_id": 3,
  "province": "浙江省",
  "city": "杭州市",
  "district": "西湖区",
  "town": "转塘街道",
  "village": "龙坞村",
  "detail_address": "XX路XX号"
}
```

---

### 2.2 客户管理模块

**实体清单**：Customer, FamilyMember, Guarantor, CustomerCreditRecord, Blacklist

#### 2.2.1 功能点分析

| 功能 | 实体 | 操作类型 | 说明 |
|------|------|----------|------|
| 客户管理 | Customer | CRUD | 客户基本信息管理 |
| 家庭成员 | FamilyMember | CRUD | 关联客户，记录家庭成员信息 |
| 担保人管理 | Guarantor | CRUD | 关联客户，记录担保人信息 |
| 信用记录 | CustomerCreditRecord | 只读 | 系统生成，仅查询 |
| 黑名单管理 | Blacklist | CRUD | 拉黑/取消拉黑客户 |
| 客户搜索 | Customer | 查询 | 多条件筛选查询 |

#### 2.2.2 接口清单

```
# 客户管理
GET    /customers                     # 客户列表
POST   /customers                     # 创建客户
GET    /customers/{id}                # 客户详情
PUT    /customers/{id}                # 更新客户
DELETE /customers/{id}                # 删除客户

# 家庭成员（嵌套在客户下）
GET    /customers/{id}/family-members     # 客户家庭成员列表
POST   /customers/{id}/family-members     # 添加家庭成员
PUT    /family-members/{id}               # 更新家庭成员
DELETE /family-members/{id}               # 删除家庭成员

# 担保人（嵌套在客户下）
GET    /customers/{id}/guarantors         # 客户担保人列表
POST   /customers/{id}/guarantors         # 添加担保人
PUT    /guarantors/{id}                   # 更新担保人
DELETE /guarantors/{id}                   # 删除担保人

# 信用记录
GET    /customers/{id}/credit-records     # 客户信用记录

# 黑名单
GET    /blacklist                     # 黑名单列表
POST   /blacklist                     # 拉黑客户
PUT    /blacklist/{id}                # 取消拉黑
GET    /blacklist/check               # 检查是否在黑名单
```

#### 2.2.3 接口详细设计

##### GET /customers - 客户列表

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| keyword | query | string | 否 | 搜索关键词（姓名/手机号/身份证） |
| id_card | query | string | 否 | 身份证号精确查询 |
| status | query | int | 否 | 状态：0正常 1黑名单 |
| min_credit_score | query | int | 否 | 最低信用分 |
| max_credit_score | query | int | 否 | 最高信用分 |
| province | query | string | 否 | 省份筛选 |
| city | query | string | 否 | 城市筛选 |
| page | query | int | 否 | 页码 |
| page_size | query | int | 否 | 每页数量 |

**响应示例**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "name": "王五",
        "phone": "13700137000",
        "id_card": "330102199001011234",
        "gender": "男",
        "education": "本科",
        "marital_status": "已婚",
        "birthday": "1990-01-01",
        "company": "XX合作社",
        "position": "负责人",
        "credit_score": 85,
        "status": 0,
        "province": "浙江省",
        "city": "杭州市",
        "district": "西湖区",
        "created_at": "2024-01-01T00:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total": 500,
      "total_pages": 25
    }
  }
}
```

---

##### POST /customers - 创建客户

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 | 验证规则 |
|--------|------|------|------|------|----------|
| name | body | string | 是 | 客户姓名 | |
| phone | body | string | 是 | 联系电话 | 手机号格式 |
| id_card | body | string | 是 | 身份证号 | 18位，唯一 |
| gender | body | string | 是 | 性别 | 男/女 |
| birthday | body | string | 是 | 出生日期 | YYYY-MM-DD |
| has_foreign_nationality | body | int | 否 | 是否取得外国国籍 | 0否 1是，默认0 |
| education | body | string | 否 | 学历 | |
| marital_status | body | string | 否 | 婚姻状况 | |
| company | body | string | 否 | 工作单位 | |
| position | body | string | 否 | 职务 | |
| native_place | body | string | 否 | 籍贯 | |
| province | body | string | 否 | 现居住省 | |
| city | body | string | 否 | 现居住市 | |
| district | body | string | 否 | 现居住区 | |
| address | body | string | 否 | 现居住详细地址 | |

**请求示例**
```json
{
  "name": "王五",
  "phone": "13700137000",
  "id_card": "330102199001011234",
  "gender": "男",
  "birthday": "1990-01-01",
  "education": "本科",
  "marital_status": "已婚",
  "company": "XX合作社",
  "position": "负责人",
  "native_place": "浙江省杭州市",
  "province": "浙江省",
  "city": "杭州市",
  "district": "西湖区",
  "address": "XX路XX号"
}
```

---

##### POST /blacklist - 拉黑客户

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| customer_id | body | int | 是 | 客户ID |
| reason | body | string | 是 | 拉黑原因 |

**请求示例**
```json
{
  "customer_id": 1,
  "reason": "多次逾期未还款"
}
```

**响应示例**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 1,
    "customer_id": 1,
    "customer_name": "王五",
    "reason": "多次逾期未还款",
    "status": 0,
    "created_at": "2024-01-15T10:00:00Z"
  }
}
```

---

### 2.3 贷款管理模块

**实体清单**：LoanApplication, LoanParameter, LoanParameterOption, ElectronicContract, DebtPackage, RiskWarning, CollectionRecord

> **核心业务流程**：贷款申请是本系统的核心实体，涉及完整的审批流程

```
申请 → 分配FA → 初审 → 尽调 → 复审 → 授信 → 放款
                           ↓
                         拒绝
```

#### 2.3.1 功能点分析

| 功能 | 实体 | 操作类型 | 说明 |
|------|------|----------|------|
| 贷款申请 | LoanApplication | 创建 | 客户提交贷款申请 |
| 申请列表 | LoanApplication | 查询 | 多条件筛选查询 |
| 分配FA | LoanApplication | 业务操作 | 将申请分配给FA处理 |
| 初审 | LoanApplication | 业务操作 | FA进行初步审核 |
| 尽调 | LoanApplication | 业务操作 | 尽职调研，现场核实 |
| 复审 | LoanApplication | 业务操作 | 复审人员复核 |
| 授信 | LoanApplication | 业务操作 | 确定授信额度和利率 |
| 放款 | LoanApplication | 业务操作 | 资金发放 |
| 拒绝 | LoanApplication | 业务操作 | 任意环节拒绝申请 |
| 贷款参数 | LoanParameter | CRUD | 贷款参数配置 |
| 参数选项 | LoanParameterOption | CRUD | 参数属性选项 |
| 电子合同 | ElectronicContract | 上传 | 上传合同文件 |
| 债权包 | DebtPackage | CRUD | 打包债权 |
| 风险预警 | RiskWarning | 查询/处理 | 逾期风险预警 |
| 催收记录 | CollectionRecord | CRUD | 催收跟进记录 |

#### 2.3.2 接口清单

```
# 贷款申请
GET    /loans                         # 贷款申请列表
POST   /loans                         # 创建贷款申请
GET    /loans/{id}                    # 贷款详情
PUT    /loans/{id}                    # 更新贷款信息

# 贷款流程操作
POST   /loans/{id}/assign             # 分配FA
POST   /loans/{id}/first-audit        # 初审
POST   /loans/{id}/due-diligence      # 尽调
POST   /loans/{id}/review             # 复审
POST   /loans/{id}/credit             # 授信
POST   /loans/{id}/disburse           # 放款
POST   /loans/{id}/reject             # 拒绝

# 贷款参数配置
GET    /loan-parameters               # 参数列表
POST   /loan-parameters               # 创建参数
GET    /loan-parameters/{id}          # 参数详情（含选项）
PUT    /loan-parameters/{id}          # 更新参数
DELETE /loan-parameters/{id}          # 删除参数
POST   /loan-parameters/{id}/options  # 添加参数选项
DELETE /loan-parameter-options/{id}   # 删除参数选项

# 电子合同
GET    /loans/{id}/contract           # 获取合同
POST   /loans/{id}/contract           # 上传合同

# 债权包
GET    /debt-packages                 # 债权包列表
POST   /debt-packages                 # 创建债权包
GET    /debt-packages/{id}            # 债权包详情
PUT    /debt-packages/{id}            # 更新债权包
DELETE /debt-packages/{id}            # 删除债权包
POST   /debt-packages/{id}/loans      # 添加贷款到债权包
DELETE /debt-packages/{id}/loans/{loan_id}  # 从债权包移除贷款

# 风险预警
GET    /risk-warnings                 # 风险预警列表
GET    /risk-warnings/{id}            # 预警详情
PUT    /risk-warnings/{id}            # 处理预警

# 催收记录
GET    /loans/{id}/collections        # 催收记录列表
POST   /loans/{id}/collections        # 添加催收记录
GET    /collections/{id}              # 催收记录详情
PUT    /collections/{id}              # 更新催收记录
```

#### 2.3.3 接口详细设计

##### GET /loans - 贷款申请列表

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| keyword | query | string | 否 | 搜索关键词（申请编号/客户姓名/手机号） |
| status | query | int | 否 | 状态：0待分配 1初审中 2尽调中 3复审中 4授信中 5已放款 6已拒绝 |
| customer_id | query | int | 否 | 客户ID |
| fa_id | query | int | 否 | FA ID |
| product_id | query | int | 否 | 金融产品ID |
| institution_id | query | int | 否 | 金融机构ID |
| min_amount | query | decimal | 否 | 最小申请金额 |
| max_amount | query | decimal | 否 | 最大申请金额 |
| apply_start_date | query | string | 否 | 申请开始日期 |
| apply_end_date | query | string | 否 | 申请结束日期 |
| page | query | int | 否 | 页码 |
| page_size | query | int | 否 | 每页数量 |

**响应示例**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "apply_no": "DK2024010001",
        "customer": {
          "id": 1,
          "name": "王五",
          "phone": "13700137000",
          "id_card": "330102199001011234"
        },
        "fa": {
          "id": 1,
          "name": "李四",
          "phone": "13800138001"
        },
        "product": {
          "id": 1,
          "name": "农户贷",
          "institution_name": "XX银行"
        },
        "apply_amount": 50000.00,
        "approved_amount": null,
        "rate": null,
        "term": 12,
        "status": 1,
        "status_text": "初审中",
        "apply_at": "2024-01-10T09:00:00Z",
        "created_at": "2024-01-10T09:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total": 200,
      "total_pages": 10
    }
  }
}
```

---

##### POST /loans - 创建贷款申请

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| customer_id | body | int | 是 | 客户ID |
| product_id | body | int | 是 | 金融产品ID |
| institution_id | body | int | 是 | 金融机构ID |
| apply_amount | body | decimal | 是 | 申请金额 |
| term | body | int | 是 | 期限（月） |
| land_area | body | string | 否 | 自有土地 |
| work_years | body | string | 否 | 从业年限 |
| loan_purpose | body | string | 否 | 贷款用途 |

**请求示例**
```json
{
  "customer_id": 1,
  "product_id": 1,
  "institution_id": 1,
  "apply_amount": 50000.00,
  "term": 12,
  "land_area": "10亩",
  "work_years": "5年",
  "loan_purpose": "购买农资"
}
```

**响应示例**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 100,
    "apply_no": "DK2024010100",
    "customer_id": 1,
    "status": 0,
    "status_text": "待分配",
    "apply_at": "2024-01-15T10:30:00Z"
  }
}
```

---

##### POST /loans/{id}/assign - 分配FA

> 将贷款申请分配给指定的FA处理

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| fa_id | body | int | 是 | FA ID |

**请求示例**
```json
{
  "fa_id": 5
}
```

**响应示例**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 100,
    "status": 1,
    "status_text": "初审中",
    "fa": {
      "id": 5,
      "name": "张三",
      "phone": "13900139000"
    },
    "assigned_at": "2024-01-15T11:00:00Z"
  }
}
```

---

##### POST /loans/{id}/first-audit - 初审

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| result | body | int | 是 | 审核结果：1通过 2拒绝 |
| opinion | body | string | 否 | 初审意见 |
| reject_reason | body | string | 条件必填 | 拒绝原因（result=2时必填） |

**请求示例**
```json
{
  "result": 1,
  "opinion": "资料齐全，符合贷款条件"
}
```

**响应示例**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 100,
    "status": 2,
    "status_text": "尽调中",
    "first_audit_at": "2024-01-16T09:00:00Z",
    "first_audit_by": 1,
    "first_audit_opinion": "资料齐全，符合贷款条件"
  }
}
```

---

##### POST /loans/{id}/credit - 授信

> 授信是贷款流程的最后审批环节，确定最终额度、利率

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| approved_amount | body | decimal | 是 | 批准金额 |
| rate | body | decimal | 是 | 年化利率（%） |
| term | body | int | 是 | 批准期限（月） |
| opinion | body | string | 否 | 授信意见 |

**请求示例**
```json
{
  "approved_amount": 45000.00,
  "rate": 6.5,
  "term": 12,
  "opinion": "综合评估后批准额度45000元"
}
```

**响应示例**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 100,
    "status": 4,
    "status_text": "授信中",
    "approved_amount": 45000.00,
    "rate": 6.5,
    "term": 12,
    "credit_at": "2024-01-20T14:00:00Z"
  }
}
```

---

##### POST /loans/{id}/contract - 上传电子合同

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| contract_files | body | array | 是 | 合同文件URL列表 |

**请求示例**
```json
{
  "contract_files": [
    "https://cdn.example.com/contracts/2024/01/contract_001.pdf",
    "https://cdn.example.com/contracts/2024/01/contract_002.pdf"
  ]
}
```

---

##### POST /collections - 添加催收记录

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| loan_id | body | int | 是 | 贷款ID |
| collection_time | body | datetime | 是 | 催收时间 |
| result | body | string | 是 | 催收结果 |
| order_no | body | string | 否 | 催收订单号（关联XX平台） |
| remark | body | string | 否 | 备注 |

**请求示例**
```json
{
  "loan_id": 100,
  "collection_time": "2024-02-15T10:00:00Z",
  "result": "已联系，承诺下周还款",
  "order_no": "CS2024020001",
  "remark": "客户表示资金周转困难"
}
```

---

### 2.4 金融机构模块

**实体清单**：FinancialInstitution, FinancialProduct

#### 2.4.1 功能点分析

| 功能 | 实体 | 操作类型 | 说明 |
|------|------|----------|------|
| 机构管理 | FinancialInstitution | CRUD | 金融机构信息管理 |
| 产品管理 | FinancialProduct | CRUD | 金融产品管理 |
| 产品上下架 | FinancialProduct | 状态更新 | 上架/下架产品 |

#### 2.4.2 接口清单

```
# 金融机构
GET    /institutions                  # 机构列表
POST   /institutions                  # 创建机构
GET    /institutions/{id}             # 机构详情
PUT    /institutions/{id}             # 更新机构
DELETE /institutions/{id}             # 删除机构
PUT    /institutions/{id}/status      # 启用/禁用机构

# 金融产品
GET    /products                      # 产品列表
POST   /products                      # 创建产品
GET    /products/{id}                 # 产品详情
PUT    /products/{id}                 # 更新产品
DELETE /products/{id}                 # 删除产品
PUT    /products/{id}/status          # 上架/下架产品
GET    /institutions/{id}/products    # 机构下的产品列表
```

#### 2.4.3 接口详细设计

##### POST /products - 创建金融产品

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| institution_id | body | int | 是 | 金融机构ID |
| code | body | string | 是 | 产品编号 |
| name | body | string | 是 | 产品名称 |
| company | body | string | 是 | 贷款公司 |
| online_payment | body | int | 否 | XX平台线上支付：0否 1是 |
| is_special_use | body | int | 否 | 是否专款专用：0否 1是 |
| is_cycle_credit | body | int | 否 | 是否循环授信：0否 1是 |
| fund_cost | body | decimal | 否 | 资金成本（%） |
| is_collection_service | body | int | 否 | 是否提供催收服务：0否 1是 |
| is_review_service | body | int | 否 | 是否提供贷后审查：0否 1是 |
| min_amount | body | decimal | 是 | 最低贷款额度 |
| max_amount | body | decimal | 是 | 最高贷款额度 |
| min_term | body | int | 是 | 最短期限（月） |
| max_term | body | int | 是 | 最长期限（月） |
| repayment_method | body | string | 是 | 还款方式（多选） |
| rate | body | decimal | 是 | 年化利率（%） |
| apply_condition | body | string | 否 | 申请条件 |
| required_material | body | string | 否 | 所需资料 |
| credit_fields | body | object | 否 | 设置授信字段 |

**请求示例**
```json
{
  "institution_id": 1,
  "code": "PROD001",
  "name": "农户贷",
  "company": "XX银行",
  "online_payment": 1,
  "is_special_use": 1,
  "is_cycle_credit": 0,
  "fund_cost": 4.5,
  "is_collection_service": 1,
  "is_review_service": 0,
  "min_amount": 10000,
  "max_amount": 100000,
  "min_term": 6,
  "max_term": 24,
  "repayment_method": "等额本息,先息后本",
  "rate": 6.5,
  "apply_condition": "具有完全民事行为能力，有稳定收入来源",
  "required_material": "身份证、户口本、收入证明",
  "credit_fields": {
    "required": ["name", "id_card", "phone"],
    "optional": ["company", "position"]
  }
}
```

---

### 2.5 内容管理模块

**实体清单**：Announcement, ContentCategory, Content

#### 2.5.1 功能点分析

| 功能 | 实体 | 操作类型 | 说明 |
|------|------|----------|------|
| 公告管理 | Announcement | CRUD | 系统公告发布 |
| 分类管理 | ContentCategory | CRUD | 内容分类管理 |
| 内容管理 | Content | CRUD | 内容发布管理 |
| 发布操作 | Announcement/Content | 业务操作 | 发布/取消发布 |

#### 2.5.2 接口清单

```
# 公告管理
GET    /announcements                 # 公告列表
POST   /announcements                 # 创建公告
GET    /announcements/{id}            # 公告详情
PUT    /announcements/{id}            # 更新公告
DELETE /announcements/{id}            # 删除公告
POST   /announcements/{id}/publish    # 发布公告

# 内容分类
GET    /content-categories            # 分类列表
POST   /content-categories            # 创建分类
GET    /content-categories/{id}       # 分类详情
PUT    /content-categories/{id}       # 更新分类
DELETE /content-categories/{id}       # 删除分类

# 内容管理
GET    /contents                      # 内容列表
POST   /contents                      # 创建内容
GET    /contents/{id}                 # 内容详情
PUT    /contents/{id}                 # 更新内容
DELETE /contents/{id}                 # 删除内容
POST   /contents/{id}/publish         # 发布内容
```

#### 2.5.3 接口详细设计

##### POST /announcements - 创建公告

> 公告支持按角色、部门、机构定向发布

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| title | body | string | 是 | 标题 |
| content | body | string | 是 | 内容 |
| target_roles | body | array | 否 | 目标角色ID列表 |
| target_departments | body | array | 否 | 目标部门ID列表 |
| target_organizations | body | array | 否 | 目标机构ID列表 |

**请求示例**
```json
{
  "title": "系统升级通知",
  "content": "系统将于本周六凌晨2:00-6:00进行升级维护...",
  "target_roles": [1, 2, 3],
  "target_departments": [1],
  "target_organizations": []
}
```

---

### 2.6 系统支撑模块

**实体清单**：OperationLog, PaymentOrder

#### 2.6.1 功能点分析

| 功能 | 实体 | 操作类型 | 说明 |
|------|------|----------|------|
| 操作日志 | OperationLog | 只读 | 系统自动记录，仅查询 |
| 支付订单 | PaymentOrder | 查询/处理 | 货款支付订单管理 |

#### 2.6.2 接口清单

```
# 操作日志
GET    /operation-logs                # 操作日志列表
GET    /operation-logs/{id}           # 日志详情

# 支付订单
GET    /payment-orders                # 支付订单列表
GET    /payment-orders/{id}           # 订单详情
PUT    /payment-orders/{id}/process   # 处理订单
```

#### 2.6.3 接口详细设计

##### GET /operation-logs - 操作日志列表

**请求参数**

| 参数名 | 位置 | 类型 | 必填 | 说明 |
|--------|------|------|------|------|
| user_id | query | int | 否 | 操作者ID |
| user_name | query | string | 否 | 操作者姓名 |
| module | query | string | 否 | 模块名称 |
| operation | query | string | 否 | 操作行为 |
| start_time | query | datetime | 否 | 开始时间 |
| end_time | query | datetime | 否 | 结束时间 |
| page | query | int | 否 | 页码 |
| page_size | query | int | 否 | 每页数量 |

**响应示例**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "user_id": 1,
        "user_name": "管理员",
        "operation_time": "2024-01-15T10:30:00Z",
        "ip_address": "192.168.1.100",
        "operation": "创建用户",
        "module": "用户管理",
        "detail": {
          "target_id": 10,
          "target_name": "张三",
          "changes": {
            "username": "zhangsan",
            "email": "zhangsan@example.com"
          }
        }
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total": 1000,
      "total_pages": 50
    }
  }
}
```

---

## 3. 通用规范

### 3.1 请求规范

#### 3.1.1 请求头

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| Content-Type | string | 是 | application/json |
| Authorization | string | 是 | Bearer {token} |
| Accept-Language | string | 否 | 语言，默认 zh-CN |
| X-Request-ID | string | 否 | 请求追踪ID |

#### 3.1.2 分页参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| page | int | 否 | 页码，默认 1 |
| page_size | int | 否 | 每页数量，默认 20，最大 100 |

#### 3.1.3 排序参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| sort_by | string | 否 | 排序字段 |
| sort_order | string | 否 | 排序方向：asc/desc，默认 desc |

#### 3.1.4 时间参数格式

- 日期：`YYYY-MM-DD`（如 `2024-01-15`）
- 日期时间：`YYYY-MM-DDTHH:mm:ssZ`（如 `2024-01-15T10:30:00Z`）

### 3.2 响应规范

#### 3.2.1 成功响应

```json
{
  "code": 0,
  "message": "success",
  "data": {
    // 业务数据
  }
}
```

#### 3.2.2 分页响应

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "list": [],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total": 100,
      "total_pages": 5
    }
  }
}
```

#### 3.2.3 错误响应

```json
{
  "code": 40001,
  "message": "参数验证失败",
  "data": {
    "errors": [
      {
        "field": "phone",
        "message": "手机号格式不正确"
      }
    ]
  }
}
```

### 3.3 HTTP 状态码

| 状态码 | 说明 |
|--------|------|
| 200 | 成功 |
| 201 | 创建成功 |
| 204 | 删除成功（无返回体） |
| 400 | 请求参数错误 |
| 401 | 未授权（未登录或 Token 失效） |
| 403 | 禁止访问（无权限） |
| 404 | 资源不存在 |
| 422 | 业务逻辑错误 |
| 500 | 服务器内部错误 |

### 3.4 错误码

#### 通用错误码 (40xxx)

| 错误码 | 说明 |
|--------|------|
| 40000 | 请求错误 |
| 40001 | 参数验证失败 |
| 40002 | 请求频率超限 |
| 40003 | 请求签名错误 |

#### 认证错误码 (41xxx)

| 错误码 | 说明 |
|--------|------|
| 41001 | 未登录或 Token 失效 |
| 41002 | 账号或密码错误 |
| 41003 | 账号被禁用 |
| 41004 | 验证码错误 |

#### 业务错误码 (42xxx)

| 错误码 | 说明 |
|--------|------|
| 42001 | 资源不存在 |
| 42002 | 资源已存在 |
| 42003 | 操作不允许 |
| 42004 | 客户在黑名单中 |
| 42005 | 贷款状态不允许此操作 |
| 42006 | 额度超限 |
| 42007 | 产品已下架 |

#### 系统错误码 (50xxx)

| 错误码 | 说明 |
|--------|------|
| 50000 | 服务器内部错误 |
| 50001 | 数据库错误 |
| 50002 | 第三方服务错误 |

---

## 4. OpenAPI模板

以下提供 OpenAPI 3.0 规范的 YAML 模板，可直接用于 Swagger UI 渲染或代码生成。

```yaml
openapi: 3.0.0
info:
  title: ELOS在线信贷系统 API
  description: |
    ELOS在线信贷系统 RESTful API 接口文档。

    ## 认证方式
    所有接口需要在请求头中携带 Bearer Token：
    ```
    Authorization: Bearer {access_token}
    ```

    ## 响应格式
    所有响应采用统一格式：
    ```json
    {
      "code": 0,
      "message": "success",
      "data": { ... }
    }
    ```
  version: 1.0.0
  contact:
    name: API 支持
    email: api@example.com

servers:
  - url: https://api.example.com/api/v1
    description: 生产环境
  - url: https://api-dev.example.com/api/v1
    description: 测试环境

tags:
  - name: auth
    description: 认证相关接口
  - name: users
    description: 用户管理接口
  - name: roles
    description: 角色管理接口
  - name: departments
    description: 部门管理接口
  - name: organizations
    description: 服务机构管理接口
  - name: fa
    description: 贷款合作商管理接口
  - name: customers
    description: 客户管理接口
  - name: loans
    description: 贷款申请接口
  - name: institutions
    description: 金融机构管理接口
  - name: products
    description: 金融产品管理接口
  - name: announcements
    description: 公告管理接口
  - name: contents
    description: 内容管理接口
  - name: logs
    description: 操作日志接口

paths:
  # ==================== 认证接口 ====================
  /auth/login:
    post:
      tags:
        - auth
      summary: 用户登录
      description: 用户登录，获取访问令牌
      operationId: login
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LoginRequest'
            example:
              username: admin@example.com
              password: password123
              remember_me: true
      responses:
        '200':
          description: 登录成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LoginResponse'
        '401':
          description: 认证失败
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'

  /auth/logout:
    post:
      tags:
        - auth
      summary: 用户登出
      operationId: logout
      responses:
        '200':
          description: 登出成功

  /auth/refresh:
    post:
      tags:
        - auth
      summary: 刷新令牌
      operationId: refreshToken
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - refresh_token
              properties:
                refresh_token:
                  type: string
      responses:
        '200':
          description: 刷新成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LoginResponse'

  /auth/me:
    get:
      tags:
        - auth
      summary: 当前用户信息
      operationId: getCurrentUser
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserResponse'

  # ==================== 用户管理 ====================
  /users:
    get:
      tags:
        - users
      summary: 用户列表
      operationId: getUsers
      parameters:
        - $ref: '#/components/parameters/keywordParam'
        - name: status
          in: query
          description: 状态筛选
          schema:
            type: integer
            enum: [0, 1]
        - name: role_id
          in: query
          description: 角色ID
          schema:
            type: integer
        - name: department_id
          in: query
          description: 部门ID
          schema:
            type: integer
        - name: organization_id
          in: query
          description: 机构ID
          schema:
            type: integer
        - $ref: '#/components/parameters/pageParam'
        - $ref: '#/components/parameters/pageSizeParam'
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserListResponse'
    post:
      tags:
        - users
      summary: 创建用户
      operationId: createUser
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
      responses:
        '201':
          description: 创建成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserResponse'

  /users/{id}:
    parameters:
      - $ref: '#/components/parameters/idParam'
    get:
      tags:
        - users
      summary: 用户详情
      operationId: getUser
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserResponse'
        '404':
          description: 用户不存在
    put:
      tags:
        - users
      summary: 更新用户
      operationId: updateUser
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateUserRequest'
      responses:
        '200':
          description: 更新成功
    delete:
      tags:
        - users
      summary: 删除用户
      operationId: deleteUser
      responses:
        '204':
          description: 删除成功

  # ==================== 客户管理 ====================
  /customers:
    get:
      tags:
        - customers
      summary: 客户列表
      operationId: getCustomers
      parameters:
        - $ref: '#/components/parameters/keywordParam'
        - name: id_card
          in: query
          description: 身份证号
          schema:
            type: string
        - name: status
          in: query
          description: 状态
          schema:
            type: integer
            enum: [0, 1]
        - $ref: '#/components/parameters/pageParam'
        - $ref: '#/components/parameters/pageSizeParam'
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/CustomerListResponse'
    post:
      tags:
        - customers
      summary: 创建客户
      operationId: createCustomer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateCustomerRequest'
      responses:
        '201':
          description: 创建成功

  /customers/{id}:
    parameters:
      - $ref: '#/components/parameters/idParam'
    get:
      tags:
        - customers
      summary: 客户详情
      operationId: getCustomer
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/CustomerResponse'
    put:
      tags:
        - customers
      summary: 更新客户
      operationId: updateCustomer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateCustomerRequest'
      responses:
        '200':
          description: 更新成功

  # ==================== 贷款申请 ====================
  /loans:
    get:
      tags:
        - loans
      summary: 贷款申请列表
      operationId: getLoans
      parameters:
        - $ref: '#/components/parameters/keywordParam'
        - name: status
          in: query
          description: 状态
          schema:
            type: integer
            enum: [0, 1, 2, 3, 4, 5, 6]
        - name: customer_id
          in: query
          schema:
            type: integer
        - name: fa_id
          in: query
          schema:
            type: integer
        - name: product_id
          in: query
          schema:
            type: integer
        - name: institution_id
          in: query
          schema:
            type: integer
        - $ref: '#/components/parameters/pageParam'
        - $ref: '#/components/parameters/pageSizeParam'
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LoanListResponse'
    post:
      tags:
        - loans
      summary: 创建贷款申请
      operationId: createLoan
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateLoanRequest'
      responses:
        '201':
          description: 创建成功

  /loans/{id}/assign:
    post:
      tags:
        - loans
      summary: 分配FA
      operationId: assignLoan
      parameters:
        - $ref: '#/components/parameters/idParam'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - fa_id
              properties:
                fa_id:
                  type: integer
      responses:
        '200':
          description: 分配成功

  /loans/{id}/first-audit:
    post:
      tags:
        - loans
      summary: 初审
      operationId: firstAuditLoan
      parameters:
        - $ref: '#/components/parameters/idParam'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AuditRequest'
      responses:
        '200':
          description: 审核成功

  /loans/{id}/due-diligence:
    post:
      tags:
        - loans
      summary: 尽调
      operationId: dueDiligenceLoan
      parameters:
        - $ref: '#/components/parameters/idParam'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AuditRequest'
      responses:
        '200':
          description: 尽调成功

  /loans/{id}/review:
    post:
      tags:
        - loans
      summary: 复审
      operationId: reviewLoan
      parameters:
        - $ref: '#/components/parameters/idParam'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AuditRequest'
      responses:
        '200':
          description: 复审成功

  /loans/{id}/credit:
    post:
      tags:
        - loans
      summary: 授信
      operationId: creditLoan
      parameters:
        - $ref: '#/components/parameters/idParam'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreditRequest'
      responses:
        '200':
          description: 授信成功

  /loans/{id}/reject:
    post:
      tags:
        - loans
      summary: 拒绝
      operationId: rejectLoan
      parameters:
        - $ref: '#/components/parameters/idParam'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - reject_reason
              properties:
                reject_reason:
                  type: string
                  description: 拒绝原因
      responses:
        '200':
          description: 拒绝成功

  # ==================== 金融机构 ====================
  /institutions:
    get:
      tags:
        - institutions
      summary: 机构列表
      operationId: getInstitutions
      responses:
        '200':
          description: 成功
    post:
      tags:
        - institutions
      summary: 创建机构
      operationId: createInstitution
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateInstitutionRequest'
      responses:
        '201':
          description: 创建成功

  # ==================== 金融产品 ====================
  /products:
    get:
      tags:
        - products
      summary: 产品列表
      operationId: getProducts
      responses:
        '200':
          description: 成功
    post:
      tags:
        - products
      summary: 创建产品
      operationId: createProduct
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateProductRequest'
      responses:
        '201':
          description: 创建成功

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  parameters:
    idParam:
      name: id
      in: path
      required: true
      description: 资源ID
      schema:
        type: integer
    keywordParam:
      name: keyword
      in: query
      description: 搜索关键词
      schema:
        type: string
    pageParam:
      name: page
      in: query
      description: 页码
      schema:
        type: integer
        default: 1
    pageSizeParam:
      name: page_size
      in: query
      description: 每页数量
      schema:
        type: integer
        default: 20
        maximum: 100

  schemas:
    # ========== 通用响应 ==========
    Pagination:
      type: object
      properties:
        page:
          type: integer
        page_size:
          type: integer
        total:
          type: integer
        total_pages:
          type: integer

    ErrorResponse:
      type: object
      properties:
        code:
          type: integer
          example: 40001
        message:
          type: string
          example: 参数验证失败
        data:
          type: object
          nullable: true

    # ========== 用户相关 ==========
    LoginRequest:
      type: object
      required:
        - username
        - password
      properties:
        username:
          type: string
          description: 用户名/邮箱/手机号
        password:
          type: string
          format: password
        remember_me:
          type: boolean
          default: false

    LoginResponse:
      type: object
      properties:
        code:
          type: integer
          example: 0
        message:
          type: string
          example: success
        data:
          type: object
          properties:
            access_token:
              type: string
            refresh_token:
              type: string
            expires_in:
              type: integer
            user_info:
              $ref: '#/components/schemas/User'

    User:
      type: object
      properties:
        id:
          type: integer
        username:
          type: string
        name:
          type: string
        phone:
          type: string
        email:
          type: string
          format: email
        status:
          type: integer
          enum: [0, 1]
        role:
          $ref: '#/components/schemas/Role'
        department:
          $ref: '#/components/schemas/Department'
        organization:
          $ref: '#/components/schemas/Organization'
        created_at:
          type: string
          format: date-time
        last_login_at:
          type: string
          format: date-time

    UserResponse:
      type: object
      properties:
        code:
          type: integer
        message:
          type: string
        data:
          $ref: '#/components/schemas/User'

    UserListResponse:
      type: object
      properties:
        code:
          type: integer
        message:
          type: string
        data:
          type: object
          properties:
            list:
              type: array
              items:
                $ref: '#/components/schemas/User'
            pagination:
              $ref: '#/components/schemas/Pagination'

    CreateUserRequest:
      type: object
      required:
        - username
        - name
        - phone
        - email
        - password
        - role_id
        - department_id
        - organization_id
      properties:
        username:
          type: string
          minLength: 4
          maxLength: 20
        name:
          type: string
        phone:
          type: string
        email:
          type: string
          format: email
        password:
          type: string
          format: password
          minLength: 6
          maxLength: 20
        role_id:
          type: integer
        department_id:
          type: integer
        organization_id:
          type: integer

    UpdateUserRequest:
      type: object
      properties:
        name:
          type: string
        phone:
          type: string
        email:
          type: string
          format: email
        status:
          type: integer
          enum: [0, 1]

    Role:
      type: object
      properties:
        id:
          type: integer
        name:
          type: string
        description:
          type: string

    Department:
      type: object
      properties:
        id:
          type: integer
        code:
          type: string
        name:
          type: string

    Organization:
      type: object
      properties:
        id:
          type: integer
        code:
          type: string
        name:
          type: string
        type:
          type: string

    # ========== 客户相关 ==========
    Customer:
      type: object
      properties:
        id:
          type: integer
        name:
          type: string
        phone:
          type: string
        id_card:
          type: string
        gender:
          type: string
        birthday:
          type: string
          format: date
        education:
          type: string
        marital_status:
          type: string
        company:
          type: string
        position:
          type: string
        credit_score:
          type: integer
        status:
          type: integer
          enum: [0, 1]
        province:
          type: string
        city:
          type: string
        district:
          type: string
        created_at:
          type: string
          format: date-time

    CustomerResponse:
      type: object
      properties:
        code:
          type: integer
        message:
          type: string
        data:
          $ref: '#/components/schemas/Customer'

    CustomerListResponse:
      type: object
      properties:
        code:
          type: integer
        message:
          type: string
        data:
          type: object
          properties:
            list:
              type: array
              items:
                $ref: '#/components/schemas/Customer'
            pagination:
              $ref: '#/components/schemas/Pagination'

    CreateCustomerRequest:
      type: object
      required:
        - name
        - phone
        - id_card
        - gender
        - birthday
      properties:
        name:
          type: string
        phone:
          type: string
        id_card:
          type: string
        gender:
          type: string
          enum: [男, 女]
        birthday:
          type: string
          format: date
        education:
          type: string
        marital_status:
          type: string
        company:
          type: string
        position:
          type: string
        native_place:
          type: string
        province:
          type: string
        city:
          type: string
        district:
          type: string
        address:
          type: string

    UpdateCustomerRequest:
      type: object
      properties:
        name:
          type: string
        phone:
          type: string
        education:
          type: string
        marital_status:
          type: string
        company:
          type: string
        position:
          type: string
        province:
          type: string
        city:
          type: string
        district:
          type: string
        address:
          type: string

    # ========== 贷款相关 ==========
    Loan:
      type: object
      properties:
        id:
          type: integer
        apply_no:
          type: string
        customer:
          $ref: '#/components/schemas/Customer'
        fa:
          $ref: '#/components/schemas/User'
        product:
          $ref: '#/components/schemas/Product'
        apply_amount:
          type: number
        approved_amount:
          type: number
          nullable: true
        rate:
          type: number
          nullable: true
        term:
          type: integer
        status:
          type: integer
          enum: [0, 1, 2, 3, 4, 5, 6]
        status_text:
          type: string
        apply_at:
          type: string
          format: date-time
        created_at:
          type: string
          format: date-time

    LoanListResponse:
      type: object
      properties:
        code:
          type: integer
        message:
          type: string
        data:
          type: object
          properties:
            list:
              type: array
              items:
                $ref: '#/components/schemas/Loan'
            pagination:
              $ref: '#/components/schemas/Pagination'

    CreateLoanRequest:
      type: object
      required:
        - customer_id
        - product_id
        - institution_id
        - apply_amount
        - term
      properties:
        customer_id:
          type: integer
        product_id:
          type: integer
        institution_id:
          type: integer
        apply_amount:
          type: number
        term:
          type: integer
        land_area:
          type: string
        work_years:
          type: string
        loan_purpose:
          type: string

    AuditRequest:
      type: object
      required:
        - result
      properties:
        result:
          type: integer
          enum: [1, 2]
          description: 1通过 2拒绝
        opinion:
          type: string
        reject_reason:
          type: string

    CreditRequest:
      type: object
      required:
        - approved_amount
        - rate
        - term
      properties:
        approved_amount:
          type: number
        rate:
          type: number
        term:
          type: integer
        opinion:
          type: string

    # ========== 金融机构/产品 ==========
    Product:
      type: object
      properties:
        id:
          type: integer
        code:
          type: string
        name:
          type: string
        institution_name:
          type: string
        min_amount:
          type: number
        max_amount:
          type: number
        min_term:
          type: integer
        max_term:
          type: integer
        rate:
          type: number
        status:
          type: integer

    CreateInstitutionRequest:
      type: object
      required:
        - code
        - name
        - contact_person
        - contact_phone
      properties:
        code:
          type: string
        name:
          type: string
        contact_person:
          type: string
        contact_phone:
          type: string
        remark:
          type: string

    CreateProductRequest:
      type: object
      required:
        - institution_id
        - code
        - name
        - company
        - min_amount
        - max_amount
        - min_term
        - max_term
        - repayment_method
        - rate
      properties:
        institution_id:
          type: integer
        code:
          type: string
        name:
          type: string
        company:
          type: string
        online_payment:
          type: integer
          enum: [0, 1]
        is_special_use:
          type: integer
          enum: [0, 1]
        is_cycle_credit:
          type: integer
          enum: [0, 1]
        fund_cost:
          type: number
        is_collection_service:
          type: integer
          enum: [0, 1]
        is_review_service:
          type: integer
          enum: [0, 1]
        min_amount:
          type: number
        max_amount:
          type: number
        min_term:
          type: integer
        max_term:
          type: integer
        repayment_method:
          type: string
        rate:
          type: number
        apply_condition:
          type: string
        required_material:
          type: string
        credit_fields:
          type: object

security:
  - bearerAuth: []
```

---

## 附录

### A. 设计原则速查表

| 原则 | 说明 |
|------|------|
| RESTful 命名 | 资源用名词复数，操作用动词 |
| HTTP 方法语义 | GET查询、POST创建、PUT更新、DELETE删除 |
| 版本控制 | URL路径版本 `/api/v1/` |
| 响应统一 | code + message + data 三段式 |
| 错误细分 | 业务错误返回 200 + code，HTTP 错误用状态码 |
| 分页标准 | list + pagination 结构 |
| 时间格式 | ISO 8601 格式 |

### B. 常见问题

**Q: 批量操作如何设计？**

A: 使用 POST 请求，请求体包含 ID 数组：
```json
POST /users/batch-delete
{
  "ids": [1, 2, 3]
}
```

**Q: 复杂查询如何设计？**

A: 使用 POST 请求 + 请求体：
```
POST /loans/search
{
  "filters": {...},
  "sort": {...},
  "page": 1,
  "page_size": 20
}
```

**Q: 文件上传如何设计？**

A: 先上传文件获取 URL，再提交业务请求：
```
1. POST /files/upload → 返回 file_url
2. POST /contracts { "file_url": "..." }
```