---
title: GridJsService class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 110
url: /aspose.cellsgridjs/gridjsservice/
is_root: false
---

## GridJsService class

Provides the basic operation apis used in controller actions.



The GridJsService type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [`__init__(self, options)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/__init__/#aspose.cellsgridjs.gridjsoptions) | The constructor for GridJsService for hosts that build the options object themselves<br/>(the browser WASM host, and any non-DI server setup). |


### Properties
| Property | Description |
| :- | :- |
| [user_provider](/cells/python-net/aspose.cellsgridjs/gridjsservice/user_provider) | Gets or sets the user provider for multi-user collaboration. |
| [ssrm_workbook_authorizer](/cells/python-net/aspose.cellsgridjs/gridjsservice/ssrm_workbook_authorizer) | Gets or sets the SSRM workbook authorizer for access control. |
| [settings](/cells/python-net/aspose.cellsgridjs/gridjsservice/settings) | Represents the workbook settings. |


### Methods
| Method | Description |
| :- | :- |
| [`add_image(self, p, uid, iscontrol, file_bytes)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/add_image/#system.string-system.string-system.string-bytes) | Applies the add image from local file operation (file bytes come from JS FormData or any host). |
| [`add_image(self, p, uid, iscontrol, file_input_stream)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/add_image/#system.string-system.string-system.string-io.rawiobase) | Applies the add image from local file operation. |
| [`get_warning_callback(self)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/get_warning_callback/#) | Gets custom warning callback for import file. |
| [`set_warning_callback(self, callback)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/set_warning_callback/#aspose.cellsgridjs.iwarningcallback) | Sets custom warning callback for import file. |
| [`apply_ssrm_options(, options)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/apply_ssrm_options/#aspose.cellsgridjs.ssrmoptions) | Copies GridJsOptions.Ssrm into Config.Ssrm field by field. Public static: test seam and<br/>external assembly (mirror of ApplyJsonCacheOptions; Config.Ssrm is never replaced, so<br/>callers holding the static instance keep working). |
| [`check_in_cache_for_collaborative(self, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/check_in_cache_for_collaborative/#system.string) | Checks whether the workbook instance is in the in-memory cache. Applies to collaborative mode only. |
| [`clear_json_cache_for_uid(self, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/clear_json_cache_for_uid/#system.string) | Clears all JSON cache entries belonging to the specified unique id.<br/>Call this after modifying the source file out of band so the next request regenerates the JSON. |
| [`clear_all_json_cache(self)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/clear_all_json_cache/#) | Clears all JSON cache entries (memory and disk). |
| [`purge_expired_json_cache(self)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/purge_expired_json_cache/#) | Purges JSON cache files on disk that exceeded the disk TTL, together with orphan<br/>metadata and leftover temp files. The library enforces the TTL lazily on read only,<br/>so files of workbooks that are never reopened would otherwise stay until the disk<br/>size limit evicts them; call this periodically (e.g. at startup or on a timer in<br/>the host application). Supported by the default cache implementation only. |
| [`update_cell(self, p, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/update_cell/#system.string-system.string) | Applies the update operation. |
| [`detail_stream_json_with_uid(self, stream, file_path, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/detail_stream_json_with_uid/#io.rawiobase-system.string-system.string) | Write the JSON string  for the file to the stream  by the specified unique id. |
| [`detail_stream_json(self, stream, file_path)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/detail_stream_json/#io.rawiobase-system.string) | Write the JSON string  for the file to the stream . |
| [`lazy_loading_stream_json(self, stream, sheet_name, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/lazy_loading_stream_json/#io.rawiobase-system.string-system.string) | Writes the JSON string of the specified sheet in the file from the cache using the specified unique id  to the stream.. |
| [`add_image_by_url(self, p, uid, imageurl)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/add_image_by_url/#system.string-system.string-system.string) | Applies the add image from remote URL operation. |
| [`copy_image(self, p, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/copy_image/#system.string-system.string) | Applies the copy image operation. |
| [`load(self, uid, filename)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/load/#system.string-system.string) | Gets the JSON  string  of the file from the cache using the specified unique id,set the output filename in the JSON. |
| [`image(self, uid, picid)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/image/#system.string-system.string) | Get Stream of image. |
| [`ole(self, uid, sheetname, oleid, label)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/ole/#system.string-system.string-int-any) | Gets the byte array data of the  embedded ole object . |
| [`image_url(self, base_url, picid, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/image_url/#system.string-system.string-system.string) | Gets the image URL. |
| [`get_file(self, fileid)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/get_file/#system.string) | Get file stream |
| [`translate_sheet(self, uid, sheet_name, translator, target_language)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/translate_sheet/#system.string-system.string-aspose.cellsgridjs.itexttranslator-system.string) | Translate all the string value to the target language in the worksheet |
| [`download(self, p, uid, filename)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/download/#system.string-system.string-system.string) | Applies the download file operation |
| [`ssrm_generation_status(self, uid, sheet_id)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/ssrm_generation_status/#system.string-system.string) | Gets generation diagnostics for a server-side row model sheet. |
| [`ssrm_init(self, uid, sheet_id, locale)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/ssrm_init/#system.string-system.string-system.string) | Initializes the server-side row model of a sheet and returns the init response JSON.<br/>Synchronous facade over the asynchronous init path, for the Python via .NET API, which<br/>exposes synchronous methods only. |
| [`ssrm_block(self, uid, sheet_id, generation_id, block_idx)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/ssrm_block/#system.string-system.string-system.string-int) | Reads one gzip-compressed server-side row model block. Synchronous facade over<br/>the asynchronous block reader for the Python via .NET API. |
| [`ssrm_apply_operations(self, uid, sheet_id, ops_json)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/ssrm_apply_operations/#system.string-system.string-system.string) | Applies a server-side row model operation batch. Synchronous facade over<br/>the asynchronous edit path for the Python via .NET API. |
| [`ssrm_search(self, uid, sheet_id, generation_id, query, lookin, within, search_by, is_case_sense, match_whole, max_results)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/ssrm_search/#system.string-system.string-system.string-system.string-system.string-system.string-system.string-bool-bool-int) | Searches a server-side row model generation for an Excel-style query. Synchronous facade<br/>over the asynchronous search path for the Python via .NET API. |
| [`destroy(self)`](/cells/python-net/aspose.cellsgridjs/gridjsservice/destroy/#) | this method is for java only ,it implement the destroy method in DisposableBean ,which will be called automatically by Spring when finish request, actually it will call Dispose method |



### See Also
* module [`aspose.cellsgridjs`](..)
* class [`IGridJsService`](/cells/python-net/aspose.cellsgridjs/igridjsservice)
