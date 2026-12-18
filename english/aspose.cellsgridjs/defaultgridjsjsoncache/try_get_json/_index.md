---
title: try_get_json method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 80
url: /aspose.cellsgridjs/defaultgridjsjsoncache/try_get_json/
is_root: false
---

## try_get_json(self, cache_key) {#System.String}

Attempts to retrieve cached JSON, checking the L1 memory cache first and the L2 disk cache
when disk caching is enabled. Expired entries are removed, and disk hits are decompressed if
needed, promoted to L1, and returned.


### Returns 


The cached JSON string, or null on a miss or read failure.


```python

def try_get_json(self, cache_key):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| cache_key | System.String | Cache key to look up. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`DefaultGridJsJsonCache`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache)
