---
title: purge_expired method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 60
url: /aspose.cellsgridjs/defaultgridjsjsoncache/purge_expired/
is_root: false
---

## purge_expired(self) {#}

Proactively sweep the on-disk cache: delete data files whose disk TTL has expired together with their
paired metadata, orphaned metadata files whose data file is missing, and leftover temporary write files.
Files written in the last 10 minutes are skipped to avoid racing with asynchronous writes.


### Returns 


Number of files deleted


```python

def purge_expired(self):
    ...
```




## purge_expired(self, min_age_ms) {#int}

Proactively sweep the on-disk cache: delete data files whose disk TTL has expired together with their
paired metadata, orphaned metadata files whose data file is missing, and leftover temporary write files.
The in-library TTL check is lazy and only happens on reads, so workbooks that have not been reopened since
a restart are never cleaned up automatically; the host application can call this method periodically
to fill that gap.


### Returns 


Number of files deleted


```python

def purge_expired(self, min_age_ms):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| min_age_ms | int | Skip files written within the last this many milliseconds to avoid racing with asynchronous writes; a negative value is treated as zero |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`DefaultGridJsJsonCache`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache)
