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

Hive CLI
========

A example for Hive CLI task, including how to use it and the detail of its parameters.

Example
-------

.. literalinclude:: ../../../src/pydolphinscheduler/examples/task_hive_cli_example.py
   :start-after: [start workflow_declare]
   :end-before: [end workflow_declare]

Dive Into
---------

.. automodule:: pydolphinscheduler.tasks.hive_cli

YAML file example
-----------------

.. literalinclude:: ../../../examples/yaml_define/HiveCli.yaml
   :start-after: # under the License.
   :language: yaml
