---
title: shutdown method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 140
url: /aspose.cellsgridjs/ssrmengine/shutdown/
is_root: false
---

## shutdown(self) {#}

Shuts the engine down: stops background maintenance, cancels and disposes all block
builders and releases their workbook handles. Safe to call more than once; pending requests
are cancelled. Register this from the host application's stop hook for deterministic cleanup;
otherwise the engine shuts down automatically when the process exits.



```python

def shutdown(self):
    ...
```





### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`SsrmEngine`](/cells/python-net/aspose.cellsgridjs/ssrmengine)
