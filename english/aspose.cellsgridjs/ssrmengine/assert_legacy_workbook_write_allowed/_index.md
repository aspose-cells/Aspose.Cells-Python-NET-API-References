---
title: assert_legacy_workbook_write_allowed method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 30
url: /aspose.cellsgridjs/ssrmengine/assert_legacy_workbook_write_allowed/
is_root: false
---

## assert_legacy_workbook_write_allowed(, uid) {#System.String}

Guards legacy whole-workbook mutation APIs: throws [`SsrmReadOnlyException`](/cells/python-net/aspose.cellsgridjs/ssrmreadonlyexception)
when the workbook is SSRM-owned and the call does not originate from the SSRM edit path. SSRM
workbooks must be modified through [`SsrmEngine.apply_operations`](/cells/python-net/aspose.cellsgridjs/ssrmengine/apply_operations).



```python

@staticmethod
def assert_legacy_workbook_write_allowed(uid):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| uid | System.String | The workbook uid being mutated. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`SsrmEngine`](/cells/python-net/aspose.cellsgridjs/ssrmengine)
* class [`SsrmReadOnlyException`](/cells/python-net/aspose.cellsgridjs/ssrmreadonlyexception)
