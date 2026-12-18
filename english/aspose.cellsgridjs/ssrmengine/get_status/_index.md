---
title: get_status method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 70
url: /aspose.cellsgridjs/ssrmengine/get_status/
is_root: false
---

## get_status(self, uid, sheet_id) {#System.String-System.String}

Returns a diagnostic JSON document describing the SSRM state of one sheet: current and
historical generations, block readiness and builder activity. Returns `{"empty":true}` when
the sheet has no SSRM state.


### Returns 


A diagnostic JSON document describing the SSRM state of the sheet, or `{"empty":true}` when the sheet has no SSRM state.


```python

def get_status(self, uid, sheet_id):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| uid | System.String | The workbook uid. |
| sheet_id | System.String | The sheet id, e.g. "s0". |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`SsrmEngine`](/cells/python-net/aspose.cellsgridjs/ssrmengine)
