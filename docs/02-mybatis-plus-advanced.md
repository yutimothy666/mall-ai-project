# 第二阶段：MyBatis-Plus 高级

**预计时间**：3周  
**前置条件**：完成第一阶段  
**当前状态**：待开始

---

## 学习目标

掌握 MyBatis-Plus 高级能力：

- [ ] Mapper 设计规范
- [ ] XML 复杂 SQL
- [ ] 动态 SQL
- [ ] 多表查询
- [ ] 分页优化
- [ ] 批量操作
- [ ] SQL 优化

---

## 知识点清单

### 1. MyBatis-Plus 核心

| 知识点 | 说明 | 掌握程度 |
|--------|------|----------|
| BaseMapper | 基础 CRUD 接口 | 熟练使用 |
| IService | 业务层接口 | 熟练使用 |
| Wrapper | 条件构造器 | 熟练使用 |
| 注解 | @TableName, @TableId, @TableField | 熟练使用 |

### 2. XML 映射

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" 
    "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.mall.module.product.mapper.ProductMapper">
    
    <!-- resultMap 定义 -->
    <resultMap id="ProductDetailMap" type="com.mall.module.product.vo.ProductDetailVO">
        <id column="id" property="id"/>
        <result column="name" property="name"/>
        <!-- 一对多映射 -->
        <collection property="skus" ofType="com.mall.module.product.entity.ProductSku">
            <id column="sku_id" property="id"/>
            <result column="price" property="price"/>
            <result column="stock" property="stock"/>
        </collection>
    </resultMap>
    
</mapper>
```

### 3. 动态 SQL

```xml
<!-- if -->
<if test="name != null and name != ''">
    AND name LIKE CONCAT('%', #{name}, '%')
</if>

<!-- choose/when/otherwise -->
<choose>
    <when test="sortBy == 'price'">
        ORDER BY price ASC
    </when>
    <when test="sortBy == 'sales'">
        ORDER BY sales DESC
    </when>
    <otherwise>
        ORDER BY create_time DESC
    </otherwise>
</choose>

<!-- foreach -->
<foreach collection="ids" item="id" open="(" separator="," close=")">
    #{id}
</foreach>
```

### 4. 分页

```java
// 配置分页插件
@Bean
public MybatisPlusInterceptor mybatisPlusInterceptor() {
    MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
    interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.POSTGRE_SQL));
    return interceptor;
}

// 使用分页
Page<Product> page = new Page<>(pageNum, pageSize);
Page<Product> result = productMapper.selectPage(page, wrapper);
```

---

## 实战任务

### 任务1：商品数据库设计

**目标**：设计商品 SPU/SKU 模型

#### 1.1 数据库表

**文件**：`src/main/resources/sql/product.sql`

```sql
-- 商品 SPU 表
CREATE TABLE product_spu (
    id BIGINT PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    category_id BIGINT NOT NULL,
    brand_id BIGINT,
    description TEXT,
    main_image VARCHAR(500),
    images TEXT[],  -- PostgreSQL 数组类型
    status INTEGER DEFAULT 0,  -- 0-下架，1-上架
    sales BIGINT DEFAULT 0,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 商品 SKU 表
CREATE TABLE product_sku (
    id BIGINT PRIMARY KEY,
    spu_id BIGINT NOT NULL,
    sku_name VARCHAR(200),
    price DECIMAL(10,2) NOT NULL,
    original_price DECIMAL(10,2),
    stock INTEGER NOT NULL DEFAULT 0,
    locked_stock INTEGER DEFAULT 0,  -- 锁定库存
    specifications JSONB,  -- 规格属性 JSON
    main_image VARCHAR(500),
    status INTEGER DEFAULT 1,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 商品分类表
CREATE TABLE product_category (
    id BIGINT PRIMARY KEY,
    parent_id BIGINT DEFAULT 0,
    name VARCHAR(100) NOT NULL,
    level INTEGER DEFAULT 1,
    sort INTEGER DEFAULT 0,
    icon VARCHAR(255),
    status INTEGER DEFAULT 1,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 商品属性表
CREATE TABLE product_attribute (
    id BIGINT PRIMARY KEY,
    category_id BIGINT NOT NULL,
    name VARCHAR(100) NOT NULL,
    type INTEGER DEFAULT 1,  -- 1-销售属性，2-基本属性
    sort INTEGER DEFAULT 0,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 商品属性值表
CREATE TABLE product_attribute_value (
    id BIGINT PRIMARY KEY,
    attribute_id BIGINT NOT NULL,
    spu_id BIGINT NOT NULL,
    value VARCHAR(200) NOT NULL,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_spu_category ON product_spu(category_id);
CREATE INDEX idx_spu_brand ON product_spu(brand_id);
CREATE INDEX idx_spu_status ON product_spu(status);
CREATE INDEX idx_sku_spu ON product_sku(spu_id);
CREATE INDEX idx_sku_status ON product_sku(status);
CREATE INDEX idx_category_parent ON product_category(parent_id);
CREATE INDEX idx_attribute_category ON product_attribute(category_id);
CREATE INDEX idx_attribute_value_spu ON product_attribute_value(spu_id);
```

#### 1.2 实体类

**文件**：`src/main/java/com/mall/module/product/entity/ProductSpu.java`

```java
@Data
@TableName("product_spu")
public class ProductSpu {
    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    
    private String name;
    
    private Long categoryId;
    
    private Long brandId;
    
    private String description;
    
    private String mainImage;
    
    private String[] images;
    
    private Integer status;
    
    private Long sales;
    
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;
    
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;
}
```

**文件**：`src/main/java/com/mall/module/product/entity/ProductSku.java`

```java
@Data
@TableName("product_sku")
public class ProductSku {
    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    
    private Long spuId;
    
    private String skuName;
    
    private BigDecimal price;
    
    private BigDecimal originalPrice;
    
    private Integer stock;
    
    private Integer lockedStock;
    
    private String specifications;  // JSON 字符串
    
    private String mainImage;
    
    private Integer status;
    
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;
    
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;
}
```

**文件**：`src/main/java/com/mall/module/product/entity/ProductCategory.java`

```java
@Data
@TableName("product_category")
public class ProductCategory {
    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    
    private Long parentId;
    
    private String name;
    
    private Integer level;
    
    private Integer sort;
    
    private String icon;
    
    private Integer status;
    
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;
    
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;
}
```

---

### 任务2：Mapper 高级查询

**目标**：实现复杂商品查询

#### 2.1 ProductMapper

**文件**：`src/main/java/com/mall/module/product/mapper/ProductMapper.java`

```java
@Mapper
public interface ProductMapper extends BaseMapper<ProductSpu> {
    
    /**
     * 查询商品详情（SPU + SKU + 分类）
     */
    ProductDetailVO selectProductDetail(@Param("spuId") Long spuId);
    
    /**
     * 分页查询商品列表
     */
    Page<ProductListVO> selectProductPage(
        @Param("page") Page<ProductListVO> page,
        @Param("query") ProductQueryDTO query
    );
    
    /**
     * 批量更新库存
     */
    int batchUpdateStock(@Param("list") List<StockUpdateDTO> list);
    
    /**
     * 查询热门商品
     */
    List<ProductListVO> selectHotProducts(@Param("limit") Integer limit);
}
```

#### 2.2 ProductMapper.xml

**文件**：`src/main/resources/mapper/product/ProductMapper.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" 
    "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.mall.module.product.mapper.ProductMapper">
    
    <!-- 商品详情 resultMap -->
    <resultMap id="ProductDetailMap" type="com.mall.module.product.vo.ProductDetailVO">
        <id column="id" property="id"/>
        <result column="name" property="name"/>
        <result column="description" property="description"/>
        <result column="main_image" property="mainImage"/>
        <result column="category_name" property="categoryName"/>
        
        <!-- SKU 一对多映射 -->
        <collection property="skus" ofType="com.mall.module.product.vo.SkuVO">
            <id column="sku_id" property="id"/>
            <result column="sku_name" property="skuName"/>
            <result column="price" property="price"/>
            <result column="original_price" property="originalPrice"/>
            <result column="stock" property="stock"/>
            <result column="specifications" property="specifications"/>
        </collection>
        
        <!-- 属性一对多映射 -->
        <collection property="attributes" ofType="com.mall.module.product.vo.AttributeVO">
            <id column="attr_id" property="id"/>
            <result column="attr_name" property="name"/>
            <result column="attr_value" property="value"/>
        </collection>
    </resultMap>
    
    <!-- 查询商品详情 -->
    <select id="selectProductDetail" resultMap="ProductDetailMap">
        SELECT 
            s.id,
            s.name,
            s.description,
            s.main_image,
            c.name as category_name,
            k.id as sku_id,
            k.sku_name,
            k.price,
            k.original_price,
            k.stock,
            k.specifications,
            a.id as attr_id,
            a.name as attr_name,
            av.value as attr_value
        FROM product_spu s
        LEFT JOIN product_category c ON s.category_id = c.id
        LEFT JOIN product_sku k ON s.id = k.spu_id AND k.status = 1
        LEFT JOIN product_attribute_value av ON s.id = av.spu_id
        LEFT JOIN product_attribute a ON av.attribute_id = a.id
        WHERE s.id = #{spuId}
          AND s.status = 1
    </select>
    
    <!-- 分页查询商品列表 -->
    <select id="selectProductPage" resultType="com.mall.module.product.vo.ProductListVO">
        SELECT 
            s.id,
            s.name,
            s.main_image,
            s.sales,
            MIN(k.price) as min_price,
            MAX(k.price) as max_price,
            c.name as category_name
        FROM product_spu s
        LEFT JOIN product_sku k ON s.id = k.spu_id AND k.status = 1
        LEFT JOIN product_category c ON s.category_id = c.id
        WHERE s.status = 1
        <if test="query.categoryId != null">
            AND s.category_id = #{query.categoryId}
        </if>
        <if test="query.keyword != null and query.keyword != ''">
            AND (s.name LIKE CONCAT('%', #{query.keyword}, '%')
                 OR s.description LIKE CONCAT('%', #{query.keyword}, '%'))
        </if>
        <if test="query.minPrice != null">
            AND k.price >= #{query.minPrice}
        </if>
        <if test="query.maxPrice != null">
            AND k.price &lt;= #{query.maxPrice}
        </if>
        GROUP BY s.id, s.name, s.main_image, s.sales, c.name
        <choose>
            <when test="query.sortBy == 'price_asc'">
                ORDER BY min_price ASC
            </when>
            <when test="query.sortBy == 'price_desc'">
                ORDER BY min_price DESC
            </when>
            <when test="query.sortBy == 'sales'">
                ORDER BY s.sales DESC
            </when>
            <otherwise>
                ORDER BY s.create_time DESC
            </otherwise>
        </choose>
    </select>
    
    <!-- 批量更新库存 -->
    <update id="batchUpdateStock">
        UPDATE product_sku
        SET stock = stock - #{item.quantity},
            update_time = CURRENT_TIMESTAMP
        FROM (
            VALUES
            <foreach collection="list" item="item" separator=",">
                (#{item.skuId}, #{item.quantity})
            </foreach>
        ) AS updates(sku_id, quantity)
        WHERE product_sku.id = updates.sku_id
          AND product_sku.stock >= updates.quantity
    </update>
    
    <!-- 查询热门商品 -->
    <select id="selectHotProducts" resultType="com.mall.module.product.vo.ProductListVO">
        SELECT 
            s.id,
            s.name,
            s.main_image,
            s.sales,
            MIN(k.price) as min_price,
            MAX(k.price) as max_price
        FROM product_spu s
        LEFT JOIN product_sku k ON s.id = k.spu_id AND k.status = 1
        WHERE s.status = 1
        GROUP BY s.id, s.name, s.main_image, s.sales
        ORDER BY s.sales DESC
        LIMIT #{limit}
    </select>
    
</mapper>
```

---

### 任务3：Service 层实现

**文件**：`src/main/java/com/mall/module/product/service/ProductService.java`

```java
public interface ProductService {
    
    /**
     * 获取商品详情
     */
    ProductDetailVO getProductDetail(Long spuId);
    
    /**
     * 分页查询商品
     */
    PageResult<ProductListVO> getProductPage(ProductQueryDTO query);
    
    /**
     * 创建商品
     */
    void createProduct(ProductCreateDTO dto);
    
    /**
     * 更新商品
     */
    void updateProduct(ProductUpdateDTO dto);
    
    /**
     * 上架/下架商品
     */
    void updateProductStatus(Long spuId, Integer status);
    
    /**
     * 扣减库存
     */
    void deductStock(List<StockUpdateDTO> list);
}
```

**文件**：`src/main/java/com/mall/module/product/service/impl/ProductServiceImpl.java`

```java
@Service
@Slf4j
public class ProductServiceImpl implements ProductService {
    
    @Autowired
    private ProductSpuMapper spuMapper;
    
    @Autowired
    private ProductSkuMapper skuMapper;
    
    @Autowired
    private ProductCategoryMapper categoryMapper;
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public ProductDetailVO getProductDetail(Long spuId) {
        // 1. 查询商品基本信息
        // 2. 查询 SKU 列表
        // 3. 查询商品属性
        // 4. 组装返回
        return spuMapper.selectProductDetail(spuId);
    }
    
    @Override
    public PageResult<ProductListVO> getProductPage(ProductQueryDTO query) {
        Page<ProductListVO> page = new Page<>(query.getPageNum(), query.getPageSize());
        Page<ProductListVO> result = spuMapper.selectProductPage(page, query);
        return PageResult.of(result);
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void createProduct(ProductCreateDTO dto) {
        // 1. 保存 SPU
        // 2. 保存 SKU 列表
        // 3. 保存属性值
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void deductStock(List<StockUpdateDTO> list) {
        // 1. 批量扣减库存
        // 2. 检查是否扣减成功
        int rows = spuMapper.batchUpdateStock(list);
        if (rows != list.size()) {
            throw new BusinessException("库存不足");
        }
    }
}
```

---

### 任务4：Controller 层

**文件**：`src/main/java/com/mall/module/product/controller/ProductController.java`

```java
@RestController
@RequestMapping("/api/product")
@Slf4j
public class ProductController {
    
    @Autowired
    private ProductService productService;
    
    @GetMapping("/{spuId}")
    public Result<ProductDetailVO> getProductDetail(@PathVariable Long spuId) {
        ProductDetailVO detail = productService.getProductDetail(spuId);
        return Result.success(detail);
    }
    
    @GetMapping("/page")
    public Result<PageResult<ProductListVO>> getProductPage(@Valid ProductQueryDTO query) {
        PageResult<ProductListVO> page = productService.getProductPage(query);
        return Result.success(page);
    }
    
    @PostMapping
    public Result<Void> createProduct(@Valid @RequestBody ProductCreateDTO dto) {
        productService.createProduct(dto);
        return Result.success();
    }
    
    @PutMapping
    public Result<Void> updateProduct(@Valid @RequestBody ProductUpdateDTO dto) {
        productService.updateProduct(dto);
        return Result.success();
    }
    
    @PutMapping("/{spuId}/status/{status}")
    public Result<Void> updateProductStatus(
            @PathVariable Long spuId, 
            @PathVariable Integer status) {
        productService.updateProductStatus(spuId, status);
        return Result.success();
    }
}
```

---

### 任务5：VO 和 DTO 设计

**文件**：`src/main/java/com/mall/module/product/vo/ProductDetailVO.java`

```java
@Data
public class ProductDetailVO {
    private Long id;
    private String name;
    private String description;
    private String mainImage;
    private String[] images;
    private String categoryName;
    private Long sales;
    
    private List<SkuVO> skus;
    private List<AttributeVO> attributes;
}
```

**文件**：`src/main/java/com/mall/module/product/vo/SkuVO.java`

```java
@Data
public class SkuVO {
    private Long id;
    private String skuName;
    private BigDecimal price;
    private BigDecimal originalPrice;
    private Integer stock;
    private String specifications;
    private String mainImage;
}
```

**文件**：`src/main/java/com/mall/module/product/vo/ProductListVO.java`

```java
@Data
public class ProductListVO {
    private Long id;
    private String name;
    private String mainImage;
    private Long sales;
    private BigDecimal minPrice;
    private BigDecimal maxPrice;
    private String categoryName;
}
```

**文件**：`src/main/java/com/mall/module/product/dto/ProductQueryDTO.java`

```java
@Data
public class ProductQueryDTO {
    private Long categoryId;
    private String keyword;
    private BigDecimal minPrice;
    private BigDecimal maxPrice;
    private String sortBy;
    
    @Min(value = 1, message = "页码最小为1")
    private Integer pageNum = 1;
    
    @Min(value = 1, message = "每页数量最小为1")
    @Max(value = 100, message = "每页数量最大为100")
    private Integer pageSize = 10;
}
```

**文件**：`src/main/java/com/mall/module/product/dto/ProductCreateDTO.java`

```java
@Data
public class ProductCreateDTO {
    @NotBlank(message = "商品名称不能为空")
    private String name;
    
    @NotNull(message = "分类不能为空")
    private Long categoryId;
    
    private Long brandId;
    
    private String description;
    
    @NotBlank(message = "主图不能为空")
    private String mainImage;
    
    private String[] images;
    
    @NotEmpty(message = "SKU不能为空")
    private List<SkuCreateDTO> skus;
}

@Data
class SkuCreateDTO {
    @NotBlank(message = "SKU名称不能为空")
    private String skuName;
    
    @NotNull(message = "价格不能为空")
    @DecimalMin(value = "0.01", message = "价格必须大于0")
    private BigDecimal price;
    
    @NotNull(message = "库存不能为空")
    @Min(value = 0, message = "库存不能小于0")
    private Integer stock;
    
    private String specifications;
}
```

---

## 验收标准

### 1. SQL 规范 (25分)

- [ ] SQL 语法正确
- [ ] 使用 resultMap 处理复杂映射
- [ ] 动态 SQL 使用合理
- [ ] 无 N+1 查询问题

### 2. 索引设计 (25分)

- [ ] 主键索引正确
- [ ] 外键字段有索引
- [ ] 查询字段有索引
- [ ] 无冗余索引

### 3. 分页实现 (25分)

- [ ] 使用 MyBatis-Plus 分页插件
- [ ] 分页参数校验
- [ ] 返回总条数
- [ ] 大数据量分页优化

### 4. 批量操作 (25分)

- [ ] 使用批量插入
- [ ] 使用批量更新
- [ ] 事务控制正确
- [ ] 性能优化

---

## 大模型辅助提示词

完成代码后，使用以下提示词让我进行审查：

```
我现在完成了第二阶段的商品模块代码。

请作为 MyBatis 高级工程师，对我的代码进行企业级审查。

审查维度：
1. SQL 是否正确
2. 是否存在 N+1 查询
3. resultMap 设计是否合理
4. 索引是否合理
5. 是否存在 SQL 注入风险
6. 是否可以优化

请给出：
1. 问题列表（严重程度：高/中/低）
2. 修改方案
3. 优化后的 SQL

我的代码如下：
[粘贴你的代码]
```

---

## 完成检查清单

- [ ] 商品表创建成功
- [ ] 商品分类表创建成功
- [ ] SKU 表创建成功
- [ ] 属性表创建成功
- [ ] 创建商品接口测试通过
- [ ] 查询商品详情接口测试通过
- [ ] 分页查询接口测试通过
- [ ] 更新库存接口测试通过

---

**下一步**：完成代码后，告诉我进行审查。审查通过后，进入第三阶段。
