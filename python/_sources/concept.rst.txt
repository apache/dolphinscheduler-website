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

Core Concepts
=============

This page covers the core building blocks of **PyDolphinScheduler**: workflows, tasks,
dependencies, task groups, and resource files.

For deeper topics, see:

- :doc:`architecture` — REST API client, authentication, and multi-version dialect compatibility.
- :doc:`parameters` — Local parameters, global workflow parameters, and built-in date macros.
- :doc:`yaml_workflow` — Declarative YAML workflows and template macros.

Workflows
---------

A :class:`pydolphinscheduler.core.workflow.Workflow` represents a DAG (Directed Acyclic Graph)
along with its metadata—such as ``name``, ``schedule``, ``start_time``, ``end_time``,
``execution_type``, and alert settings.

You can instantiate a ``Workflow`` either as a normal Python object or as a context manager
(recommended):

.. code-block:: python

   # Standard assignment
   workflow = Workflow(name="my_first_workflow")

   # Context manager (recommended)
   with Workflow(name="my_first_workflow") as workflow:
       workflow.submit()

``submit()`` vs ``run()``
~~~~~~~~~~~~~~~~~~~~~~~~~

Defining a workflow in Python stays local until you send it to the DolphinScheduler API server:

- ``workflow.submit()`` creates or updates the workflow definition (and its schedule, if set) on the
  server without starting an execution.
- ``workflow.run()`` submits the workflow definition **and** immediately triggers a workflow instance.

.. code-block:: python

   # Submit the definition only
   workflow.submit()

   # Submit and immediately trigger execution
   workflow.run()

Schedule
~~~~~~~~

The ``schedule`` parameter accepts a 7-field Quartz cron expression:

.. code-block:: text

    * * * * * * *
    ┬ ┬ ┬ ┬ ┬ ┬ ┬
    │ │ │ │ │ │ │
    │ │ │ │ │ │ └─── year
    │ │ │ │ │ └───── day of week (1 - 7, or SUN-SAT; 1=Sunday, or use `?`)
    │ │ │ │ └─────── month (1 - 12)
    │ │ │ └───────── day of month (1 - 31)
    │ │ └─────────── hour (0 - 23)
    │ └───────────── minute (0 - 59)
    └─────────────── second (0 - 59)

Common examples:

- ``0 0 0 * * ? *`` — Run every day at ``00:00:00``.
- ``10 2 * * * ? *`` — Run every hour at ``mm:02:10``.
- ``10,11 20 0 1,2 * ? *`` — Run on the 1st and 2nd of every month at ``00:20:10`` and ``00:20:11``.

Execution Type
~~~~~~~~~~~~~~

When a workflow is scheduled frequently, a new trigger may fire before the previous instance
finishes. Use ``execution_type`` to control concurrency:

- ``parallel`` *(default)*: Allow multiple workflow instances to run concurrently.
- ``serial_wait``: Queue new instances and run them sequentially in scheduled order.
- ``serial_discard``: Discard new instances if a previous instance is still running.
- ``serial_priority``: Queue new instances and run them sequentially by workflow priority.

You can set ``execution_type`` directly on the workflow or globally via :doc:`config`:

.. code-block:: python

   workflow = Workflow(
       name="serial_pipeline",
       execution_type="serial_wait",
   )

Alerts
~~~~~~

Configure workflow notifications using ``warning_type`` and ``warning_group_id``:

- ``warning_type``: Controls when alerts are sent—one of ``NONE`` (default), ``SUCCESS``,
  ``FAILURE``, or ``ALL``.
- ``warning_group_id``: The numeric ID of the alert group configured in the DolphinScheduler Web UI.

Tasks
-----

A **Task** is the smallest unit of execution and forms a node in the workflow DAG. Every task
requires a unique ``name`` within its workflow along with task-specific parameters (such as
``command`` for :class:`pydolphinscheduler.tasks.shell.Shell`):

.. code-block:: python

   from pydolphinscheduler.tasks.shell import Shell

   shell_task = Shell(name="shell", command="echo 'Hello from DolphinScheduler'")

See :doc:`tasks/index` for all 21+ built-in task types.

Task Dependencies
~~~~~~~~~~~~~~~~~

Tasks without explicit dependencies run in parallel. Connect tasks into a DAG using the
``>>`` / ``<<`` operators or ``set_downstream()`` / ``set_upstream()``:

.. code-block:: python

   # task1 runs before task2
   task1 >> task2
   task1.set_downstream(task2)  # equivalent

   # task1 runs after task2
   task1 << task2
   task1.set_upstream(task2)    # equivalent

   # Fan-out: task1 runs before both task2 and task3
   task1 >> [task2, task3]

Binding Tasks to a Workflow
~~~~~~~~~~~~~~~~~~~~~~~~~~~

When you create tasks inside a ``with Workflow(...)`` block, they are bound to that workflow
automatically. Outside a context manager, pass ``workflow=workflow`` explicitly:

.. code-block:: python

   # Explicit binding
   workflow = Workflow(name="explicit_binding")
   shell_task = Shell(name="shell", command="echo hello", workflow=workflow)

   # Implicit binding via context manager (recommended)
   with Workflow(name="implicit_binding") as workflow:
       shell_task = Shell(name="shell", command="echo hello")

Task Groups
~~~~~~~~~~~

A **Task Group** caps the maximum number of tasks that can run concurrently across workflows—for
example, to protect a source database from too many simultaneous ETL extract connections.

Configure task groups with two parameters:

- ``task_group_id`` *(int, default ``0``)*: Numeric ID of the task group created in the
  DolphinScheduler Web UI. ``0`` disables task group throttling.
- ``task_group_priority`` *(int, default ``0``)*: Execution priority within the task group; higher
  values run first when slots become available.

.. code-block:: python

   extract = Shell(
       name="extract",
       command="echo 'Extracting from database...'",
       task_group_id=1,
       task_group_priority=123,
   )

Resource Files
--------------

When tasks depend on external scripts, SQL files, or helper modules, you can upload them to the
DolphinScheduler Resource Center alongside your workflow and reference them by name at runtime.

For example, suppose you have a local script ``echo-ten.sh``:

.. code-block:: bash

   #!/usr/bin/env bash
   for ((i=1; i <= 10; ++i)); do
       echo "$i"
   done

Upload it via ``resource_list`` on ``Workflow`` and attach it to the task's ``resource_list``:

.. code-block:: python

   from pydolphinscheduler.core.resource import Resource
   from pydolphinscheduler.core.workflow import Workflow
   from pydolphinscheduler.tasks.shell import Shell

   file_name = "echo-ten.sh"
   with open(file_name) as f:
       content = f.read()

   with Workflow(
       name="upload_and_run",
       resource_list=[Resource(name=file_name, content=content)],
   ) as workflow:
       shell_task = Shell(
           name="run_script",
           command=f"bash {file_name}",
           resource_list=[file_name],
       )
       workflow.run()

When ``workflow.run()`` executes, ``echo-ten.sh`` is uploaded to the Resource Center and
automatically downloaded into the task's working directory on the worker.

You can also reference files that already exist in the Resource Center by name without
re-uploading them, or upload standalone files using ``Resource.create_or_update_resource()``:

.. code-block:: python

   from pydolphinscheduler.core.resource import Resource

   resource = Resource(name="bare-create.py", content="print('Standalone resource')")
   resource.create_or_update_resource()

.. note::

   Both ``Workflow.resource_list`` and ``Task.resource_list`` support multiple files. See
   :doc:`howto/multi-resources` for a multi-file example, or :doc:`resources_plugin/index` to fetch
   scripts directly from Local disk, GitHub, GitLab, S3, or OSS.

Authentication
--------------

PyDolphinScheduler authenticates with DolphinScheduler's REST API using either an **Access Token**
(``api.token`` / ``PYDS_API_TOKEN``, recommended for production) or **username/password** session
login (``api.username`` / ``api.password``). See :doc:`architecture` and :doc:`config` for details.
