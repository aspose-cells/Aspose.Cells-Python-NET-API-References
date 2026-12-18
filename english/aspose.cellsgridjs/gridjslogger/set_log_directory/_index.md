---
title: set_log_directory method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 70
url: /aspose.cellsgridjs/gridjslogger/set_log_directory/
is_root: false
---

## set_log_directory(, directory) {#System.String}

Sets the log directory with daily rolling file strategy and enables file output.
Log files will be named as: gridjs_{period}.log



```python

@staticmethod
def set_log_directory(directory):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| directory | System.String | The directory to store log files. |


## set_log_directory(, directory, rolling) {#System.String-aspose.cellsgridjs.GridJsLogRolling}

Sets the log directory with rolling file strategy and enables file output.
Log files will be named as: gridjs_{period}.log



```python

@staticmethod
def set_log_directory(directory, rolling):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| directory | System.String | The directory to store log files. |
| rolling | aspose.cellsgridjs.GridJsLogRolling | The rolling strategy (Daily/Weekly/Monthly). |


## set_log_directory(, directory, rolling, file_prefix) {#System.String-aspose.cellsgridjs.GridJsLogRolling-System.String}

Sets the log directory with rolling file strategy and enables file output.
Log files will be named as: {prefix}_{period}.log
Examples: gridjs_2026-07-27.log (Daily), gridjs_2026-W30.log (Weekly), gridjs_2026-07.log (Monthly)



```python

@staticmethod
def set_log_directory(directory, rolling, file_prefix):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| directory | System.String | The directory to store log files. |
| rolling | aspose.cellsgridjs.GridJsLogRolling | The rolling strategy (Daily/Weekly/Monthly). |
| file_prefix | System.String | The file name prefix. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`GridJsLogger`](/cells/python-net/aspose.cellsgridjs/gridjslogger)
