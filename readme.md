# 🕷️分布式 Scrapy-Redis爬虫框架

> 一套「开箱即用、插件化、可水平扩展」的通用爬虫骨架，以 Scrapy-Redis 为核心，支持多站点、多算法、自动参数刷新与 Docker 一键部署。

---

## 📦 核心能力

| 模块             | 特性                                  | 状态 |
| ---------------- | ------------------------------------- | ---- |
| **Scrapy-Redis** | 分布式调度、去重、断点续爬            | ✅    |
| **插件化解密**   | `eco/decode/<site>.py` 单文件即一站点 | ✅    |
| **自动刷新**     | Token/签名/时间戳失效自动重计算       | ✅    |
| **代理池**       | 中间件级动态切换                      | ✅    |
| **MongoDB**      | 默认持久化（支持管道复写）            | ✅    |
| **Docker**       | 开发/生产同一镜像                     | ✅    |
| **Kafka**        | 可选消息队列导出                      | ✅    |


## 📁 项目结构

```
srframe/                      # 项目根
├── eco/                  # 核心包
│   ├── spiders/          # Spider 集合
│   ├── middlewares.py    # 代理·指纹·签名·Token 刷新 一条链
│   ├── pipelines.py      # Mongo 默认落地 + Kafka 导出
│   ├── settings.py       # 分布式、Redis、代理、Mongo 全配置
│   ├── exceptions.py     # 自定义异常（TokenRefreshException）
│   ├── fingerprints.py   # UA / 指纹生成库
│   ├── items.py          # 统一 Item 定义
│   ├── models.py         # Mongo 集合映射（可选 ODM）
│   ├── extensions.py     # Scrapy 扩展钩子（监控、统计）
│   └── starturl_redis.py # 脚本：向 Redis 灌起始 URL
├── docker-compose.yml    # 一键集群（Scrapy-Redis + Mongo + Kafka）
├── Dockerfile            # 含 Chrome 的瘦镜像
├── requirements.txt      # 依赖锁定
├── scrapy.cfg            # Scrapy 项目标识
├── proxies.txt           # 代理池列表（ip:port 每行）
├── monitor.yml           # Prometheus 指标导出（可选）
├── kafka_consumer.py     # 示例：消费 Kafka 结果
└── kafkatest.py          # Kafka 连通性快速测试
```
---

## 🔌 插件接口约定

| 文件名      | 必须实现                    | 可选                             |
| ----------- | --------------------------- | -------------------------------- |
| `<site>.py` | `sign(inputs: dict) -> str` | `refresh_inputs(inputs) -> dict` |

工厂 3 行代码，运行时 `importlib` 动态加载：

```python
from eco.decode import get_signer
sign = get_signer(spider.name)   # 返回模块，直接调 sign(...)
```

---

## 🐳 生产部署

```bash
# 单节点
docker-compose up -d

# 扩容爬虫
docker-compose up -d --scale crawler=4
```

镜像已含 Chrome、依赖、代码；挂载卷即可热更新插件。

---

## 📊 监控 & 日志

- Scrapy 默认日志 + Redis 统计  
- 可选 Prometheus Exporter（见 `monitor.yml`）  
- Kafka 导出实时数据流（`kafka_consumer.py` 示例）

---

## 📄 许可证

MIT © 2024 eco-org

持续完善中