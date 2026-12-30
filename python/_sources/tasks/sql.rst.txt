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

SQL
===

Executes SQL queries and DML/DDL statements against a configured DolphinScheduler datasource,
including:

- MySQL
- PostgreSQL
- Oracle
- SQL Server
- DB2
- Hive
- Presto
- Trino
- ClickHouse

Example
-------

.. literalinclude:: ../../../src/pydolphinscheduler/examples/task_sql_example.py
   :start-after: [start workflow_declare]
   :end-before: [end workflow_declare]

You can supply SQL to the ``sql`` parameter in two ways:

- **Inline SQL**: Pass a SQL string directly (e.g., ``SELECT * FROM table1``).

  .. literalinclude:: ../../../src/pydolphinscheduler/examples/task_sql_example.py
     :start-after: [start bare_sql_desc]
     :end-before: [end bare_sql_desc]

- **SQL Files**: Load SQL from a file via a :doc:`resource plugin <../resources_plugin/index>`.

  .. literalinclude:: ../../../src/pydolphinscheduler/examples/task_sql_example.py
     :start-after: [start sql_file_desc]
     :end-before: [end sql_file_desc]

Use ``pre_statements`` and ``post_statements`` to run setup or cleanup statements before and after
the main query (accepting either a single SQL string or a list of SQL strings):

.. literalinclude:: ../../../src/pydolphinscheduler/examples/task_sql_example.py
   :start-after: [start sql_with_pre_post_desc]
   :end-before: [end sql_with_pre_post_desc]

.. note::

   ``pre_statements`` and ``post_statements`` currently support only non-query statements (such as
   ``CREATE TABLE``, ``DROP TABLE``, or ``UPDATE``) provided as inline SQL strings.

API Reference
-------------

.. automodule:: pydolphinscheduler.tasks.sql

YAML Example
------------

.. literalinclude:: ../../../examples/yaml_define/Sql.yaml
   :start-after: # under the License.
   :language: yaml

``example_sql.sql``:

.. literalinclude:: ../../../examples/yaml_define/example_sql.sql
   :start-after: */
   :language: sql
