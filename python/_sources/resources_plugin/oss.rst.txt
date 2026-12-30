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

OSS
===

``OSS`` reads task scripts and files from Aliyun Object Storage Service (OSS).

Installation
------------

Install the optional ``oss`` extra:

.. code-block:: bash

   python -m pip install "apache-dolphinscheduler[oss]"

Usage
-----

For publicly readable objects, pass ``resource_plugin=OSS(prefix="...")``.

For private buckets or objects, provide your Aliyun AccessKey credentials (see
`obtaining an AccessKey pair`_):

.. code-block:: python

   resource_plugin = OSS(
       prefix="...",
       access_key_id="<ACCESS_KEY_ID>",
       access_key_secret="<ACCESS_KEY_SECRET>",
   )

.. note::

   Object ACLs inherit from the bucket by default, but individual objects in a private bucket can
   still be granted public-read access. Credentials are only required when the target object is
   not publicly readable.

For general usage and precedence rules, see :doc:`resource-plugin`.

API Reference
-------------

.. automodule:: pydolphinscheduler.resources_plugin.OSS

.. _`obtaining an AccessKey pair`: https://www.alibabacloud.com/help/en/tablestore/latest/how-can-i-obtain-an-accesskey-pair
