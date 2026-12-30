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

GitHub
======

``GitHub`` reads task scripts and files from a GitHub repository.

Pass ``resource_plugin=GitHub(prefix="https://github.com/org/repo", access_token="ghp_...")`` to a
workflow or task. ``access_token`` is optional for public repositories and required for private ones
(see `creating a personal access token`_).

For general usage and precedence rules, see :doc:`resource-plugin`.

API Reference
-------------

.. automodule:: pydolphinscheduler.resources_plugin.github

.. _`creating a personal access token`: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token
