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

Command Line Interface
======================

**PyDolphinScheduler** provides the ``pydolphinscheduler`` CLI for inspecting your SDK version,
managing configuration files, and deploying YAML workflows from the terminal.

Make sure you have :ref:`installed PyDolphinScheduler <start:installing pydolphinscheduler>` before
running these commands.

Common Commands
---------------

.. code-block:: bash

   # Print the installed SDK version
   pydolphinscheduler version

   # Initialize ~/pydolphinscheduler/config.yaml
   pydolphinscheduler config --init

   # Configure a remote server URL and Access Token
   pydolphinscheduler config --set api.url http://192.168.1.1:12345/dolphinscheduler --set api.token <YOUR-TOKEN>

   # Deploy a workflow defined in YAML
   pydolphinscheduler yaml -f tutorial.yaml

   # List, inspect, copy, or run built-in workflow examples
   pydolphinscheduler example list
   pydolphinscheduler example show tutorial
   pydolphinscheduler example copy tutorial
   pydolphinscheduler example run tutorial

CLI Reference
-------------

.. click:: pydolphinscheduler.cli.commands:cli
   :prog: pydolphinscheduler
   :nested: full
