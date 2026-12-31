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

Configuration
=============

**PyDolphinScheduler** ships with sensible built-in defaults so you can run local examples out of
the box. For remote servers or production deployments, you can override settings using either
**environment variables** or a **YAML configuration file**.

Configuration Priority
----------------------

Settings are resolved in the following order (highest precedence first):

``Environment Variables > Configuration File (~/pydolphinscheduler/config.yaml) > Built-in Defaults``

This allows you to keep global defaults in ``config.yaml`` while temporarily overriding values in
Docker containers, Kubernetes pods, or CI pipelines via environment variables.

Using Environment Variables
---------------------------

You can set environment variables in your shell or directly in Python before importing/running
workflows.

.. tab:: Bash

   .. code-block:: bash

      # Set DolphinScheduler REST API URL and Access Token
      export PYDS_API_URL="http://192.168.1.1:12345/dolphinscheduler"
      export PYDS_API_TOKEN="<YOUR-ACCESS-TOKEN>"

      # Set default workflow project
      export PYDS_WORKFLOW_PROJECT="custom-project"

.. tab:: Python

   .. code-block:: python

      import os

      os.environ["PYDS_API_URL"] = "http://192.168.1.1:12345/dolphinscheduler"
      os.environ["PYDS_API_TOKEN"] = "<YOUR-ACCESS-TOKEN>"
      os.environ["PYDS_WORKFLOW_PROJECT"] = "custom-project"

Supported Environment Variables
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

+------------------+------------------------------------+---------------------------------------------------------------------------------------------------------------------+
| Section          | Variable Name                      | Description                                                                                                         |
+==================+====================================+=====================================================================================================================+
|                  | ``PYDS_API_URL``                   | Base URL of the DolphinScheduler REST API server (default ``http://127.0.0.1:12345/dolphinscheduler``).             |
+                  +------------------------------------+---------------------------------------------------------------------------------------------------------------------+
|                  | ``PYDS_API_TOKEN``                 | Access token generated in the DolphinScheduler Web UI (recommended for production).                                 |
+                  +------------------------------------+---------------------------------------------------------------------------------------------------------------------+
|                  | ``PYDS_API_USERNAME``              | Username for ``/login`` session authentication when ``PYDS_API_TOKEN`` is not set.                                  |
+   REST API       +------------------------------------+---------------------------------------------------------------------------------------------------------------------+
|                  | ``PYDS_API_PASSWORD``              | Password for ``/login`` session authentication when ``PYDS_API_TOKEN`` is not set.                                  |
+                  +------------------------------------+---------------------------------------------------------------------------------------------------------------------+
|                  | ``PYDS_API_TIMEOUT``               | HTTP request timeout in seconds (default ``30``).                                                                   |
+                  +------------------------------------+---------------------------------------------------------------------------------------------------------------------+
|                  | ``PYDS_API_VERIFY_SSL``            | Whether to verify TLS/SSL certificates (default ``true``).                                                          |
+                  +------------------------------------+---------------------------------------------------------------------------------------------------------------------+
|                  | ``PYDS_API_DIALECT``               | API dialect: ``auto`` (default), or a DolphinScheduler version >= ``2.0`` (e.g. ``3.1``, ``3.2``, ``3.3``,          |
|                  |                                    | ``3.4.3``).                                                                                                         |
+------------------+------------------------------------+---------------------------------------------------------------------------------------------------------------------+
|                  | ``PYDS_WORKFLOW_PROJECT``          | Default project name used when ``Workflow(project=...)`` is not specified.                                          |
+                  +------------------------------------+---------------------------------------------------------------------------------------------------------------------+
| Default Workflow | ``PYDS_WORKFLOW_WORKER_GROUP``     | Default worker group used when ``Workflow(worker_group=...)`` is not specified.                                     |
+                  +------------------------------------+---------------------------------------------------------------------------------------------------------------------+
|                  | ``PYDS_WORKFLOW_RELEASE_STATE``    | Default release state (``online`` or ``offline``) when ``Workflow(release_state=...)`` is not specified.            |
+                  +------------------------------------+---------------------------------------------------------------------------------------------------------------------+
|                  | ``PYDS_WORKFLOW_TIME_ZONE``        | Default time zone used when ``Workflow(timezone=...)`` is not specified (default ``Asia/Shanghai``).                |
+                  +------------------------------------+---------------------------------------------------------------------------------------------------------------------+
|                  | ``PYDS_WORKFLOW_WARNING_TYPE``     | Default alert trigger (``NONE``, ``SUCCESS``, ``FAILURE``, ``ALL``) when ``warning_type`` is not specified.         |
+                  +------------------------------------+---------------------------------------------------------------------------------------------------------------------+
|                  | ``PYDS_WORKFLOW_EXECUTION_TYPE``   | Default execution type (``parallel``, ``SERIAL_WAIT``, ``SERIAL_DISCARD``, ``SERIAL_PRIORITY``).                    |
+------------------+------------------------------------+---------------------------------------------------------------------------------------------------------------------+

.. note::

   Environment variables apply only at runtime and do not modify ``config.yaml``. Consequently,
   ``pydolphinscheduler config --get`` reads from ``config.yaml`` and will not reflect runtime
   environment variable overrides.

Using a Configuration File
--------------------------

If you prefer persisting settings in a file (or storing them in version control), export the
built-in configuration template and edit it locally.

Initialize the Configuration File
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   pydolphinscheduler config --init

By default, this creates ``~/pydolphinscheduler/config.yaml``. To store the file in a custom
directory, set ``PYDS_HOME`` before running ``--init``:

.. code-block:: bash

   export PYDS_HOME=/path/to/custom/dir
   pydolphinscheduler config --init

This writes the configuration to ``/path/to/custom/dir/config.yaml``.

Read and Update Settings
~~~~~~~~~~~~~~~~~~~~~~~~

You can edit ``config.yaml`` directly in any text editor or manage leaf keys via the :doc:`cli`
using ``--get`` and ``--set``:

.. code-block:: bash

   # Read a single leaf key
   pydolphinscheduler config --get api.url
   # api.url = http://127.0.0.1:12345/dolphinscheduler

   # Read multiple keys
   pydolphinscheduler config --get api.url --get api.timeout

   # Read an entire section
   pydolphinscheduler config --get api

   # Update a single leaf key
   pydolphinscheduler config --set api.url http://192.168.1.1:12345/dolphinscheduler

   # Update multiple leaf keys in one command
   pydolphinscheduler config --set api.url http://192.168.1.1:12345/dolphinscheduler --set api.timeout 60

.. note::

   ``config --set`` only accepts leaf keys (e.g., ``api.url``). Passing a parent section such as
   ``api`` will raise an error.

Default Configuration Reference
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Below is the complete built-in ``default_config.yaml``:

.. literalinclude:: ../../src/pydolphinscheduler/default_config.yaml
   :language: yaml
   :lines: 18-
