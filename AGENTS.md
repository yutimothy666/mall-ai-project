# AGENTS.md

## Project Overview

AI-assisted learning project for building an enterprise e-commerce mall system.
Current state: **docs-only, no source code yet**. Code is built incrementally across 6 phases defined in `docs/`.

## Tech Stack (Exact Versions)

- **Java 8** (not 11+, not 17+)
- **Spring Boot 2.5.15** (not 3.x — no Jakarta namespace)
- **MyBatis-Plus 3.5.3.1**
- **PostgreSQL** with JSONB, tsvector (full-text search), pgvector (vector search)
- **Redis** (Lettuce client)
- **RabbitMQ** (spring-boot-starter-amqp)
- **LangChain4j 0.24.0** for AI/RAG
- **Lombok** everywhere

## Package Structure

```
com.mall
├── common/
│   ├── result/       # Result<T>, ResultCode
│   ├── exception/    # BusinessException, GlobalExceptionHandler
│   ├── constant/     # CommonConstant
│   └── lock/         # RedisLock, DistributedLock annotation + aspect
├── config/           # MyBatisPlusConfig, RedisConfig, RabbitMQConfig
└── module/
    ├── user/         # controller, service, impl, mapper, entity, dto, vo
    ├── product/      # same layered pattern
    ├── order/
    ├── stock/
    ├── cart/
    ├── coupon/
    └── ai/           # embedding, knowledge base, customer service
```

Each module follows: `controller → service interface → impl → mapper`. Never skip layers.

## Key Conventions

- **Unified response**: All endpoints return `Result<T>` with `code`, `message`, `data`.
- **Exception handling**: Throw `BusinessException` for business errors. `GlobalExceptionHandler` catches all — never expose raw stack traces.
- **Entity vs DTO vs VO**: Entity = DB table mapping. DTO = input. VO = output. Never return Entity directly from Controller.
- **ID generation**: `@TableId(type = IdType.ASSIGN_ID)` (snowflake). Never use AUTO.
- **Auto-fill fields**: `@TableField(fill = FieldFill.INSERT)` for `createTime`, `FieldFill.INSERT_UPDATE` for `updateTime`. Configured in `MyBatisPlusConfig`.
- **Mapper scanning**: `@MapperScan("com.mall.module.*.mapper")` on config class.
- **User ID**: Passed via `@RequestHeader("X-User-Id")`, not from JWT body (JWT comes later).
- **API prefix**: All endpoints under `/api/{module}/...` (e.g., `/api/user/register`).

## Database Conventions

- Table names: `mall_user`, `product_spu`, `product_sku`, `order_info`, `order_item`
- PostgreSQL-specific: use `JSONB` for flexible attributes, `tsvector` for search, `vector(1536)` for embeddings
- Index naming: `idx_{table}_{column}`
- Always create indexes on foreign keys and frequently queried columns

## Phase Implementation Order

Phases are sequential. Each phase has tasks, acceptance criteria, and a review prompt in its doc.

1. **Phase 1** (`01-spring-boot-basics.md`): Project skeleton, Result, exception handling, User module CRUD
2. **Phase 2** (`02-mybatis-plus-advanced.md`): Product SPU/SKU, complex SQL, pagination, batch ops
3. **Phase 3** (`03-postgresql-advanced.md`): JSONB, full-text search, pgvector semantic search
4. **Phase 4** (`04-complex-business-design.md`): Order state machine, stock locking, coupons, payment
5. **Phase 5** (`05-redis-mq.md`): Redis cart, distributed lock, RabbitMQ async processing
6. **Phase 6** (`06-ai-rag-enhancement.md`): RAG, document processing, knowledge base, smart customer service

**Current phase**: Phase 1. Implement tasks in the order listed in the phase doc.

## Build & Run (Once pom.xml Exists)

```bash
mvn clean compile          # compile
mvn spring-boot:run        # start dev server (requires PostgreSQL + Redis running)
mvn test                   # run tests
```

No CI, linter, or formatter config exists yet.

## Gotchas

- Spring Boot 2.5 uses `javax.*` not `jakarta.*`
- MyBatis-Plus pagination requires explicit `PaginationInnerInterceptor` bean with `DbType.POSTGRE_SQL`
- pgvector extension must be created in PostgreSQL: `CREATE EXTENSION IF NOT EXISTS vector;`
- RabbitMQ manual ack mode is required (`acknowledge-mode: manual` in config)
- `application-{profile}.yml` files (local, dev, prod) are gitignored — never commit them
- Passwords must use BCrypt, never store plaintext
- SQL files go in `src/main/resources/sql/`, mapper XMLs in `src/main/resources/mapper/{module}/`
