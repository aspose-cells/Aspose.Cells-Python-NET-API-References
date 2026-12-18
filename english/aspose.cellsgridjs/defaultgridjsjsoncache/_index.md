---
title: DefaultGridJsJsonCache class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 30
url: /aspose.cellsgridjs/defaultgridjsjsoncache/
is_root: false
---

## DefaultGridJsJsonCache class

Default JSON cache implementation with two levels: an in-memory L1 cache with LRU eviction and TTL,
and an optional on-disk L2 cache with gzip storage, TTL, and a size budget.



The DefaultGridJsJsonCache type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [`__init__(self, options)`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache/__init__/#aspose.cellsgridjs.gridjsoptions) | Creates a cache instance configured from the given GridJsOptions. |
| [`__init__(self)`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache/__init__/#) | Creates a cache instance configured from the global Config.JsonCache settings. |


### Methods
| Method | Description |
| :- | :- |
| [`purge_expired(self, min_age_ms)`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache/purge_expired/#int) | Proactively sweep the on-disk cache: delete data files whose disk TTL has expired together with their<br/>paired metadata, orphaned metadata files whose data file is missing, and leftover temporary write files.<br/>The in-library TTL check is lazy and only happens on reads, so workbooks that have not been reopened since<br/>a restart are never cleaned up automatically; the host application can call this method periodically<br/>to fill that gap. |
| [`purge_expired(self)`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache/purge_expired/#) | Proactively sweep the on-disk cache: delete data files whose disk TTL has expired together with their<br/>paired metadata, orphaned metadata files whose data file is missing, and leftover temporary write files.<br/>Files written in the last 10 minutes are skipped to avoid racing with asynchronous writes. |
| [`get_cache_key(self, uid, file_name)`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache/get_cache_key/#system.string-system.string) | Generates the cache key for a workbook JSON payload. The key always starts with "gridjs_json_"<br/>and includes the uid and/or file name when available, so detail and sheet-level JSON entries<br/>remain independent. |
| [`try_get_json(self, cache_key)`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache/try_get_json/#system.string) | Attempts to retrieve cached JSON, checking the L1 memory cache first and the L2 disk cache<br/>when disk caching is enabled. Expired entries are removed, and disk hits are decompressed if<br/>needed, promoted to L1, and returned. |
| [`set_json(self, cache_key, json)`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache/set_json/#system.string-system.string) | Writes JSON to the L1 memory cache immediately and, when disk caching is enabled,<br/>schedules an asynchronous write to the L2 disk cache. |
| [`invalidate(self, cache_key)`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache/invalidate/#system.string) | Invalidates a single entry from both L1 and L2. Pending disk writes for the key are<br/>awaited for up to five seconds so a late write cannot recreate the entry after deletion. |
| [`clear_all(self)`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache/clear_all/#) | Clears all in-memory entries and deletes all cached .gz data files and .meta sidecars<br/>from the disk cache directory. |
| [`invalidate_all_for_uid(self, uid)`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache/invalidate_all_for_uid/#system.string) | Invalidates all entries whose cache key contains the given uid. Besides in-memory keys,<br/>disk-only entries are discovered through the .meta sidecar files, so this also covers<br/>workbooks that have not been reopened since a server restart. |



### See Also
* module [`aspose.cellsgridjs`](..)
* class [`IGridJsJsonCache`](/cells/python-net/aspose.cellsgridjs/igridjsjsoncache)
