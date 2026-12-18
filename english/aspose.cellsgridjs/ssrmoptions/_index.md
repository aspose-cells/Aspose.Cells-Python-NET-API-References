---
title: SsrmOptions class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 290
url: /aspose.cellsgridjs/ssrmoptions/
is_root: false
---

## SsrmOptions class

Configures server-side row model behavior. SSRM is disabled when [`SsrmOptions.block_row_size`](/cells/python-net/aspose.cellsgridjs/ssrmoptions#block_row_size) is below [`SsrmOptions.MinBlockRowSize`](/cells/python-net/aspose.cellsgridjs/ssrmoptions) or [`Config.is_wasm`](/cells/python-net/aspose.cellsgridjs/config#is_wasm) is enabled.



The SsrmOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [`__init__(self)`](/cells/python-net/aspose.cellsgridjs/ssrmoptions/__init__/#) | Constructs a new instance of SsrmOptions |


### Properties
| Property | Description |
| :- | :- |
| [block_row_size](/cells/python-net/aspose.cellsgridjs/ssrmoptions/block_row_size) | Gets or sets the number of rows per block. A value below [`SsrmOptions.MinBlockRowSize`](/cells/python-net/aspose.cellsgridjs/ssrmoptions) disables SSRM. |
| [max_active_builders](/cells/python-net/aspose.cellsgridjs/ssrmoptions/max_active_builders) | Gets or sets the maximum number of active builders, including lingering builders. |
| [max_queued_tasks_per_builder](/cells/python-net/aspose.cellsgridjs/ssrmoptions/max_queued_tasks_per_builder) | Gets or sets the maximum number of queued demands per builder before [`SsrmQueueFullException`](/cells/python-net/aspose.cellsgridjs/ssrmqueuefullexception) is thrown and the request maps to HTTP 429. |
| [builder_idle_timeout_seconds](/cells/python-net/aspose.cellsgridjs/ssrmoptions/builder_idle_timeout_seconds) | Gets or sets the idle linger window, in seconds, during which a builder can be reused. |
| [copy_parallelism](/cells/python-net/aspose.cellsgridjs/ssrmoptions/copy_parallelism) | Gets or sets the parallelism used when copying generations. |
| [anti_starvation_slice](/cells/python-net/aspose.cellsgridjs/ssrmoptions/anti_starvation_slice) | Gets or sets the number of demand slices processed per anti-starvation round. |
| [keep_generations](/cells/python-net/aspose.cellsgridjs/ssrmoptions/keep_generations) | Gets or sets the number of historical generations retained after a commit. |
| [max_disk_size_mb](/cells/python-net/aspose.cellsgridjs/ssrmoptions/max_disk_size_mb) | Gets or sets the disk budget, in megabytes, for each sheet. Zero means unlimited. |
| [disk_ttl](/cells/python-net/aspose.cellsgridjs/ssrmoptions/disk_ttl) | Gets or sets the disk block expiration time in minutes. Zero means no expiration; expiration scanning is not enabled in this phase. |
| [MIN_BLOCK_ROW_SIZE](/cells/python-net/aspose.cellsgridjs/ssrmoptions/min_block_row_size) | Gets the minimum effective block row size. Values from 1 to MinBlockRowSize-1 disable SSRM, matching zero. |


### Methods
| Method | Description |
| :- | :- |
| [`copy_to(self, o)`](/cells/python-net/aspose.cellsgridjs/ssrmoptions/copy_to/#aspose.cellsgridjs.ssrmoptions) | Copies each option value to the specified target instance without replacing the target reference. |



### See Also
* module [`aspose.cellsgridjs`](..)
* class [`SsrmQueueFullException`](/cells/python-net/aspose.cellsgridjs/ssrmqueuefullexception)
