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

Troubleshooting
===============

Common problems when submitting workflows, and how to fix them.

Connection errors (``httpx.ConnectError``, timeouts)
----------------------------------------------------

- Check that ``api.url`` includes the context path, for example
  ``http://<host>:12345/dolphinscheduler``. A bare ``http://<host>:12345`` will not work.
- Open the URL in a browser, or run ``curl <api.url>/actuator/health``, from the machine that runs your script.
- Slow servers: raise ``api.timeout`` (default ``30`` seconds), for example ``PYDS_API_TIMEOUT=60``.
- Check which values are active with ``pydolphinscheduler config --get api``. Environment variables
  override ``config.yaml`` and are not shown there, so also run ``env | grep PYDS_``.

Authentication errors (``PyDSAuthException``)
---------------------------------------------

HTTP ``401`` / ``403`` mean the credentials were rejected or the user lacks permission.

- With a token, confirm it has not expired and was created for a user that can access the project.
- Without a token, the SDK logs in with ``api.username`` / ``api.password``. The defaults
  (``admin`` / ``dolphinscheduler123``) only work on a fresh standalone server.
- The project (``default.workflow.project``, ``project-pydolphin`` by default) is created
  automatically when it does not exist. If it already exists and belongs to someone else, ask an
  administrator to grant your user access to it.

User or tenant does not exist
-----------------------------

``Workflow.submit()`` never creates users or tenants. Create the tenant and assign it to your user in
the DolphinScheduler Web UI (**Security -> Tenant manage** / **User manage**) before submitting.

Certificate errors (``SSL: CERTIFICATE_VERIFY_FAILED``)
-------------------------------------------------------

Install the CA certificate on the client machine. For temporary testing against a self-signed
server only, set ``PYDS_API_VERIFY_SSL=false``.

Task type is not supported (``PyDSParamException``)
---------------------------------------------------

On DolphinScheduler ``3.1.0`` and later, the SDK checks the DAG against the task types enabled on the
server before it writes anything. If a task type is missing, enable it on the server or remove that
task from the workflow.

Other API errors (``PyDSApiException``)
---------------------------------------

The exception carries ``msg``, ``code``, and ``status_code`` from the server response. The message is
the server's own error text; look it up in the API server log (``logs/dolphinscheduler-api.log``) for
details.

.. code-block:: python

   from pydolphinscheduler.exceptions import PyDSApiException

   try:
       workflow.submit()
   except PyDSApiException as e:
       print(e.status_code, e.code, e.msg)
