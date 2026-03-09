# 字段名称映射参考表

本文档提供常见字段名称的中英文映射关系，用于提高对比验证的匹配准确率。

## 1. 通用标识字段

### 主键字段

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| ID/编号 | id, ID, _id | 主键 |
| 主键 | id PK | 主键标识 |
| 唯一标识 | uuid, guid | UUID主键 |

### 外键字段

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 用户ID | user_id, userId, userIdFK | 用户外键 |
| 部门ID | department_id, dept_id, deptId | 部门外键 |
| 角色ID | role_id, roleId | 角色外键 |
| 机构ID | organization_id, org_id, orgId | 机构外键 |
| 客户ID | customer_id, cust_id | 客户外键 |
| 订单ID | order_id, orderId | 订单外键 |
| 产品ID | product_id, productId | 产品外键 |
| 父级ID | parent_id, parentId | 树形结构父键 |

### 唯一键字段

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 编码 | code UK, code_UK | 唯一编码 |
| 编号 | no UK, number UK | 唯一编号 |
| 用户名 | username UK | 用户名唯一 |
| 身份证号 | id_card UK, idCard UK, id_number UK | 身份证唯一 |

---

## 2. 时间日期字段

### 创建相关

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 创建时间 | created_at, create_time, createTime, createdAt | 创建时间戳 |
| 创建日期 | create_date, createDate, created_date | 创建日期 |
| 添加时间 | add_time, added_at | 添加时间 |
| 注册时间 | register_time, registered_at, registerTime | 注册时间 |
| 申请时间 | apply_at, apply_time, application_time | 申请时间 |

### 更新相关

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 更新时间 | updated_at, update_time, updateTime, updatedAt | 更新时间戳 |
| 修改时间 | modify_time, modified_at, modifyTime | 修改时间 |
| 编辑时间 | edit_time, edited_at | 编辑时间 |

### 删除相关

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 删除时间 | deleted_at, delete_time, deleteTime | 软删除时间 |
| 作废时间 | cancel_time, cancelled_at | 作废时间 |

### 业务时间

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 签署时间 | sign_at, sign_time, signed_at | 合同签署 |
| 发布时间 | publish_at, publish_time, published_at | 公告发布 |
| 处理时间 | processed_at, process_time | 订单处理 |
| 审核时间 | audit_at, audit_time, audited_at | 审核时间 |
| 入职时间 | entry_date, hire_date, onboard_date | 入职日期 |
| 登录时间 | login_at, last_login_at, login_time | 登录时间 |

---

## 3. 用户信息字段

### 基本信息

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 姓名 | name, real_name, realName, nick_name | 用户姓名 |
| 用户名 | username, user_name, userName, account | 登录用户名 |
| 昵称 | nickname, nick_name, displayName | 显示名称 |
| 账号 | account, account_no | 账号 |
| 密码 | password, password_hash, pwd | 密码或哈希 |

### 联系方式

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 手机号 | phone, mobile, phone_number, mobilePhone | 手机号 |
| 电话 | telephone, tel, phone | 固定电话 |
| 邮箱 | email, email_address, emailAddress | 电子邮箱 |
| 地址 | address, addr | 地址 |
| 详细地址 | detail_address, full_address, addressDetail | 详细地址 |

### 地址字段

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 省 | province, province_code, provinceName | 省份 |
| 市 | city, city_code, cityName | 城市 |
| 区/县 | district, county, area, districtName | 区县 |
| 镇 | town, town_code, township | 镇 |
| 村 | village, village_code | 村 |

---

## 4. 状态类型字段

### 状态字段

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 状态 | status, state, statusCode | 通用状态 |
| 审核状态 | audit_status, auditStatus, review_status | 审核状态 |
| 审核结果 | audit_result, auditResult | 审核结果 |
| 订单状态 | order_status, orderStatus | 订单状态 |
| 支付状态 | pay_status, payment_status, payStatus | 支付状态 |

### 类型字段

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 类型 | type, type_code, category | 通用类型 |
| 记录类型 | record_type, recordType | 记录分类 |
| 预警类型 | warning_type, warningType | 预警分类 |
| 机构类型 | org_type, organization_type, institutionType | 机构分类 |

---

## 5. 数值金额字段

### 金额字段

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 金额 | amount, money, price | 金额 |
| 申请金额 | apply_amount, applyAmount, application_amount | 申请金额 |
| 批准金额 | approved_amount, approveAmount, approval_amount | 批准金额 |
| 总金额 | total_amount, totalAmount, total | 总金额 |
| 余额 | balance, remaining_amount | 余额 |

### 数量字段

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 数量 | quantity, qty, count, num | 数量 |
| 成员数量 | member_count, memberCount | 成员数 |
| 贷款笔数 | loan_count, loanCount | 贷款笔数 |

### 利率期限

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 利率 | rate, interest_rate, interestRate | 利率 |
| 最低利率 | min_rate, minRate, min_interest_rate | 利率下限 |
| 最高利率 | max_rate, maxRate, max_interest_rate | 利率上限 |
| 期限 | term, period, duration | 期限 |
| 最短期限 | min_term, minTerm | 期限下限 |
| 最长期限 | max_term, maxTerm | 期限上限 |

---

## 6. 文本描述字段

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 名称 | name, title | 名称/标题 |
| 标题 | title, subject, heading | 标题 |
| 描述 | description, desc, summary | 描述 |
| 内容 | content, body, text | 内容 |
| 备注 | remark, memo, note, comment | 备注 |
| 原因 | reason, cause | 原因 |
| 说明 | description, explain, note | 说明 |

---

## 7. 特殊字段

### JSON字段

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 权限列表 | permissions, permission_list | JSON权限 |
| 负责区域 | responsible_region, responsibleRegion | JSON区域 |
| 操作详情 | detail, operation_detail | JSON详情 |
| 目标角色 | target_roles, targetRoles | JSON角色 |
| 目标部门 | target_departments, targetDepartments | JSON部门 |

### 链接字段

| 中文名 | 英文名变体 | 说明 |
|--------|------------|------|
| 链接 | url, link, href | URL链接 |
| 签署链接 | sign_url, signUrl | 签署链接 |
| 图片 | image, image_url, img, avatar | 图片链接 |

---

## 8. 同义词扩展

以下词汇在对比时应视为相同含义：

### 用户相关
- 用户 = User = 会员 = Member
- 客户 = Customer = Client
- 管理员 = Admin = Administrator

### 订单相关
- 订单 = Order = 订单信息
- 申请 = Application = Apply = 申请单
- 合同 = Contract = 协议 = Agreement

### 机构相关
- 机构 = Organization = Institution
- 部门 = Department = Dept
- 角色 = Role = 角色

### 时间相关
- 时间 = Time = 日期 = Date
- 创建 = 新增 = 添加
- 更新 = 修改 = 编辑
- 删除 = 作废 = 取消

---

## 9. 类型映射

### 数据类型对照

| 需求文档类型 | 生成类型 | 说明 |
|--------------|----------|------|
| 整数 | int, integer, bigint | 整型 |
| 长整型 | bigint, long | 长整型 |
| 字符串 | string, varchar, char | 字符串 |
| 文本 | text, longtext | 长文本 |
| 小数 | decimal, double, float | 浮点数 |
| 日期 | date | 日期 |
| 时间 | datetime, timestamp | 时间戳 |
| 布尔 | boolean, bool, tinyint | 布尔值 |

### 类型兼容性

以下类型变更应视为兼容，不标记为差异：

| 需求类型 | 生成类型 | 兼容性 |
|----------|----------|--------|
| int | bigint | 向上兼容 |
| varchar(N) | string | 兼容 |
| char | string | 兼容 |
| timestamp | datetime | 兼容 |