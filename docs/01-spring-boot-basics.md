# 第一阶段：Spring Boot 企业开发基础

**预计时间**：2周  
**当前状态**：待开始

---

## 学习目标

掌握 Spring Boot 核心能力：

- [ ] Spring IOC 容器原理
- [ ] Bean 生命周期管理
- [ ] AOP 切面编程
- [ ] 自动配置机制
- [ ] Starter 机制
- [ ] Spring MVC 请求处理流程

---

## 知识点清单

### 1. Spring IOC

| 知识点 | 说明 | 掌握程度 |
|--------|------|----------|
| IOC 容器 | BeanFactory vs ApplicationContext | 理解原理 |
| Bean 注册 | @Component, @Service, @Repository, @Configuration | 熟练使用 |
| 依赖注入 | @Autowired, @Resource, @Qualifier | 熟练使用 |
| Bean 作用域 | singleton, prototype, request, session | 理解 |

### 2. Bean 生命周期

```
实例化 → 属性赋值 → 初始化 → 使用 → 销毁

关键接口：
- BeanNameAware
- BeanFactoryAware
- ApplicationContextAware
- InitializingBean / @PostConstruct
- DisposableBean / @PreDestroy
```

### 3. AOP

| 概念 | 说明 |
|------|------|
| 切面 (Aspect) | 横切关注点的模块化 |
| 连接点 (JoinPoint) | 程序执行的特定点 |
| 切点 (Pointcut) | 匹配连接点的表达式 |
| 通知 (Advice) | 切面在特定连接点执行的动作 |

### 4. 自动配置

```
@SpringBootApplication
    ├── @SpringBootConfiguration
    ├── @EnableAutoConfiguration
    └── @ComponentScan

自动配置原理：
1. @EnableAutoConfiguration
2. META-INF/spring.factories
3. 条件注解 @Conditional
```

---

## 实战任务

### 任务1：项目初始化

**目标**：创建 Spring Boot 项目骨架

**要求**：
1. 使用 Maven 创建项目
2. 配置 pom.xml 依赖
3. 创建启动类
4. 配置 application.yml

**pom.xml 依赖**：

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.5.15</version>
</parent>

<dependencies>
    <!-- Spring Boot Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    
    <!-- MyBatis-Plus -->
    <dependency>
        <groupId>com.baomidou</groupId>
        <artifactId>mybatis-plus-boot-starter</artifactId>
        <version>3.5.3.1</version>
    </dependency>
    
    <!-- PostgreSQL -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>
    
    <!-- Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
    
    <!-- 参数校验 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
</dependencies>
```

---

### 任务2：统一响应封装

**目标**：实现统一 API 响应格式

**文件**：`src/main/java/com/mall/common/result/Result.java`

```java
// 要求实现
public class Result<T> {
    private Integer code;      // 状态码
    private String message;    // 消息
    private T data;            // 数据
    
    // 静态方法
    public static <T> Result<T> success(T data);
    public static <T> Result<T> fail(String message);
    public static <T> Result<T> fail(Integer code, String message);
}
```

**文件**：`src/main/java/com/mall/common/result/ResultCode.java`

```java
// 要求定义状态码枚举
public enum ResultCode {
    SUCCESS(200, "成功"),
    FAIL(500, "失败"),
    PARAM_ERROR(400, "参数错误"),
    NOT_FOUND(404, "未找到"),
    UNAUTHORIZED(401, "未授权"),
    FORBIDDEN(403, "禁止访问");
    
    private Integer code;
    private String message;
}
```

---

### 任务3：全局异常处理

**目标**：统一处理异常，不暴露内部错误

**文件**：`src/main/java/com/mall/common/exception/BusinessException.java`

```java
// 自定义业务异常
public class BusinessException extends RuntimeException {
    private Integer code;
    private String message;
}
```

**文件**：`src/main/java/com/mall/common/exception/GlobalExceptionHandler.java`

```java
// 要求处理以下异常
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    // 业务异常
    @ExceptionHandler(BusinessException.class)
    public Result<?> handleBusinessException(BusinessException e);
    
    // 参数校验异常
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Result<?> handleValidException(MethodArgumentNotValidException e);
    
    // 未知异常
    @ExceptionHandler(Exception.class)
    public Result<?> handleException(Exception e);
}
```

---

### 任务4：用户模块

**目标**：实现用户 CRUD

#### 4.1 用户实体

**文件**：`src/main/java/com/mall/module/user/entity/User.java`

```java
@Data
@TableName("mall_user")
public class User {
    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    
    @NotBlank(message = "用户名不能为空")
    private String username;
    
    private String password;
    
    private String nickname;
    
    @Pattern(regexp = "^1[3-9]\\d{9}$", message = "手机号格式不正确")
    private String phone;
    
    private String email;
    
    private String avatar;
    
    private Integer status;
    
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;
    
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;
}
```

#### 4.2 DTO 对象

**文件**：`src/main/java/com/mall/module/user/dto/UserRegisterDTO.java`

```java
@Data
public class UserRegisterDTO {
    @NotBlank(message = "用户名不能为空")
    @Size(min = 4, max = 20, message = "用户名长度4-20位")
    private String username;
    
    @NotBlank(message = "密码不能为空")
    @Size(min = 6, max = 20, message = "密码长度6-20位")
    private String password;
    
    @NotBlank(message = "确认密码不能为空")
    private String confirmPassword;
    
    @NotBlank(message = "手机号不能为空")
    @Pattern(regexp = "^1[3-9]\\d{9}$", message = "手机号格式不正确")
    private String phone;
}
```

**文件**：`src/main/java/com/mall/module/user/dto/UserLoginDTO.java`

```java
@Data
public class UserLoginDTO {
    @NotBlank(message = "用户名不能为空")
    private String username;
    
    @NotBlank(message = "密码不能为空")
    private String password;
}
```

#### 4.3 Mapper

**文件**：`src/main/java/com/mall/module/user/mapper/UserMapper.java`

```java
@Mapper
public interface UserMapper extends BaseMapper<User> {
    // 继承 BaseMapper 获得基础 CRUD 能力
}
```

#### 4.4 Service

**文件**：`src/main/java/com/mall/module/user/service/UserService.java`

```java
public interface UserService {
    /**
     * 用户注册
     */
    void register(UserRegisterDTO dto);
    
    /**
     * 用户登录
     */
    String login(UserLoginDTO dto);
    
    /**
     * 根据ID获取用户信息
     */
    UserVO getUserById(Long id);
    
    /**
     * 更新用户信息
     */
    void updateUser(UserUpdateDTO dto);
}
```

**文件**：`src/main/java/com/mall/module/user/service/impl/UserServiceImpl.java`

```java
@Service
@Slf4j
public class UserServiceImpl implements UserService {
    
    @Autowired
    private UserMapper userMapper;
    
    @Override
    public void register(UserRegisterDTO dto) {
        // 1. 检查用户名是否已存在
        // 2. 检查两次密码是否一致
        // 3. 密码加密
        // 4. 保存用户
    }
    
    @Override
    public String login(UserLoginDTO dto) {
        // 1. 根据用户名查询用户
        // 2. 验证密码
        // 3. 生成 token（暂时返回固定字符串，后续实现JWT）
    }
    
    // ... 其他方法
}
```

#### 4.5 Controller

**文件**：`src/main/java/com/mall/module/user/controller/UserController.java`

```java
@RestController
@RequestMapping("/api/user")
@Slf4j
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @PostMapping("/register")
    public Result<Void> register(@Valid @RequestBody UserRegisterDTO dto) {
        userService.register(dto);
        return Result.success();
    }
    
    @PostMapping("/login")
    public Result<String> login(@Valid @RequestBody UserLoginDTO dto) {
        String token = userService.login(dto);
        return Result.success(token);
    }
    
    @GetMapping("/{id}")
    public Result<UserVO> getUserById(@PathVariable Long id) {
        UserVO user = userService.getUserById(id);
        return Result.success(user);
    }
    
    @PutMapping
    public Result<Void> updateUser(@Valid @RequestBody UserUpdateDTO dto) {
        userService.updateUser(dto);
        return Result.success();
    }
}
```

---

### 任务5：配置类

**文件**：`src/main/java/com/mall/config/MyBatisPlusConfig.java`

```java
@Configuration
@MapperScan("com.mall.module.*.mapper")
public class MyBatisPlusConfig {
    
    @Bean
    public MetaObjectHandler metaObjectHandler() {
        return new MetaObjectHandler() {
            @Override
            public void insertFill(MetaObject metaObject) {
                this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, LocalDateTime.now());
                this.strictInsertFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
            }
            
            @Override
            public void updateFill(MetaObject metaObject) {
                this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
            }
        };
    }
}
```

---

### 任务6：数据库建表

**文件**：`src/main/resources/sql/init.sql`

```sql
-- 用户表
CREATE TABLE mall_user (
    id BIGINT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(100) NOT NULL,
    nickname VARCHAR(50),
    phone VARCHAR(20),
    email VARCHAR(100),
    avatar VARCHAR(255),
    status INTEGER DEFAULT 1,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_user_username ON mall_user(username);
CREATE INDEX idx_user_phone ON mall_user(phone);
```

---

## 项目结构

完成后的项目结构：

```
mall-ai-project/
├── pom.xml
├── src/main/java/com/mall/
│   ├── MallApplication.java
│   ├── common/
│   │   ├── result/
│   │   │   ├── Result.java
│   │   │   └── ResultCode.java
│   │   ├── exception/
│   │   │   ├── BusinessException.java
│   │   │   └── GlobalExceptionHandler.java
│   │   └── constant/
│   │       └── CommonConstant.java
│   ├── module/
│   │   └── user/
│   │       ├── controller/
│   │       │   └── UserController.java
│   │       ├── service/
│   │       │   ├── UserService.java
│   │       │   └── impl/
│   │       │       └── UserServiceImpl.java
│   │       ├── mapper/
│   │       │   └── UserMapper.java
│   │       ├── entity/
│   │       │   └── User.java
│   │       └── dto/
│   │           ├── UserRegisterDTO.java
│   │           ├── UserLoginDTO.java
│   │           └── UserUpdateDTO.java
│   └── config/
│       └── MyBatisPlusConfig.java
├── src/main/resources/
│   ├── application.yml
│   ├── sql/
│   │   └── init.sql
│   └── mapper/
└── docs/
```

---

## 验收标准

完成代码后，我会按以下标准审查：

### 1. Spring 规范 (20分)

- [ ] 正确使用 @Service, @Repository, @Controller 注解
- [ ] 依赖注入使用构造器注入或 @Autowired
- [ ] Bean 作用域使用正确
- [ ] 无循环依赖

### 2. 分层设计 (20分)

- [ ] Controller 层只做参数接收和响应
- [ ] Service 层处理业务逻辑
- [ ] Mapper 层只做数据访问
- [ ] DTO 和 Entity 分离

### 3. 异常处理 (20分)

- [ ] 自定义业务异常
- [ ] 全局异常处理器
- [ ] 不暴露内部错误信息
- [ ] 日志记录异常

### 4. 安全问题 (20分)

- [ ] 密码加密存储（BCrypt）
- [ ] 参数校验完整
- [ ] SQL 注入防护（MyBatis-Plus）
- [ ] 敏感信息不暴露

### 5. 代码质量 (20分)

- [ ] 命名规范
- [ ] 注释完整
- [ ] 无冗余代码
- [ ] 日志使用正确

---

## 大模型辅助提示词

完成代码后，使用以下提示词让我进行审查：

```
我现在完成了第一阶段的用户服务代码。

请作为阿里P8 Java架构师，对我的代码进行企业级审查。

审查维度：
1. Spring 规范
2. 分层设计
3. 异常处理
4. 安全问题
5. 代码质量

请给出：
1. 优点
2. 问题列表（严重程度：高/中/低）
3. 修改建议
4. 优化后的代码

我的代码如下：
[粘贴你的代码]
```

---

## 完成检查清单

- [ ] 项目可以正常启动
- [ ] 数据库表创建成功
- [ ] 注册接口测试通过
- [ ] 登录接口测试通过
- [ ] 查询用户接口测试通过
- [ ] 更新用户接口测试通过
- [ ] 异常处理正常工作
- [ ] 参数校验正常工作

---

**下一步**：完成代码后，告诉我进行审查。审查通过后，进入第二阶段。
