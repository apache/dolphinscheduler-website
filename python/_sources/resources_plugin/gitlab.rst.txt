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

GitLab
======

``GitLab`` reads task scripts and files from a GitLab repository.

Installation
------------

Install the optional ``gitlab`` extra:

.. code-block:: bash

   python -m pip install "apache-dolphinscheduler[gitlab]"

Usage
-----

For public repositories, pass ``resource_plugin=GitLab(prefix="...")``.

For private or internal repositories, authenticate using one of three methods:

- **Personal Access Token** (see `GitLab personal access tokens`_):
  ``GitLab(prefix="...", private_token="<TOKEN>")``
- **Username & Password**:
  ``GitLab(prefix="...", username="<USER>", password="<PASSWORD>")``
- **OAuth Token**:
  ``GitLab(prefix="...", oauth_token="<OAUTH_TOKEN>")``

For general usage and precedence rules, see :doc:`resource-plugin`.

API Reference
-------------

.. automodule:: pydolphinscheduler.resources_plugin.gitlab

.. _`GitLab personal access tokens`: https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html#create-a-personal-access-token
