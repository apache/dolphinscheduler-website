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

API Reference
=============

Auto-generated API documentation for PyDolphinScheduler's public modules.

Core
----

Workflows, tasks, task relations, parameters, resources, and YAML workflow parsing.

.. automodule:: pydolphinscheduler.core
  :inherited-members:

Client
------

Unified HTTP transport (``DolphinClient``) and DolphinScheduler version dialect resolution (``DS_3_1``, ``DS_3_2``, ``DS_3_3``).

.. automodule:: pydolphinscheduler.client
  :inherited-members:

Domain API
----------

Typed REST API wrappers for projects, workflows, datasources, resources, environments, tenants, and users.

.. automodule:: pydolphinscheduler.api
  :inherited-members:

Models
------

Lightweight data models representing DolphinScheduler entities.

.. automodule:: pydolphinscheduler.models
  :inherited-members:

Tasks
-----

Built-in task plugin classes and the ``@task`` decorator.

.. automodule:: pydolphinscheduler.tasks
  :inherited-members:

Constants
---------

Enums and constants for task types, flags, priorities, and symbols.

.. automodule:: pydolphinscheduler.constants

Exceptions
----------

Exception hierarchy raised by SDK configuration, parameter validation, and REST API calls.

.. automodule:: pydolphinscheduler.exceptions
