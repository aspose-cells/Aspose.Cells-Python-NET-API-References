---
title: IGridJsJsonCache class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 180
url: /aspose.cellsgridjs/igridjsjsoncache/
is_root: false
---

## IGridJsJsonCache class

JSON cache interface - customers implement specific storage and invalidation strategies



The IGridJsJsonCache type exposes the following members:

### Methods
| Method | Description |
| :- | :- |
| [`get_cache_key(self, uid, file_name)`](/cells/python-net/aspose.cellsgridjs/igridjsjsoncache/get_cache_key/#system.string-system.string) | Generate a cache key.<br/>Customers can decide whether to include the uid based on business requirements.<br/>- If only the file name matters: ignore uid and use fileName only (recommended, allows sharing cache across same file).<br/>- If distinguishing files with the same name is required: use uid (strict mode). |
| [`try_get_json(self, cache_key)`](/cells/python-net/aspose.cellsgridjs/igridjsjsoncache/try_get_json/#system.string) | Attempt to retrieve JSON from cache. |
| [`set_json(self, cache_key, json)`](/cells/python-net/aspose.cellsgridjs/igridjsjsoncache/set_json/#system.string-system.string) | Write JSON into cache. |
| [`invalidate(self, cache_key)`](/cells/python-net/aspose.cellsgridjs/igridjsjsoncache/invalidate/#system.string) | Invalidate the specified cache entry. |
| [`invalidate_all_for_uid(self, uid)`](/cells/python-net/aspose.cellsgridjs/igridjsjsoncache/invalidate_all_for_uid/#system.string) | Invalidate all cache entries containing the specified uid.<br/>This is useful when you don't know the exact fileName used for caching. |
| [`clear_all(self)`](/cells/python-net/aspose.cellsgridjs/igridjsjsoncache/clear_all/#) | Clear all caches |



### See Also
* module [`aspose.cellsgridjs`](..)
