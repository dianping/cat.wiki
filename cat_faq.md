# 常见问题

## 采样只会上报一部分数据吗？

- 采样不影响 Transaction、Event、Heartbeat、Problem、Bussiness 报表，这些报表都在客户端做了轻量级的聚合处理，保证服务端的全量。
- 采样是基于特征采样, 符合一些特征的消息不做采样：
    - 消息链路有long-url, long-sql, long-service, long-cache
    - 链路中有抛异常的消息
    - 心跳消息、业务指标监控消息