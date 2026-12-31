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

.. important::

   **Starting with PyDolphinScheduler 5.0.0, workflows are submitted through the DolphinScheduler REST API.**

   - One release supports **every DolphinScheduler version from 2.0.0 onward** (up to ``3.4.x`` / ``dev``).
     You do not need to match SDK and server versions.
   - The SDK detects your server automatically and picks the right ``ApiDialect``. Pin it with
     ``api.dialect`` only if you want to skip the one-time probe.
   - Nothing extra is needed on the server: if the API server is reachable, you can submit.

.. image:: _static/unified-rest-support.svg
   :alt: Python API, the @task decorator and YAML workflows go through PyDolphinScheduler 5.0.0 and the REST API to DolphinScheduler 2.0.0 through 3.4.x and dev, using the DS_3_1, DS_3_2 and DS_3_3 dialects.
   :align: center
   :width: 100%

Key Highlights
--------------

- **Pythonic DAG Authoring**: Define workflows with context managers, ``>>`` / ``<<`` dependency operators, or the ``@task`` Python function decorator.
- **Declarative YAML Support**: Author workflows in YAML with built-in macros (``$FILE``, ``$WORKFLOW``, ``$ENV``, ``${CONFIG.*}``) and deploy them via the CLI.
- **One SDK for Every Server Version**: Talks to the DolphinScheduler REST API over HTTP and automatically adapts to any server from ``2.0.0`` through ``3.4.x`` / ``dev``. Nothing to install on the server side.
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

.. toctree::
   :maxdepth: 2
   :caption: Documentation

   getting_started
   core_concepts
   tasks/index
   resources_plugin/index
   howto/index
   reference
   deprecated

Indices and tables
==================

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
