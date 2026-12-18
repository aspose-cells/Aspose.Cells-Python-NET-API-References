---
title: GridJsWorkbook class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 120
url: /aspose.cellsgridjs/gridjsworkbook/
is_root: false
---

## GridJsWorkbook class

Represents the main entry class for GridJs



The GridJsWorkbook type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [`__init__(self)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/__init__/#) | Creates a new instance of GridJsWorkbook. |


### Properties
| Property | Description |
| :- | :- |
| [settings](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/settings) | Represents the workbook settings. |
| [warning_callback](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/warning_callback) | Gets or sets warning callback for import file. |
| [cache_directory](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/cache_directory) | Gets/Sets the cache directory for storing spreadsheet file.<br/>if this is not set ,we will use the static propertie from [`Config.file_cache_directory`](/cells/python-net/aspose.cellsgridjs/config#file_cache_directory) or [`GridJsWorkbook.CacheImp`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook) . |
| [cache_imp](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/cache_imp) | Custom  implemention for cache storage,If you want to store cache in stream way ,you  need to set and implement it. |
| [calculate_engine](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/calculate_engine) | Custom  implemention for calculation engine ,If you want to do custom calculation, you  need to set and implement it. |
| [update_monitor](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/update_monitor) | Gets/Sets the update monitor to track update operation |
| [PICTURE_TYPE](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/picture_type) | const value for the type of the image |


### Methods
| Method | Description |
| :- | :- |
| [`import_excel_file(self, uid, file_name, password)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/import_excel_file/#system.string-system.string-system.string) | Imports the excel file from file path and open password. |
| [`import_excel_file(self, uid, file_name)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/import_excel_file/#system.string-system.string) | Imports the excel file from the file path. |
| [`import_excel_file(self, file_name)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/import_excel_file/#system.string) | Imports the excel file from the file path. |
| [`import_excel_file(self, uid, filestream, format, password)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/import_excel_file/#system.string-io.rawiobase-aspose.cellsgridjs.gridloadformat-system.string) | Imports the excel file from  file stream with load format and open password. |
| [`import_excel_file(self, uid, filestream, format)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/import_excel_file/#system.string-io.rawiobase-aspose.cellsgridjs.gridloadformat) | Imports the excel file from file stream. |
| [`import_excel_file(self, filestream, format, password)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/import_excel_file/#io.rawiobase-aspose.cellsgridjs.gridloadformat-system.string) | Imports the excel file from file stream with load format and open password. |
| [`import_excel_file(self, filestream, format)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/import_excel_file/#io.rawiobase-aspose.cellsgridjs.gridloadformat) | Imports the excel file from file stream with load format. |
| [`export_to_json(self, filename)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/export_to_json/#system.string) | Gets JSON  string from memory data,set the output filename in the JSON. |
| [`export_to_json(self)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/export_to_json/#) | Gets JSON string from memory data, the default filename in the JSON is: book1. |
| [`save_to_excel_file(self, stream)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/save_to_excel_file/#io.rawiobase) | Saves the memory data to the sream, baseed on the origin file format. |
| [`save_to_excel_file(self, path)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/save_to_excel_file/#system.string) | Saves the memory data to the file path,if the file has extension ,save format is baseed on the file extension . |
| [`save_to_pdf(self, path)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/save_to_pdf/#system.string) | Saves the memory data to the file path,the save format is pdf. |
| [`save_to_pdf(self, stream)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/save_to_pdf/#io.rawiobase) | Saves the memory data to the sream,the save format is pdf. |
| [`save_to_xlsx(self, path)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/save_to_xlsx/#system.string) | Saves the memory data to the file path,the save format is xlsx. |
| [`save_to_xlsx(self, stream)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/save_to_xlsx/#io.rawiobase) | Saves the memory data to the sream,the save format is xlsx. |
| [`save_to_html(self, path)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/save_to_html/#system.string) | Saves the memory data to the file path,the save format is html. |
| [`save_to_html(self, stream)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/save_to_html/#io.rawiobase) | Saves the memory data to the sream,the save format is html |
| [`json_to_stream_by_uid(self, stream, uid, filename)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/json_to_stream_by_uid/#io.rawiobase-system.string-system.string) | Retrieve the JSON string of the file from the cache using the specified unique id,set the output filename in the JSON,and write it to the stream. |
| [`json_to_stream(self, stream, filename, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/json_to_stream/#io.rawiobase-system.string-system.string) | Generate JSON from the in-memory Workbook and write it to the specified stream.<br/>Optionally caches the generated JSON for faster subsequent retrieval.<br/><br/>Key differences from JsonToStreamByUid:<br/>- This method uses the current in-memory Workbook state (wb field)<br/>- JsonToStreamByUid reloads the Workbook from .cells cache files on disk<br/>- Use this method when you want to export the current workbook state after modifications<br/>- Use JsonToStreamByUid when you need to regenerate JSON from a previously cached file state<br/><br/>Caching behavior (when uid is provided):<br/>- Checks JSON cache before generating (L1 memory + L2 disk)<br/>- If cache miss, generates JSON from in-memory workbook<br/>- Stores generated JSON in cache for future requests |
| [`lazy_loading_stream(self, stream, uid, sheet_name)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/lazy_loading_stream/#io.rawiobase-system.string-system.string) | Retrieve the JSON string of the specified sheet in the file from the cache using the specified unique id, and write it to the stream. |
| [`get_json_str_by_uid(self, uid, filename)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/get_json_str_by_uid/#system.string-system.string) | Gets the JSON  string  of the file from the cache using the specified unique id,set the output filename in the JSON. |
| [`lazy_loading_json_str(self, uid, sheet_name)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/lazy_loading_json_str/#system.string-system.string) | Gets the JSON string of the specified sheet in the file from the cache using the specified unique id. |
| [`get_uid_for_file(, file_name)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/get_uid_for_file/#system.string) | Generates a new unique id for the file cache using the given file name. |
| [`encode_uid_for_cache_key(, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/encode_uid_for_cache_key/#system.string) | Encodes a workbook uid into a URL and file-system safe cache key. The encoding is injective and reversible, use [`GridJsWorkbook.decode_uid_from_cache_key`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/decode_uid_from_cache_key) to restore the original uid. |
| [`decode_uid_from_cache_key(, key)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/decode_uid_from_cache_key/#system.string) | Decodes a cache key produced by [`GridJsWorkbook.encode_uid_for_cache_key`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/encode_uid_for_cache_key) back to the original workbook uid. |
| [`import_excel_file_from_json(self, json)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/import_excel_file_from_json/#system.string) | Imports the excel file from JSON format string. |
| [`merge_excel_file_from_json(self, uid, json)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/merge_excel_file_from_json/#system.string-system.string) | Applies a batch update to the memory data. |
| [`save_to_cache_with_file_name(self, uid, filename, password)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/save_to_cache_with_file_name/#system.string-system.string-system.string) | Saves the memory data to the cache file with the specified filename and also set the open password, the save format is baseed on the file extension of the filename  . |
| [`get_image_stream(, uid, picid, cachedir)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/get_image_stream/#system.string-system.string-system.string) | Get Stream of image. |
| [`get_ole(self, uid, sheetname, oleid, label)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/get_ole/#system.string-system.string-int-any) | Gets the byte array data of the  embedded ole object . |
| [`check_in_cache_for_collaborative(self, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/check_in_cache_for_collaborative/#system.string) | Checks whether the workbook instance is in the in-memory cache. Applies to collaborative mode only. |
| [`update_cell(self, p, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/update_cell/#system.string-system.string) | Applies the update operation. |
| [`redact_file(self, excel_file_path, uid, array_of_redaction_opr)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/redact_file/#system.string-system.string-list) | Performs redaction on an Excel file based on an array of JSON operations. |
| [`set_trans_parent_view(self, excel_file_path, uid, is_transparent)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/set_trans_parent_view/#system.string-system.string-bool) | Sets the transparency of redaction shapes in the workbook. |
| [`burn_redaction_file(self, excel_file_path, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/burn_redaction_file/#system.string-system.string) | Burns (applies) all redaction operations in the workbook by removing redaction shapes <br/>and their target shapes or clearing target cell range contents. |
| [`dispose(self)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/dispose/#) | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [`insert_image(self, uid, p, s, image_url)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/insert_image/#system.string-system.string-io.rawiobase-system.string) | Inserts image in the worksheet from file stream or the URL,(either the file stream or the URL shall be provided)<br/>or<br/>Inserts shape ,when the p.type is one of AutoShapeType |
| [`copy_image_or_shape(self, uid, p)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/copy_image_or_shape/#system.string-system.string) | Copys image or shape. |
| [`error_json(self, msg)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/error_json/#system.string) | Gets the error message string in JSON format. |
| [`get_grid_load_format(, extension)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/get_grid_load_format/#system.string) | Gets the load format by file extension |
| [`get_image_url(, uid, picid, delimiter)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/get_image_url/#system.string-system.string-system.string) | Gets the image URL. |
| [`set_image_url_base(, base_image_url)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/set_image_url_base/#system.string) | Set the base image get action URL from controller . |
| [`translate_sheet(self, uid, sheet_name, translator, target_language)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/translate_sheet/#system.string-system.string-aspose.cellsgridjs.itexttranslator-system.string) | Translate all the string value to the target language in the worksheet |
| [`get_workbook_json_with_cache(self, uid, file_name)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/get_workbook_json_with_cache/#system.string-system.string) | 获取整个工作簿的 JSON（带缓存） |
| [`get_sheet_json_with_cache(self, uid, sheet_name, file_name)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/get_sheet_json_with_cache/#system.string-system.string-system.string) | 获取指定 sheet 的 JSON（带缓存） |
| [`clear_json_cache_for_uid(self, uid)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/clear_json_cache_for_uid/#system.string) | 根据 uid 清除 JSON 缓存（用于 UpdateCell 等只有 uid 的场景） |
| [`clear_all_json_cache(self)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/clear_all_json_cache/#) | 清除所有 JSON 缓存 |
| [`purge_expired_json_cache(self)`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook/purge_expired_json_cache/#) | Proactively sweeps JSON cache files that exceeded the disk TTL, together with orphan metadata<br/>and leftover temporary files. Supported by the default cache implementation only; a custom<br/>IGridJsJsonCache implementation manages its own cleanup (this method returns 0 then). |



### See Also
* module [`aspose.cellsgridjs`](..)
