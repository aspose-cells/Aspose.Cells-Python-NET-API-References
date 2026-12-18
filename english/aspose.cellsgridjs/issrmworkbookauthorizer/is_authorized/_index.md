---
title: is_authorized method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 20
url: /aspose.cellsgridjs/issrmworkbookauthorizer/is_authorized/
is_root: false
---

## is_authorized(self, uid, sheet_id, operation) {#System.String-System.String-aspose.cellsgridjs.CoWorkOperationType}

Returns true only when the current host principal may perform the operation on this workbook.


### Returns 


`true` if the current host principal may perform the operation; otherwise, `false`.


```python

def is_authorized(self, uid, sheet_id, operation):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| uid | System.String | The workbook uid. |
| sheet_id | System.String | The sheet id, e.g. "s0". |
| operation | aspose.cellsgridjs.CoWorkOperationType | The operation being authorized. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`ISsrmWorkbookAuthorizer`](/cells/python-net/aspose.cellsgridjs/issrmworkbookauthorizer)
