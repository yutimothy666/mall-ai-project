# 第五阶段：Redis + MQ

**预计时间**：3周  
**前置条件**：完成第四阶段  
**当前状态**：待开始

---

## 学习目标

掌握分布式系统核心组件：

- [ ] Redis 缓存设计
- [ ] Redis 分布式锁
- [ ] 消息队列（RabbitMQ/Kafka）
- [ ] 数据一致性保证
- [ ] 幂等性处理
- [ ] 高并发处理

---

## 知识点清单

### 1. Redis 应用场景

| 场景 | 数据结构 | 说明 |
|------|----------|------|
| 购物车 | Hash | 用户ID为key，商品ID为field |
| 库存缓存 | String | 使用原子操作扣减 |
| 热点商品 | String | 缓存热门商品信息 |
| 分布式锁 | String + SETNX | 防止并发操作 |
| 排行榜 | Sorted Set | 销量排行 |
| 限流 | String + 滑动窗口 | 接口限流 |

### 2. 消息队列应用场景

| 场景 | 说明 |
|------|------|
| 订单超时取消 | 延时消息 |
| 库存扣减 | 异步处理 |
| 支付通知 | 事件驱动 |
| 日志收集 | 异步处理 |
| 搜索索引更新 | 数据同步 |

### 3. RabbitMQ 核心概念

```
Producer → Exchange → Queue → Consumer

Exchange类型：
- Direct：精确匹配
- Fanout：广播
- Topic：通配符匹配
- Headers：头部匹配
```

---

## 实战任务

### 任务1：Redis 配置

#### 1.1 Redis 配置类

**文件**：`src/main/java/com/mall/config/RedisConfig.java`

```java
@Configuration
public class RedisConfig {
    
    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        
        // 使用 Jackson 序列化
        Jackson2JsonRedisSerializer<Object> serializer = new Jackson2JsonRedisSerializer<>(Object.class);
        ObjectMapper mapper = new ObjectMapper();
        mapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
        mapper.activateDefaultTyping(LaissezFaireSubTypeValidator.instance, ObjectMapper.DefaultTyping.NON_FINAL);
        serializer.setObjectMapper(mapper);
        
        // String 序列化
        StringRedisSerializer stringSerializer = new StringRedisSerializer();
        
        template.setKeySerializer(stringSerializer);
        template.setHashKeySerializer(stringSerializer);
        template.setValueSerializer(serializer);
        template.setHashValueSerializer(serializer);
        template.afterPropertiesSet();
        
        return template;
    }
    
    @Bean
    public CacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofHours(1))
            .serializeKeysWith(RedisSerializationContext.SerializationPair.fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(new Jackson2JsonRedisSerializer<>(Object.class)))
            .disableCachingNullValues();
        
        return RedisCacheManager.builder(factory)
            .cacheDefaults(config)
            .build();
    }
}
```

#### 1.2 application.yml 配置

```yaml
spring:
  redis:
    host: localhost
    port: 6379
    password: 
    database: 0
    lettuce:
      pool:
        max-active: 8
        max-idle: 8
        min-idle: 0
        max-wait: -1ms
```

---

### 任务2：购物车服务

#### 2.1 购物车服务接口

**文件**：`src/main/java/com/mall/module/cart/service/CartService.java`

```java
public interface CartService {
    
    /**
     * 添加商品到购物车
     */
    void addToCart(Long userId, CartItemDTO dto);
    
    /**
     * 更新购物车商品数量
     */
    void updateQuantity(Long userId, Long skuId, Integer quantity);
    
    /**
     * 删除购物车商品
     */
    void removeFromCart(Long userId, List<Long> skuIds);
    
    /**
     * 清空购物车
     */
    void clearCart(Long userId);
    
    /**
     * 获取购物车列表
     */
    List<CartItemVO> getCartItems(Long userId);
    
    /**
     * 选中/取消选中商品
     */
    void checkItem(Long userId, Long skuId, Boolean checked);
    
    /**
     * 全选/取消全选
     */
    void checkAll(Long userId, Boolean checked);
}
```

#### 2.2 购物车服务实现

**文件**：`src/main/java/com/mall/module/cart/service/impl/CartServiceImpl.java`

```java
@Service
@Slf4j
public class CartServiceImpl implements CartService {
    
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    
    @Autowired
    private ProductService productService;
    
    private static final String CART_KEY_PREFIX = "cart:";
    
    @Override
    public void addToCart(Long userId, CartItemDTO dto) {
        String key = CART_KEY_PREFIX + userId;
        
        // 1. 查询商品信息
        ProductInfo product = productService.getProductInfo(dto.getSkuId());
        if (product == null) {
            throw new BusinessException("商品不存在");
        }
        
        // 2. 检查库存
        if (product.getStock() < dto.getQuantity()) {
            throw new BusinessException("库存不足");
        }
        
        // 3. 构建购物车项
        CartItemVO item = new CartItemVO();
        item.setSkuId(dto.getSkuId());
        item.setProductId(product.getProductId());
        item.setProductName(product.getProductName());
        item.setSkuName(product.getSkuName());
        item.setProductImage(product.getProductImage());
        item.setPrice(product.getPrice());
        item.setQuantity(dto.getQuantity());
        item.setChecked(true);
        
        // 4. 存入 Redis Hash
        redisTemplate.opsForHash().put(key, dto.getSkuId().toString(), item);
        
        log.info("添加购物车成功，userId={}, skuId={}", userId, dto.getSkuId());
    }
    
    @Override
    public void updateQuantity(Long userId, Long skuId, Integer quantity) {
        String key = CART_KEY_PREFIX + userId;
        
        // 1. 获取购物车项
        CartItemVO item = (CartItemVO) redisTemplate.opsForHash().get(key, skuId.toString());
        if (item == null) {
            throw new BusinessException("购物车中无此商品");
        }
        
        // 2. 检查库存
        ProductInfo product = productService.getProductInfo(skuId);
        if (product.getStock() < quantity) {
            throw new BusinessException("库存不足");
        }
        
        // 3. 更新数量
        item.setQuantity(quantity);
        redisTemplate.opsForHash().put(key, skuId.toString(), item);
        
        log.info("更新购物车数量成功，userId={}, skuId={}, quantity={}", userId, skuId, quantity);
    }
    
    @Override
    public void removeFromCart(Long userId, List<Long> skuIds) {
        String key = CART_KEY_PREFIX + userId;
        
        // 批量删除
        List<String> hashKeys = skuIds.stream()
            .map(Object::toString)
            .collect(Collectors.toList());
        
        redisTemplate.opsForHash().delete(key, hashKeys.toArray());
        
        log.info("删除购物车商品成功，userId={}, skuIds={}", userId, skuIds);
    }
    
    @Override
    public void clearCart(Long userId) {
        String key = CART_KEY_PREFIX + userId;
        redisTemplate.delete(key);
        
        log.info("清空购物车成功，userId={}", userId);
    }
    
    @Override
    public List<CartItemVO> getCartItems(Long userId) {
        String key = CART_KEY_PREFIX + userId;
        
        Map<Object, Object> entries = redisTemplate.opsForHash().entries(key);
        
        return entries.values().stream()
            .map(obj -> (CartItemVO) obj)
            .sorted(Comparator.comparing(CartItemVO::getCreateTime).reversed())
            .collect(Collectors.toList());
    }
    
    @Override
    public void checkItem(Long userId, Long skuId, Boolean checked) {
        String key = CART_KEY_PREFIX + userId;
        
        CartItemVO item = (CartItemVO) redisTemplate.opsForHash().get(key, skuId.toString());
        if (item == null) {
            throw new BusinessException("购物车中无此商品");
        }
        
        item.setChecked(checked);
        redisTemplate.opsForHash().put(key, skuId.toString(), item);
    }
    
    @Override
    public void checkAll(Long userId, Boolean checked) {
        String key = CART_KEY_PREFIX + userId;
        
        Map<Object, Object> entries = redisTemplate.opsForHash().entries(key);
        
        entries.forEach((k, v) -> {
            CartItemVO item = (CartItemVO) v;
            item.setChecked(checked);
            redisTemplate.opsForHash().put(key, k.toString(), item);
        });
    }
}
```

#### 2.3 购物车 Controller

**文件**：`src/main/java/com/mall/module/cart/controller/CartController.java`

```java
@RestController
@RequestMapping("/api/cart")
@Slf4j
public class CartController {
    
    @Autowired
    private CartService cartService;
    
    @PostMapping
    public Result<Void> addToCart(
            @Valid @RequestBody CartItemDTO dto,
            @RequestHeader("X-User-Id") Long userId) {
        cartService.addToCart(userId, dto);
        return Result.success();
    }
    
    @PutMapping("/{skuId}")
    public Result<Void> updateQuantity(
            @PathVariable Long skuId,
            @RequestParam Integer quantity,
            @RequestHeader("X-User-Id") Long userId) {
        cartService.updateQuantity(userId, skuId, quantity);
        return Result.success();
    }
    
    @DeleteMapping
    public Result<Void> removeFromCart(
            @RequestBody List<Long> skuIds,
            @RequestHeader("X-User-Id") Long userId) {
        cartService.removeFromCart(userId, skuIds);
        return Result.success();
    }
    
    @DeleteMapping("/clear")
    public Result<Void> clearCart(@RequestHeader("X-User-Id") Long userId) {
        cartService.clearCart(userId);
        return Result.success();
    }
    
    @GetMapping
    public Result<List<CartItemVO>> getCartItems(@RequestHeader("X-User-Id") Long userId) {
        List<CartItemVO> items = cartService.getCartItems(userId);
        return Result.success(items);
    }
    
    @PutMapping("/{skuId}/check")
    public Result<Void> checkItem(
            @PathVariable Long skuId,
            @RequestParam Boolean checked,
            @RequestHeader("X-User-Id") Long userId) {
        cartService.checkItem(userId, skuId, checked);
        return Result.success();
    }
    
    @PutMapping("/check-all")
    public Result<Void> checkAll(
            @RequestParam Boolean checked,
            @RequestHeader("X-User-Id") Long userId) {
        cartService.checkAll(userId, checked);
        return Result.success();
    }
}
```

---

### 任务3：分布式锁

#### 3.1 分布式锁工具类

**文件**：`src/main/java/com/mall/common/lock/RedisLock.java`

```java
@Component
@Slf4j
public class RedisLock {
    
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    
    private static final String LOCK_PREFIX = "lock:";
    private static final long DEFAULT_EXPIRE = 10;  // 默认过期时间（秒）
    
    /**
     * 尝试获取锁
     * @param lockKey 锁的key
     * @param requestId 请求ID（用于释放锁）
     * @param expireTime 过期时间（秒）
     * @return 是否获取成功
     */
    public boolean tryLock(String lockKey, String requestId, long expireTime) {
        String key = LOCK_PREFIX + lockKey;
        
        Boolean result = redisTemplate.opsForValue()
            .setIfAbsent(key, requestId, expireTime, TimeUnit.SECONDS);
        
        return Boolean.TRUE.equals(result);
    }
    
    /**
     * 尝试获取锁（使用默认过期时间）
     */
    public boolean tryLock(String lockKey, String requestId) {
        return tryLock(lockKey, requestId, DEFAULT_EXPIRE);
    }
    
    /**
     * 释放锁
     */
    public void unlock(String lockKey, String requestId) {
        String key = LOCK_PREFIX + lockKey;
        
        // 使用 Lua 脚本保证原子性
        String script = "if redis.call('get', KEYS[1]) == ARGV[1] then " +
                        "return redis.call('del', KEYS[1]) " +
                        "else " +
                        "return 0 " +
                        "end";
        
        DefaultRedisScript<Long> redisScript = new DefaultRedisScript<>(script, Long.class);
        
        Long result = redisTemplate.execute(redisScript, Collections.singletonList(key), requestId);
        
        if (result != null && result > 0) {
            log.info("释放锁成功，key={}", key);
        } else {
            log.warn("释放锁失败，key={}，可能已过期或被其他线程释放", key);
        }
    }
    
    /**
     * 阻塞等待获取锁
     */
    public boolean lock(String lockKey, String requestId, long waitTime, long expireTime) {
        long startTime = System.currentTimeMillis();
        
        while (true) {
            if (tryLock(lockKey, requestId, expireTime)) {
                return true;
            }
            
            // 检查是否超时
            if (System.currentTimeMillis() - startTime > waitTime * 1000) {
                return false;
            }
            
            // 休眠 100 毫秒后重试
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return false;
            }
        }
    }
}
```

#### 3.2 分布式锁注解

**文件**：`src/main/java/com/mall/common/lock/DistributedLock.java`

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface DistributedLock {
    
    /**
     * 锁的key
     */
    String key();
    
    /**
     * 等待时间（秒）
     */
    long waitTime() default 3;
    
    /**
     * 过期时间（秒）
     */
    long expireTime() default 10;
    
    /**
     * 错误信息
     */
    String message() default "操作频繁，请稍后重试";
}
```

#### 3.3 分布式锁切面

**文件**：`src/main/java/com/mall/common/lock/DistributedLockAspect.java`

```java
@Aspect
@Component
@Slf4j
public class DistributedLockAspect {
    
    @Autowired
    private RedisLock redisLock;
    
    @Around("@annotation(distributedLock)")
    public Object around(ProceedingJoinPoint point, DistributedLock distributedLock) throws Throwable {
        String lockKey = distributedLock.key();
        String requestId = UUID.randomUUID().toString();
        
        // 尝试获取锁
        boolean locked = redisLock.lock(
            lockKey, 
            requestId, 
            distributedLock.waitTime(), 
            distributedLock.expireTime()
        );
        
        if (!locked) {
            throw new BusinessException(distributedLock.message());
        }
        
        try {
            // 执行方法
            return point.proceed();
        } finally {
            // 释放锁
            redisLock.unlock(lockKey, requestId);
        }
    }
}
```

#### 3.4 使用示例

```java
@Service
public class SeckillService {
    
    @DistributedLock(key = "seckill:#{#seckillId}", waitTime = 3, expireTime = 10)
    public void seckill(Long seckillId, Long userId) {
        // 秒杀逻辑
    }
}
```

---

### 任务4：消息队列配置

#### 4.1 RabbitMQ 配置

**文件**：`src/main/java/com/mall/config/RabbitMQConfig.java`

```java
@Configuration
public class RabbitMQConfig {
    
    // 订单交换机
    public static final String ORDER_EXCHANGE = "order.exchange";
    
    // 订单队列
    public static final String ORDER_QUEUE = "order.queue";
    
    // 订单延迟队列
    public static final String ORDER_DELAY_QUEUE = "order.delay.queue";
    
    // 库存交换机
    public static final String STOCK_EXCHANGE = "stock.exchange";
    
    // 库存队列
    public static final String STOCK_QUEUE = "stock.queue";
    
    /**
     * 订单交换机
     */
    @Bean
    public DirectExchange orderExchange() {
        return new DirectExchange(ORDER_EXCHANGE);
    }
    
    /**
     * 订单队列
     */
    @Bean
    public Queue orderQueue() {
        return new Queue(ORDER_QUEUE, true);
    }
    
    /**
     * 订单延迟队列
     */
    @Bean
    public Queue orderDelayQueue() {
        return QueueBuilder.durable(ORDER_DELAY_QUEUE)
            .withArgument("x-dead-letter-exchange", ORDER_EXCHANGE)
            .withArgument("x-dead-letter-routing-key", ORDER_QUEUE)
            .withArgument("x-message-ttl", 30 * 60 * 1000)  // 30分钟
            .build();
    }
    
    /**
     * 绑定订单队列
     */
    @Bean
    public Binding orderBinding() {
        return BindingBuilder.bind(orderQueue())
            .to(orderExchange())
            .with("order.create");
    }
    
    /**
     * 绑定订单延迟队列
     */
    @Bean
    public Binding orderDelayBinding() {
        return BindingBuilder.bind(orderDelayQueue())
            .to(orderExchange())
            .with("order.delay");
    }
    
    /**
     * 库存交换机
     */
    @Bean
    public DirectExchange stockExchange() {
        return new DirectExchange(STOCK_EXCHANGE);
    }
    
    /**
     * 库存队列
     */
    @Bean
    public Queue stockQueue() {
        return new Queue(STOCK_QUEUE, true);
    }
    
    /**
     * 绑定库存队列
     */
    @Bean
    public Binding stockBinding() {
        return BindingBuilder.bind(stockQueue())
            .to(stockExchange())
            .with("stock.deduct");
    }
    
    /**
     * 消息转换器
     */
    @Bean
    public MessageConverter messageConverter() {
        return new Jackson2JsonMessageConverter();
    }
}
```

#### 4.2 application.yml 配置

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest
    virtual-host: /
    listener:
      simple:
        acknowledge-mode: manual  # 手动确认
        prefetch: 1
        retry:
          enabled: true
          initial-interval: 3000
          max-attempts: 3
          max-interval: 10000
          multiplier: 2
```

---

### 任务5：消息生产者

#### 5.1 订单消息生产者

**文件**：`src/main/java/com/mall/module/order/mq/OrderProducer.java`

```java
@Component
@Slf4j
public class OrderProducer {
    
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    /**
     * 发送订单创建消息
     */
    public void sendOrderCreateMessage(OrderInfo order) {
        OrderMessage message = new OrderMessage();
        message.setOrderNo(order.getOrderNo());
        message.setUserId(order.getUserId());
        message.setTotalAmount(order.getTotalAmount());
        message.setCreateTime(LocalDateTime.now());
        
        rabbitTemplate.convertAndSend(
            RabbitMQConfig.ORDER_EXCHANGE,
            "order.create",
            message,
            msg -> {
                msg.getMessageProperties().setMessageId(UUID.randomUUID().toString());
                return msg;
            }
        );
        
        log.info("发送订单创建消息，orderNo={}", order.getOrderNo());
    }
    
    /**
     * 发送订单延迟消息（用于超时取消）
     */
    public void sendOrderDelayMessage(String orderNo) {
        OrderMessage message = new OrderMessage();
        message.setOrderNo(orderNo);
        message.setMessageType("TIMEOUT_CANCEL");
        
        rabbitTemplate.convertAndSend(
            RabbitMQConfig.ORDER_EXCHANGE,
            "order.delay",
            message,
            msg -> {
                msg.getMessageProperties().setMessageId(UUID.randomUUID().toString());
                return msg;
            }
        );
        
        log.info("发送订单延迟消息，orderNo={}", orderNo);
    }
    
    /**
     * 发送订单支付成功消息
     */
    public void sendOrderPaidMessage(OrderInfo order) {
        OrderMessage message = new OrderMessage();
        message.setOrderNo(order.getOrderNo());
        message.setUserId(order.getUserId());
        message.setMessageType("ORDER_PAID");
        
        rabbitTemplate.convertAndSend(
            RabbitMQConfig.ORDER_EXCHANGE,
            "order.paid",
            message,
            msg -> {
                msg.getMessageProperties().setMessageId(UUID.randomUUID().toString());
                return msg;
            }
        );
        
        log.info("发送订单支付成功消息，orderNo={}", order.getOrderNo());
    }
}
```

#### 5.2 库存消息生产者

**文件**：`src/main/java/com/mall/module/stock/mq/StockProducer.java`

```java
@Component
@Slf4j
public class StockProducer {
    
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    /**
     * 发送库存扣减消息
     */
    public void sendStockDeductMessage(String orderNo, List<StockItem> items) {
        StockMessage message = new StockMessage();
        message.setOrderNo(orderNo);
        message.setItems(items);
        message.setMessageType("STOCK_DEDUCT");
        
        rabbitTemplate.convertAndSend(
            RabbitMQConfig.STOCK_EXCHANGE,
            "stock.deduct",
            message,
            msg -> {
                msg.getMessageProperties().setMessageId(UUID.randomUUID().toString());
                return msg;
            }
        );
        
        log.info("发送库存扣减消息，orderNo={}", orderNo);
    }
    
    /**
     * 发送库存释放消息
     */
    public void sendStockReleaseMessage(String orderNo) {
        StockMessage message = new StockMessage();
        message.setOrderNo(orderNo);
        message.setMessageType("STOCK_RELEASE");
        
        rabbitTemplate.convertAndSend(
            RabbitMQConfig.STOCK_EXCHANGE,
            "stock.release",
            message,
            msg -> {
                msg.getMessageProperties().setMessageId(UUID.randomUUID().toString());
                return msg;
            }
        );
        
        log.info("发送库存释放消息，orderNo={}", orderNo);
    }
}
```

---

### 任务6：消息消费者

#### 6.1 订单消息消费者

**文件**：`src/main/java/com/mall/module/order/mq/OrderConsumer.java`

```java
@Component
@Slf4j
public class OrderConsumer {
    
    @Autowired
    private OrderService orderService;
    
    /**
     * 处理订单超时取消
     */
    @RabbitListener(queues = RabbitMQConfig.ORDER_QUEUE)
    public void handleOrderMessage(OrderMessage message, Channel channel, 
                                   @Header(AmqpHeaders.DELIVERY_TAG) long deliveryTag) {
        try {
            log.info("收到订单消息，orderNo={}, type={}", message.getOrderNo(), message.getMessageType());
            
            // 根据消息类型处理
            if ("TIMEOUT_CANCEL".equals(message.getMessageType())) {
                // 处理超时取消
                orderService.handleTimeoutCancel(message.getOrderNo());
            } else if ("ORDER_PAID".equals(message.getMessageType())) {
                // 处理支付成功
                orderService.handleOrderPaid(message.getOrderNo());
            }
            
            // 手动确认消息
            channel.basicAck(deliveryTag, false);
            
            log.info("处理订单消息成功，orderNo={}", message.getOrderNo());
        } catch (Exception e) {
            log.error("处理订单消息失败，orderNo={}", message.getOrderNo(), e);
            
            try {
                // 拒绝消息，重新入队
                channel.basicNack(deliveryTag, false, true);
            } catch (IOException ex) {
                log.error("消息确认失败", ex);
            }
        }
    }
}
```

#### 6.2 库存消息消费者

**文件**：`src/main/java/com/mall/module/stock/mq/StockConsumer.java`

```java
@Component
@Slf4j
public class StockConsumer {
    
    @Autowired
    private StockService stockService;
    
    /**
     * 处理库存扣减
     */
    @RabbitListener(queues = RabbitMQConfig.STOCK_QUEUE)
    public void handleStockMessage(StockMessage message, Channel channel,
                                   @Header(AmqpHeaders.DELIVERY_TAG) long deliveryTag) {
        try {
            log.info("收到库存消息，orderNo={}, type={}", message.getOrderNo(), message.getMessageType());
            
            // 幂等性检查
            if (isProcessed(message.getOrderNo())) {
                log.warn("消息已处理，orderNo={}", message.getOrderNo());
                channel.basicAck(deliveryTag, false);
                return;
            }
            
            // 根据消息类型处理
            if ("STOCK_DEDUCT".equals(message.getMessageType())) {
                stockService.deductStock(message.getItems());
            } else if ("STOCK_RELEASE".equals(message.getMessageType())) {
                stockService.releaseStock(message.getOrderNo());
            }
            
            // 标记为已处理
            markAsProcessed(message.getOrderNo());
            
            // 手动确认消息
            channel.basicAck(deliveryTag, false);
            
            log.info("处理库存消息成功，orderNo={}", message.getOrderNo());
        } catch (Exception e) {
            log.error("处理库存消息失败，orderNo={}", message.getOrderNo(), e);
            
            try {
                // 拒绝消息，重新入队
                channel.basicNack(deliveryTag, false, true);
            } catch (IOException ex) {
                log.error("消息确认失败", ex);
            }
        }
    }
    
    /**
     * 检查消息是否已处理
     */
    private boolean isProcessed(String orderNo) {
        String key = "processed:stock:" + orderNo;
        return Boolean.TRUE.equals(redisTemplate.hasKey(key));
    }
    
    /**
     * 标记消息为已处理
     */
    private void markAsProcessed(String orderNo) {
        String key = "processed:stock:" + orderNo;
        redisTemplate.opsForValue().set(key, "1", 24, TimeUnit.HOURS);
    }
}
```

---

### 任务7：RabbitMQ 依赖

**文件**：`pom.xml` 添加依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

---

## 验收标准

### 1. Redis 缓存 (25分)

- [ ] Redis 配置正确
- [ ] 购物车功能正常
- [ ] 缓存过期策略合理
- [ ] 缓存穿透、击穿、雪崩处理

### 2. 分布式锁 (25分)

- [ ] 锁的获取和释放正确
- [ ] 使用 Lua 脚本保证原子性
- [ ] 锁的过期时间合理
- [ ] 防止死锁

### 3. 消息队列 (25分)

- [ ] RabbitMQ 配置正确
- [ ] 消息发送成功
- [ ] 消息消费正确
- [ ] 手动确认消息

### 4. 幂等性处理 (25分)

- [ ] 消息幂等性处理
- [ ] 防止重复消费
- [ ] 使用 Redis 标记已处理
- [ ] 异常处理完善

---

## 大模型辅助提示词

完成代码后，使用以下提示词让我进行审查：

```
我现在完成了第五阶段的 Redis 和 MQ 代码。

请作为分布式系统专家，对我的代码进行企业级审查。

审查维度：
1. 数据一致性
2. 重复消费
3. 消息丢失
4. 幂等处理
5. 高并发问题

请给出：
1. 问题列表（严重程度：高/中/低）
2. 修改方案
3. 生产环境建议

我的代码如下：
[粘贴你的代码]
```

---

## 完成检查清单

- [ ] Redis 配置成功
- [ ] 购物车功能正常
- [ ] 分布式锁功能正常
- [ ] RabbitMQ 配置成功
- [ ] 订单消息发送成功
- [ ] 订单消息消费成功
- [ ] 库存消息发送成功
- [ ] 库存消息消费成功
- [ ] 幂等性处理正常

---

**下一步**：完成代码后，告诉我进行审查。审查通过后，进入第六阶段。
