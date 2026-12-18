---
title: get_cache_key method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 30
url: /aspose.cellsgridjs/defaultgridjsjsoncache/get_cache_key/
is_root: false
---

## get_cache_key(self, uid, file_name) {#System.String-System.String}

Generates the cache key for a workbook JSON payload. The key always starts with "gridjs_json_"
and includes the uid and/or file name when available, so detail and sheet-level JSON entries
remain independent.


### Returns 


The cache key, or "gridjs_json_default" when neither uid nor fileName is provided.


```python

def get_cache_key(self, uid, file_name):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| uid | System.String | Unique identifier of the workbook; may differ per load. |
| file_name | System.String | Original file name; sheet-level callers pass fileName plus "_" plus the sheet name. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`DefaultGridJsJsonCache`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache)
