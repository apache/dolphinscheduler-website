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

Migrating from Py4J (4.0.x) to REST API (4.1+)
==============================================

Starting in **4.1+**, PyDolphinScheduler replaced the legacy Py4J ``PythonGateway`` bridge with a
pure-Python REST API client (:class:`pydolphinscheduler.client.DolphinClient` over ``httpx``).

What Changed
------------

- **No Py4J or JVM Gateway**: The ``py4j`` dependency, ``pydolphinscheduler.java_gateway``, and
  ``pydolphinscheduler.models.meta.ModelMeta`` have been removed.
- **New ``api.*`` Configuration**: The ``java_gateway.*`` config section and
  ``PYDS_JAVA_GATEWAY_*`` environment variables have been replaced by ``api.*`` and ``PYDS_API_*``.
- **Explicit Users & Tenants**: ``Workflow.submit()`` no longer implicitly creates ``User`` or
  ``Tenant`` records on the server. Obsolete ``default.user.*``, ``workflow.user``, and
  ``workflow.queue`` configuration keys were removed.
- **Automatic v3/v4 Dialect**: ``DolphinClient`` automatically supports both DolphinScheduler 3.2/3.3
  (``v3``) and 3.4+/dev (``v4``) REST endpoints.

Configuration Mapping
---------------------

+---------------------------------------+---------------------------------------+--------------------------------------------+
| Legacy Setting (4.0.x)                | New Setting (4.1+)                    | Notes                                      |
+=======================================+=======================================+============================================+
| ``java_gateway.address`` /            | ``api.url`` / ``PYDS_API_URL``        | Full base URL, e.g.                        |
| ``java_gateway.port``                 |                                       | ``http://127.0.0.1:12345/dolphinscheduler``|
+---------------------------------------+---------------------------------------+--------------------------------------------+
| ``PYDS_JAVA_GATEWAY_ADDRESS`` /       | ``PYDS_API_URL``                      | Combine host, port, and context path       |
| ``PYDS_JAVA_GATEWAY_PORT``            |                                       |                                            |
+---------------------------------------+---------------------------------------+--------------------------------------------+
| ``auth_token`` / ``PYDS_AUTH_TOKEN``  | ``api.token`` / ``PYDS_API_TOKEN``    | Recommended for production                 |
+---------------------------------------+---------------------------------------+--------------------------------------------+
| ``default.user.name`` /               | ``api.username`` / ``api.password``   | Used only for ``/login`` when no token is  |
| ``default.user.password``             |                                       | configured                                 |
+---------------------------------------+---------------------------------------+--------------------------------------------+
| ``default.user.tenant``               | *(Removed)*                           | Configure tenant on the user/project in    |
|                                       |                                       | DolphinScheduler Web UI                    |
+---------------------------------------+---------------------------------------+--------------------------------------------+

Migration Checklist
-------------------

1. **Upgrade the package**:

   .. code-block:: bash

      python -m pip install --upgrade apache-dolphinscheduler

2. **Generate an Access Token**: In the DolphinScheduler Web UI, open **Security -> Token manage**
   and create a token for your user.
3. **Update configuration**: Replace any ``PYDS_JAVA_GATEWAY_*`` environment variables with
   ``PYDS_API_URL`` and ``PYDS_API_TOKEN`` (or regenerate ``~/pydolphinscheduler/config.yaml`` with
   ``pydolphinscheduler config --init``).
4. **Clean up workflow code**: Remove any ``tenant`` argument on ``Workflow(...)`` (deprecated in
   4.0) and verify that your target project and tenant exist in DolphinScheduler.
5. **Test submission**: Run a workflow script with ``workflow.submit()`` and confirm it appears in
   the DolphinScheduler Web UI.
