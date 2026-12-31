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

Tasks
=====

PyDolphinScheduler provides 21 built-in task types covering scripting, SQL, control flow,
big-data compute engines, data integration, and ML/AI pipelines:

- **Core & Scripting**: ``@task`` decorator (:doc:`func_wrap`), :doc:`shell`, :doc:`sql`,
  :doc:`hive_cli`, :doc:`python`, :doc:`http`, :doc:`sub_workflow`
- **Control Flow & Dependencies**: :doc:`switch`, :doc:`condition`, :doc:`dependent`
- **Big Data & Compute**: :doc:`spark`, :doc:`flink`, :doc:`map_reduce`, :doc:`procedure`,
  :doc:`kubernetes`
- **Data Integration & ML/AI**: :doc:`datax`, :doc:`sagemaker`, :doc:`mlflow`, :doc:`openmldb`,
  :doc:`pytorch`, :doc:`dvc`

Common Task Options
-------------------

Every task type accepts the following keyword arguments in addition to its own parameters:

.. list-table::
   :header-rows: 1
   :widths: 25 20 55

   * - Argument
     - Default
     - Description
   * - ``description``
     - ``None``
     - Free-text description shown in the Web UI.
   * - ``worker_group``
     - ``default.workflow.worker_group``
     - Worker group that runs the task.
   * - ``environment_name``
     - ``None``
     - DolphinScheduler environment (for example a conda or JDK setup) used by the task.
   * - ``task_priority``
     - ``MEDIUM``
     - Scheduling priority of the task instance.
   * - ``fail_retry_times`` / ``fail_retry_interval``
     - ``0`` / ``1``
     - How many times to retry after a failure, and the wait between retries in minutes.
   * - ``delay_time``
     - ``0``
     - Minutes to wait before the task starts.
   * - ``timeout`` / ``timeout_notify_strategy``
     - ``None``
     - Maximum run time (a ``timedelta`` or minutes) and what to do when it is exceeded.
   * - ``task_group_id`` / ``task_group_priority``
     - ``0`` / ``0``
     - Limit parallelism through a task group. See :ref:`concept:task groups`.
   * - ``resource_list``
     - ``None``
     - Resource Center files downloaded to the worker. See :ref:`concept:resource files`.
   * - ``resource_plugin``
     - ``None``
     - Load the script from Local, GitHub, GitLab, S3, or OSS. See :doc:`../resources_plugin/index`.
   * - ``input_params`` / ``output_params``
     - ``None``
     - Local input and output parameters, as ``{name: value}``. See :doc:`../parameters`.

.. note::

   ``SubProcess`` is a deprecated alias of :doc:`sub_workflow`; use ``SubWorkflow`` in new code.

.. toctree::
   :maxdepth: 1

   func_wrap
   shell
   sql
   hive_cli
   python
   http
   sub_workflow

   switch
   condition
   dependent

   spark
   flink
   map_reduce
   procedure
   kubernetes

   datax
   sagemaker
   mlflow
   openmldb
   pytorch
   dvc
