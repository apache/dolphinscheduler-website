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

Getting Started
===============

This guide walks you through installing **PyDolphinScheduler**, starting a local Apache DolphinScheduler
instance, and running your first workflow.

Prerequisites
-------------

- **Python 3.10 or higher** (tested on Python 3.10 through 3.15).
- **Apache DolphinScheduler 3.2+**, or Docker to spin up a local standalone server.

Installing PyDolphinScheduler
-----------------------------

Install the latest stable release from PyPI using ``pip`` or ``uv``:

.. tab:: pip

   .. code-block:: bash

      python -m pip install apache-dolphinscheduler

.. tab:: uv

   .. code-block:: bash

      uv add apache-dolphinscheduler

Verify the installation by checking the CLI version:

.. code-block:: bash

   pydolphinscheduler version

Optional Resource Plugin Extras
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Cloud resource plugins use optional dependencies so the core package stays lightweight. Install only
the backends you need:

.. code-block:: bash

   # Install individual cloud backends
   python -m pip install "apache-dolphinscheduler[s3]"
   python -m pip install "apache-dolphinscheduler[oss]"
   python -m pip install "apache-dolphinscheduler[gitlab]"

   # Or install all optional resource plugin dependencies
   python -m pip install "apache-dolphinscheduler[all]"

Install from Source (Development)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To try unreleased features from the ``main`` branch, install directly from GitHub or clone the repository:

.. tab:: Direct from GitHub

   .. code-block:: bash

      python -m pip install "git+https://github.com/apache/dolphinscheduler-sdk-python.git"

.. tab:: Local Clone (uv)

   .. code-block:: bash

      git clone https://github.com/apache/dolphinscheduler-sdk-python.git
      cd dolphinscheduler-sdk-python
      uv sync

Starting DolphinScheduler
-------------------------

PyDolphinScheduler defines workflows in Python or YAML and submits them to DolphinScheduler's REST API.
To execute workflows, you need a running DolphinScheduler server.

.. tab:: Docker (Recommended)

   Start an all-in-one standalone server container:

   .. code-block:: bash

      docker run --name dolphinscheduler-standalone-server \
        -p 12345:12345 \
        -d apache/dolphinscheduler-standalone-server:latest

   Once the container is ready, open the DolphinScheduler Web UI at
   ``http://localhost:12345/dolphinscheduler``.

.. tab:: Binary Distribution

   If you downloaded the `Apache DolphinScheduler binary distribution`_, start the standalone server
   for local development (or ``api-server`` in a cluster):

   .. code-block:: bash

      ./bin/dolphinscheduler-daemon.sh start standalone-server

   You can verify that the API server is running with ``jps`` (look for ``ApiApplicationServer``)
   or by opening ``http://localhost:12345/dolphinscheduler`` in your browser.

Authentication
--------------

PyDolphinScheduler communicates with DolphinScheduler's REST API on port ``12345`` by default.

- **Local Development**: Out of the box, the SDK falls back to the default standalone credentials
  (``admin`` / ``dolphinscheduler123``) via ``POST /login``.
- **Production Environments**: Generate an Access Token in the DolphinScheduler Web UI under
  **Security -> Token manage**, then configure it via an environment variable or configuration file:

  .. code-block:: bash

     export PYDS_API_TOKEN="<YOUR-ACCESS-TOKEN>"

  Or persist it in ``~/pydolphinscheduler/config.yaml``:

  .. code-block:: bash

     pydolphinscheduler config --init
     pydolphinscheduler config --set api.token <YOUR-ACCESS-TOKEN>

Running Your First Workflow
---------------------------

Download the tutorial workflow example and run it:

.. code-block:: bash

   curl -O https://raw.githubusercontent.com/apache/dolphinscheduler-sdk-python/main/src/pydolphinscheduler/examples/tutorial.py
   python tutorial.py

If your DolphinScheduler API server runs on a remote host, set ``PYDS_API_URL`` and ``PYDS_API_TOKEN``
before running the script:

.. code-block:: bash

   export PYDS_API_URL="http://<YOUR-API-SERVER-HOST>:12345/dolphinscheduler"
   export PYDS_API_TOKEN="<YOUR-ACCESS-TOKEN>"
   python tutorial.py

After the script finishes, open the DolphinScheduler Web UI and navigate to
**Project -> Workflow -> Workflow Definition** (inside the default project ``project-pydolphin``).
You will see the newly created ``tutorial`` workflow DAG and its running instance under
**Workflow Instance**.

Next Steps
----------

- :doc:`tutorial` — Walk through Python API, ``@task`` decorator, and YAML workflow examples line by line.
- :doc:`architecture` — Understand how ``DolphinClient`` and ``ApiDialect`` talk to the REST API.
- :doc:`concept` — Learn about schedules, execution types, task dependencies, task groups, and resources.
- :doc:`tasks/index` — Explore all 21+ built-in task types.
- :doc:`config` — Customize defaults via environment variables or ``config.yaml``.

.. _`Apache DolphinScheduler binary distribution`: https://dolphinscheduler.apache.org/#/en-us/docs/3.2.2/guide/installation/standalone
