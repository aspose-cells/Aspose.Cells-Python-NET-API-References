---
title: search method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 130
url: /aspose.cellsgridjs/ssrmengine/search/
is_root: false
---

## search(self, uid, sheet_id, generation_id, query_text, lookin, within, search_by, is_case_sense, match_whole, max_results) {#System.String-System.String-System.String-System.String-System.String-System.String-System.String-bool-bool-int}

Blocking counterpart of the asynchronous search, for hosts without an async model such as
the Python via .NET API.


### Returns 


The search result with match coordinates, display text and hit kind.


```python

def search(self, uid, sheet_id, generation_id, query_text, lookin, within, search_by, is_case_sense, match_whole, max_results):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| uid | System.String | The workbook uid. |
| sheet_id | System.String | The sheet id, e.g. "s0"; ignored when `within` is "workbook". |
| generation_id | System.String | The generation to scan; empty means the current generation. |
| query_text | System.String | The text or formula to search for. |
| lookin | System.String | What to scan: "values" (default) or "formulas". |
| within | System.String | Search scope: "sheet" (default, one sheet) or "workbook" (all SSRM sheets). |
| search_by | System.String | Match layout: "row" (default) or "column". |
| is_case_sense | bool | Whether matching is case-sensitive. |
| match_whole | bool | Whether only whole-cell matches count. |
| max_results | int | Maximum number of matches to return; the scan itself is capped at a hard limit of 5000. |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`SsrmEngine`](/cells/python-net/aspose.cellsgridjs/ssrmengine)
* class [`SsrmSearchResult`](/cells/python-net/aspose.cellsgridjs/ssrmsearchresult)
