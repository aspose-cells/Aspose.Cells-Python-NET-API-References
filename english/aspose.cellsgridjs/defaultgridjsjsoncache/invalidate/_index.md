---
title: invalidate method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 40
url: /aspose.cellsgridjs/defaultgridjsjsoncache/invalidate/
is_root: false
---

## invalidate(self, cache_key) {#System.String}

Invalidates a single entry from both L1 and L2. Pending disk writes for the key are
awaited for up to five seconds so a late write cannot recreate the entry after deletion.



```python

def invalidate(self, cache_key):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| cache_key | System.String | Cache key to invalidate. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`DefaultGridJsJsonCache`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache)
