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

Spark
=====

Submits Apache Spark jobs (Spark2 / Spark3) using JARs, Python scripts, or Spark SQL.

Example
-------

.. literalinclude:: ../../../src/pydolphinscheduler/examples/task_spark_example.py
   :start-after: [start workflow_declare]
   :end-before: [end workflow_declare]

API Reference
-------------

.. automodule:: pydolphinscheduler.tasks.spark

YAML Example
------------

.. literalinclude:: ../../../examples/yaml_define/Spark.yaml
   :start-after: # under the License.
   :language: yaml
