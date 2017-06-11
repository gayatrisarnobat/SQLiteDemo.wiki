Welcome to the SQLiteDemo wiki!

# SQLite : 
* SQLite is a self contained, high reliability, embedded, full-featured, public domain, SQL database engine.
* It is the most used database engine in the world.

# Features : 
* Transactions are atomic, consistent, isolated and durable (ACID) even after system crashes and power failures.
* Zero-configuration : No setup or administration needed.
* Full-featured SQL implementation with advanced capabilities like partial indexes, indexes on expressions, JSON and common table expressions.
* A complete database is stored in a single-cross platform disk file.
* Small code footprint. Less than 500KiB fully configured or much less with optional features omitted.
* Written in ANSI C. TCL bindings included.

# Usage :
* Database for the Internet Of Things.
* Application file format(a format used to write application state to disk).
* Website database for small-medium sized websites.
* Stand-in for an enterprise RDBMS.

# The SQLite OS Interface or VFS : 
* Tokenizer -> Parser -> Code Generator -> Virtual Machine -> B-Tree -> Pager -> OS Interface.
* The Tokenizer, Parser and Code Generator components are used to process SQL statements and convert them into executable programs in a virtual machine or byte code. These top three layers implement sqlite3_prepare_ve(). The byte code generated is the prepared statement.
* The Virtual Machine module is responsible for running the SQL statement byte code.
* The B-Tree module organises a database file into multiple key-value stores with ordered keys and logarithmic performance.
* The Pager module is responsible for loading pages of the database file into memory, for implementing and controlling transactions and for creating and maintaining the journal files that prevent database corruption.
* The OS Interface is a thin abstraction that provides a common set of routines for adapting SQLite to run on different OS.
* The bottom four layers implement sqlite3_step().
* For further details, refer to http://sqlite.org site.