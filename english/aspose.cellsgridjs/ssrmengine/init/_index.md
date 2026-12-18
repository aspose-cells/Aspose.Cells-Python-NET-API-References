---
title: init method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 80
url: /aspose.cellsgridjs/ssrmengine/init/
is_root: false
---

## init(self, uid, sheet_id, locale) {#System.String-System.String-System.String}

Blocking counterpart of the asynchronous SSRM init pipeline for hosts without an async
model, such as the Python via .NET API. The build work runs on the thread pool and no awaited
task captures a synchronization context, so waiting here cannot deadlock; the calling thread is
held until the generation is ready.


### Returns 


A JSON string with the generation id, metadata and first blocks.


```python

def init(self, uid, sheet_id, locale):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| uid | System.String | The workbook uid. |
| sheet_id | System.String | The sheet id, e.g. "s0". |
| locale | System.String | Optional locale used for localized cell display values. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`SsrmEngine`](/cells/python-net/aspose.cellsgridjs/ssrmengine)
