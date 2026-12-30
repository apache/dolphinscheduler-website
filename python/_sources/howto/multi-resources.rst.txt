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

Upload and Use Multiple Resources
=================================

The DolphinScheduler Resource Center lets you manage scripts and dependencies centrally and
distribute them automatically to workers at runtime. For single-file basics, see
:ref:`concept:resource files`.

This guide shows how to upload multiple Python files to the Resource Center and use them together
in a single task—a common pattern in production pipelines.

Overview
--------

.. literalinclude:: ../../../src/pydolphinscheduler/examples/multi_resources_example.py
   :dedent: 0
   :start-after: [start workflow]
   :end-before: [end workflow]

In this example, we upload two Python files—``dependence.py`` and ``main.py``—to the Resource Center.
``main.py`` imports ``now`` from ``dependence.py`` and prints it when the task executes
``python main.py``.

Upload Resources
----------------

First, import ``Resource``:

.. code-block:: python

   from pydolphinscheduler.core.resource import Resource

Next, create ``Resource`` objects with their ``name`` and ``content``, and pass them to the
workflow's ``resource_list`` parameter:

.. literalinclude:: ../../../src/pydolphinscheduler/examples/multi_resources_example.py
   :dedent: 0
   :start-after: [start create_new_resources]
   :end-before: [end create_new_resources]

Use Resources in a Task
-----------------------

Attach the same file names to the task's ``resource_list`` parameter so DolphinScheduler downloads
both files into the task's runtime working directory before executing ``python main.py``:

.. literalinclude:: ../../../src/pydolphinscheduler/examples/multi_resources_example.py
   :dedent: 0
   :start-after: [start use_exists_resources]
   :end-before: [end use_exists_resources]

When the workflow runs, ``main.py`` imports ``dependence.py`` and outputs the current timestamp:

.. code-block:: text

   2022-11-29 16:16:51.952742
