# Cloud Native Monorepo Architecture

这是一个基于云原生设计理念的高可用（HA）、高可扩展（Scalable）微服务架构模板。

## 📂 目录结构说明

### `apps/` (业务服务)
存放独立的微服务应用，支持垂直扩展。
- **api-gateway**: 流量入口与路由分发。
- **auth-service**: 统一认证与授权中心。
- **order-service**: 订单处理逻辑。
- **payment-service**: 支付对接逻辑。

### `libs/` (共享库)
存放跨服务复用的代码，通过 DRY 原则提升开发效率与水平扩展能力。
- **common**: 通用工具类 (Logger, Error Codes)。
- **database**: 统一的 DB 连接池与 ORM 封装。
- **api-contracts**: gRPC Proto 文件或 Swagger 定义。

### `infrastructure/` (基础设施即代码)
保障高可用性的核心配置。
- **k8s**: Kubernetes 编排文件 (HPA, Deployments)。
- **terraform**: 云资源基础设施 (VPC, RDS, LB)。

### `docs/`
存放架构决策记录 (ADR) 与详细设计文档。

## 🚀 快速开始

1. **环境准备**: 确保安装 Docker 和 K8s (Minikube/Kind)。
2. **启动本地环境**: `docker-compose up -d`
3. **运行测试**: `./tools/run-tests.sh`

## 🛡 贡献指南
基础设施代码 (`infrastructure/`) 的修改需要 DevOps 团队审核 (Code Owners)。
