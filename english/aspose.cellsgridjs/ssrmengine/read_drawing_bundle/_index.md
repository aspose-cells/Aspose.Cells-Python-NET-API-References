---
title: read_drawing_bundle method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 120
url: /aspose.cellsgridjs/ssrmengine/read_drawing_bundle/
is_root: false
---

## read_drawing_bundle(self, uid, sheet_id, generation_id) {#System.String-System.String-System.String}

Reads the drawing bundle (a zip archive) of a sheet generation for the
SsrmBundle endpoint. The generation must be current. An empty generation id is
rejected; a sheet without bundle bytes (for example a chart-only sheet) throws
FileNotFoundException.


### Returns 


The bundle bytes (a zip archive).


```python

def read_drawing_bundle(self, uid, sheet_id, generation_id):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| uid | System.String | The workbook uid. |
| sheet_id | System.String | The sheet id, e.g. "s0". |
| generation_id | System.String | The generation id the caller expects to be current. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`SsrmEngine`](/cells/python-net/aspose.cellsgridjs/ssrmengine)
