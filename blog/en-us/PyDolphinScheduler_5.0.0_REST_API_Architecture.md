# PyDolphinScheduler 5.0.0 Architecture Deep Dive: Moving to Direct REST API and Unified Multi-Version Support

Starting with **PyDolphinScheduler 5.0.0**, the official Python SDK for Apache DolphinScheduler undergoes its largest architectural overhaul since moving to its own repository: **the legacy Py4J `PythonGateway` bridge is gone**, replaced by a pure-Python REST API client (`DolphinClient` powered by `httpx`) and an automatic version-adaptation layer (`ApiDialect`).

With this change, a single PyDolphinScheduler release now works seamlessly with **every Apache DolphinScheduler server from `2.0.0` through `3.4.x` and `dev`**—without installing or running any extra gateway service on the server.

![PyDolphinScheduler Architecture: Legacy Py4J Gateway vs. 5.0.0 Direct REST API](/img/2026-12-31/py4j-vs-rest-architecture.svg)

---

## 1. What's New in PyDolphinScheduler 5.0.0

PyDolphinScheduler 5.0.0 rebuilds the entire client and transport layer while keeping the familiar Python DAG authoring experience (`Workflow`, `Task`, `>>` / `<<`, `@task`, and YAML workflows) intact:

- **Direct REST API Client (`DolphinClient`)**: Communicates directly with the DolphinScheduler API server over HTTP/HTTPS via `httpx`, with clean domain wrappers (`WorkflowAPI`, `ProjectAPI`, `ResourceAPI`, `DatasourceAPI`, `EnvironmentAPI`, `TenantAPI`, `UserAPI`) and structured exceptions (`PyDSAuthException`, `PyDSNotFoundException`, `PyDSApiException`).
- **Unified Multi-Version Support (`ApiDialect`)**: Automatically probes the target server once per client lifecycle and selects the right protocol milestone (`DS_3_1`, `DS_3_2`, or `DS_3_3`), covering DolphinScheduler `2.0.0` through `3.4.x` / `dev`. You can also pin `api.dialect` explicitly to skip the probe.
- **Standard Authentication & Explicit Permissions**: Supports Access Token authentication (`api.token` / `PYDS_API_TOKEN`, recommended for production) and username/password session login (`POST /login`), without silently mutating server users or tenants.
- **Pre-Submit Task Type Validation**: On DolphinScheduler `3.1.0+`, `Workflow.submit()` checks the DAG against `GET /favourite/taskTypes` before issuing write requests, catching unsupported task types early with a clear `PyDSParamException`.
- **Lighter Packaging & Modern Tooling**: Cloud resource plugin dependencies (`boto3`, `oss2`, `python-gitlab`) are now optional extras (`[s3]`, `[oss]`, `[gitlab]`, `[all]`), dependency management is unified around `uv` and `pyproject.toml`, and Python `3.10`–`3.15` are supported.

---

## 2. Why We Made This Change

### Pain Points of the Legacy Py4J Approach

In `4.0.x` and earlier releases, PyDolphinScheduler relied on **Py4J** to invoke Java methods inside DolphinScheduler's `PythonGateway` service. While this let the SDK reuse internal Java service classes early on, it created persistent friction for both users and maintainers:

1. **Strict Version Lockstep**: Because Py4J called internal Java signatures directly, any refactor in DolphinScheduler's server-side Java classes could break the Python SDK. Users had to carefully consult a version-mapping matrix to match their PyDolphinScheduler version to their DolphinScheduler cluster version.
2. **Extra Gateway Surface & Operational Overhead**: Users had to expose and maintain a separate Py4J gateway port (`25333`) alongside the standard REST API (`12345`), complicating firewall rules, TLS termination, Kubernetes Ingress, and remote CI/CD submission.
3. **Implicit Side Effects & Security Concerns**: Previously, `Workflow.submit()` could implicitly create `User` or `Tenant` records through the internal gateway—a pattern that bypassed standard RBAC expectations in shared production clusters.
4. **High Maintenance Cost**: Every new DolphinScheduler server release required coordinating changes across both repositories just to keep gateway bindings aligned.

### How 5.0.0 Solves These Problems

Instead of talking to internal Java classes over Py4J, PyDolphinScheduler 5.0.0 speaks **the same public REST API that the DolphinScheduler Web UI uses**.

Because DolphinScheduler's REST API endpoints, resource contracts, and sub-workflow fields evolved across releases, 5.0.0 introduces **`ApiDialect`**, which consolidates every release from `2.0.0` to `dev` into three protocol milestones:

| Dialect | DolphinScheduler Versions | Protocol Contract |
| :--- | :--- | :--- |
| `DS_3_1` | `2.0.0` – `3.1.9` | `process-definition` (with `tenantCode`), `SUB_PROCESS`, `pid` / `{id}` resource APIs |
| `DS_3_2` | `3.2.0` – `3.2.2` | `process-definition`, `processDefinitionCode`, `SUB_PROCESS`, `fullName` + `tenantCode` resources |
| `DS_3_3` | `3.3.0-alpha` – `3.4.x` / `dev` | `workflow-definition`, `workflowDefinitionCode`, `SUB_WORKFLOW`, `fullName`-based resource updates |

By default (`api.dialect = auto`), `DolphinClient` probes the server once, caches the matching dialect, and routes every call through it with zero per-request retry overhead:

![One SDK for every DolphinScheduler version](/img/2026-12-31/unified-rest-support.svg)

Users no longer need to figure out which SDK version matches their cluster—**just install the latest PyDolphinScheduler**.

---

## 3. What This Unlocks for the Future

Moving to a clean, layered REST architecture (`DolphinClient` + domain API wrappers + `ApiDialect`) turns PyDolphinScheduler from a "workflow definition submitter" into a foundation for **full-lifecycle workflow operations and observability**:

- **Workflow & Task Execution Inspection**: Query workflow instances, track real-time execution states, inspect failed task instances, and build automated health checks or SLA monitors directly in Python.
- **Task Log Retrieval & Diagnostics**: Fetch task execution logs programmatically through the API for CI/CD pipelines, alert enrichment, or automated failure triage.
- **Operational Actions Beyond `submit()` / `run()`**: Support backfill (complement data), rerun, pause, stop, and recovery operations from Python scripts or the CLI—without switching back to the Web UI.
- **Full Resource & Metadata CRUD**: Manage projects, datasources, environments, schedules, and Resource Center files end-to-end through typed domain APIs (`client.projects`, `client.datasources`, `client.resources`, `client.workflows`, etc.).

Because these capabilities sit on top of `DolphinClient` and `ApiDialect`, new operational features can be delivered in the Python SDK independently of server release cycles while remaining compatible across DolphinScheduler versions.

---

## 4. Migrating to 5.0.0

For most users, workflow DAG definitions (`Workflow`, `Task`, `>>`, `@task`, and YAML files) require **little to no change**. The main updates are configuration keys, authentication, and removed legacy symbols.

### Core Configuration Mapping

| Legacy Setting (`4.0.x`) | New Setting (`5.0.0+`) | Notes |
| :--- | :--- | :--- |
| `java_gateway.address` / `java_gateway.port` | `api.url` / `PYDS_API_URL` | Full base URL, e.g. `http://127.0.0.1:12345/dolphinscheduler` |
| `PYDS_JAVA_GATEWAY_ADDRESS` / `PYDS_JAVA_GATEWAY_PORT` | `PYDS_API_URL` | Combine host, port, and context path |
| `auth_token` / `PYDS_AUTH_TOKEN` | `api.token` / `PYDS_API_TOKEN` | Recommended for production |
| `default.user.name` / `default.user.password` | `api.username` / `api.password` | Used for `/login` when no token is configured |
| `default.user.tenant` | *(Removed)* | Configure the tenant on the user in the DolphinScheduler Web UI |

### 4-Step Migration Checklist

1. **Upgrade the package**:
   ```bash
   python -m pip install -U apache-dolphinscheduler
   # Or install optional cloud resource plugin extras as needed:
   # python -m pip install -U "apache-dolphinscheduler[s3]"
   ```
2. **Update configuration**: Replace `java_gateway.*` / `PYDS_JAVA_GATEWAY_*` with `api.url` (`PYDS_API_URL`) and `api.token` (`PYDS_API_TOKEN`).
3. **Verify user, tenant, and project permissions**: `Workflow.submit()` no longer creates users or tenants implicitly—ensure the configured account and tenant already exist in DolphinScheduler.
4. **Clean up legacy imports**: Remove any imports of `pydolphinscheduler.java_gateway` and replace `PyDSJavaGatewayException` with `PyDSApiException`.

For the complete migration reference and full list of breaking changes, see the official [Deprecated & Migration Guide](https://dolphinscheduler.apache.org/python/deprecated.html) and [UPDATING.md](https://github.com/apache/dolphinscheduler-sdk-python/blob/main/UPDATING.md).

---

## 5. Feedback & Community Support

We welcome bug reports, compatibility feedback (especially against different DolphinScheduler `2.x` / `3.x` clusters), and feature proposals for `DolphinClient` and the CLI:

- **GitHub Issues (Primary)**: Report bugs or request features at [apache/dolphinscheduler-sdk-python/issues](https://github.com/apache/dolphinscheduler-sdk-python/issues). When reporting an issue, please include your DolphinScheduler server version, PyDolphinScheduler version (`pydolphinscheduler version`), `api.dialect` setting, and the full traceback or `PyDSApiException` details.
- **GitHub Discussions**: Share usage patterns, migration experiences, and ideas in [GitHub Discussions](https://github.com/apache/dolphinscheduler-sdk-python/discussions).
- **Apache Dev Mailing List**: Join architectural discussions on `dev@dolphinscheduler.apache.org` (see the [Apache DolphinScheduler Community page](https://dolphinscheduler.apache.org/en-us/community) to subscribe).
