---
title: JsonCacheOptions class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 230
url: /aspose.cellsgridjs/jsoncacheoptions/
is_root: false
---

## JsonCacheOptions class

Configuration options for JSON caching in GridJs.
Controls both memory (L1) and disk (L2) cache behavior.



The JsonCacheOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [`__init__(self)`](/cells/python-net/aspose.cellsgridjs/jsoncacheoptions/__init__/#) | Constructs a new instance of JsonCacheOptions |


### Properties
| Property | Description |
| :- | :- |
| [enable](/cells/python-net/aspose.cellsgridjs/jsoncacheoptions/enable) | Gets/Sets whether to enable JSON caching for faster response.<br/>When enabled, GridJs will cache the generated JSON and reuse it for subsequent requests.<br/>The default value is false.<br/>Note: You need to set Implementation to use custom cache storage. |
| [implementation](/cells/python-net/aspose.cellsgridjs/jsoncacheoptions/implementation) | Gets/Sets the custom JSON cache implementation.<br/>If not set, GridJs will use the default memory + disk cache. |
| [max_memory_entries](/cells/python-net/aspose.cellsgridjs/jsoncacheoptions/max_memory_entries) | Gets/Sets the maximum number of entries in memory cache (default: 1000).<br/>Takes effect when Enable = true and using default cache. |
| [memory_ttl](/cells/python-net/aspose.cellsgridjs/jsoncacheoptions/memory_ttl) | Gets/Sets the TTL for memory cache, in minutes (default: 60).<br/>Takes effect when Enable = true and using default cache. |
| [enable_disk](/cells/python-net/aspose.cellsgridjs/jsoncacheoptions/enable_disk) | Gets/Sets whether to enable disk cache (default: true).<br/>Takes effect when Enable = true and using default cache. |
| [disk_path](/cells/python-net/aspose.cellsgridjs/jsoncacheoptions/disk_path) | Gets/Sets the disk cache directory path.<br/>Takes effect when Enable = true and using default cache.<br/>Default: [FileCacheDirectory]/json_cache |
| [max_disk_size_mb](/cells/python-net/aspose.cellsgridjs/jsoncacheoptions/max_disk_size_mb) | Gets/Sets the maximum disk cache size in MB (default: 500 MB).<br/>Takes effect when Enable = true and using default cache. |
| [disk_ttl](/cells/python-net/aspose.cellsgridjs/jsoncacheoptions/disk_ttl) | Gets/Sets the TTL for disk cache, in minutes (default: 1440).<br/>Takes effect when Enable = true and using default cache. |
| [compress_disk](/cells/python-net/aspose.cellsgridjs/jsoncacheoptions/compress_disk) | Gets/Sets whether to compress disk cache using Gzip (default: true).<br/>Takes effect when Enable = true and using default cache. |



### See Also
* module [`aspose.cellsgridjs`](..)
