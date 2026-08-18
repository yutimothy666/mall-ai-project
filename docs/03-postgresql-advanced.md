# 第三阶段：PostgreSQL 高级应用

**预计时间**：3周  
**前置条件**：完成第二阶段  
**当前状态**：待开始

---

## 学习目标

掌握 PostgreSQL 高级特性：

- [ ] 复杂关系查询
- [ ] JSONB 数据类型
- [ ] 全文搜索
- [ ] pgvector 向量搜索
- [ ] 索引优化
- [ ] 分区表设计

---

## 知识点清单

### 1. PostgreSQL 特性

| 特性 | 说明 | 应用场景 |
|------|------|----------|
| JSONB | 二进制 JSON | 商品扩展属性 |
| Array | 数组类型 | 商品图片 |
| tsvector | 全文搜索向量 | 商品搜索 |
| GIN | 倒排索引 | 全文搜索、JSONB |
| pgvector | 向量扩展 | AI 语义搜索 |

### 2. JSONB 操作

```sql
-- 插入 JSONB
INSERT INTO product (id, attributes) 
VALUES (1, '{"cpu": "i7", "memory": "32G", "color": "black"}');

-- 查询 JSONB
SELECT attributes->>'cpu' as cpu FROM product;
SELECT attributes->'cpu' as cpu FROM product;

-- JSONB 条件查询
SELECT * FROM product WHERE attributes @> '{"color": "black"}';
SELECT * FROM product WHERE attributes ? 'cpu';
SELECT * FROM product WHERE attributes::text LIKE '%i7%';

-- JSONB 索引
CREATE INDEX idx_product_attributes ON product USING GIN (attributes);
```

### 3. 全文搜索

```sql
-- 创建全文搜索向量
ALTER TABLE product ADD COLUMN search_vector tsvector;

-- 更新搜索向量
UPDATE product SET search_vector = 
    to_tsvector('chinese', name || ' ' || description);

-- 创建 GIN 索引
CREATE INDEX idx_product_search ON product USING GIN (search_vector);

-- 全文搜索查询
SELECT * FROM product 
WHERE search_vector @@ to_tsquery('chinese', '苹果 & 手机');

-- 搜索结果排序
SELECT *, ts_rank(search_vector, query) as rank
FROM product, to_tsquery('chinese', '苹果 & 手机') as query
WHERE search_vector @@ query
ORDER BY rank DESC;
```

### 4. pgvector 向量搜索

```sql
-- 安装扩展
CREATE EXTENSION IF NOT EXISTS vector;

-- 创建向量表
CREATE TABLE product_embedding (
    id BIGINT PRIMARY KEY,
    product_id BIGINT NOT NULL,
    embedding vector(1536),  -- OpenAI 维度
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建向量索引
CREATE INDEX idx_embedding ON product_embedding 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- 向量相似度查询
SELECT pe.*, 
       1 - (embedding <=> '[0.1, 0.2, ...]') as similarity
FROM product_embedding pe
ORDER BY embedding <=> '[0.1, 0.2, ...]'
LIMIT 10;
```

---

## 实战任务

### 任务1：商品 JSONB 扩展

**目标**：使用 JSONB 存储商品扩展属性

#### 1.1 修改商品表

**文件**：`src/main/resources/sql/product_jsonb.sql`

```sql
-- 添加 JSONB 字段
ALTER TABLE product_spu ADD COLUMN attributes JSONB;
ALTER TABLE product_spu ADD COLUMN specifications JSONB;

-- 更新数据示例
UPDATE product_spu SET attributes = '{
    "brand": "Apple",
    "origin": "中国",
    "warranty": "1年"
}' WHERE id = 1;

UPDATE product_spu SET specifications = '{
    "screen": "6.7英寸",
    "cpu": "A17 Pro",
    "memory": "256GB",
    "battery": "4500mAh"
}' WHERE id = 1;

-- 创建 GIN 索引
CREATE INDEX idx_spu_attributes ON product_spu USING GIN (attributes);
CREATE INDEX idx_spu_specifications ON product_spu USING GIN (specifications);
```

#### 1.2 实体类更新

**文件**：`src/main/java/com/mall/module/product/entity/ProductSpu.java`

```java
@Data
@TableName("product_spu")
public class ProductSpu {
    // ... 原有字段
    
    /**
     * 商品属性 JSONB
     * 示例: {"brand": "Apple", "origin": "中国"}
     */
    @TableField(typeHandler = JacksonTypeHandler.class)
    private Map<String, String> attributes;
    
    /**
     * 商品规格 JSONB
     * 示例: {"screen": "6.7英寸", "cpu": "A17 Pro"}
     */
    @TableField(typeHandler = JacksonTypeHandler.class)
    private Map<String, String> specifications;
}
```

#### 1.3 Mapper 查询

**文件**：`src/main/resources/mapper/product/ProductMapper.xml`

```xml
<!-- JSONB 条件查询 -->
<select id="selectByAttribute" resultType="com.mall.module.product.entity.ProductSpu">
    SELECT * FROM product_spu
    WHERE attributes @> #{attributeJson}::jsonb
    AND status = 1
</select>

<!-- JSONB 字段提取 -->
<select id="selectWithAttribute" resultType="com.mall.module.product.vo.ProductDetailVO">
    SELECT 
        s.*,
        s.attributes->>'brand' as brand,
        s.attributes->>'origin' as origin,
        s.specifications->>'cpu' as cpu,
        s.specifications->>'memory' as memory
    FROM product_spu s
    WHERE s.id = #{id}
</select>
```

---

### 任务2：全文搜索

**目标**：实现商品全文搜索功能

#### 2.1 搜索向量设计

**文件**：`src/main/resources/sql/search.sql`

```sql
-- 添加搜索向量字段
ALTER TABLE product_spu ADD COLUMN search_vector tsvector;

-- 创建更新搜索向量的函数
CREATE OR REPLACE FUNCTION update_product_search_vector()
RETURNS TRIGGER AS $$
BEGIN
    NEW.search_vector := 
        setweight(to_tsvector('chinese', COALESCE(NEW.name, '')), 'A') ||
        setweight(to_tsvector('chinese', COALESCE(NEW.description, '')), 'B') ||
        setweight(to_tsvector('chinese', COALESCE(NEW.attributes->>'brand', '')), 'C');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- 创建触发器
CREATE TRIGGER trigger_update_search_vector
BEFORE INSERT OR UPDATE ON product_spu
FOR EACH ROW
EXECUTE FUNCTION update_product_search_vector();

-- 更新现有数据的搜索向量
UPDATE product_spu SET search_vector = 
    setweight(to_tsvector('chinese', COALESCE(name, '')), 'A') ||
    setweight(to_tsvector('chinese', COALESCE(description, '')), 'B') ||
    setweight(to_tsvector('chinese', COALESCE(attributes->>'brand', '')), 'C');

-- 创建 GIN 索引
CREATE INDEX idx_product_search_vector ON product_spu USING GIN (search_vector);
```

#### 2.2 搜索 Mapper

**文件**：`src/main/java/com/mall/module/product/mapper/SearchMapper.java`

```java
@Mapper
public interface SearchMapper {
    
    /**
     * 全文搜索
     */
    Page<ProductListVO> fullTextSearch(
        @Param("page") Page<ProductListVO> page,
        @Param("keyword") String keyword,
        @Param("categoryId") Long categoryId
    );
    
    /**
     * 搜索建议
     */
    List<String> searchSuggestions(@Param("keyword") String keyword, @Param("limit") Integer limit);
}
```

**文件**：`src/main/resources/mapper/product/SearchMapper.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" 
    "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.mall.module.product.mapper.SearchMapper">
    
    <!-- 全文搜索 -->
    <select id="fullTextSearch" resultType="com.mall.module.product.vo.ProductListVO">
        SELECT 
            s.id,
            s.name,
            s.main_image,
            s.sales,
            MIN(k.price) as min_price,
            MAX(k.price) as max_price,
            ts_rank(s.search_vector, query) as rank
        FROM 
            product_spu s,
            to_tsquery('chinese', #{keyword}) as query
        LEFT JOIN product_sku k ON s.id = k.spu_id AND k.status = 1
        WHERE 
            s.search_vector @@ query
            AND s.status = 1
            <if test="categoryId != null">
                AND s.category_id = #{categoryId}
            </if>
        GROUP BY s.id, s.name, s.main_image, s.sales, s.search_vector, query
        ORDER BY rank DESC, s.sales DESC
    </select>
    
    <!-- 搜索建议 -->
    <select id="searchSuggestions" resultType="java.lang.String">
        SELECT DISTINCT name
        FROM product_spu
        WHERE search_vector @@ to_tsquery('chinese', #{keyword})
        AND status = 1
        ORDER BY sales DESC
        LIMIT #{limit}
    </select>
    
</mapper>
```

#### 2.3 搜索 Service

**文件**：`src/main/java/com/mall/module/product/service/SearchService.java`

```java
public interface SearchService {
    
    /**
     * 全文搜索
     */
    PageResult<ProductListVO> fullTextSearch(SearchDTO dto);
    
    /**
     * 搜索建议
     */
    List<String> getSearchSuggestions(String keyword, Integer limit);
    
    /**
     * 热门搜索
     */
    List<String> getHotSearches(Integer limit);
}
```

**文件**：`src/main/java/com/mall/module/product/service/impl/SearchServiceImpl.java`

```java
@Service
@Slf4j
public class SearchServiceImpl implements SearchService {
    
    @Autowired
    private SearchMapper searchMapper;
    
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    
    private static final String HOT_SEARCH_KEY = "hot:search";
    
    @Override
    public PageResult<ProductListVO> fullTextSearch(SearchDTO dto) {
        // 1. 参数处理：将用户输入转换为 tsquery 格式
        String tsQuery = convertToTsQuery(dto.getKeyword());
        
        // 2. 执行搜索
        Page<ProductListVO> page = new Page<>(dto.getPageNum(), dto.getPageSize());
        Page<ProductListVO> result = searchMapper.fullTextSearch(
            page, tsQuery, dto.getCategoryId()
        );
        
        // 3. 记录搜索关键词（用于热门搜索统计）
        recordSearchKeyword(dto.getKeyword());
        
        return PageResult.of(result);
    }
    
    /**
     * 将用户输入转换为 tsquery 格式
     * 例如: "苹果手机" -> "苹果 & 手机"
     */
    private String convertToTsQuery(String keyword) {
        if (StringUtils.isBlank(keyword)) {
            return "";
        }
        // 使用 jieba 分词（需要额外集成）
        // 简单实现：按空格分割，用 & 连接
        String[] words = keyword.trim().split("\\s+");
        return String.join(" & ", words);
    }
    
    /**
     * 记录搜索关键词
     */
    private void recordSearchKeyword(String keyword) {
        redisTemplate.opsForZSet().incrementScore(HOT_SEARCH_KEY, keyword, 1);
    }
    
    @Override
    public List<String> getHotSearches(Integer limit) {
        // 从 Redis 获取热门搜索
        Set<Object> hotKeywords = redisTemplate.opsForZSet()
            .reverseRange(HOT_SEARCH_KEY, 0, limit - 1);
        
        return hotKeywords.stream()
            .map(Object::toString)
            .collect(Collectors.toList());
    }
}
```

---

### 任务3：pgvector 语义搜索

**目标**：实现基于向量的语义搜索

#### 3.1 安装 pgvector

**文件**：`src/main/resources/sql/pgvector.sql`

```sql
-- 安装 pgvector 扩展
CREATE EXTENSION IF NOT EXISTS vector;

-- 商品向量表
CREATE TABLE product_embedding (
    id BIGINT PRIMARY KEY,
    product_id BIGINT NOT NULL,
    content TEXT NOT NULL,  -- 被向量化的文本内容
    embedding vector(1536) NOT NULL,  -- 向量
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引（使用 IVFFlat 或 HNSW）
CREATE INDEX idx_embedding_ivfflat ON product_embedding 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- 或者使用 HNSW（更推荐）
CREATE INDEX idx_embedding_hnsw ON product_embedding 
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);

-- 创建关联索引
CREATE INDEX idx_embedding_product ON product_embedding(product_id);
```

#### 3.2 向量化服务

**文件**：`src/main/java/com/mall/module/ai/service/EmbeddingService.java`

```java
public interface EmbeddingService {
    
    /**
     * 将文本转换为向量
     */
    List<Float> embed(String text);
    
    /**
     * 批量转换
     */
    List<List<Float>> batchEmbed(List<String> texts);
}
```

**文件**：`src/main/java/com/mall/module/ai/service/impl/EmbeddingServiceImpl.java`

```java
@Service
@Slf4j
public class EmbeddingServiceImpl implements EmbeddingService {
    
    @Value("${ai.embedding.api-url}")
    private String apiUrl;
    
    @Value("${ai.embedding.api-key}")
    private String apiKey;
    
    @Value("${ai.embedding.model:text-embedding-ada-002}")
    private String model;
    
    @Autowired
    private RestTemplate restTemplate;
    
    @Override
    public List<Float> embed(String text) {
        // 调用 OpenAI 或其他 Embedding API
        Map<String, Object> request = new HashMap<>();
        request.put("model", model);
        request.put("input", text);
        
        HttpHeaders headers = new HttpHeaders();
        headers.set("Authorization", "Bearer " + apiKey);
        headers.setContentType(MediaType.APPLICATION_JSON);
        
        HttpEntity<Map<String, Object>> entity = new HttpEntity<>(request, headers);
        
        try {
            ResponseEntity<Map> response = restTemplate.exchange(
                apiUrl, HttpMethod.POST, entity, Map.class
            );
            
            Map<String, Object> body = response.getBody();
            List<Map<String, Object>> data = (List<Map<String, Object>>) body.get("data");
            List<Double> embedding = (List<Double>) data.get(0).get("embedding");
            
            return embedding.stream()
                .map(Double::floatValue)
                .collect(Collectors.toList());
        } catch (Exception e) {
            log.error("Embedding failed", e);
            throw new BusinessException("向量化失败");
        }
    }
    
    @Override
    public List<List<Float>> batchEmbed(List<String> texts) {
        // 批量向量化实现
        return texts.stream()
            .map(this::embed)
            .collect(Collectors.toList());
    }
}
```

#### 3.3 向量 Mapper

**文件**：`src/main/java/com/mall/module/ai/mapper/EmbeddingMapper.java`

```java
@Mapper
public interface EmbeddingMapper {
    
    /**
     * 插入向量
     */
    int insertEmbedding(@Param("productId") Long productId, 
                       @Param("content") String content,
                       @Param("embedding") String embedding);
    
    /**
     * 向量相似度搜索
     */
    List<ProductEmbeddingVO> similaritySearch(
        @Param("embedding") String embedding,
        @Param("limit") Integer limit,
        @Param("threshold") Double threshold
    );
    
    /**
     * 更新向量
     */
    int updateEmbedding(@Param("productId") Long productId,
                       @Param("content") String content,
                       @Param("embedding") String embedding);
}
```

**文件**：`src/main/resources/mapper/ai/EmbeddingMapper.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" 
    "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.mall.module.ai.mapper.EmbeddingMapper">
    
    <!-- 插入向量 -->
    <insert id="insertEmbedding">
        INSERT INTO product_embedding (id, product_id, content, embedding)
        VALUES (
            nextval('product_embedding_seq'),
            #{productId},
            #{content},
            #{embedding}::vector
        )
    </insert>
    
    <!-- 向量相似度搜索 -->
    <select id="similaritySearch" resultType="com.mall.module.ai.vo.ProductEmbeddingVO">
        SELECT 
            pe.id,
            pe.product_id,
            pe.content,
            1 - (pe.embedding <=> #{embedding}::vector) as similarity,
            ps.name as product_name,
            ps.main_image as product_image
        FROM product_embedding pe
        JOIN product_spu ps ON pe.product_id = ps.id
        WHERE 1 - (pe.embedding <=> #{embedding}::vector) >= #{threshold}
          AND ps.status = 1
        ORDER BY pe.embedding <=> #{embedding}::vector
        LIMIT #{limit}
    </select>
    
    <!-- 更新向量 -->
    <update id="updateEmbedding">
        UPDATE product_embedding
        SET content = #{content},
            embedding = #{embedding}::vector,
            update_time = CURRENT_TIMESTAMP
        WHERE product_id = #{productId}
    </update>
    
</mapper>
```

#### 3.4 语义搜索服务

**文件**：`src/main/java/com/mall/module/ai/service/SemanticSearchService.java`

```java
public interface SemanticSearchService {
    
    /**
     * 语义搜索
     */
    List<ProductEmbeddingVO> semanticSearch(String query, Integer limit);
    
    /**
     * 相似商品推荐
     */
    List<ProductEmbeddingVO> similarProducts(Long productId, Integer limit);
    
    /**
     * 更新商品向量
     */
    void updateProductEmbedding(Long productId);
}
```

**文件**：`src/main/java/com/mall/module/ai/service/impl/SemanticSearchServiceImpl.java`

```java
@Service
@Slf4j
public class SemanticSearchServiceImpl implements SemanticSearchService {
    
    @Autowired
    private EmbeddingService embeddingService;
    
    @Autowired
    private EmbeddingMapper embeddingMapper;
    
    @Autowired
    private ProductSpuMapper spuMapper;
    
    private static final double SIMILARITY_THRESHOLD = 0.7;
    
    @Override
    public List<ProductEmbeddingVO> semanticSearch(String query, Integer limit) {
        // 1. 将查询文本向量化
        List<Float> queryEmbedding = embeddingService.embed(query);
        String embeddingStr = convertToVectorString(queryEmbedding);
        
        // 2. 执行向量相似度搜索
        List<ProductEmbeddingVO> results = embeddingMapper.similaritySearch(
            embeddingStr, limit, SIMILARITY_THRESHOLD
        );
        
        return results;
    }
    
    @Override
    public List<ProductEmbeddingVO> similarProducts(Long productId, Integer limit) {
        // 1. 获取商品的向量
        List<ProductEmbeddingVO> productEmbedding = embeddingMapper.similaritySearch(
            getProductEmbedding(productId), 1, 1.0
        );
        
        if (productEmbedding.isEmpty()) {
            return Collections.emptyList();
        }
        
        // 2. 搜索相似商品
        String embedding = getProductEmbedding(productId);
        return embeddingMapper.similaritySearch(embedding, limit + 1, SIMILARITY_THRESHOLD)
            .stream()
            .filter(e -> !e.getProductId().equals(productId))
            .limit(limit)
            .collect(Collectors.toList());
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void updateProductEmbedding(Long productId) {
        // 1. 获取商品信息
        ProductSpu spu = spuMapper.selectById(productId);
        if (spu == null) {
            throw new BusinessException("商品不存在");
        }
        
        // 2. 构建需要向量化的文本
        String content = buildEmbeddingContent(spu);
        
        // 3. 向量化
        List<Float> embedding = embeddingService.embed(content);
        String embeddingStr = convertToVectorString(embedding);
        
        // 4. 更新或插入向量
        int rows = embeddingMapper.updateEmbedding(productId, content, embeddingStr);
        if (rows == 0) {
            embeddingMapper.insertEmbedding(productId, content, embeddingStr);
        }
    }
    
    /**
     * 构建需要向量化的文本
     */
    private String buildEmbeddingContent(ProductSpu spu) {
        StringBuilder sb = new StringBuilder();
        sb.append(spu.getName());
        if (StringUtils.isNotBlank(spu.getDescription())) {
            sb.append(" ").append(spu.getDescription());
        }
        if (spu.getAttributes() != null) {
            spu.getAttributes().values().forEach(v -> sb.append(" ").append(v));
        }
        return sb.toString();
    }
    
    /**
     * 将 List<Float> 转换为 PostgreSQL vector 字符串
     */
    private String convertToVectorString(List<Float> embedding) {
        return "[" + embedding.stream()
            .map(String::valueOf)
            .collect(Collectors.joining(",")) + "]";
    }
    
    private String getProductEmbedding(Long productId) {
        // 从数据库获取商品向量
        // 实现省略
        return "";
    }
}
```

---

### 任务4：搜索 Controller

**文件**：`src/main/java/com/mall/module/product/controller/SearchController.java`

```java
@RestController
@RequestMapping("/api/search")
@Slf4j
public class SearchController {
    
    @Autowired
    private SearchService searchService;
    
    @Autowired
    private SemanticSearchService semanticSearchService;
    
    /**
     * 全文搜索
     */
    @GetMapping("/fulltext")
    public Result<PageResult<ProductListVO>> fullTextSearch(@Valid SearchDTO dto) {
        PageResult<ProductListVO> result = searchService.fullTextSearch(dto);
        return Result.success(result);
    }
    
    /**
     * 搜索建议
     */
    @GetMapping("/suggestions")
    public Result<List<String>> getSearchSuggestions(
            @RequestParam String keyword,
            @RequestParam(defaultValue = "10") Integer limit) {
        List<String> suggestions = searchService.getSearchSuggestions(keyword, limit);
        return Result.success(suggestions);
    }
    
    /**
     * 热门搜索
     */
    @GetMapping("/hot")
    public Result<List<String>> getHotSearches(
            @RequestParam(defaultValue = "10") Integer limit) {
        List<String> hotSearches = searchService.getHotSearches(limit);
        return Result.success(hotSearches);
    }
    
    /**
     * 语义搜索
     */
    @GetMapping("/semantic")
    public Result<List<ProductEmbeddingVO>> semanticSearch(
            @RequestParam String query,
            @RequestParam(defaultValue = "10") Integer limit) {
        List<ProductEmbeddingVO> results = semanticSearchService.semanticSearch(query, limit);
        return Result.success(results);
    }
    
    /**
     * 相似商品推荐
     */
    @GetMapping("/similar/{productId}")
    public Result<List<ProductEmbeddingVO>> similarProducts(
            @PathVariable Long productId,
            @RequestParam(defaultValue = "10") Integer limit) {
        List<ProductEmbeddingVO> results = semanticSearchService.similarProducts(productId, limit);
        return Result.success(results);
    }
}
```

---

### 任务5：分区表设计（可选）

**目标**：为大数据量表设计分区

**文件**：`src/main/resources/sql/partition.sql`

```sql
-- 订单表分区设计
CREATE TABLE order_info (
    id BIGINT,
    user_id BIGINT NOT NULL,
    order_no VARCHAR(50) NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    status INTEGER NOT NULL,
    create_time TIMESTAMP NOT NULL,
    update_time TIMESTAMP
) PARTITION BY RANGE (create_time);

-- 创建月分区
CREATE TABLE order_info_2024_01 PARTITION OF order_info
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE order_info_2024_02 PARTITION OF order_info
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

-- 自动创建分区的函数
CREATE OR REPLACE FUNCTION create_monthly_partition()
RETURNS void AS $$
DECLARE
    next_month date;
    partition_name text;
    start_date text;
    end_date text;
BEGIN
    next_month := date_trunc('month', CURRENT_DATE + interval '1 month');
    partition_name := 'order_info_' || to_char(next_month, 'YYYY_MM');
    start_date := to_char(next_month, 'YYYY-MM-DD');
    end_date := to_char(next_month + interval '1 month', 'YYYY-MM-DD');
    
    EXECUTE format(
        'CREATE TABLE IF NOT EXISTS %I PARTITION OF order_info FOR VALUES FROM (%L) TO (%L)',
        partition_name, start_date, end_date
    );
END;
$$ LANGUAGE plpgsql;

-- 每月自动创建分区（通过 pg_cron 扩展）
-- SELECT cron.schedule('0 0 1 * *', 'SELECT create_monthly_partition()');
```

---

## 验收标准

### 1. JSONB 应用 (25分)

- [ ] 正确使用 JSONB 存储扩展属性
- [ ] JSONB 查询性能良好
- [ ] 创建了 GIN 索引
- [ ] 支持动态属性查询

### 2. 全文搜索 (25分)

- [ ] 搜索向量正确创建
- [ ] 使用了中文分词
- [ ] 支持权重排序
- [ ] 搜索性能良好

### 3. pgvector 应用 (25分)

- [ ] 向量表设计合理
- [ ] 向量索引创建正确
- [ ] 相似度查询正确
- [ ] 支持阈值过滤

### 4. 性能优化 (25分)

- [ ] 索引设计合理
- [ ] 查询性能达标
- [ ] 无慢查询
- [ ] 支持大数据量

---

## 大模型辅助提示词

完成代码后，使用以下提示词让我进行审查：

```
我现在完成了第三阶段的 PostgreSQL 高级应用代码。

请作为 PostgreSQL 专家，对我的代码进行企业级审查。

审查维度：
1. 表结构设计
2. 索引设计
3. SQL 性能
4. JSONB 应用
5. 全文搜索实现
6. pgvector 应用

请给出：
1. 问题列表（严重程度：高/中/低）
2. 修改方案
3. 优化建议

我的代码如下：
[粘贴你的代码]
```

---

## 完成检查清单

- [ ] JSONB 字段创建成功
- [ ] JSONB 查询测试通过
- [ ] 全文搜索功能正常
- [ ] 搜索建议功能正常
- [ ] pgvector 扩展安装成功
- [ ] 向量存储功能正常
- [ ] 语义搜索功能正常
- [ ] 相似商品推荐正常

---

**下一步**：完成代码后，告诉我进行审查。审查通过后，进入第四阶段。
