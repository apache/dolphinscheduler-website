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

PyDolphinScheduler is a pure-Python **Workflow-as-Code** SDK that communicates directly with
Apache DolphinScheduler's REST API over HTTP/HTTPS. It does **not** require a local JVM, Py4J,
or a separate Python Gateway service.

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
   |   DolphinClient (httpx)  <--->  ApiDialect (auto / v4 / v3)           |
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

   Unlike legacy Py4J versions, ``Workflow.submit()`` does **not** implicitly create ``User`` or
   ``Tenant`` records on the server. Ensure the configured user, token, and project permissions
   already exist in DolphinScheduler.

Version Compatibility (``ApiDialect``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

DolphinScheduler renamed its workflow endpoints between 3.2/3.3 and 3.4+/dev:

+-------------+-----------------------------------+------------------------------+
| Dialect     | DolphinScheduler Versions         | Endpoint & Parameter Style   |
+=============+===================================+==============================+
| ``v4``      | 3.4+ / ``dev``                    | ``workflow-definition``,     |
|             |                                   | ``workflowDefinitionCode``   |
+-------------+-----------------------------------+------------------------------+
| ``v3``      | 3.2 / 3.3                         | ``process-definition``,      |
|             |                                   | ``processDefinitionCode``    |
+-------------+-----------------------------------+------------------------------+

By default, ``api.dialect`` is set to ``auto``: ``DolphinClient`` starts with ``v4`` and, if a
request receives HTTP 404, transparently switches to ``v3`` for the remainder of the session. You
can also pin ``PYDS_API_DIALECT=v3`` or ``v4`` explicitly in :doc:`config`.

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
