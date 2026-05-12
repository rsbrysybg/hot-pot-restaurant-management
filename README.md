# 火锅店管理系统

## 项目简介
基于Java Swing开发的火锅店管理系统，用于管理火锅店订单、菜品、客户信息及相关业务数据，提供火锅店管理的各项功能。

## 技术栈
- Java
- Java Swing (GUI)
- JDBC
- MySQL 8.0

## 主要功能
- 订单管理（菜品订单、客户信息）
- 用户登录认证
- 数据的增删改查操作
- 店长界面管理

## 项目结构
```
火锅店管理系统/
└── HG/
    └── MISPoject第11周课堂例子/
        ├── src/
        │   └── misproject/
        │       ├── dao/          # 数据访问层
        │       │   ├── HGUserDao.java
        │       │   ├── JDBC.java
        │       │   ├── LoginUserDao.java
        │       │   └── UserDao.java
        │       ├── pojo/         # 实体类
        │       │   ├── HGUser.java
        │       │   ├── LoginUser.java
        │       │   └── User.java
        │       └── window/       # 界面层
        │           ├── HGEdit.java
        │           ├── Login.java
        │           ├── Main.java
        │           ├── MainHG.java
        │           ├── MyTable.java
        │           └── UserEdit.java
```

## 运行说明

### 环境要求
- JDK版本：JDK 8 或以上
- IDE：IntelliJ IDEA 或 Eclipse
- 数据库：MySQL 8.0

### 运行步骤
1. 克隆项目到本地
   ```bash
   git clone [仓库地址]
   ```

2. 使用IDE打开项目

3. 配置数据库连接
   - 创建数据库：根据实际需求创建
   - 导入SQL文件（如有）
   - 修改`JDBC.java`中的数据库连接信息（用户名、密码）

4. 运行主程序
   - 找到主类：`misproject.window.MainHG`
   - 运行主类

## 项目截图
[可添加项目运行截图，展示界面效果]

## 开发时间
2024年4月

## 作者
魏嘉良

## 许可证
MIT License
