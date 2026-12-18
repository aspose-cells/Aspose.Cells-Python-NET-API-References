---
title: IGridJsService class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 190
url: /aspose.cellsgridjs/igridjsservice/
is_root: false
---

## IGridJsService class

Reprensents the basic operation apis interface used in controller actions.



The IGridJsService type exposes the following members:

### Methods
| Method | Description |
| :- | :- |
| [`add_image(self, p, uid, iscontrol, file_bytes)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/add_image/#system.string-system.string-system.string-bytes) | Applies the add image from local file operation, taking the image bytes directly. |
| [`add_image(self, p, uid, iscontrol, file_input_stream)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/add_image/#system.string-system.string-system.string-io.rawiobase) | Applies the add image from local file operation. |
| [`update_cell(self, p, uid)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/update_cell/#system.string-system.string) | Applies the update operation. |
| [`check_in_cache_for_collaborative(self, uid)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/check_in_cache_for_collaborative/#system.string) | Check wether workbook instance is in memory cache .this method is apply for Collaborative mode only. |
| [`clear_json_cache_for_uid(self, uid)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/clear_json_cache_for_uid/#system.string) | Clears all JSON cache entries belonging to the specified unique id.<br/>Call this after modifying the source file out of band so the next request regenerates the JSON. |
| [`clear_all_json_cache(self)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/clear_all_json_cache/#) | Clears all JSON cache entries (memory and disk). |
| [`purge_expired_json_cache(self)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/purge_expired_json_cache/#) | Purges JSON cache files on disk that exceeded the disk TTL, together with orphan<br/>metadata and leftover temp files. The library enforces the TTL lazily on read only,<br/>so files of workbooks that are never reopened would otherwise stay until the disk<br/>size limit evicts them; call this periodically (e.g. at startup or on a timer in<br/>the host application). Supported by the default cache implementation only. |
| [`detail_stream_json_with_uid(self, stream, file_path, uid)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/detail_stream_json_with_uid/#io.rawiobase-system.string-system.string) | Write the JSON string  for the file to the stream  by the specified unique id. |
| [`detail_stream_json(self, stream, file_path)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/detail_stream_json/#io.rawiobase-system.string) | Write the JSON string  for the Workbook to the stream |
| [`lazy_loading_stream_json(self, stream, sheet_name, uid)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/lazy_loading_stream_json/#io.rawiobase-system.string-system.string) | Writes the JSON string of the specified sheet in the file from the cache using the specified unique id  to the stream.. |
| [`ssrm_generation_status(self, uid, sheet_id)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/ssrm_generation_status/#system.string-system.string) | Gets generation diagnostics for a server-side row model sheet. |
| [`ssrm_init(self, uid, sheet_id, locale)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/ssrm_init/#system.string-system.string-system.string) | Initializes the server-side row model of a sheet. Importing the workbook and building<br/>the first row blocks complete before this call returns. When the workbook content has not changed<br/>since a previous call, the existing generation is reused and no rebuild happens; concurrent calls<br/>for the same sheet are coalesced into a single execution. |
| [`ssrm_block(self, uid, sheet_id, generation_id, block_idx)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/ssrm_block/#system.string-system.string-system.string-int) | Reads one gzip-compressed row block of a server-side row model sheet. An empty or current<br/>generation id reads from the current generation; a block that is not built yet is built on demand.<br/>A stale generation id reads that historical generation read-only, and the result still reports the<br/>current generation id so the caller can detect the change. |
| [`ssrm_apply_operations(self, uid, sheet_id, ops_json)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/ssrm_apply_operations/#system.string-system.string-system.string) | Applies a batch of edit operations to a server-side row model sheet and returns the<br/>operation result JSON with the new generation and version information. Edits are serialized per<br/>sheet and checked against an optimistic data version, so concurrent writers cannot silently<br/>overwrite each other. |
| [`ssrm_search(self, uid, sheet_id, generation_id, query, lookin, within, search_by, is_case_sense, match_whole, max_results)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/ssrm_search/#system.string-system.string-system.string-system.string-system.string-system.string-system.string-bool-bool-int) | Runs an Excel-style search over the blocks of a server-side row model generation and<br/>returns the ordered matches. |
| [`add_image_by_url(self, p, uid, imageurl)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/add_image_by_url/#system.string-system.string-system.string) | Applies the add image from remote URL operation. |
| [`copy_image(self, p, uid)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/copy_image/#system.string-system.string) | Applies the copy image operation. |
| [`load(self, uid, filename)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/load/#system.string-system.string) | Gets the JSON  string  of the file from the cache using the specified unique id,set the output filename in the JSON. |
| [`image(self, uid, picid)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/image/#system.string-system.string) | Get Stream of image. |
| [`ole(self, uid, sheetname, oleid, label)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/ole/#system.string-system.string-int-any) | Gets the byte array data of the  embedded ole object . |
| [`image_url(self, base_url, picid, uid)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/image_url/#system.string-system.string-system.string) | Gets the image URL. |
| [`get_file(self, fileid)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/get_file/#system.string) | Get file stream |
| [`download(self, p, uid, filename)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/download/#system.string-system.string-system.string) | Applies the download file operation |
| [`get_warning_callback(self)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/get_warning_callback/#) | Gets custom warning callback for import file. |
| [`set_warning_callback(self, callback)`](/cells/python-net/aspose.cellsgridjs/igridjsservice/set_warning_callback/#aspose.cellsgridjs.iwarningcallback) | Sets custom warning callback for import file. |



### See Also
* module [`aspose.cellsgridjs`](..)
