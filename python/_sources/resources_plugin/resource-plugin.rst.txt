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

ResourcePlugin Base Class
=========================

:class:`pydolphinscheduler.core.resource_plugin.ResourcePlugin` is the abstract base class for all
resource plugins passed to workflows or tasks via the ``resource_plugin`` parameter.

Class Definition
----------------

.. literalinclude:: ../../../src/pydolphinscheduler/core/resource_plugin.py
   :start-after: [start resource_plugin_definition]
   :end-before: [end resource_plugin_definition]

Key Methods
-----------

- ``__init__(prefix: str)``: Initializes the plugin with a base path, URL, or bucket prefix.
  Subclasses may override this to accept credentials or backend-specific options.

  .. literalinclude:: ../../../src/pydolphinscheduler/core/resource_plugin.py
     :start-after: [start init_method]
     :end-before: [end init_method]

- ``read_file(suf: str)``: Abstract method that resolves ``prefix`` + ``suf`` and returns the
  file's text content. Every subclass must implement this method.

  .. literalinclude:: ../../../src/pydolphinscheduler/core/resource_plugin.py
     :start-after: [start abstractmethod read_file]
     :end-before: [end abstractmethod read_file]

.. automodule:: pydolphinscheduler.core.resource_plugin

Usage & Precedence
------------------

Attach a resource plugin to either a ``Workflow`` or an individual ``Task`` via ``resource_plugin``
(for example, ``resource_plugin=Local("/tmp")``).

Currently supported built-in plugins are ``Local``, ``GitHub``, ``GitLab``, ``OSS``, and ``S3``.

.. literalinclude:: ../../../src/pydolphinscheduler/examples/tutorial_resource_plugin.py
   :start-after: [start workflow_declare]
   :end-before: [end task_declare]

Resolution precedence:

1. If ``resource_plugin`` is set on the **task**, the task's plugin is used.
2. Otherwise, if ``resource_plugin`` is set on the **workflow**, the workflow's plugin is used.
3. If neither sets ``resource_plugin``, the task's command or script string is executed inline as usual.
