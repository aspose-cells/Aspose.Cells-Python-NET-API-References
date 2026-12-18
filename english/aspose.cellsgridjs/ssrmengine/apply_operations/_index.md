---
title: apply_operations method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 20
url: /aspose.cellsgridjs/ssrmengine/apply_operations/
is_root: false
---

## apply_operations(self, uid, sheet_id, ops_json) {#System.String-System.String-System.String}

Blocking counterpart of the asynchronous edit pipeline, for hosts without an async model such
as the Python via .NET API. Large batches still commit in
the background after this call returns, and the response reports that pending state.


### Returns 


A JSON string describing the committed generation and versions.


```python

def apply_operations(self, uid, sheet_id, ops_json):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| uid | System.String | The workbook uid. |
| sheet_id | System.String | The sheet id, e.g. "s0". |
| ops_json | System.String | The operations batch JSON, e.g. {"ops":[{"type":"setCell","r":0,"c":0,"v":"x"}],"expectedDataVersion":-1}. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`SsrmEngine`](/cells/python-net/aspose.cellsgridjs/ssrmengine)
