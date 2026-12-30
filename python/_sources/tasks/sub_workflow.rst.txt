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

Sub Workflow
============

Triggers another workflow in the same project as a child task. The target workflow must already
exist in DolphinScheduler before you submit the parent workflow.

Example
-------

First, create (or reference) the child workflow that will be invoked as a sub-workflow:

.. literalinclude:: ../../../src/pydolphinscheduler/examples/task_sub_workflow_example.py
   :start-after: [start sub_workflow_declare]
   :end-before: [end sub_workflow_declare]

After ``submit()`` completes, ``sub_workflow_upstream`` exists in the project. Next, define the
``SubWorkflow`` task referencing that workflow name:

.. literalinclude:: ../../../src/pydolphinscheduler/examples/task_sub_workflow_example.py
   :start-after: [start sub_workflow_task_declare]
   :end-before: [end sub_workflow_task_declare]

Finally, submit or run the parent workflow. You can also reference any pre-existing workflow in the
same project by name without recreating it.

.. note::

   Running the parent workflow automatically triggers execution of the referenced sub-workflow.

.. literalinclude:: ../../../src/pydolphinscheduler/examples/task_sub_workflow_example.py
   :start-after: [start workflow_declare]
   :end-before: [end workflow_declare]

API Reference
-------------

.. automodule:: pydolphinscheduler.tasks.sub_workflow

YAML Example
------------

.. literalinclude:: ../../../examples/yaml_define/SubWorkflow.yaml
   :start-after: # under the License.
   :language: yaml

``example_sub_workflow.yaml``:

.. literalinclude:: ../../../examples/yaml_define/example_sub_workflow.yaml
   :start-after: # under the License.
   :language: yaml
