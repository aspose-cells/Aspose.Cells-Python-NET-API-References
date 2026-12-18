---
title: invalidate_all_for_uid method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 50
url: /aspose.cellsgridjs/defaultgridjsjsoncache/invalidate_all_for_uid/
is_root: false
---

## invalidate_all_for_uid(self, uid) {#System.String}

Invalidates all entries whose cache key contains the given uid. Besides in-memory keys,
disk-only entries are discovered through the .meta sidecar files, so this also covers
workbooks that have not been reopened since a server restart.



```python

def invalidate_all_for_uid(self, uid):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| uid | System.String | Unique identifier to match in cache keys; does nothing when empty. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`DefaultGridJsJsonCache`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache)
