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

Tutorial
========

This tutorial walks you through defining, linking, and running your first workflow in
**PyDolphinScheduler**. Before starting, make sure you have installed the SDK and have a running
DolphinScheduler server—see :doc:`start` if you haven't set that up yet.

Three Ways to Define Workflows
------------------------------

PyDolphinScheduler supports three authoring styles depending on your use case:

- **Python API (Traditional)**: The most flexible approach, supporting all :doc:`built-in task types <tasks/index>`
  (Shell, SQL, Spark, Flink, HTTP, Switch, and more).
- **Task Decorator** (``@task``): Turns plain Python functions into DolphinScheduler tasks. Ideal when
  your pipeline consists purely of Python functions or you are migrating existing Python scripts.
- **YAML File**: Declarative workflow definitions deployed via the CLI
  (``pydolphinscheduler yaml -f tutorial.yaml``). See :doc:`yaml_workflow` for full details and template macros.

.. tab:: Python API

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial.py
      :dedent: 0
      :start-after: [start tutorial]
      :end-before: [end tutorial]

.. tab:: Task Decorator

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial_decorator.py
      :dedent: 0
      :start-after: [start tutorial]
      :end-before: [end tutorial]

.. tab:: YAML File

   .. literalinclude:: ../../examples/yaml_define/tutorial.yaml
      :start-after: # under the License.
      :language: yaml

Step 1: Import Modules
----------------------

Start by importing ``Workflow`` and the task classes or decorator you need.

.. tab:: Python API

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial.py
      :dedent: 0
      :start-after: [start package_import]
      :end-before: [end package_import]

   Here we import :class:`pydolphinscheduler.core.workflow.Workflow` and
   :class:`pydolphinscheduler.tasks.shell.Shell`. Explore :doc:`tasks/index` for all available task types.

.. tab:: Task Decorator

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial_decorator.py
      :dedent: 0
      :start-after: [start package_import]
      :end-before: [end package_import]

   Here we import :class:`pydolphinscheduler.core.workflow.Workflow` and the
   :func:`pydolphinscheduler.tasks.func_wrap.task` decorator.

Step 2: Declare the Workflow
----------------------------

Instantiate :class:`pydolphinscheduler.core.workflow.Workflow` using a `Python context manager`_.
The only required parameter is ``name``. In this example, we also configure ``schedule`` (a 7-field
Quartz cron expression) and ``start_time``.

.. tab:: Python API

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial.py
      :dedent: 0
      :start-after: [start workflow_declare]
      :end-before: [end workflow_declare]

.. tab:: Task Decorator

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial_decorator.py
      :dedent: 0
      :start-after: [start workflow_declare]
      :end-before: [end workflow_declare]

.. tab:: YAML File

   .. literalinclude:: ../../examples/yaml_define/tutorial.yaml
      :start-after: # under the License.
      :end-before: # Define the tasks within the workflow
      :language: yaml

See :ref:`concept:workflows` for all workflow options, or check :doc:`api` for the full parameter reference.

Step 3: Declare Tasks
---------------------

Inside the ``with Workflow(...)`` block, tasks are automatically bound to the enclosing workflow.
Every task requires a unique ``name`` within the workflow.

.. tab:: Python API

   In this example we create ``Shell`` tasks—including ``task_child_one`` with local parameters and
   ``resource_limit`` demonstrating CPU and memory quotas:

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial.py
      :dedent: 0
      :start-after: [start task_declare]
      :end-before: [end task_declare]

.. tab:: Task Decorator

   Annotate any Python function with ``@task`` from :func:`pydolphinscheduler.tasks.func_wrap.task`,
   then call the decorated functions inside the ``Workflow`` context:

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial_decorator.py
      :dedent: 0
      :start-after: [start task_declare]
      :end-before: [end task_declare]

   .. note::

      The ``@task`` decorator packages each Python function (along with its imported modules and global
      dependencies) into an independent DolphinScheduler Python task. To use non-Python task types
      (SQL, Spark, HTTP, etc.), use the standard Python API or YAML format.

.. tab:: YAML File

   .. literalinclude:: ../../examples/yaml_define/tutorial.yaml
      :start-after: # Define the tasks within the workflow
      :language: yaml

Step 4: Set Task Dependencies
-----------------------------

By default, tasks in a workflow have no dependencies and run in parallel. Use ``set_downstream`` /
``set_upstream`` or the bitwise operators ``>>`` and ``<<`` to wire tasks into a DAG.

You can also group tasks into a Python list (such as ``task_group = [task_child_one, task_child_two]``)
to fan out or fan in dependencies in a single statement.

.. tab:: Python API

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial.py
      :dedent: 0
      :start-after: [start task_relation_declare]
      :end-before: [end task_relation_declare]

.. tab:: Task Decorator

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial_decorator.py
      :dedent: 0
      :start-after: [start task_relation_declare]
      :end-before: [end task_relation_declare]

.. tab:: YAML File

   Use ``deps: [...]`` on each task to declare its upstream dependencies:

   .. literalinclude:: ../../examples/yaml_define/tutorial.yaml
      :start-after: # Define the tasks within the workflow
      :language: yaml

See :ref:`concept:task dependencies` for more dependency patterns.

Step 5: Submit or Run the Workflow
----------------------------------

Defining a workflow in Python is local until you send it to the DolphinScheduler server:

- ``workflow.submit()`` creates or updates the workflow definition (and schedule, if configured) without
  triggering an immediate run.
- ``workflow.run()`` submits the workflow definition **and** triggers an immediate workflow instance.

.. tab:: Python API

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial.py
      :dedent: 0
      :start-after: [start submit_or_run]
      :end-before: [end submit_or_run]

.. tab:: Task Decorator

   .. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial_decorator.py
      :dedent: 0
      :start-after: [start submit_or_run]
      :end-before: [end submit_or_run]

.. tab:: YAML File

   ``pydolphinscheduler yaml -f tutorial.yaml`` always submits the workflow. Set ``run: true`` under
   ``workflow:`` to trigger execution immediately after submission:

   .. code-block:: yaml

      workflow:
        name: "tutorial"
        run: true

Run the built-in ``tutorial`` example directly from your terminal (or run your own script with ``python tutorial.py``):

.. code-block:: bash

   pydolphinscheduler example run tutorial

Resulting DAG
-------------

After running the tutorial, log in to the DolphinScheduler Web UI and open your
`DolphinScheduler project page`_. You will find the ``tutorial`` (or ``tutorial_decorator``)
workflow with its automatically laid-out DAG:

.. literalinclude:: ../../src/pydolphinscheduler/examples/tutorial.py
   :language: text
   :lines: 23-27

Next Steps
----------

- Explore :doc:`concept` for schedules, execution types, alerts, task groups, and resource files.
- Learn about :doc:`parameters` to pass variables between tasks.
- Check :doc:`yaml_workflow` for YAML templating macros (``$FILE``, ``$WORKFLOW``, ``$ENV``, ``${CONFIG.*}``).

.. _`DolphinScheduler project page`: https://dolphinscheduler.apache.org/#/en-us/docs/3.2.2/guide/project/workflow-definition
.. _`Python context manager`: https://docs.python.org/3/library/stdtypes.html#context-manager-types
