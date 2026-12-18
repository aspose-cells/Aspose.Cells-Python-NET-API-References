---
title: GridJsLogger class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 80
url: /aspose.cellsgridjs/gridjslogger/
is_root: false
---

## GridJsLogger class

Provides a lightweight logging system for GridJs server.
Supports console and file output with configurable log levels.
Default level is None.
In DEBUG build, the default level is Debug (outputs all messages).
Supports log file rolling by day/week/month.



The GridJsLogger type exposes the following members:

### Properties
| Property | Description |
| :- | :- |
| [level](/cells/python-net/aspose.cellsgridjs/gridjslogger/level) | Gets or sets the minimum log level. Messages below this level will be ignored. Default is None. |
| [enable_console_output](/cells/python-net/aspose.cellsgridjs/gridjslogger/enable_console_output) | Gets or sets whether to output log messages to the console. Default is false. |
| [enable_file_output](/cells/python-net/aspose.cellsgridjs/gridjslogger/enable_file_output) | Gets or sets whether to output log messages to a file. Default is false.<br/>Must call [`GridJsLogger.set_log_file`](/cells/python-net/aspose.cellsgridjs/gridjslogger/set_log_file) or [`GridJsLogger.set_log_directory`](/cells/python-net/aspose.cellsgridjs/gridjslogger/set_log_directory) before enabling. |
| [log_file_path](/cells/python-net/aspose.cellsgridjs/gridjslogger/log_file_path) | Gets the current log file path, or null if not set. |
| [max_file_size](/cells/python-net/aspose.cellsgridjs/gridjslogger/max_file_size) | Gets or sets the maximum size (in bytes) for a single log file before rolling.<br/>Only effective when rolling is enabled. 0 means no size limit. Default is 0. |


### Methods
| Method | Description |
| :- | :- |
| [`set_log_file(, file_path)`](/cells/python-net/aspose.cellsgridjs/gridjslogger/set_log_file/#system.string) | Sets the log file path and enables file output (single file mode, no rolling). Appends to existing file. |
| [`set_log_file(, file_path, append)`](/cells/python-net/aspose.cellsgridjs/gridjslogger/set_log_file/#system.string-bool) | Sets the log file path and enables file output (single file mode, no rolling). |
| [`set_log_directory(, directory)`](/cells/python-net/aspose.cellsgridjs/gridjslogger/set_log_directory/#system.string) | Sets the log directory with daily rolling file strategy and enables file output.<br/>Log files will be named as: gridjs_{period}.log |
| [`set_log_directory(, directory, rolling)`](/cells/python-net/aspose.cellsgridjs/gridjslogger/set_log_directory/#system.string-aspose.cellsgridjs.gridjslogrolling) | Sets the log directory with rolling file strategy and enables file output.<br/>Log files will be named as: gridjs_{period}.log |
| [`set_log_directory(, directory, rolling, file_prefix)`](/cells/python-net/aspose.cellsgridjs/gridjslogger/set_log_directory/#system.string-aspose.cellsgridjs.gridjslogrolling-system.string) | Sets the log directory with rolling file strategy and enables file output.<br/>Log files will be named as: {prefix}_{period}.log<br/>Examples: gridjs_2026-07-27.log (Daily), gridjs_2026-W30.log (Weekly), gridjs_2026-07.log (Monthly) |
| [`close_log_file()`](/cells/python-net/aspose.cellsgridjs/gridjslogger/close_log_file/#) | Closes the log file writer and disables file output. |
| [`debug(, message)`](/cells/python-net/aspose.cellsgridjs/gridjslogger/debug/#system.string) | Logs a debug level message. |
| [`info(, message)`](/cells/python-net/aspose.cellsgridjs/gridjslogger/info/#system.string) | Logs an info level message. |
| [`warn(, message)`](/cells/python-net/aspose.cellsgridjs/gridjslogger/warn/#system.string) | Logs a warning level message. |
| [`error(, message)`](/cells/python-net/aspose.cellsgridjs/gridjslogger/error/#system.string) | Logs an error level message. |
| [`log(, level, message)`](/cells/python-net/aspose.cellsgridjs/gridjslogger/log/#aspose.cellsgridjs.gridjsloglevel-system.string) | Logs a message at the specified level. |



### See Also
* module [`aspose.cellsgridjs`](..)
