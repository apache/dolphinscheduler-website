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

Submit Workflows to a Remote Server
===================================

Because **PyDolphinScheduler** communicates with Apache DolphinScheduler over HTTP/REST, you can
author and test workflow scripts on your laptop or in CI/CD and submit them to a remote
DolphinScheduler API server. The only requirement on your machine is Python and network access to
the API server.

Option 1: Persist Settings in ``config.yaml``
---------------------------------------------

Initialize a local configuration file and point it to your remote server with an Access Token
(generated in the DolphinScheduler Web UI under **Security -> Token manage**):

.. code-block:: bash

   pydolphinscheduler config --init
   pydolphinscheduler config \
     --set api.url http://<YOUR-API-SERVER-HOST>:12345/dolphinscheduler \
     --set api.token <YOUR-ACCESS-TOKEN>

See :doc:`../config` for all configuration file options.

Option 2: Use Environment Variables (CI/CD & Containers)
--------------------------------------------------------

For Docker, Kubernetes, or CI/CD runners, configure the connection via environment variables:

.. code-block:: bash

   export PYDS_API_URL="https://dolphinscheduler.example.com/dolphinscheduler"
   export PYDS_API_TOKEN="<YOUR-ACCESS-TOKEN>"
   export PYDS_API_TIMEOUT=60

TLS & API Dialect Options
-------------------------

- **Self-signed TLS certificates**: If your remote API server uses an internal or self-signed HTTPS
  certificate during testing, you can disable TLS verification with
  ``export PYDS_API_VERIFY_SSL=false`` (keep ``true`` in production).
- **Pinning the API dialect**: By default (``PYDS_API_DIALECT=auto``), ``DolphinClient`` probes
  the server once and automatically selects the matching dialect for DolphinScheduler ``2.0.0``
  through ``3.4.x`` / ``dev`` (``DS_3_1``, ``DS_3_2``, or ``DS_3_3``). To skip the one-time probe,
  set ``PYDS_API_DIALECT`` to your target DolphinScheduler version (e.g. ``3.1.9``, ``3.2``, or
  ``3.4.3``).
