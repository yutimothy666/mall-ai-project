# 第六阶段：AI 增强商城

**预计时间**：4周  
**前置条件**：完成第五阶段  
**当前状态**：待开始

---

## 学习目标

掌握 AI 能力集成：

- [ ] RAG（检索增强生成）原理
- [ ] 文档向量化
- [ ] 向量检索
- [ ] Prompt 工程
- [ ] 智能客服系统
- [ ] 商品知识库

---

## 知识点清单

### 1. RAG 核心概念

```
RAG 流程：
1. 数据采集 → 文档收集
2. 文档切片 → 分块处理
3. 向量化 → Embedding
4. 向量存储 → pgvector
5. 检索 → 相似度搜索
6. 生成 → LLM 回答
```

### 2. 文档处理

| 步骤 | 工具 | 说明 |
|------|------|------|
| 文档解析 | Apache Tika | PDF/Word/Excel |
| 文本切片 | LangChain4j | 分块处理 |
| 向量化 | OpenAI/本地模型 | 生成向量 |
| 存储 | pgvector | 向量数据库 |

### 3. 检索策略

| 策略 | 说明 |
|------|------|
| 向量检索 | 语义相似度 |
| 关键词检索 | 传统搜索 |
| 混合检索 | 结合两者 |
| 重排序 | 结果优化 |

---

## 实战任务

### 任务1：AI 依赖配置

**文件**：`pom.xml` 添加依赖

```xml
<!-- LangChain4j -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-spring-boot-starter</artifactId>
    <version>0.24.0</version>
</dependency>

<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-spring-boot-starter</artifactId>
    <version>0.24.0</version>
</dependency>

<!-- Apache Tika（文档解析） -->
<dependency>
    <groupId>org.apache.tika</groupId>
    <artifactId>tika-core</artifactId>
    <version>2.9.1</version>
</dependency>
```

**文件**：`application.yml` 添加配置

```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}
      model-name: gpt-3.5-turbo
      temperature: 0.7
      max-tokens: 2000
    embedding-model:
      api-key: ${OPENAI_API_KEY}
      model-name: text-embedding-ada-002

ai:
  knowledge-base:
    chunk-size: 500
    chunk-overlap: 50
    top-k: 5
    similarity-threshold: 0.7
```

---

### 任务2：文档处理服务

#### 2.1 文档处理接口

**文件**：`src/main/java/com/mall/module/ai/service/DocumentService.java`

```java
public interface DocumentService {
    
    /**
     * 上传文档
     */
    DocumentUploadVO uploadDocument(MultipartFile file, DocumentUploadDTO dto);
    
    /**
     * 处理文档（切片 + 向量化）
     */
    void processDocument(Long documentId);
    
     * 删除文档
     */
    void deleteDocument(Long documentId);
    
    /**
     * 查询文档列表
     */
    List<DocumentVO> getDocuments(Long knowledgeBaseId);
}
```

#### 2.2 文档处理实现

**文件**：`src/main/java/com/mall/module/ai/service/impl/DocumentServiceImpl.java`

```java
@Service
@Slf4j
public class DocumentServiceImpl implements DocumentService {
    
    @Autowired
    private DocumentMapper documentMapper;
    
    @Autowired
    private DocumentChunkMapper chunkMapper;
    
    @Autowired
    private EmbeddingService embeddingService;
    
    @Autowired
    private MinioClient minioClient;
    
    @Value("${ai.knowledge-base.chunk-size}")
    private Integer chunkSize;
    
    @Value("${ai.knowledge-base.chunk-overlap}")
    private Integer chunkOverlap;
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public DocumentUploadVO uploadDocument(MultipartFile file, DocumentUploadDTO dto) {
        // 1. 验证文件类型
        validateFileType(file);
        
        // 2. 上传文件到 MinIO
        String filePath = uploadToMinio(file);
        
        // 3. 保存文档记录
        Document document = new Document();
        document.setName(dto.getName());
        document.setFilePath(filePath);
        document.setFileType(getFileType(file.getOriginalFilename()));
        document.setFileSize(file.getSize());
        document.setKnowledgeBaseId(dto.getKnowledgeBaseId());
        document.setStatus(0);  // 0-待处理
        documentMapper.insert(document);
        
        // 4. 异步处理文档
        processDocumentAsync(document.getId());
        
        DocumentUploadVO vo = new DocumentUploadVO();
        vo.setDocumentId(document.getId());
        vo.setName(document.getName());
        vo.setStatus("待处理");
        return vo;
    }
    
    @Async
    public void processDocumentAsync(Long documentId) {
        try {
            processDocument(documentId);
        } catch (Exception e) {
            log.error("处理文档失败，documentId={}", documentId, e);
            // 更新状态为失败
            Document update = new Document();
            update.setId(documentId);
            update.setStatus(-1);
            update.setErrorMsg(e.getMessage());
            documentMapper.updateById(update);
        }
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void processDocument(Long documentId) {
        // 1. 获取文档信息
        Document document = documentMapper.selectById(documentId);
        if (document == null) {
            throw new BusinessException("文档不存在");
        }
        
        // 2. 更新状态为处理中
        Document update = new Document();
        update.setId(documentId);
        update.setStatus(1);  // 1-处理中
        documentMapper.updateById(update);
        
        // 3. 解析文档内容
        String content = parseDocument(document.getFilePath(), document.getFileType());
        
        // 4. 文本切片
        List<String> chunks = splitText(content);
        
        // 5. 批量向量化
        List<List<Float>> embeddings = embeddingService.batchEmbed(chunks);
        
        // 6. 保存切片和向量
        for (int i = 0; i < chunks.size(); i++) {
            DocumentChunk chunk = new DocumentChunk();
            chunk.setDocumentId(documentId);
            chunk.setContent(chunks.get(i));
            chunk.setChunkIndex(i);
            chunk.setEmbedding(convertToVectorString(embeddings.get(i)));
            chunkMapper.insert(chunk);
        }
        
        // 7. 更新状态为完成
        update.setStatus(2);  // 2-已完成
        update.setChunkCount(chunks.size());
        documentMapper.updateById(update);
        
        log.info("文档处理完成，documentId={}, chunks={}", documentId, chunks.size());
    }
    
    /**
     * 解析文档内容
     */
    private String parseDocument(String filePath, String fileType) {
        try {
            // 从 MinIO 下载文件
            InputStream inputStream = minioClient.getObject(
                GetObjectArgs.builder()
                    .bucket("documents")
                    .object(filePath)
                    .build()
            );
            
            // 使用 Tika 解析
            Tika tika = new Tika();
            return tika.parseToString(inputStream);
        } catch (Exception e) {
            throw new BusinessException("文档解析失败");
        }
    }
    
    /**
     * 文本切片
     */
    private List<String> splitText(String content) {
        List<String> chunks = new ArrayList<>();
        
        // 简单实现：按字符数切分
        int start = 0;
        while (start < content.length()) {
            int end = Math.min(start + chunkSize, content.length());
            
            // 尝试在句号、换行符处断句
            if (end < content.length()) {
                int lastPeriod = content.lastIndexOf("。", end);
                int lastNewline = content.lastIndexOf("\n", end);
                int breakPoint = Math.max(lastPeriod, lastNewline);
                
                if (breakPoint > start) {
                    end = breakPoint + 1;
                }
            }
            
            String chunk = content.substring(start, end).trim();
            if (!chunk.isEmpty()) {
                chunks.add(chunk);
            }
            
            start = end - chunkOverlap;
        }
        
        return chunks;
    }
    
    private String convertToVectorString(List<Float> embedding) {
        return "[" + embedding.stream()
            .map(String::valueOf)
            .collect(Collectors.joining(",")) + "]";
    }
}
```

---

### 任务3：知识库服务

#### 3.1 知识库接口

**文件**：`src/main/java/com/mall/module/ai/service/KnowledgeBaseService.java`

```java
public interface KnowledgeBaseService {
    
    /**
     * 创建知识库
     */
    KnowledgeBaseVO createKnowledgeBase(KnowledgeBaseCreateDTO dto);
    
    /**
     * 知识库问答
     */
    KnowledgeBaseAnswerVO askQuestion(KnowledgeBaseAskDTO dto);
    
    /**
     * 相似内容检索
     */
    List<DocumentChunkVO> searchSimilar(Long knowledgeBaseId, String query, Integer topK);
    
    /**
     * 删除知识库
     */
    void deleteKnowledgeBase(Long knowledgeBaseId);
}
```

#### 3.2 知识库实现

**文件**：`src/main/java/com/mall/module/ai/service/impl/KnowledgeBaseServiceImpl.java`

```java
@Service
@Slf4j
public class KnowledgeBaseServiceImpl implements KnowledgeBaseService {
    
    @Autowired
    private KnowledgeBaseMapper knowledgeBaseMapper;
    
    @Autowired
    private DocumentChunkMapper chunkMapper;
    
    @Autowired
    private EmbeddingService embeddingService;
    
    @Autowired
    private ChatLanguageModel chatModel;
    
    @Value("${ai.knowledge-base.top-k:5}")
    private Integer topK;
    
    @Value("${ai.knowledge-base.similarity-threshold:0.7}")
    private Double similarityThreshold;
    
    @Override
    public KnowledgeBaseAnswerVO askQuestion(KnowledgeBaseAskDTO dto) {
        // 1. 查询向量化
        List<Float> queryEmbedding = embeddingService.embed(dto.getQuestion());
        String embeddingStr = convertToVectorString(queryEmbedding);
        
        // 2. 检索相似内容
        List<DocumentChunkVO> similarChunks = chunkMapper.searchSimilar(
            dto.getKnowledgeBaseId(),
            embeddingStr,
            topK,
            similarityThreshold
        );
        
        if (similarChunks.isEmpty()) {
            KnowledgeBaseAnswerVO vo = new KnowledgeBaseAnswerVO();
            vo.setAnswer("抱歉，我没有找到相关的答案。");
            vo.setSources(Collections.emptyList());
            return vo;
        }
        
        // 3. 构建 Prompt
        String prompt = buildPrompt(dto.getQuestion(), similarChunks);
        
        // 4. 调用 LLM 生成答案
        String answer = chatModel.generate(prompt);
        
        // 5. 构建返回结果
        KnowledgeBaseAnswerVO vo = new KnowledgeBaseAnswerVO();
        vo.setAnswer(answer);
        vo.setSources(similarChunks.stream()
            .map(chunk -> {
                KnowledgeBaseAnswerVO.Source source = new KnowledgeBaseAnswerVO.Source();
                source.setContent(chunk.getContent());
                source.setDocumentName(chunk.getDocumentName());
                source.setSimilarity(chunk.getSimilarity());
                return source;
            })
            .collect(Collectors.toList()));
        
        return vo;
    }
    
    /**
     * 构建 Prompt
     */
    private String buildPrompt(String question, List<DocumentChunkVO> chunks) {
        StringBuilder prompt = new StringBuilder();
        
        prompt.append("你是一个专业的客服助手。请根据以下参考资料回答用户的问题。\n\n");
        prompt.append("参考资料：\n");
        
        for (int i = 0; i < chunks.size(); i++) {
            prompt.append(String.format("[%d] %s\n\n", i + 1, chunks.get(i).getContent()));
        }
        
        prompt.append("用户问题：").append(question).append("\n\n");
        prompt.append("请根据参考资料回答问题。如果参考资料中没有相关信息，请说明无法回答。");
        prompt.append("回答要简洁、准确、专业。");
        
        return prompt.toString();
    }
    
    @Override
    public List<DocumentChunkVO> searchSimilar(Long knowledgeBaseId, String query, Integer topK) {
        // 1. 查询向量化
        List<Float> queryEmbedding = embeddingService.embed(query);
        String embeddingStr = convertToVectorString(queryEmbedding);
        
        // 2. 检索相似内容
        return chunkMapper.searchSimilar(knowledgeBaseId, embeddingStr, topK, 0.0);
    }
}
```

---

### 任务4：智能客服系统

#### 4.1 客服接口

**文件**：`src/main/java/com/mall/module/ai/service/CustomerServiceService.java`

```java
public interface CustomerServiceService {
    
    /**
     * 客服问答
     */
    CustomerServiceAnswerVO chat(CustomerServiceAskDTO dto);
    
    /**
     * 商品咨询
     */
    CustomerServiceAnswerVO productConsultation(Long productId, String question);
    
    /**
     * 售后咨询
     */
    CustomerServiceAnswerVO afterSaleConsultation(Long orderId, String question);
    
    /**
     * 获取聊天历史
     */
    List<ChatHistoryVO> getChatHistory(Long userId, Integer limit);
}
```

#### 4.2 客服实现

**文件**：`src/main/java/com/mall/module/ai/service/impl/CustomerServiceServiceImpl.java`

```java
@Service
@Slf4j
public class CustomerServiceServiceImpl implements CustomerServiceService {
    
    @Autowired
    private ChatLanguageModel chatModel;
    
    @Autowired
    private KnowledgeBaseService knowledgeBaseService;
    
    @Autowired
    private ProductService productService;
    
    @Autowired
    private OrderService orderService;
    
    @Autowired
    private ChatHistoryMapper chatHistoryMapper;
    
    @Override
    public CustomerServiceAnswerVO chat(CustomerServiceAskDTO dto) {
        // 1. 分析问题类型
        QuestionType questionType = analyzeQuestion(dto.getQuestion());
        
        // 2. 根据类型处理
        CustomerServiceAnswerVO answer;
        switch (questionType) {
            case PRODUCT:
                answer = handleProductQuestion(dto);
                break;
            case ORDER:
                answer = handleOrderQuestion(dto);
                break;
            case AFTER_SALE:
                answer = handleAfterSaleQuestion(dto);
                break;
            default:
                answer = handleGeneralQuestion(dto);
                break;
        }
        
        // 3. 保存聊天历史
        saveChatHistory(dto.getUserId(), dto.getQuestion(), answer.getAnswer());
        
        return answer;
    }
    
    /**
     * 分析问题类型
     */
    private QuestionType analyzeQuestion(String question) {
        // 使用关键词匹配或 LLM 分类
        if (question.contains("商品") || question.contains("产品") || question.contains("价格")) {
            return QuestionType.PRODUCT;
        } else if (question.contains("订单") || question.contains("物流") || question.contains("发货")) {
            return QuestionType.ORDER;
        } else if (question.contains("退款") || question.contains("退货") || question.contains("售后")) {
            return QuestionType.AFTER_SALE;
        } else {
            return QuestionType.GENERAL;
        }
    }
    
    /**
     * 处理商品问题
     */
    private CustomerServiceAnswerVO handleProductQuestion(CustomerServiceAskDTO dto) {
        // 1. 从知识库检索
        KnowledgeBaseAskDTO kbAsk = new KnowledgeBaseAskDTO();
        kbAsk.setKnowledgeBaseId(getProductKnowledgeBaseId());
        kbAsk.setQuestion(dto.getQuestion());
        
        KnowledgeBaseAnswerVO kbAnswer = knowledgeBaseService.askQuestion(kbAsk);
        
        // 2. 如果有商品ID，获取商品信息
        if (dto.getProductId() != null) {
            ProductInfo product = productService.getProductInfo(dto.getProductId());
            // 补充商品信息到答案
        }
        
        CustomerServiceAnswerVO answer = new CustomerServiceAnswerVO();
        answer.setAnswer(kbAnswer.getAnswer());
        answer.setSources(kbAnswer.getSources());
        answer.setQuestionType("PRODUCT");
        
        return answer;
    }
    
    /**
     * 处理通用问题
     */
    private CustomerServiceAnswerVO handleGeneralQuestion(CustomerServiceAskDTO dto) {
        // 使用 LLM 直接回答
        String prompt = buildGeneralPrompt(dto.getQuestion());
        String answerText = chatModel.generate(prompt);
        
        CustomerServiceAnswerVO answer = new CustomerServiceAnswerVO();
        answer.setAnswer(answerText);
        answer.setQuestionType("GENERAL");
        
        return answer;
    }
    
    private String buildGeneralPrompt(String question) {
        return "你是一个专业的电商客服助手。请用友好、专业的语气回答以下问题。\n\n" +
               "问题：" + question + "\n\n" +
               "回答要简洁、准确、有帮助。";
    }
    
    private void saveChatHistory(Long userId, String question, String answer) {
        ChatHistory history = new ChatHistory();
        history.setUserId(userId);
        history.setQuestion(question);
        history.setAnswer(answer);
        chatHistoryMapper.insert(history);
    }
}
```

#### 4.3 客服 Controller

**文件**：`src/main/java/com/mall/module/ai/controller/CustomerServiceController.java`

```java
@RestController
@RequestMapping("/api/ai/customer-service")
@Slf4j
public class CustomerServiceController {
    
    @Autowired
    private CustomerServiceService customerServiceService;
    
    @PostMapping("/chat")
    public Result<CustomerServiceAnswerVO> chat(
            @Valid @RequestBody CustomerServiceAskDTO dto,
            @RequestHeader("X-User-Id") Long userId) {
        dto.setUserId(userId);
        CustomerServiceAnswerVO answer = customerServiceService.chat(dto);
        return Result.success(answer);
    }
    
    @GetMapping("/product/{productId}")
    public Result<CustomerServiceAnswerVO> productConsultation(
            @PathVariable Long productId,
            @RequestParam String question) {
        CustomerServiceAnswerVO answer = customerServiceService.productConsultation(productId, question);
        return Result.success(answer);
    }
    
    @GetMapping("/order/{orderId}")
    public Result<CustomerServiceAnswerVO> orderConsultation(
            @PathVariable Long orderId,
            @RequestParam String question) {
        CustomerServiceAnswerVO answer = customerServiceService.afterSaleConsultation(orderId, question);
        return Result.success(answer);
    }
    
    @GetMapping("/history")
    public Result<List<ChatHistoryVO>> getChatHistory(
            @RequestHeader("X-User-Id") Long userId,
            @RequestParam(defaultValue = "20") Integer limit) {
        List<ChatHistoryVO> history = customerServiceService.getChatHistory(userId, limit);
        return Result.success(history);
    }
}
```

---

### 任务5：商品知识库

#### 5.1 知识库数据采集

**文件**：`src/main/java/com/mall/module/ai/service/KnowledgeCollector.java`

```java
@Component
@Slf4j
public class KnowledgeCollector {
    
    @Autowired
    private DocumentService documentService;
    
    @Autowired
    private ProductService productService;
    
    /**
     * 采集商品知识
     */
    @Async
    public void collectProductKnowledge(Long productId) {
        try {
            // 1. 获取商品信息
            ProductDetailVO product = productService.getProductDetail(productId);
            
            // 2. 构建知识文本
            String knowledge = buildProductKnowledge(product);
            
            // 3. 保存到知识库
            saveToKnowledgeBase(productId, knowledge, "PRODUCT");
            
            log.info("采集商品知识完成，productId={}", productId);
        } catch (Exception e) {
            log.error("采集商品知识失败，productId={}", productId, e);
        }
    }
    
    /**
     * 采集售后知识
     */
    @Async
    public void collectAfterSaleKnowledge() {
        try {
            // 1. 获取售后政策文档
            String afterSalePolicy = getAfterSalePolicy();
            
            // 2. 保存到知识库
            saveToKnowledgeBase(null, afterSalePolicy, "AFTER_SALE");
            
            log.info("采集售后知识完成");
        } catch (Exception e) {
            log.error("采集售后知识失败", e);
        }
    }
    
    private String buildProductKnowledge(ProductDetailVO product) {
        StringBuilder sb = new StringBuilder();
        
        sb.append("商品名称：").append(product.getName()).append("\n");
        sb.append("商品描述：").append(product.getDescription()).append("\n");
        sb.append("价格：").append(product.getSkus().get(0).getPrice()).append("元\n");
        
        if (product.getAttributes() != null) {
            sb.append("商品属性：\n");
            product.getAttributes().forEach(attr -> 
                sb.append("  ").append(attr.getName()).append("：").append(attr.getValue()).append("\n")
            );
        }
        
        if (product.getSpecifications() != null) {
            sb.append("商品规格：\n");
            product.getSpecifications().forEach((key, value) -> 
                sb.append("  ").append(key).append("：").append(value).append("\n")
            );
        }
        
        return sb.toString();
    }
}
```

---

### 任务6：RAG API

#### 6.1 RAG Controller

**文件**：`src/main/java/com/mall/module/ai/controller/RAGController.java`

```java
@RestController
@RequestMapping("/api/ai/rag")
@Slf4j
public class RAGController {
    
    @Autowired
    private KnowledgeBaseService knowledgeBaseService;
    
    @Autowired
    private CustomerServiceService customerServiceService;
    
    @Autowired
    private SemanticSearchService semanticSearchService;
    
    /**
     * 知识库问答
     */
    @PostMapping("/ask")
    public Result<KnowledgeBaseAnswerVO> askQuestion(@Valid @RequestBody KnowledgeBaseAskDTO dto) {
        KnowledgeBaseAnswerVO answer = knowledgeBaseService.askQuestion(dto);
        return Result.success(answer);
    }
    
    /**
     * 商品语义搜索
     */
    @GetMapping("/search/product")
    public Result<List<ProductEmbeddingVO>> searchProduct(
            @RequestParam String query,
            @RequestParam(defaultValue = "10") Integer limit) {
        List<ProductEmbeddingVO> results = semanticSearchService.semanticSearch(query, limit);
        return Result.success(results);
    }
    
    /**
     * 相似商品推荐
     */
    @GetMapping("/recommend/product/{productId}")
    public Result<List<ProductEmbeddingVO>> recommendProduct(
            @PathVariable Long productId,
            @RequestParam(defaultValue = "10") Integer limit) {
        List<ProductEmbeddingVO> results = semanticSearchService.similarProducts(productId, limit);
        return Result.success(results);
    }
    
    /**
     * 智能客服
     */
    @PostMapping("/customer-service/chat")
    public Result<CustomerServiceAnswerVO> customerServiceChat(
            @Valid @RequestBody CustomerServiceAskDTO dto,
            @RequestHeader("X-User-Id") Long userId) {
        dto.setUserId(userId);
        CustomerServiceAnswerVO answer = customerServiceService.chat(dto);
        return Result.success(answer);
    }
}
```

---

### 任务7：数据库设计

**文件**：`src/main/resources/sql/ai.sql`

```sql
-- 知识库表
CREATE TABLE knowledge_base (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description VARCHAR(500),
    type VARCHAR(50),  -- PRODUCT, AFTER_SALE, GENERAL
    status INTEGER DEFAULT 1,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 文档表
CREATE TABLE document (
    id BIGINT PRIMARY KEY,
    knowledge_base_id BIGINT NOT NULL,
    name VARCHAR(200) NOT NULL,
    file_path VARCHAR(500),
    file_type VARCHAR(50),
    file_size BIGINT,
    status INTEGER DEFAULT 0,  -- 0-待处理，1-处理中，2-已完成，-1-失败
    chunk_count INTEGER DEFAULT 0,
    error_msg VARCHAR(500),
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 文档切片表
CREATE TABLE document_chunk (
    id BIGINT PRIMARY KEY,
    document_id BIGINT NOT NULL,
    content TEXT NOT NULL,
    chunk_index INTEGER NOT NULL,
    embedding vector(1536),
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 聊天历史表
CREATE TABLE chat_history (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    question TEXT NOT NULL,
    answer TEXT NOT NULL,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_document_kb ON document(knowledge_base_id);
CREATE INDEX idx_chunk_document ON document_chunk(document_id);
CREATE INDEX idx_chunk_embedding ON document_chunk USING hnsw (embedding vector_cosine_ops);
CREATE INDEX idx_chat_user ON chat_history(user_id);
CREATE INDEX idx_chat_time ON chat_history(create_time);
```

---

## 验收标准

### 1. 文档处理 (25分)

- [ ] 文档上传功能正常
- [ ] 文档解析正确
- [ ] 文本切片合理
- [ ] 向量化成功

### 2. 知识库检索 (25分)

- [ ] 向量检索功能正常
- [ ] 检索结果准确
- [ ] 相似度阈值合理
- [ ] 返回结果数量正确

### 3. 智能问答 (25分)

- [ ] RAG 流程完整
- [ ] Prompt 设计合理
- [ ] 答案质量高
- [ ] 引用来源正确

### 4. 智能客服 (25分)

- [ ] 问题分类正确
- [ ] 回答准确
- [ ] 聊天历史保存
- [ ] 用户体验良好

---

## 大模型辅助提示词

完成代码后，使用以下提示词让我进行审查：

```
我现在完成了第六阶段的 AI 增强商城代码。

请作为 AI 应用架构师，对我的代码进行企业级审查。

审查维度：
1. 数据采集流程
2. 文档切片策略
3. 向量化实现
4. 检索策略
5. Prompt 设计
6. 系统架构

请给出：
1. 问题列表（严重程度：高/中/低）
2. 修改方案
3. 优化建议

我的代码如下：
[粘贴你的代码]
```

---

## 完成检查清单

- [ ] AI 依赖配置成功
- [ ] 文档上传功能正常
- [ ] 文档解析功能正常
- [ ] 文本切片功能正常
- [ ] 向量化功能正常
- [ ] 知识库创建功能正常
- [ ] 问答功能正常
- [ ] 智能客服功能正常
- [ ] 商品推荐功能正常

---

**下一步**：完成代码后，告诉我进行审查。审查通过后，进入性能优化阶段。
