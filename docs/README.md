# AI 辅助企业级商城实战课程

## 课程目标

利用大模型作为架构导师 + 代码审查员 + 测试工程师，完成一个企业级商城系统。

**技术栈**：Java8、Spring Boot 2.5、MyBatis-Plus、PostgreSQL、Redis、MQ、RAG/MCP

---

## 最终项目目标

实现一个类似京东/淘宝后台核心能力的商城系统：

```
mall-ai-project
├── 用户中心
│   ├── 注册登录
│   ├── JWT认证
│   ├── 用户等级
│   └── 收货地址
│
├── 商品中心
│   ├── SPU/SKU模型
│   ├── 商品分类
│   ├── 商品属性
│   ├── 商品图片
│   └── 库存管理
│
├── 搜索中心
│   ├── PostgreSQL全文搜索
│   ├── pgvector商品语义搜索
│   └── 推荐搜索
│
├── 购物车
│   ├── Redis缓存
│   └── 分布式锁
│
├── 订单中心
│   ├── 下单
│   ├── 支付状态
│   ├── 订单状态机
│   └── 超时取消
│
├── 库存中心
│   ├── 扣库存
│   ├── 防超卖
│   └── MQ异步处理
│
├── 营销中心
│   ├── 优惠券
│   ├── 秒杀
│   └── 活动规则
│
├── 数据分析
│   ├── 销售统计
│   └── BI报表
│
└── AI能力
    ├── 商品知识库
    ├── 智能客服
    └── RAG查询
```

---

## 学习路线

| 阶段 | 主题 | 时间 | 文件 |
|------|------|------|------|
| 第一阶段 | Spring Boot 基础 | 2周 | [01-spring-boot-basics.md](./01-spring-boot-basics.md) |
| 第二阶段 | MyBatis-Plus 高级 | 3周 | [02-mybatis-plus-advanced.md](./02-mybatis-plus-advanced.md) |
| 第三阶段 | PostgreSQL 高级应用 | 3周 | [03-postgresql-advanced.md](./03-postgresql-advanced.md) |
| 第四阶段 | 复杂业务设计 | 6周 | [04-complex-business-design.md](./04-complex-business-design.md) |
| 第五阶段 | Redis + MQ | 3周 | [05-redis-mq.md](./05-redis-mq.md) |
| 第六阶段 | AI增强商城 | 4周 | [06-ai-rag-enhancement.md](./06-ai-rag-enhancement.md) |
| 附录 | 代码审查模板 | - | [07-code-review-template.md](./07-code-review-template.md) |

**总计：约5个月达到企业高级Java架构水平**

---

## 学习方式

1. **我给出目标**：每个阶段的学习目标和具体任务
2. **你来实现**：按要求完成代码
3. **我来检查**：使用代码审查模板进行企业级审查

---

## 项目结构

```
mall-ai-project/
├── docs/                           # 学习文档
│   ├── README.md                   # 整体大纲
│   ├── 01-spring-boot-basics.md    # 第一阶段
│   ├── 02-mybatis-plus-advanced.md # 第二阶段
│   ├── 03-postgresql-advanced.md   # 第三阶段
│   ├── 04-complex-business-design.md # 第四阶段
│   ├── 05-redis-mq.md             # 第五阶段
│   ├── 06-ai-rag-enhancement.md   # 第六阶段
│   └── 07-code-review-template.md # 代码审查模板
├── src/                            # 源代码
├── pom.xml                         # Maven配置
└── README.md                       # 项目说明
```

---

## 开始学习

**当前进度**：第一阶段 - Spring Boot 基础

请打开 [01-spring-boot-basics.md](./01-spring-boot-basics.md) 开始学习。
