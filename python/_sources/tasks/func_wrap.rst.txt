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

Python Function Decorator
=========================

The ``@task`` decorator (:func:`pydolphinscheduler.tasks.func_wrap.task`) turns a standard Python
function into a DolphinScheduler Python task.

Because each decorated task runs in an isolated Python process on a DolphinScheduler worker,
PyDolphinScheduler automatically analyzes the function's AST and bundles any referenced imports,
global variables, and helper functions into the generated task script.

For example, given:

.. code-block:: python

   import time

   @task
   def depend_import():
       time.sleep(2)

PyDolphinScheduler detects that ``depend_import`` uses ``time.sleep(2)`` and automatically
prepends ``import time`` to the submitted task code:

.. code-block:: python

   import time

   def depend_import():
       time.sleep(2)

   depend_import()

.. note::

   Dependency extraction is powered by `stmdency <https://pypi.org/project/stmdency>`_. If you
   encounter unexpected behavior with complex closures or imports, please report an issue to
   ``apache/dolphinscheduler-sdk-python`` or ``stmdency``.

Example
-------

.. literalinclude:: ../../../src/pydolphinscheduler/examples/tutorial_decorator.py
   :start-after: [start tutorial]
   :end-before: [end tutorial]

API Reference
-------------

.. automodule:: pydolphinscheduler.tasks.func_wrap
