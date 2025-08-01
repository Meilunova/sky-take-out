# 苍穹外卖 API 接口文档

## 📋 文档概述

**项目名称**: 苍穹外卖 (Sky Take Out)  
**API 版本**: 2.0  
**基础 URL**: http://localhost:8080  
**文档类型**: RESTful API  
**认证方式**: JWT Token

## 🔐 认证说明

### JWT Token 认证

- **Header 名称**: `token`
- **Token 格式**: `Bearer {jwt_token}`
- **获取方式**: 通过登录接口获取
- **有效期**: 2 小时 (7200000ms)

### 权限说明

- **管理端**: 需要 JWT Token 认证
- **用户端**: 微信小程序授权
- **公开接口**: 登录接口无需认证

## 📊 统一响应格式

### 成功响应

```json
{
  "code": 1,
  "msg": "success",
  "data": {
    // 具体数据
  }
}
```

### 失败响应

```json
{
  "code": 0,
  "msg": "错误信息",
  "data": null
}
```

### 分页响应

```json
{
  "code": 1,
  "msg": "success",
  "data": {
    "total": 100,
    "records": [
      // 数据列表
    ]
  }
}
```

## 🏢 管理端接口

### 1. 员工管理模块

#### 1.1 员工登录

**接口描述**: 管理端员工登录认证

**请求信息**:

- **URL**: `/admin/employee/login`
- **Method**: `POST`
- **Content-Type**: `application/json`

**请求参数**:

```json
{
  "username": "admin", // 用户名，必填
  "password": "123456" // 密码，必填
}
```

**参数说明**:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| username | String | 是 | 员工用户名 |
| password | String | 是 | 员工密码 |

**响应示例**:

```json
{
  "code": 1,
  "msg": "success",
  "data": {
    "id": 1,
    "userName": "admin",
    "name": "管理员",
    "token": "eyJhbGciOiJIUzI1NiJ9..."
  }
}
```

**响应参数说明**:
| 参数名 | 类型 | 说明 |
|--------|------|------|
| id | Long | 员工 ID |
| userName | String | 用户名 |
| name | String | 员工姓名 |
| token | String | JWT 令牌 |

**错误码**:

- `ACCOUNT_NOT_FOUND`: 账号不存在
- `PASSWORD_ERROR`: 密码错误
- `ACCOUNT_LOCKED`: 账号被锁定

#### 1.2 员工退出

**接口描述**: 管理端员工退出登录

**请求信息**:

- **URL**: `/admin/employee/logout`
- **Method**: `POST`
- **Headers**: `token: {jwt_token}`

**请求参数**: 无

**响应示例**:

```json
{
  "code": 1,
  "msg": "success",
  "data": null
}
```

## 🛠️ 数据传输对象 (DTO)

### EmployeeLoginDTO

```java
public class EmployeeLoginDTO {
    private String username;    // 用户名
    private String password;    // 密码
}
```

### EmployeeDTO

```java
public class EmployeeDTO {
    private Long id;           // 员工ID
    private String username;   // 用户名
    private String name;       // 姓名
    private String phone;      // 手机号
    private String sex;        // 性别
    private String idNumber;   // 身份证号
}
```

### EmployeePageQueryDTO

```java
public class EmployeePageQueryDTO {
    private String name;       // 员工姓名
    private int page;          // 页码
    private int pageSize;      // 每页记录数
}
```

## 📦 视图对象 (VO)

### EmployeeLoginVO

```java
public class EmployeeLoginVO {
    private Long id;           // 员工ID
    private String userName;   // 用户名
    private String name;       // 姓名
    private String token;      // JWT令牌
}
```

## 🗃️ 实体类 (Entity)

### Employee

```java
public class Employee {
    private Long id;                    // 主键
    private String username;            // 用户名
    private String name;                // 姓名
    private String password;            // 密码
    private String phone;               // 手机号
    private String sex;                 // 性别
    private String idNumber;            // 身份证号
    private Integer status;             // 状态 0:禁用 1:启用
    private LocalDateTime createTime;   // 创建时间
    private LocalDateTime updateTime;   // 更新时间
    private Long createUser;            // 创建人
    private Long updateUser;            // 修改人
}
```

### User

```java
public class User {
    private Long id;                    // 主键
    private String openid;              // 微信用户唯一标识
    private String name;                // 姓名
    private String phone;               // 手机号
    private String sex;                 // 性别 0:女 1:男
    private String idNumber;            // 身份证号
    private String avatar;              // 头像
    private LocalDateTime createTime;   // 注册时间
}
```

## 🔧 配置信息

### JWT 配置

```yaml
sky:
  jwt:
    admin-secret-key: itcast # 管理端密钥
    admin-ttl: 7200000 # 过期时间(毫秒)
    admin-token-name: token # 令牌名称
```

### 数据库配置

```yaml
spring:
  datasource:
    druid:
      driver-class-name: com.mysql.cj.jdbc.Driver
      url: jdbc:mysql://localhost:3306/sky_take_out
      username: root
      password: 123456
```

## 📝 接口调用示例

### 使用 curl 调用登录接口

```bash
curl -X POST http://localhost:8080/admin/employee/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "123456"
  }'
```

### 使用 JavaScript 调用

```javascript
// 登录
const login = async () => {
  const response = await fetch("/admin/employee/login", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      username: "admin",
      password: "123456",
    }),
  });

  const result = await response.json();
  if (result.code === 1) {
    // 保存token
    localStorage.setItem("token", result.data.token);
  }
};

// 带token的请求
const apiCall = async () => {
  const token = localStorage.getItem("token");
  const response = await fetch("/admin/employee/logout", {
    method: "POST",
    headers: {
      token: token,
    },
  });
};
```

## 🚨 错误处理

### 常见错误码

| 错误码 | 说明       | 解决方案            |
| ------ | ---------- | ------------------- |
| 401    | 未授权     | 检查 token 是否有效 |
| 403    | 禁止访问   | 检查权限            |
| 404    | 接口不存在 | 检查 URL 路径       |
| 500    | 服务器错误 | 查看服务器日志      |

### 业务异常

- `ACCOUNT_NOT_FOUND`: 账号不存在
- `PASSWORD_ERROR`: 密码错误
- `ACCOUNT_LOCKED`: 账号被锁定
- `LOGIN_FAILED`: 登录失败

## 🍽️ 菜品管理模块 (预期接口)

### 2.1 菜品分页查询

**接口描述**: 分页查询菜品信息

**请求信息**:

- **URL**: `/admin/dish/page`
- **Method**: `GET`
- **Headers**: `token: {jwt_token}`

**请求参数**:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| page | Integer | 是 | 页码，从 1 开始 |
| pageSize | Integer | 是 | 每页记录数 |
| name | String | 否 | 菜品名称 |
| categoryId | Long | 否 | 分类 ID |
| status | Integer | 否 | 状态 0:停售 1:起售 |

### 2.2 新增菜品

**接口描述**: 新增菜品信息

**请求信息**:

- **URL**: `/admin/dish`
- **Method**: `POST`
- **Headers**: `token: {jwt_token}`
- **Content-Type**: `application/json`

**请求参数**:

```json
{
  "name": "宫保鸡丁",
  "categoryId": 1,
  "price": 28.0,
  "image": "https://example.com/image.jpg",
  "description": "经典川菜",
  "status": 1,
  "flavors": [
    {
      "name": "辣度",
      "value": "['不辣','微辣','中辣','重辣']"
    }
  ]
}
```

## 🥘 套餐管理模块 (预期接口)

### 3.1 套餐分页查询

**接口描述**: 分页查询套餐信息

**请求信息**:

- **URL**: `/admin/setmeal/page`
- **Method**: `GET`
- **Headers**: `token: {jwt_token}`

**请求参数**:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| page | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页记录数 |
| name | String | 否 | 套餐名称 |
| categoryId | Long | 否 | 分类 ID |
| status | Integer | 否 | 状态 |

## 📋 分类管理模块 (预期接口)

### 4.1 分类分页查询

**接口描述**: 分页查询分类信息

**请求信息**:

- **URL**: `/admin/category/page`
- **Method**: `GET`
- **Headers**: `token: {jwt_token}`

**请求参数**:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| page | Integer | 是 | 页码 |
| pageSize | Integer | 是 | 每页记录数 |
| name | String | 否 | 分类名称 |
| type | Integer | 否 | 类型 1:菜品分类 2:套餐分类 |

## 📦 扩展数据传输对象

### CategoryDTO

```java
public class CategoryDTO {
    private Long id;           // 分类ID
    private Integer type;      // 类型 1:菜品分类 2:套餐分类
    private String name;       // 分类名称
    private Integer sort;      // 排序
}
```

### DishDTO

```java
public class DishDTO {
    private Long id;                    // 菜品ID
    private String name;                // 菜品名称
    private Long categoryId;            // 分类ID
    private BigDecimal price;           // 价格
    private String image;               // 图片
    private String description;         // 描述
    private Integer status;             // 状态 0:停售 1:起售
    private List<DishFlavor> flavors;   // 口味列表
}
```

### SetmealDTO

```java
public class SetmealDTO {
    private Long id;                        // 套餐ID
    private Long categoryId;                // 分类ID
    private String name;                    // 套餐名称
    private BigDecimal price;               // 价格
    private Integer status;                 // 状态
    private String description;             // 描述
    private String image;                   // 图片
    private List<SetmealDish> setmealDishes; // 套餐菜品关系
}
```

### OrdersDTO

```java
public class OrdersDTO {
    private Long id;                        // 订单ID
    private String number;                  // 订单号
    private Integer status;                 // 订单状态
    private Long userId;                    // 用户ID
    private Long addressBookId;             // 地址ID
    private LocalDateTime orderTime;        // 下单时间
    private LocalDateTime checkoutTime;     // 结账时间
    private Integer payMethod;              // 支付方式
    private BigDecimal amount;              // 实收金额
    private String remark;                  // 备注
    private String userName;                // 用户名
    private String phone;                   // 手机号
    private String address;                 // 地址
    private String consignee;               // 收货人
    private List<OrderDetail> orderDetails; // 订单明细
}
```

## 🗃️ 扩展实体类

### Category

```java
public class Category {
    private Long id;                    // 主键
    private Integer type;               // 类型 1:菜品分类 2:套餐分类
    private String name;                // 分类名称
    private Integer sort;               // 排序
    private Integer status;             // 状态 0:禁用 1:启用
    private LocalDateTime createTime;   // 创建时间
    private LocalDateTime updateTime;   // 更新时间
    private Long createUser;            // 创建人
    private Long updateUser;            // 修改人
}
```

### Dish

```java
public class Dish {
    private Long id;                    // 主键
    private String name;                // 菜品名称
    private Long categoryId;            // 分类ID
    private BigDecimal price;           // 价格
    private String image;               // 图片
    private String description;         // 描述
    private Integer status;             // 状态 0:停售 1:起售
    private LocalDateTime createTime;   // 创建时间
    private LocalDateTime updateTime;   // 更新时间
    private Long createUser;            // 创建人
    private Long updateUser;            // 修改人
}
```

### Orders

```java
public class Orders {
    private Long id;                            // 主键
    private String number;                      // 订单号
    private Integer status;                     // 订单状态
    private Long userId;                        // 用户ID
    private Long addressBookId;                 // 地址ID
    private LocalDateTime orderTime;            // 下单时间
    private LocalDateTime checkoutTime;         // 结账时间
    private Integer payMethod;                  // 支付方式
    private Integer payStatus;                  // 支付状态
    private BigDecimal amount;                  // 实收金额
    private String remark;                      // 备注
    private String userName;                    // 用户名
    private String phone;                       // 手机号
    private String address;                     // 地址
    private String consignee;                   // 收货人
    private String cancelReason;                // 取消原因
    private String rejectionReason;             // 拒绝原因
    private LocalDateTime cancelTime;           // 取消时间
    private LocalDateTime estimatedDeliveryTime; // 预计送达时间
    private Integer deliveryStatus;             // 配送状态
    private LocalDateTime deliveryTime;         // 送达时间
    private Integer packAmount;                 // 打包费
    private Integer tablewareNumber;            // 餐具数量
    private Integer tablewareStatus;            // 餐具状态
}
```

## 📊 业务状态码说明

### 订单状态

- `1`: 待付款
- `2`: 待派送
- `3`: 已派送
- `4`: 已完成
- `5`: 已取消

### 支付状态

- `0`: 未支付
- `1`: 已支付
- `2`: 退款

### 支付方式

- `1`: 微信支付
- `2`: 支付宝

### 菜品/套餐状态

- `0`: 停售
- `1`: 起售

### 员工状态

- `0`: 禁用
- `1`: 启用

---

_文档生成时间: 2025-08-01_
_API 版本: 2.0_
_在线文档: http://localhost:8080/doc.html_
