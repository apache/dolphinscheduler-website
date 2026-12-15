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

.. automodule:: pydolphinscheduler.tasks.http


HTTP parameters
---------------

In Python and YAML, ``http_params`` accepts a dictionary or an ordered list of
entries. Use the list form to repeat a name or specify where each value goes.
Each entry has a ``prop`` (name), a ``value`` and an ``httpParametersType``:
``PARAMETER`` for a request parameter, ``BODY`` for a JSON body field, or
``HEADERS`` for a request header. The previous example's spelling ``header``
is also accepted and serialized as ``HEADERS``.

YAML file example
-----------------

.. literalinclude:: ../../../examples/yaml_define/Http.yaml
   :start-after: # under the License.
   :language: yaml
