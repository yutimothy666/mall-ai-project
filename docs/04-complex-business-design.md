# 第四阶段：复杂业务设计

**预计时间**：6周  
**前置条件**：完成第三阶段  
**当前状态**：待开始

---

## 学习目标

掌握复杂业务系统设计：

- [ ] 订单系统设计
- [ ] 状态机模式
- [ ] 支付系统集成
- [ ] 库存扣减
- [ ] 优惠券系统
- [ ] 秒杀系统

---

## 知识点清单

### 1. 订单状态机

```
订单状态流转：

[待支付] --支付成功--> [已支付]
    |
    |--超时取消--> [已取消]
    
[已支付] --商家发货--> [已发货]
    |
    |--申请退款--> [退款中]

[已发货] --确认收货--> [已完成]
    |
    |--申请售后--> [售后中]

[退款中] --退款成功--> [已退款]
[售后中] --售后完成--> [已完成]
```

### 2. 状态机实现

```java
// 状态枚举
public enum OrderStatus {
    WAIT_PAY(0, "待支付"),
    PAID(1, "已支付"),
    SHIPPED(2, "已发货"),
    COMPLETED(3, "已完成"),
    CANCELLED(4, "已取消"),
    REFUNDING(5, "退款中"),
    REFUNDED(6, "已退款"),
    AFTERSALE(7, "售后中");
    
    private Integer code;
    private String desc;
}

// 状态转换规则
public class OrderStateMachine {
    private static final Map<OrderStatus, Set<OrderStatus>> TRANSITIONS = new HashMap<>();
    
    static {
        TRANSITIONS.put(OrderStatus.WAIT_PAY, Set.of(OrderStatus.PAID, OrderStatus.CANCELLED));
        TRANSITIONS.put(OrderStatus.PAID, Set.of(OrderStatus.SHIPPED, OrderStatus.REFUNDING));
        TRANSITIONS.put(OrderStatus.SHIPPED, Set.of(OrderStatus.COMPLETED, OrderStatus.AFTERSALE));
        TRANSITIONS.put(OrderStatus.COMPLETED, Set.of(OrderStatus.AFTERSALE));
        TRANSITIONS.put(OrderStatus.REFUNDING, Set.of(OrderStatus.REFUNDED));
    }
    
    public static boolean canTransit(OrderStatus from, OrderStatus to) {
        Set<OrderStatus> allowed = TRANSITIONS.get(from);
        return allowed != null && allowed.contains(to);
    }
}
```

---

## 实战任务

### 任务1：订单系统设计

#### 1.1 数据库设计

**文件**：`src/main/resources/sql/order.sql`

```sql
-- 订单主表
CREATE TABLE order_info (
    id BIGINT PRIMARY KEY,
    order_no VARCHAR(50) NOT NULL UNIQUE,
    user_id BIGINT NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    pay_amount DECIMAL(10,2) NOT NULL,
    discount_amount DECIMAL(10,2) DEFAULT 0,
    freight_amount DECIMAL(10,2) DEFAULT 0,
    status INTEGER NOT NULL DEFAULT 0,
    pay_type INTEGER,
    pay_time TIMESTAMP,
    ship_time TIMESTAMP,
    receive_time TIMESTAMP,
    receiver_name VARCHAR(50),
    receiver_phone VARCHAR(20),
    receiver_address TEXT,
    remark VARCHAR(500),
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 订单商品表
CREATE TABLE order_item (
    id BIGINT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    order_no VARCHAR(50) NOT NULL,
    product_id BIGINT NOT NULL,
    sku_id BIGINT NOT NULL,
    product_name VARCHAR(200),
    sku_name VARCHAR(200),
    product_image VARCHAR(500),
    price DECIMAL(10,2) NOT NULL,
    quantity INTEGER NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 订单状态变更日志
CREATE TABLE order_status_log (
    id BIGINT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    order_no VARCHAR(50) NOT NULL,
    from_status INTEGER,
    to_status INTEGER NOT NULL,
    operator VARCHAR(50),
    remark VARCHAR(500),
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 支付记录表
CREATE TABLE payment_record (
    id BIGINT PRIMARY KEY,
    order_no VARCHAR(50) NOT NULL,
    pay_no VARCHAR(100),
    pay_type INTEGER NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    status INTEGER DEFAULT 0,
    callback_time TIMESTAMP,
    callback_content TEXT,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_order_user ON order_info(user_id);
CREATE INDEX idx_order_no ON order_info(order_no);
CREATE INDEX idx_order_status ON order_info(status);
CREATE INDEX idx_order_create ON order_info(create_time);
CREATE INDEX idx_order_item_order ON order_item(order_id);
CREATE INDEX idx_order_item_product ON order_item(product_id);
CREATE INDEX idx_payment_order ON payment_record(order_no);
CREATE INDEX idx_payment_no ON payment_record(pay_no);
```

#### 1.2 实体类

**文件**：`src/main/java/com/mall/module/order/entity/OrderInfo.java`

```java
@Data
@TableName("order_info")
public class OrderInfo {
    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    
    private String orderNo;
    
    private Long userId;
    
    private BigDecimal totalAmount;
    
    private BigDecimal payAmount;
    
    private BigDecimal discountAmount;
    
    private BigDecimal freightAmount;
    
    private Integer status;
    
    private Integer payType;
    
    private LocalDateTime payTime;
    
    private LocalDateTime shipTime;
    
    private LocalDateTime receiveTime;
    
    private String receiverName;
    
    private String receiverPhone;
    
    private String receiverAddress;
    
    private String remark;
    
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;
    
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;
    
    @TableField(exist = false)
    private List<OrderItem> items;
}
```

**文件**：`src/main/java/com/mall/module/order/entity/OrderItem.java`

```java
@Data
@TableName("order_item")
public class OrderItem {
    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    
    private Long orderId;
    
    private String orderNo;
    
    private Long productId;
    
    private Long skuId;
    
    private String productName;
    
    private String skuName;
    
    private String productImage;
    
    private BigDecimal price;
    
    private Integer quantity;
    
    private BigDecimal totalAmount;
    
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;
}
```

---

### 任务2：订单服务实现

#### 2.1 订单服务接口

**文件**：`src/main/java/com/mall/module/order/service/OrderService.java`

```java
public interface OrderService {
    
    /**
     * 创建订单
     */
    OrderCreateVO createOrder(OrderCreateDTO dto);
    
    /**
     * 支付回调
     */
    void payCallback(PayCallbackDTO dto);
    
     * 发货
     */
    void shipOrder(ShipOrderDTO dto);
    
    /**
     * 确认收货
     */
    void confirmReceive(Long orderId);
    
    /**
     * 取消订单
     */
    void cancelOrder(Long orderId, String reason);
    
    /**
     * 申请退款
     */
    void applyRefund(Long orderId, String reason);
    
    /**
     * 获取订单详情
     */
    OrderDetailVO getOrderDetail(Long orderId);
    
    /**
     * 分页查询订单
     */
    PageResult<OrderListVO> getOrderPage(OrderQueryDTO dto);
    
    /**
     * 超时订单处理
     */
    void handleTimeoutOrders();
}
```

#### 2.2 订单服务实现

**文件**：`src/main/java/com/mall/module/order/service/impl/OrderServiceImpl.java`

```java
@Service
@Slf4j
public class OrderServiceImpl implements OrderService {
    
    @Autowired
    private OrderInfoMapper orderMapper;
    
    @Autowired
    private OrderItemMapper orderItemMapper;
    
    @Autowired
    private OrderStatusLogMapper statusLogMapper;
    
    @Autowired
    private PaymentRecordMapper paymentMapper;
    
    @Autowired
    private ProductService productService;
    
    @Autowired
    private StockService stockService;
    
    @Autowired
    private CouponService couponService;
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public OrderCreateVO createOrder(OrderCreateDTO dto) {
        // 1. 参数校验
        validateOrderItems(dto.getItems());
        
        // 2. 查询商品信息
        List<ProductInfo> products = productService.batchGetProducts(dto.getItems());
        
        // 3. 校验库存
        stockService.checkStock(dto.getItems());
        
        // 4. 计算订单金额
        OrderAmount amount = calculateAmount(products, dto.getItems());
        
        // 5. 处理优惠券
        if (dto.getCouponId() != null) {
            couponService.useCoupon(dto.getUserId(), dto.getCouponId());
            amount.setDiscountAmount(couponService.calculateDiscount(dto.getCouponId()));
        }
        
        // 6. 生成订单号
        String orderNo = generateOrderNo();
        
        // 7. 创建订单
        OrderInfo order = new OrderInfo();
        order.setOrderNo(orderNo);
        order.setUserId(dto.getUserId());
        order.setTotalAmount(amount.getTotalAmount());
        order.setPayAmount(amount.getPayAmount());
        order.setDiscountAmount(amount.getDiscountAmount());
        order.setFreightAmount(amount.getFreightAmount());
        order.setStatus(OrderStatus.WAIT_PAY.getCode());
        order.setReceiverName(dto.getReceiverName());
        order.setReceiverPhone(dto.getReceiverPhone());
        order.setReceiverAddress(dto.getReceiverAddress());
        order.setRemark(dto.getRemark());
        orderMapper.insert(order);
        
        // 8. 创建订单商品
        createOrderItems(order, products, dto.getItems());
        
        // 9. 锁定库存
        stockService.lockStock(dto.getItems(), orderNo);
        
        // 10. 记录状态日志
        saveStatusLog(order, null, OrderStatus.WAIT_PAY);
        
        // 11. 发送延时消息（30分钟未支付自动取消）
        sendDelayMessage(orderNo);
        
        // 12. 返回订单信息
        OrderCreateVO vo = new OrderCreateVO();
        vo.setOrderId(order.getId());
        vo.setOrderNo(orderNo);
        vo.setPayAmount(amount.getPayAmount());
        return vo;
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void payCallback(PayCallbackDTO dto) {
        // 1. 查询订单
        OrderInfo order = orderMapper.selectByOrderNo(dto.getOrderNo());
        if (order == null) {
            throw new BusinessException("订单不存在");
        }
        
        // 2. 校验状态
        if (!OrderStatus.WAIT_PAY.getCode().equals(order.getStatus())) {
            log.warn("订单状态不正确，orderNo={}, status={}", dto.getOrderNo(), order.getStatus());
            return;
        }
        
        // 3. 更新订单状态
        OrderInfo update = new OrderInfo();
        update.setId(order.getId());
        update.setStatus(OrderStatus.PAID.getCode());
        update.setPayType(dto.getPayType());
        update.setPayTime(LocalDateTime.now());
        orderMapper.updateById(update);
        
        // 4. 记录支付记录
        PaymentRecord payment = new PaymentRecord();
        payment.setOrderNo(dto.getOrderNo());
        payment.setPayNo(dto.getPayNo());
        payment.setPayType(dto.getPayType());
        payment.setAmount(dto.getAmount());
        payment.setStatus(1);
        payment.setCallbackTime(LocalDateTime.now());
        payment.setCallbackContent(dto.getCallbackContent());
        paymentMapper.insert(payment);
        
        // 5. 确认库存扣减
        stockService.confirmStock(dto.getOrderNo());
        
        // 6. 记录状态日志
        saveStatusLog(order, OrderStatus.WAIT_PAY, OrderStatus.PAID);
        
        // 7. 发送消息（通知其他服务）
        sendOrderPaidMessage(order);
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void cancelOrder(Long orderId, String reason) {
        // 1. 查询订单
        OrderInfo order = orderMapper.selectById(orderId);
        if (order == null) {
            throw new BusinessException("订单不存在");
        }
        
        // 2. 校验状态转换
        if (!OrderStatus.canTransit(
                OrderStatus.fromCode(order.getStatus()), 
                OrderStatus.CANCELLED)) {
            throw new BusinessException("当前状态不允许取消");
        }
        
        // 3. 更新订单状态
        OrderInfo update = new OrderInfo();
        update.setId(orderId);
        update.setStatus(OrderStatus.CANCELLED.getCode());
        orderMapper.updateById(update);
        
        // 4. 释放库存
        stockService.releaseStock(order.getOrderNo());
        
        // 5. 退还优惠券
        if (order.getDiscountAmount().compareTo(BigDecimal.ZERO) > 0) {
            couponService.returnCoupon(order.getUserId(), order.getOrderNo());
        }
        
        // 6. 记录状态日志
        saveStatusLog(order, OrderStatus.fromCode(order.getStatus()), OrderStatus.CANCELLED);
    }
    
    @Override
    public void handleTimeoutOrders() {
        // 1. 查询超时订单（30分钟未支付）
        List<OrderInfo> timeoutOrders = orderMapper.selectTimeoutOrders(
            OrderStatus.WAIT_PAY.getCode(),
            LocalDateTime.now().minusMinutes(30)
        );
        
        // 2. 批量取消
        for (OrderInfo order : timeoutOrders) {
            try {
                cancelOrder(order.getId(), "超时未支付自动取消");
            } catch (Exception e) {
                log.error("取消超时订单失败，orderNo={}", order.getOrderNo(), e);
            }
        }
    }
    
    private String generateOrderNo() {
        // 生成订单号：时间戳 + 随机数
        return LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyyMMddHHmmss"))
            + String.format("%06d", new Random().nextInt(999999));
    }
    
    private OrderAmount calculateAmount(List<ProductInfo> products, List<OrderItemDTO> items) {
        OrderAmount amount = new OrderAmount();
        BigDecimal total = BigDecimal.ZERO;
        
        for (OrderItemDTO item : items) {
            ProductInfo product = products.stream()
                .filter(p -> p.getSkuId().equals(item.getSkuId()))
                .findFirst()
                .orElseThrow(() -> new BusinessException("商品不存在"));
            
            total = total.add(product.getPrice().multiply(BigDecimal.valueOf(item.getQuantity())));
        }
        
        amount.setTotalAmount(total);
        amount.setPayAmount(total);  // 实际支付金额（减去优惠）
        amount.setFreightAmount(BigDecimal.ZERO);  // 运费
        
        return amount;
    }
    
    private void saveStatusLog(OrderInfo order, OrderStatus from, OrderStatus to) {
        OrderStatusLog log = new OrderStatusLog();
        log.setOrderId(order.getId());
        log.setOrderNo(order.getOrderNo());
        log.setFromStatus(from != null ? from.getCode() : null);
        log.setToStatus(to.getCode());
        log.setRemark("状态变更");
        statusLogMapper.insert(log);
    }
}
```

---

### 任务3：库存服务

#### 3.1 库存服务接口

**文件**：`src/main/java/com/mall/module/stock/service/StockService.java`

```java
public interface StockService {
    
    /**
     * 校验库存
     */
    void checkStock(List<OrderItemDTO> items);
    
    /**
     * 锁定库存
     */
    void lockStock(List<OrderItemDTO> items, String orderNo);
    
    /**
     * 确认库存扣减
     */
    void confirmStock(String orderNo);
    
    /**
     * 释放库存
     */
    void releaseStock(String orderNo);
    
    /**
     * 查询库存
     */
    Integer getStock(Long skuId);
}
```

#### 3.2 库存服务实现

**文件**：`src/main/java/com/mall/module/stock/service/impl/StockServiceImpl.java`

```java
@Service
@Slf4j
public class StockServiceImpl implements StockService {
    
    @Autowired
    private ProductSkuMapper skuMapper;
    
    @Autowired
    private StockLockMapper stockLockMapper;
    
    @Override
    public void checkStock(List<OrderItemDTO> items) {
        for (OrderItemDTO item : items) {
            ProductSku sku = skuMapper.selectById(item.getSkuId());
            if (sku == null) {
                throw new BusinessException("商品不存在");
            }
            if (sku.getStock() - sku.getLockedStock() < item.getQuantity()) {
                throw new BusinessException("库存不足：" + sku.getSkuName());
            }
        }
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void lockStock(List<OrderItemDTO> items, String orderNo) {
        for (OrderItemDTO item : items) {
            // 1. 更新锁定库存
            int rows = skuMapper.lockStock(item.getSkuId(), item.getQuantity());
            if (rows == 0) {
                throw new BusinessException("锁定库存失败");
            }
            
            // 2. 记录锁定记录
            StockLock lock = new StockLock();
            lock.setOrderNo(orderNo);
            lock.setSkuId(item.getSkuId());
            lock.setQuantity(item.getQuantity());
            lock.setStatus(0);  // 0-锁定，1-确认，2-释放
            stockLockMapper.insert(lock);
        }
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void confirmStock(String orderNo) {
        // 1. 查询锁定记录
        List<StockLock> locks = stockLockMapper.selectByOrderNo(orderNo);
        
        for (StockLock lock : locks) {
            // 2. 扣减库存
            int rows = skuMapper.deductStock(lock.getSkuId(), lock.getQuantity());
            if (rows == 0) {
                throw new BusinessException("扣减库存失败");
            }
            
            // 3. 更新锁定状态
            lock.setStatus(1);
            stockLockMapper.updateById(lock);
        }
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void releaseStock(String orderNo) {
        // 1. 查询锁定记录
        List<StockLock> locks = stockLockMapper.selectByOrderNo(orderNo);
        
        for (StockLock lock : locks) {
            // 2. 释放锁定库存
            int rows = skuMapper.releaseLockStock(lock.getSkuId(), lock.getQuantity());
            if (rows == 0) {
                throw new BusinessException("释放库存失败");
            }
            
            // 3. 更新锁定状态
            lock.setStatus(2);
            stockLockMapper.updateById(lock);
        }
    }
}
```

#### 3.3 库存 Mapper

**文件**：`src/main/java/com/mall/module/stock/mapper/ProductSkuMapper.java`

```java
@Mapper
public interface ProductSkuMapper extends BaseMapper<ProductSku> {
    
    /**
     * 锁定库存
     * @return 影响行数
     */
    @Update("UPDATE product_sku SET locked_stock = locked_stock + #{quantity} " +
            "WHERE id = #{skuId} AND stock - locked_stock >= #{quantity}")
    int lockStock(@Param("skuId") Long skuId, @Param("quantity") Integer quantity);
    
    /**
     * 扣减库存
     * @return 影响行数
     */
    @Update("UPDATE product_sku SET stock = stock - #{quantity}, " +
            "locked_stock = locked_stock - #{quantity} " +
            "WHERE id = #{skuId} AND stock >= #{quantity}")
    int deductStock(@Param("skuId") Long skuId, @Param("quantity") Integer quantity);
    
    /**
     * 释放锁定库存
     * @return 影响行数
     */
    @Update("UPDATE product_sku SET locked_stock = locked_stock - #{quantity} " +
            "WHERE id = #{skuId} AND locked_stock >= #{quantity}")
    int releaseLockStock(@Param("skuId") Long skuId, @Param("quantity") Integer quantity);
}
```

---

### 任务4：优惠券系统

#### 4.1 数据库设计

**文件**：`src/main/resources/sql/coupon.sql`

```sql
-- 优惠券模板表
CREATE TABLE coupon_template (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    type INTEGER NOT NULL,  -- 1-满减，2-折扣，3-无门槛
    discount_amount DECIMAL(10,2),
    discount_rate DECIMAL(3,2),
    min_amount DECIMAL(10,2),  -- 最低消费金额
    total_count INTEGER NOT NULL,
    used_count INTEGER DEFAULT 0,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    status INTEGER DEFAULT 1,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 用户优惠券表
CREATE TABLE user_coupon (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    template_id BIGINT NOT NULL,
    order_no VARCHAR(50),
    status INTEGER DEFAULT 0,  -- 0-未使用，1-已使用，2-已过期
    used_time TIMESTAMP,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_coupon_template_status ON coupon_template(status);
CREATE INDEX idx_coupon_template_time ON coupon_template(start_time, end_time);
CREATE INDEX idx_user_coupon_user ON user_coupon(user_id);
CREATE INDEX idx_user_coupon_status ON user_coupon(status);
```

#### 4.2 优惠券服务

**文件**：`src/main/java/com/mall/module/coupon/service/CouponService.java`

```java
public interface CouponService {
    
    /**
     * 领取优惠券
     */
    void receiveCoupon(Long userId, Long templateId);
    
    /**
     * 使用优惠券
     */
    void useCoupon(Long userId, Long couponId);
    
    /**
     * 退还优惠券
     */
    void returnCoupon(Long userId, String orderNo);
    
    /**
     * 计算优惠金额
     */
    BigDecimal calculateDiscount(Long couponId);
    
    /**
     * 查询用户优惠券列表
     */
    List<UserCouponVO> getUserCoupons(Long userId, Integer status);
}
```

---

### 任务5：订单 Controller

**文件**：`src/main/java/com/mall/module/order/controller/OrderController.java`

```java
@RestController
@RequestMapping("/api/order")
@Slf4j
public class OrderController {
    
    @Autowired
    private OrderService orderService;
    
    @PostMapping
    public Result<OrderCreateVO> createOrder(
            @Valid @RequestBody OrderCreateDTO dto,
            @RequestHeader("X-User-Id") Long userId) {
        dto.setUserId(userId);
        OrderCreateVO vo = orderService.createOrder(dto);
        return Result.success(vo);
    }
    
    @GetMapping("/{orderId}")
    public Result<OrderDetailVO> getOrderDetail(@PathVariable Long orderId) {
        OrderDetailVO vo = orderService.getOrderDetail(orderId);
        return Result.success(vo);
    }
    
    @GetMapping("/page")
    public Result<PageResult<OrderListVO>> getOrderPage(
            @Valid OrderQueryDTO dto,
            @RequestHeader("X-User-Id") Long userId) {
        dto.setUserId(userId);
        PageResult<OrderListVO> page = orderService.getOrderPage(dto);
        return Result.success(page);
    }
    
    @PutMapping("/{orderId}/cancel")
    public Result<Void> cancelOrder(
            @PathVariable Long orderId,
            @RequestParam String reason) {
        orderService.cancelOrder(orderId, reason);
        return Result.success();
    }
    
    @PutMapping("/{orderId}/confirm")
    public Result<Void> confirmReceive(@PathVariable Long orderId) {
        orderService.confirmReceive(orderId);
        return Result.success();
    }
    
    @PostMapping("/{orderId}/refund")
    public Result<Void> applyRefund(
            @PathVariable Long orderId,
            @RequestParam String reason) {
        orderService.applyRefund(orderId, reason);
        return Result.success();
    }
}
```

---

### 任务6：支付回调接口

**文件**：`src/main/java/com/mall/module/order/controller/PayCallbackController.java`

```java
@RestController
@RequestMapping("/api/pay")
@Slf4j
public class PayCallbackController {
    
    @Autowired
    private OrderService orderService;
    
    /**
     * 微信支付回调
     */
    @PostMapping("/wechat/callback")
    public String wechatCallback(@RequestBody String xmlData) {
        log.info("微信支付回调：{}", xmlData);
        try {
            // 1. 解析回调数据
            PayCallbackDTO dto = parseWechatCallback(xmlData);
            
            // 2. 验证签名
            verifySign(dto);
            
            // 3. 处理回调
            orderService.payCallback(dto);
            
            return "<xml><return_code><![CDATA[SUCCESS]]></return_code></xml>";
        } catch (Exception e) {
            log.error("处理微信支付回调失败", e);
            return "<xml><return_code><![CDATA[FAIL]]></return_code></xml>";
        }
    }
    
    /**
     * 支付宝回调
     */
    @PostMapping("/alipay/callback")
    public String alipayCallback(@RequestParam Map<String, String> params) {
        log.info("支付宝回调：{}", params);
        try {
            // 1. 验证签名
            verifyAlipaySign(params);
            
            // 2. 解析回调数据
            PayCallbackDTO dto = parseAlipayCallback(params);
            
            // 3. 处理回调
            orderService.payCallback(dto);
            
            return "success";
        } catch (Exception e) {
            log.error("处理支付宝回调失败", e);
            return "fail";
        }
    }
}
```

---

## 验收标准

### 1. 订单系统 (25分)

- [ ] 订单创建流程完整
- [ ] 状态机正确实现
- [ ] 订单号生成唯一
- [ ] 金额计算正确

### 2. 库存管理 (25分)

- [ ] 库存校验正确
- [ ] 锁定库存实现
- [ ] 防超卖机制
- [ ] 库存释放正确

### 3. 支付系统 (25分)

- [ ] 支付回调处理正确
- [ ] 签名验证实现
- [ ] 幂等性处理
- [ ] 异常处理完善

### 4. 优惠券系统 (25分)

- [ ] 优惠券领取功能
- [ ] 优惠券使用功能
- [ ] 优惠金额计算正确
- [ ] 还原优惠券功能

---

## 大模型辅助提示词

完成代码后，使用以下提示词让我进行审查：

```
我现在完成了第四阶段的订单系统代码。

请作为电商架构师，对我的代码进行企业级审查。

审查维度：
1. 订单流程设计
2. 状态机实现
3. 库存管理
4. 支付处理
5. 并发问题
6. 数据一致性

请给出：
1. 问题列表（严重程度：高/中/低）
2. 修改方案
3. 优化建议

我的代码如下：
[粘贴你的代码]
```

---

## 完成检查清单

- [ ] 订单表创建成功
- [ ] 订单商品表创建成功
- [ ] 状态日志表创建成功
- [ ] 支付记录表创建成功
- [ ] 创建订单接口测试通过
- [ ] 支付回调接口测试通过
- [ ] 取消订单接口测试通过
- [ ] 库存锁定功能正常
- [ ] 库存释放功能正常
- [ ] 优惠券使用功能正常

---

**下一步**：完成代码后，告诉我进行审查。审查通过后，进入第五阶段。
