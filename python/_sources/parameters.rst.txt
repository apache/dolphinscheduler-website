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

Parameters & Variables
======================

DolphinScheduler supports passing parameters at both the **task** and **workflow** levels, as well
as referencing built-in date/time macros at runtime.

Local Task Parameters
---------------------

Use ``input_params`` (and ``output_params`` for values a task passes downstream) on any task to
define key-value parameters that are available in the task's execution environment (for example, as
``${var_name}`` in a Shell task).

.. literalinclude:: ../../src/pydolphinscheduler/examples/local_parameter_example.py
   :start-after: [start parameter example]
   :end-before: [end parameter example]
   :language: python

Ways to Define Local Parameters
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

PyDolphinScheduler supports two forms for defining local parameters:

- **Simple dictionary**: Pass ``{"name": value}`` directly—``ParameterHelper`` infers the parameter
  type and direction (``IN`` by default).
- **Explicit parameter objects**: Use ``ParameterHelper`` or typed parameter dictionaries when you
  need explicit types (``VARCHAR``, ``INTEGER``, ``LONG``, ``FLOAT``, ``DOUBLE``, ``DATE``,
  ``TIME``, ``TIMESTAMP``, ``BOOLEAN``, ``LIST``) or ``OUT`` parameters.

.. literalinclude:: ../../src/pydolphinscheduler/examples/local_parameter_example.py
   :start-after: [start parameter define]
   :end-before: [end parameter define]
   :language: python

Complete Example
~~~~~~~~~~~~~~~~

.. literalinclude:: ../../src/pydolphinscheduler/examples/local_parameter_example.py
   :start-after: [start workflow_declare]
   :end-before: [end workflow_declare]
   :language: python

Built-in Date & Time Variables
------------------------------

DolphinScheduler provides built-in time macros that evaluate relative to the workflow instance's
scheduled execution time (``schedule_time``). Pass them as parameter values or reference them in
scripts:

- ``$[yyyy-MM-dd]`` — Current business date (e.g., ``2026-01-15``)
- ``$[yyyyMMdd]`` — Compact date (e.g., ``20260115``)
- ``$[yyyy-MM-dd HH:mm:ss]`` — Full timestamp
- ``$[yyyy-MM-dd-1]`` — Previous day (offset by ``-1`` day)

For example, in :doc:`tutorial`:

.. code-block:: python

   Shell(
       name="daily_report",
       command="echo Running for date ${biz_date}",
       input_params={"biz_date": "$[yyyy-MM-dd]"},
   )

Workflow Global Parameters
--------------------------

To share parameters across all tasks in a workflow, pass ``param`` (a dictionary of global
parameters) when declaring :class:`pydolphinscheduler.core.workflow.Workflow`:

.. code-block:: python

   with Workflow(
       name="global_param_demo",
       param={"env": "production", "region": "us-east"},
   ) as workflow:
       task = Shell(name="print_env", command="echo ${env} ${region}")
       workflow.submit()
