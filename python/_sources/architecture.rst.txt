.. Licensed to the Apache Software Foundation (ASF) under one
   or more contributor license agreements.  See the NOTICE file
   distributed with this work for additional information
   regarding copyright ownership.  The ASF licenses this file
   to you under the Apache License, Version 2.0 (the
   "License"); you may not use this file except in compliance
   with the License.  You may obtain a copy of the License at

..   http://www.apache.org/licenses/LICENSE-2.0

.. Unless required by applicable law or agreed to in writing,
   software distributed under the License is distributed on an
   "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
   KIND, either express or implied.  See the License for the
   specific language governing permissions and limitations
   under the License.

Architecture
============

PyDolphinScheduler is a pure-Python **Workflow-as-Code** SDK. It turns your Python or YAML workflow
definitions into calls to Apache DolphinScheduler's REST API over HTTP/HTTPS, so the only thing it
needs from the server is a reachable API endpoint.

System Overview
---------------

.. code-block:: text

   +-----------------------------------------------------------------------+
   | User Authoring Layer                                                  |
   |   Python API (Workflow / Task)  |  @task Decorator  |  YAML Workflow  |
   +-----------------------------------------------------------------------+
                                       |
                                       v
   +-----------------------------------------------------------------------+
   | Core DAG & Resource Layer (pydolphinscheduler.core)                   |
   |   Workflow  |  Task  |  TaskRelation  |  ParameterHelper  | Resource  |
   +-----------------------------------------------------------------------+
                                       |
                                       v
   +-----------------------------------------------------------------------+
   | Domain REST API Wrappers (pydolphinscheduler.api)                     |
   |   WorkflowAPI | ProjectAPI | ResourceAPI | DatasourceAPI | UserAPI    |
   +-----------------------------------------------------------------------+
                                       |
                                       v
   +-----------------------------------------------------------------------+
   | Unified HTTP Transport & Dialect (pydolphinscheduler.client)          |
   |   DolphinClient (httpx)  <--->  ApiDialect (auto / 3.1 / 3.2 / 3.3)     |
   +-----------------------------------------------------------------------+
                                       |  HTTP / HTTPS (REST + JSON)
                                       v
   +-----------------------------------------------------------------------+
   | Apache DolphinScheduler API Server (port 12345)                       |
   +-----------------------------------------------------------------------+

Key Components
--------------

HTTP Transport (``DolphinClient``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``pydolphinscheduler.client.DolphinClient`` wraps ``httpx.Client`` to manage connections,
authentication, request parameter cleanup, and response unwrapping:

- **Lazy Initialization**: The underlying ``httpx.Client`` is created on first request and closed
  when used as a context manager (``with DolphinClient(...) as client:``) or via ``client.close()``.
- **Timeouts & TLS**: Controlled by ``api.timeout`` (default ``30`` seconds) and ``api.verify_ssl``
  (default ``true``).
- **Structured Error Handling**: Non-2xx HTTP responses and DolphinScheduler error envelopes
  (``code != 0`` / ``success != true``) raise typed exceptions:

  - :class:`pydolphinscheduler.exceptions.PyDSAuthException` (HTTP 401 / 403)
  - :class:`pydolphinscheduler.exceptions.PyDSNotFoundException` (HTTP 404)
  - :class:`pydolphinscheduler.exceptions.PyDSApiException` (other API or JSON errors)

Authentication
~~~~~~~~~~~~~~

PyDolphinScheduler supports two authentication modes:

1. **Access Token (Recommended for Production)**:
   Set ``api.token`` (or ``PYDS_API_TOKEN``). Every request includes the ``token`` HTTP header.
   Generate tokens in the DolphinScheduler Web UI under **Security -> Token manage**.
2. **Username & Password Session Login**:
   When no token is configured, ``DolphinClient`` authenticates via ``POST /login`` using
   ``api.username`` and ``api.password`` (defaults to ``admin`` / ``dolphinscheduler123`` for local
   development), caches the ``sessionId`` cookie, and automatically re-authenticates once on HTTP 401.

.. note::

   ``Workflow.submit()`` does **not** create ``User`` or ``Tenant`` records on the server. Make sure
   the configured user (or token owner) already exists, has a tenant, and has permission on the
   target project.

Server Versions (``ApiDialect``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The DolphinScheduler REST API changed its paths, resource endpoints, and sub-workflow contracts across
releases. You do not need to handle this yourself: ``ApiDialect`` groups every version from ``2.0.0``
through ``dev`` into three protocol milestones, and the SDK picks the right one for your server:

+-------------+-----------------------------------+-------------------------------------------------------------+
| Dialect     | DolphinScheduler Versions         | Endpoint, Resource & SubWorkflow Contract                   |
+=============+===================================+=============================================================+
| ``DS_3_3``  | ``3.3.0-alpha`` – ``3.4.x`` / dev | ``workflow-definition``, ``workflowDefinitionCode``,        |
|             |                                   | ``SUB_WORKFLOW``, ``fullName``-based resource updates       |
+-------------+-----------------------------------+-------------------------------------------------------------+
| ``DS_3_2``  | ``3.2.0`` – ``3.2.2``             | ``process-definition``, ``processDefinitionCode``,          |
|             |                                   | ``SUB_PROCESS``, ``fullName`` + ``tenantCode`` resources    |
+-------------+-----------------------------------+-------------------------------------------------------------+
| ``DS_3_1``  | ``2.0.0`` – ``3.1.9``             | ``process-definition`` (requires ``tenantCode``),           |
|             |                                   | ``SUB_PROCESS``, ``pid`` / ``{id}``-based resource APIs     |
+-------------+-----------------------------------+-------------------------------------------------------------+

By default, ``api.dialect`` is set to ``auto``: ``DolphinClient`` probes the server once per client
lifecycle (querying ``GET /ui-plugins/query-product-info`` for exact version mapping on ``3.3+``, and
falling back to ``GET /resources/list?type=FILE`` to distinguish ``3.2`` from ``<= 3.1``) and caches
the resolved dialect with zero per-request retries.

To skip the probe, set ``api.dialect`` (or ``PYDS_API_DIALECT``) to your server version, for example
``3.1.9``, ``3.2``, or ``3.4.3``. See :doc:`config`.

Additionally, on DolphinScheduler ``3.1.0+``, ``Workflow.submit()`` queries
``GET /favourite/taskTypes`` before issuing write requests and raises :class:`PyDSParamException`
early if any task in the DAG is not supported by the target server.

Direct Client Usage
-------------------

While most users interact with :class:`pydolphinscheduler.core.workflow.Workflow`, you can also
use ``DolphinClient`` directly for automation, inspection, or custom tooling:

.. code-block:: python

   from pydolphinscheduler.client import DolphinClient

   with DolphinClient(
       url="http://127.0.0.1:12345/dolphinscheduler",
       token="<YOUR-ACCESS-TOKEN>",
   ) as client:
       projects = client.projects.query_project_list_paging()
       print(projects)
