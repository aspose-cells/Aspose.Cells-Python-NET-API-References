---
title: SsrmSearchResult class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 330
url: /aspose.cellsgridjs/ssrmsearchresult/
is_root: false
---

## SsrmSearchResult class

Result of a server-side SSRM search over the current generation.



The SsrmSearchResult type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [`__init__(self)`](/cells/python-net/aspose.cellsgridjs/ssrmsearchresult/__init__/#) | Constructs a new instance of SsrmSearchResult |


### Properties
| Property | Description |
| :- | :- |
| [generation_id](/cells/python-net/aspose.cellsgridjs/ssrmsearchresult/generation_id) | Gets or sets the generation id the matches were scanned from. |
| [current_generation_id](/cells/python-net/aspose.cellsgridjs/ssrmsearchresult/current_generation_id) | Gets or sets the engine's current generation id, so a stale request can retry against it. |
| [stale](/cells/python-net/aspose.cellsgridjs/ssrmsearchresult/stale) | Gets or sets a value indicating the requested generation is no longer current and no scan was performed. |
| [total](/cells/python-net/aspose.cellsgridjs/ssrmsearchresult/total) | Gets or sets the total number of matches found, capped at the hard scan limit (5000). |
| [returned](/cells/python-net/aspose.cellsgridjs/ssrmsearchresult/returned) | Gets or sets the number of matches returned in this response. |
| [truncated](/cells/python-net/aspose.cellsgridjs/ssrmsearchresult/truncated) | Gets or sets a value indicating more matches exist than were returned. |
| [sheets](/cells/python-net/aspose.cellsgridjs/ssrmsearchresult/sheets) | Gets or sets the sheets that participated in the search. |
| [matches](/cells/python-net/aspose.cellsgridjs/ssrmsearchresult/matches) | Gets or sets the ordered match list. |



### See Also
* module [`aspose.cellsgridjs`](..)
