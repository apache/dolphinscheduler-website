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
