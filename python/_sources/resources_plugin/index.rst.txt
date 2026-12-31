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

Resource Plugins
================

**Resource Plugins** allow PyDolphinScheduler to fetch task scripts, SQL queries, and configuration
files from local directories, Git repositories, or cloud object storage at workflow definition time.

Unlike DolphinScheduler's Resource Center (which distributes runtime files to workers), a Resource
Plugin reads the referenced file content when your Python workflow script is evaluated and embeds it
into the task definition.

Supported Backends
------------------

+------------+-------------------------------+-----------------------------------------------------+
| Plugin     | Backend                       | Optional Extra                                      |
+============+===============================+=====================================================+
| ``Local``  | Local filesystem              | Built-in                                            |
+------------+-------------------------------+-----------------------------------------------------+
| ``GitHub`` | GitHub repositories           | Built-in                                            |
+------------+-------------------------------+-----------------------------------------------------+
| ``GitLab`` | GitLab repositories           | ``pip install "apache-dolphinscheduler[gitlab]"``   |
+------------+-------------------------------+-----------------------------------------------------+
| ``OSS``    | Aliyun Object Storage Service | ``pip install "apache-dolphinscheduler[oss]"``      |
+------------+-------------------------------+-----------------------------------------------------+
| ``S3``     | Amazon S3                     | ``pip install "apache-dolphinscheduler[s3]"``       |
+------------+-------------------------------+-----------------------------------------------------+

Cloud backends use optional dependencies so the core package stays lightweight. Install only the
extras you need, or all of them at once:

.. code-block:: bash

   python -m pip install "apache-dolphinscheduler[s3]"
   python -m pip install "apache-dolphinscheduler[oss]"
   python -m pip install "apache-dolphinscheduler[gitlab]"

   # All optional resource plugin dependencies
   python -m pip install "apache-dolphinscheduler[all]"

.. toctree::
   :maxdepth: 1

   resource-plugin
   local
   github
   gitlab
   oss
   s3
   develop
