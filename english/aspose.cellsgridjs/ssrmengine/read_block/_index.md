---
title: read_block method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 110
url: /aspose.cellsgridjs/ssrmengine/read_block/
is_root: false
---

## read_block(self, uid, sheet_id, generation_id, block_idx) {#System.String-System.String-System.String-int}

Blocking counterpart of the asynchronous block reader, for hosts without an async model
such as the Python via .NET API. Blocks that are not built yet
are still built on demand while this call waits.


### Returns 


The block payload with its generation and version information.


```python

def read_block(self, uid, sheet_id, generation_id, block_idx):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| uid | System.String | The workbook uid. |
| sheet_id | System.String | The sheet id, e.g. "s0". |
| generation_id | System.String | The generation to read from; empty means the current generation. |
| block_idx | int | Zero-based block index. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`SsrmBlockResult`](/cells/python-net/aspose.cellsgridjs/ssrmblockresult)
* class [`SsrmEngine`](/cells/python-net/aspose.cellsgridjs/ssrmengine)
