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

Deprecated
==========

.. note::

   New users can skip this page. Install the latest ``apache-dolphinscheduler`` release; it works
   with every DolphinScheduler server from ``2.0.0`` onward.

This page is for users who still run an older PyDolphinScheduler release or need to upgrade from one.
For a per-release list of breaking changes, see
`UPDATING.md <https://github.com/apache/dolphinscheduler-sdk-python/blob/main/UPDATING.md>`_.

Version Compatibility
---------------------

PyDolphinScheduler has been maintained in its own `repository <https://github.com/apache/dolphinscheduler-sdk-python>`_
since November 7, 2022, with a release cycle independent of Apache DolphinScheduler (see the
`separation discussion <https://lists.apache.org/thread/4z7l5l54c4d81smjlk1n8nq380p9f0oo>`_).
Older releases only worked with specific server versions:

+--------------------------+----------------------------+-----------------------------------------------+
| DolphinScheduler Version | PyDolphinScheduler Version | Notes                                         |
+==========================+============================+===============================================+
| >= 2.0.0 (up to ``dev``) | >= 5.0.0                   | Current releases, REST API, any server version|
+--------------------------+----------------------------+-----------------------------------------------+
| >= 3.1.5, < 3.2.0        | >= 4.0.4, < 5.0.0          | Legacy Py4J gateway                           |
+--------------------------+----------------------------+-----------------------------------------------+
| >= 3.1.2, < 3.1.4        | >= 4.0.0, < 4.0.3          | First independent release (Py4J)              |
+--------------------------+----------------------------+-----------------------------------------------+
| 3.1.0 – 3.1.1            | 3.1.0                      | Before the split (version matched the server) |
+--------------------------+----------------------------+-----------------------------------------------+
| 3.0.0 – 3.0.x            | 3.0.0 / 3.0.1              | Before the split (version matched the server) |
+--------------------------+----------------------------+-----------------------------------------------+
| 2.0.5 – 2.0.x            | 2.0.5 / 2.0.6              | Before the split (version matched the server) |
+--------------------------+----------------------------+-----------------------------------------------+

Migrating from 4.0.x (Py4J) to 5.0+
-----------------------------------

Releases before ``5.0`` connected through the Py4J ``PythonGateway`` service. From ``5.0`` the SDK
calls the DolphinScheduler REST API directly, so the gateway is no longer needed.

What changed:

- The ``py4j`` dependency, ``pydolphinscheduler.java_gateway``, and
  ``pydolphinscheduler.models.meta.ModelMeta`` were removed.
- The ``java_gateway.*`` settings and ``PYDS_JAVA_GATEWAY_*`` environment variables became ``api.*``
  and ``PYDS_API_*``.
- ``Workflow.submit()`` no longer creates ``User`` or ``Tenant`` records. The obsolete
  ``default.user.*``, ``workflow.user``, and ``workflow.queue`` settings were removed.
- ``PyDSJavaGatewayException`` was replaced by ``PyDSApiException``, and
  ``DependentItem.get_code_from_gateway`` was renamed to ``get_code_from_api``.

Configuration mapping:

+---------------------------------------+---------------------------------------+--------------------------------------------+
| Old Setting (4.0.x)                   | New Setting (5.0+)                    | Notes                                      |
+=======================================+=======================================+============================================+
| ``java_gateway.address`` /            | ``api.url`` / ``PYDS_API_URL``        | Full base URL, e.g.                        |
| ``java_gateway.port``                 |                                       | ``http://127.0.0.1:12345/dolphinscheduler``|
+---------------------------------------+---------------------------------------+--------------------------------------------+
| ``PYDS_JAVA_GATEWAY_ADDRESS`` /       | ``PYDS_API_URL``                      | Combine host, port, and context path       |
| ``PYDS_JAVA_GATEWAY_PORT``            |                                       |                                            |
+---------------------------------------+---------------------------------------+--------------------------------------------+
| ``auth_token`` / ``PYDS_AUTH_TOKEN``  | ``api.token`` / ``PYDS_API_TOKEN``    | Recommended for production                 |
+---------------------------------------+---------------------------------------+--------------------------------------------+
| ``default.user.name`` /               | ``api.username`` / ``api.password``   | Used only for ``/login`` without a token   |
| ``default.user.password``             |                                       |                                            |
+---------------------------------------+---------------------------------------+--------------------------------------------+
| ``default.user.tenant``               | *(Removed)*                           | Set the tenant on the user in the Web UI   |
+---------------------------------------+---------------------------------------+--------------------------------------------+

Migration checklist:

1. Upgrade: ``python -m pip install -U apache-dolphinscheduler``.
2. Replace any ``PYDS_JAVA_GATEWAY_*`` variables or ``java_gateway`` config keys with ``PYDS_API_URL``
   and ``PYDS_API_TOKEN`` (see :doc:`config`).
3. Make sure the user, tenant, and project permissions already exist on the server.
4. Replace imports of the removed ``java_gateway`` module and catch ``PyDSApiException`` instead of
   ``PyDSJavaGatewayException``.
