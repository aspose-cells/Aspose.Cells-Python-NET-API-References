---
title: SsrmBlockResult class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 270
url: /aspose.cellsgridjs/ssrmblockresult/
is_root: false
---

## SsrmBlockResult class

One SSRM row block returned by [`IGridJsService.ssrm_block`](/cells/python-net/aspose.cellsgridjs/igridjsservice/ssrm_block),
carrying the gzip-compressed block payload together with the generation and version information the
client needs to validate and place the block.



The SsrmBlockResult type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [`__init__(self)`](/cells/python-net/aspose.cellsgridjs/ssrmblockresult/__init__/#) | Constructs a new instance of SsrmBlockResult |


### Properties
| Property | Description |
| :- | :- |
| [gzip_bytes](/cells/python-net/aspose.cellsgridjs/ssrmblockresult/gzip_bytes) | Gets or sets the gzip-compressed JSON payload of the requested block. |
| [generation_id](/cells/python-net/aspose.cellsgridjs/ssrmblockresult/generation_id) | Gets or sets the generation id the block was read from. |
| [current_generation_id](/cells/python-net/aspose.cellsgridjs/ssrmblockresult/current_generation_id) | Gets or sets the engine's current generation id, so a caller can detect that the requested generation is no longer current and retry against it. |
| [data_version](/cells/python-net/aspose.cellsgridjs/ssrmblockresult/data_version) | Gets or sets the data version of the generation this block belongs to. |
| [metadata_version](/cells/python-net/aspose.cellsgridjs/ssrmblockresult/metadata_version) | Gets or sets the metadata version of the generation this block belongs to. |



### See Also
* module [`aspose.cellsgridjs`](..)
