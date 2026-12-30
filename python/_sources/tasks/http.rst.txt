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

HTTP
====

Sends HTTP/HTTPS requests and validates response status codes or body content.

.. automodule:: pydolphinscheduler.tasks.http

HTTP Parameters
---------------

In both Python and YAML, ``http_params`` accepts either a dictionary or an ordered list of
entries. Use the list form when you need repeated parameter names or explicit placement. Each
entry specifies ``prop`` (name), ``value``, and ``httpParametersType``:

- ``PARAMETER`` — Query/request parameter
- ``BODY`` — JSON body field
- ``HEADERS`` — Request header (``header`` is also accepted and normalized to ``HEADERS``)

YAML Configuration
------------------

.. literalinclude:: ../../../examples/yaml_define/Http.yaml
   :start-after: # under the License.
   :language: yaml
