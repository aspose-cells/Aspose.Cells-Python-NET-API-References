---
title: get_cache_key method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 30
url: /aspose.cellsgridjs/igridjsjsoncache/get_cache_key/
is_root: false
---

## get_cache_key(self, uid, file_name) {#System.String-System.String}

Generate a cache key.
Customers can decide whether to include the uid based on business requirements.
- If only the file name matters: ignore uid and use fileName only (recommended, allows sharing cache across same file).
- If distinguishing files with the same name is required: use uid (strict mode).


### Returns 


Cache key


```python

def get_cache_key(self, uid, file_name):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| uid | System.String | Unique identifier of the file (may differ per load) |
| file_name | System.String | Original file name |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`IGridJsJsonCache`](/cells/python-net/aspose.cellsgridjs/igridjsjsoncache)
