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

YAML Workflows
==============

In addition to Python code, **PyDolphinScheduler** lets you define workflows declaratively in YAML
and deploy them directly from the command line. This is especially useful for CI/CD pipelines,
GitOps workflows, or teams that prefer configuration-driven DAGs.

Running a YAML Workflow
-----------------------

Submit a YAML workflow using the ``pydolphinscheduler yaml`` CLI command:

.. code-block:: bash

   pydolphinscheduler yaml -f tutorial.yaml

You can find complete YAML examples for every supported task type in
`examples/yaml_define <https://github.com/apache/dolphinscheduler-sdk-python/tree/main/examples/yaml_define>`_.

YAML Structure
--------------

A YAML workflow file has two top-level keys:

- ``workflow``: Workflow metadata, schedule, and whether to trigger immediately (``run: true``).
- ``tasks``: A list of task definitions, each with a ``name``, ``task_type``, task-specific
  parameters, and optional ``deps`` listing upstream task names.

.. literalinclude:: ../../examples/yaml_define/tutorial.yaml
   :start-after: # under the License.
   :language: yaml

Template Macros
---------------

PyDolphinScheduler supports four template macros inside YAML workflow files to keep definitions DRY
and environment-agnostic:

- ``$FILE{"path/to/file"}``: Reads the contents of the specified file and substitutes it inline
  (ideal for long SQL queries or DataX JSON configs).
- ``$WORKFLOW{"other_workflow.yaml"}``: References another YAML workflow definition and substitutes
  its workflow name (useful for ``SubWorkflow`` and ``Dependent`` tasks).
- ``$ENV{ENV_VAR}``: Substitutes the value of an operating system environment variable.
- ``${CONFIG.key_name}``: Substitutes a value from PyDolphinScheduler's configuration
  (e.g., ``${CONFIG.default.workflow.project}``).

Relative Path Resolution
~~~~~~~~~~~~~~~~~~~~~~~~

When using ``$FILE{"..."}`` or ``$WORKFLOW{"..."}``, if the path does not exist relative to the
current working directory, PyDolphinScheduler automatically resolves it relative to the directory
containing the YAML file itself—and does so recursively for nested ``$WORKFLOW`` references.

For example, given this directory layout:

.. code-block:: text

   yaml_define/
   ├── SubWorkflow.yaml
   ├── example_sub_workflow.yaml
   ├── Sql.yaml
   └── example_sql.sql

Running:

.. code-block:: bash

   pydolphinscheduler yaml -f yaml_define/SubWorkflow.yaml

automatically resolves ``$WORKFLOW{"example_sub_workflow.yaml"}`` inside ``SubWorkflow.yaml`` to
``yaml_define/example_sub_workflow.yaml``.
