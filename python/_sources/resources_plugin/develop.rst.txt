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

Developing a Custom Resource Plugin
===================================

To add a custom resource backend, create a class in ``pydolphinscheduler.resources_plugin`` that
inherits from :class:`pydolphinscheduler.core.resource_plugin.ResourcePlugin` and implements
``read_file(suf: str)``.

- ``__init__(prefix: str, ...)`` stores the base ``prefix`` (directory, repository URL, or bucket)
  and any backend-specific credentials.
- ``read_file(suf: str) -> str`` combines ``prefix`` and the relative file path ``suf`` and
  returns the file content as a string.

Reference Implementation (``Local``)
------------------------------------

- ``__init__`` method:

  .. literalinclude:: ../../../src/pydolphinscheduler/resources_plugin/local.py
     :start-after: [start init_method]
     :end-before: [end init_method]

- ``read_file`` method:

  .. literalinclude:: ../../../src/pydolphinscheduler/resources_plugin/local.py
     :start-after: [start read_file_method]
     :end-before: [end read_file_method]
