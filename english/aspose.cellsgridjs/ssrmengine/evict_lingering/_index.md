---
title: evict_lingering method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 50
url: /aspose.cellsgridjs/ssrmengine/evict_lingering/
is_root: false
---

## evict_lingering(self) {#}

Evict Builders past the linger window (port of toy EvictLingering). Called by warmup-gated polling and Shutdown.



```python

def evict_lingering(self):
    ...
```


### Remarks

Controller decision R1 (carried forward from the Task 11 review): the predicate has three states, with a unified time basis of
SsrmBuilder.IdleSince as the silent anchor — the final Task 11 implementation puts the linger wait inside RunAsync
(waiting while state=Working, only timing out to Idle -> exit), so Idle is transient and the brief skeleton's
"only pick State==Idle" never matches. Three states:
1) Spawned AND Token.IsCancellationRequested: lingering after cancellation (RunGatedAsync's pre-check exits silently /
canceled before Task.Run was even scheduled);
2) Idle: transient state after a linger timeout exit;
3) Draining: RunAsync has exited but the registration remains (the Workbook is still held on the normal path); DisposeNow is needed to release it and remove it from _builders.
A non-cancelled Spawned is a legitimate gated builder waiting for a warmup slot and must not be evicted.


### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`SsrmEngine`](/cells/python-net/aspose.cellsgridjs/ssrmengine)
