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

PyDolphinScheduler
==================

**PyDolphinScheduler** is the official Python SDK for `Apache DolphinScheduler <https://dolphinscheduler.apache.org>`_.
It lets you define, schedule, and trigger workflows using clean Python code or declarative YAML
(*workflow-as-code*), communicating directly with DolphinScheduler over its REST API.

Key Highlights
--------------

- **Pythonic DAG Authoring**: Define workflows with context managers, ``>>`` / ``<<`` dependency operators, or the ``@task`` Python function decorator.
- **Declarative YAML Support**: Author workflows in YAML with built-in macros (``$FILE``, ``$WORKFLOW``, ``$ENV``, ``${CONFIG.*}``) and deploy them via the CLI.
- **Direct REST API Client**: Communicates directly over HTTP/REST via ``DolphinClient`` (``httpx``), with automatic ``v3`` (3.2/3.3) and ``v4`` (3.4+/dev) API dialect detection.
- **21+ Built-in Task Types**: Native support for Shell, Python, SQL, Hive CLI, Spark, Flink, MapReduce, Kubernetes, HTTP, DataX, MLflow, Switch, Condition, SubWorkflow, and more.
- **Pluggable Resource Backends**: Fetch scripts and SQL files directly from Local disk, GitHub, GitLab, Amazon S3, or Aliyun OSS.

Hello World
-----------

.. code-block:: python

   from pydolphinscheduler.core.workflow import Workflow
   from pydolphinscheduler.tasks.shell import Shell

   with Workflow(name="hello_world", schedule="0 0 0 * * ? *", start_time="2026-01-01") as workflow:
       extract = Shell(name="extract", command="echo 'Extracting data...'")
       transform = Shell(name="transform", command="echo 'Transforming data...'")
       extract >> transform
       workflow.run()

Ready to try it? Head over to :doc:`start` to install PyDolphinScheduler and run your first workflow in minutes.

Version Compatibility
---------------------

PyDolphinScheduler has been maintained in its own `dedicated repository <https://github.com/apache/dolphinscheduler-sdk-python>`_
since November 7, 2022, with an independent release cycle from Apache DolphinScheduler
(see the `separation discussion <https://lists.apache.org/thread/4z7l5l54c4d81smjlk1n8nq380p9f0oo>`_ for background).

Starting in `4.1+`, PyDolphinScheduler communicates directly with DolphinScheduler's REST API via
``DolphinClient`` and ``ApiDialect``—supporting both ``v4`` (3.4+/dev ``workflow-definition``) and ``v3``
(3.2/3.3 ``process-definition``) endpoints—without requiring the legacy Py4J ``PythonGateway`` service.

+--------------------------+----------------------------+---------------------------------------------+
| DolphinScheduler Version | PyDolphinScheduler Version | Notes                                       |
+==========================+============================+=============================================+
| >= 3.2.0                 | >= 4.1.0                   | Direct REST API (auto ``v3`` / ``v4``)      |
+--------------------------+----------------------------+---------------------------------------------+
| >= 3.1.5, < 3.2.0        | >= 4.0.4, < 4.1.0          | Legacy Py4J gateway                         |
+--------------------------+----------------------------+---------------------------------------------+
| >= 3.1.2, < 3.1.4        | >= 4.0.0, < 4.0.3          | First independent release (Py4J)            |
+--------------------------+----------------------------+---------------------------------------------+
| 3.1.0 – 3.1.1            | 3.1.0                      | Pre-separation (matched server version)     |
+--------------------------+----------------------------+---------------------------------------------+
| 3.0.0 – 3.0.x            | 3.0.0 / 3.0.1              | Pre-separation (matched server version)     |
+--------------------------+----------------------------+---------------------------------------------+
| 2.0.5 – 2.0.x            | 2.0.5 / 2.0.6              | Pre-separation (matched server version)     |
+--------------------------+----------------------------+---------------------------------------------+

.. toctree::
   :maxdepth: 2
   :caption: Getting Started

   start
   tutorial

.. toctree::
   :maxdepth: 2
   :caption: Core Concepts

   architecture
   concept
   parameters
   yaml_workflow

.. toctree::
   :maxdepth: 2
   :caption: Task Types

   tasks/index

.. toctree::
   :maxdepth: 2
   :caption: Resource Plugins

   resources_plugin/index

.. toctree::
   :maxdepth: 2
   :caption: How-To Guides

   howto/index

.. toctree::
   :maxdepth: 2
   :caption: Reference

   config
   cli
   api

Indices and tables
==================

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
