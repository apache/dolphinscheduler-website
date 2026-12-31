# PyDolphinScheduler 5.0.0 架构演进：全面转向 REST API 与多版本统一支持

从 **PyDolphinScheduler 5.0.0** 开始，Apache DolphinScheduler 官方 Python SDK 迎来了自独立仓库维护以来最彻底的一次架构升级：**全面移除历史遗留的 Py4J `PythonGateway` 桥接层**，改为基于 `httpx` 的纯 Python REST API 客户端（`DolphinClient`）以及自动版本适配层（`ApiDialect`）。

借助这次架构重构，**同一份 PyDolphinScheduler 安装包即可无缝兼容从 `2.0.0` 到 `3.4.x` / `dev` 的所有 Apache DolphinScheduler 服务端版本**，且服务端无需再额外部署或维护任何网关服务。

![PyDolphinScheduler 架构对比：旧版 Py4J Gateway 与 5.0.0 直连 REST API](/img/2026-12-31/py4j-vs-rest-architecture.svg)

---

## 一、5.0.0 的核心变化

PyDolphinScheduler 5.0.0 在保留熟悉的 Workflow-as-Code 编写体验（`Workflow`、`Task`、`>>` / `<<`、`@task` 装饰器及 YAML 工作流）的前提下，重写了整个通信与客户端层：

- **直连 REST API 客户端（`DolphinClient`）**：基于 `httpx` 通过标准 HTTP/HTTPS 直接调用 DolphinScheduler REST API，按领域拆分为 `WorkflowAPI`、`ProjectAPI`、`ResourceAPI`、`DatasourceAPI`、`EnvironmentAPI`、`TenantAPI`、`UserAPI`，并提供结构化异常体系（`PyDSAuthException`、`PyDSNotFoundException`、`PyDSApiException`）。
- **多版本统一适配（`ApiDialect`）**：客户端在生命周期内仅做一次轻量探测，即可自动匹配目标服务端对应的协议里程碑（`DS_3_1`、`DS_3_2`、`DS_3_3`），覆盖 DolphinScheduler `2.0.0` 至 `3.4.x` / `dev`；也支持通过 `api.dialect` 显式指定版本以跳过探测。
- **标准认证与显式权限模型**：支持生产推荐的 Access Token 认证（`api.token` / `PYDS_API_TOKEN`）以及用户名密码登录（`POST /login`），不再隐式修改服务端用户或租户数据。
- **提交前任务类型校验**：面向 DolphinScheduler `3.1.0+`，`Workflow.submit()` 在发起写操作前会先查询 `GET /favourite/taskTypes`，如果 DAG 中包含服务端未启用的任务类型，会立即抛出 `PyDSParamException` 提前拦截。
- **更轻量的依赖与现代工具链**：云存储资源插件依赖（`boto3`、`oss2`、`python-gitlab`）调整为按需安装的可选依赖组（`[s3]`、`[oss]`、`[gitlab]`、`[all]`），项目构建与依赖管理迁移至 `uv` + `pyproject.toml`，并支持 Python `3.10`–`3.15`。

---

## 二、为什么要做这个变化

### 旧架构（Py4J）的核心痛点

在 `4.0.x` 及更早版本中，PyDolphinScheduler 通过 **Py4J** 调用 DolphinScheduler 服务端 `PythonGateway` 暴露的内部 Java 方法。这种设计在早期帮助项目快速复用服务端代码，但也带来了长期难以回避的问题：

1. **版本强绑定**：由于直接依赖服务端内部 Java 类与方法签名，DolphinScheduler 服务端一旦重构接口，Python SDK 就会失效。用户每次安装或升级都必须对照繁琐的“版本兼容矩阵”，寻找与集群严格对应的 SDK 版本。
2. **额外的网关端口与运维负担**：除了标准 API 端口（`12345`），集群还必须额外开启并维护 Py4J 网关端口（`25333`），给防火墙策略、HTTPS/TLS 终止、Kubernetes Ingress 暴露以及远程 CI/CD 提交增加了不必要的复杂度与安全面。
3. **隐式副作用与权限边界不清**：旧版 `Workflow.submit()` 会通过内部网关隐式创建 `User` 或 `Tenant`，在多团队共享的生产集群中容易绕过正常的权限治理流程。
4. **双仓库协同成本高**：服务端每次演进都要同步调整网关绑定，拖慢了 Python SDK 自身的发布与迭代节奏。

### 5.0.0 如何解决这些问题

PyDolphinScheduler 5.0.0 不再穿透到服务端内部 Java 方法，而是**直接复用与 DolphinScheduler Web UI 一致的公开 REST API**。

针对 DolphinScheduler 不同版本在接口路径、资源管理参数及子工作流字段上的演进差异，5.0.0 引入了 **`ApiDialect`** 抽象，将 `2.0.0` 到 `dev` 的所有版本归类为三个协议里程碑：

| Dialect | 覆盖的 DolphinScheduler 版本 | 协议差异摘要 |
| :--- | :--- | :--- |
| `DS_3_1` | `2.0.0` – `3.1.9` | `process-definition`（需传 `tenantCode`）、`SUB_PROCESS`、`pid` / `{id}` 资源接口 |
| `DS_3_2` | `3.2.0` – `3.2.2` | `process-definition`、`processDefinitionCode`、`SUB_PROCESS`、`fullName` + `tenantCode` 资源接口 |
| `DS_3_3` | `3.3.0-alpha` – `3.4.x` / `dev` | `workflow-definition`、`workflowDefinitionCode`、`SUB_WORKFLOW`、`fullName` 资源更新接口 |

默认配置下（`api.dialect = auto`），`DolphinClient` 会自动探测并缓存对应 Dialect，后续请求零额外重试开销：

![一套 SDK 统一支持 DolphinScheduler 2.0.0 起所有版本](/img/2026-12-31/unified-rest-support.svg)

从此用户再也不需要关心“我的 DolphinScheduler 应该装哪个版本的 PyDolphinScheduler”——**直接安装最新版本即可**。

---

## 三、有了这个变化后，未来我们能做到什么

建立在 `DolphinClient` + 领域 API 封装 + `ApiDialect` 之上，PyDolphinScheduler 不再只是“提交 DAG 定义的工具”，而是具备了演进为**全生命周期工作流运维与可观测 SDK** 的架构基础：

- **工作流与任务状态可观测**：直接通过 Python 查询工作流实例状态、追踪实时运行进度、定位失败任务节点，方便集成到自定义巡检、SLA 监控或外部调度编排系统中。
- **任务日志拉取与问题排查**：通过 API 编程式获取任务运行日志，可用于 CI/CD 流水线回显、告警消息富化以及自动化故障诊断。
- **覆盖提交之外的完整运维动作**：除了 `submit()` 和 `run()`，未来可以自然扩展补数（重跑历史日期）、失败重跑、暂停、停止、恢复等运维操作，不再需要频繁切回 Web UI 手动点击。
- **全量资源与元数据 CRUD**：基于强类型的领域 API（`client.projects`、`client.datasources`、`client.resources`、`client.workflows` 等），以代码方式统一管理项目、数据源、运行环境、定时调度和资源中心文件。

更重要的是，这些新能力都构建在标准 REST API 与 `ApiDialect` 之上，SDK 可以按独立节奏持续发布，同时保持对跨版本 DolphinScheduler 集群的平滑兼容。

---

## 四、如何迁移到 5.0.0

对于大多数用户而言，原有的工作流与任务定义代码（`Workflow`、`Task`、`>>`、`@task`、YAML 文件）**基本无需修改**，主要调整集中在连接配置项、认证方式以及少量已移除的旧符号。

### 核心配置项映射

| 旧版配置（`4.0.x`） | 新版配置（`5.0.0+`） | 说明 |
| :--- | :--- | :--- |
| `java_gateway.address` / `java_gateway.port` | `api.url` / `PYDS_API_URL` | 完整 API 基础地址，例如 `http://127.0.0.1:12345/dolphinscheduler` |
| `PYDS_JAVA_GATEWAY_ADDRESS` / `PYDS_JAVA_GATEWAY_PORT` | `PYDS_API_URL` | 合并主机、端口与上下文路径 |
| `auth_token` / `PYDS_AUTH_TOKEN` | `api.token` / `PYDS_API_TOKEN` | 生产环境推荐使用 Access Token |
| `default.user.name` / `default.user.password` | `api.username` / `api.password` | 未配置 Token 时用于 `/login` 会话登录 |
| `default.user.tenant` | *（已移除）* | 请在 DolphinScheduler Web UI 中为用户配置租户 |

### 4 步迁移清单

1. **升级安装包**：
   ```bash
   python -m pip install -U apache-dolphinscheduler
   # 如使用了云存储资源插件，按需安装对应 extras：
   # python -m pip install -U "apache-dolphinscheduler[s3]"
   ```
2. **更新连接配置**：将 `java_gateway.*` 配置项或 `PYDS_JAVA_GATEWAY_*` 环境变量替换为 `api.url`（`PYDS_API_URL`）和 `api.token`（`PYDS_API_TOKEN`）。
3. **确认账号与租户权限**：`Workflow.submit()` 不再自动创建用户或租户，请先确保目标账号、租户及对应项目权限已在 DolphinScheduler 服务端配置完成。
4. **清理旧版引用**：移除对已删除模块 `pydolphinscheduler.java_gateway` 的引用，并将异常捕获中的 `PyDSJavaGatewayException` 替换为 `PyDSApiException`。

更多详细变更记录与迁移说明，请参考官方文档的 [Deprecated 迁移指南](https://dolphinscheduler.apache.org/python/deprecated.html) 和仓库内的 [UPDATING.md](https://github.com/apache/dolphinscheduler-sdk-python/blob/main/UPDATING.md)。

---

## 五、如何反馈问题与参与讨论

非常欢迎大家在自己的 DolphinScheduler 集群（尤其是 `2.x` 与 `3.x` 各版本环境）中体验 5.0.0，并通过以下渠道反馈问题或提出新能力建议：

- **GitHub Issues（主要渠道）**：前往 [apache/dolphinscheduler-sdk-python/issues](https://github.com/apache/dolphinscheduler-sdk-python/issues) 提交 Bug 或功能需求。反馈问题时，建议附上 DolphinScheduler 服务端版本、`pydolphinscheduler version` 输出、`api.dialect` 配置以及完整的异常堆栈（或 `PyDSApiException` 信息）。
- **GitHub Discussions**：在 [GitHub Discussions](https://github.com/apache/dolphinscheduler-sdk-python/discussions) 交流迁移经验、最佳实践与功能构想。
- **Apache Dev 邮件列表**：发送邮件至 `dev@dolphinscheduler.apache.org` 参与社区架构讨论（订阅方式可参考 [Apache DolphinScheduler 社区页面](https://dolphinscheduler.apache.org/zh-cn/community)）。
