# DeployLens

DeployLens 是一套用于真实测试云主机、容器平台和 PaaS 的开源基准项目。

与普通 Hello World 不同，它用一致的界面和接口验证：

- 公网 HTTPS 与响应时间
- 运行时版本、CPU 架构和资源限制
- 冷启动和休眠策略
- 临时磁盘读写
- 环境变量注入
- 健康检查、日志和部署体验

## 运行时仓库

- [deploylens-python](https://github.com/chatwebweb/deploylens-python)
- [deploylens-node](https://github.com/chatwebweb/deploylens-node)
- [deploylens-go](https://github.com/chatwebweb/deploylens-go)
- [deploylens-static](https://github.com/chatwebweb/deploylens-static)

## 标准测试流程

1. 记录注册要求、免费额度和是否需要信用卡。
2. 部署对应运行时探针。
3. 验证 `/`、`/healthz`、`/api/info` 和 `/api/storage`。
4. 连续请求三次，记录 HTTP 状态、TTFB 和总耗时。
5. 等待平台自动休眠后，记录真实冷启动时间。
6. 测试日志、环境变量、重新部署和回滚。
7. 将结果写入统一报告，区分官网信息与实测证据。

## 安全原则

探针只暴露白名单信息，不打印全部环境变量、Token、密码、内部 IP 或云平台元数据凭据。

MIT License
