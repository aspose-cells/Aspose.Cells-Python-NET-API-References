---
title: GridJsOptions class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 90
url: /aspose.cellsgridjs/gridjsoptions/
is_root: false
---

## GridJsOptions class

Represents  all the load options for GridJs



The GridJsOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [`__init__(self)`](/cells/python-net/aspose.cellsgridjs/gridjsoptions/__init__/#) | Constructs a new instance of GridJsOptions |


### Properties
| Property | Description |
| :- | :- |
| [is_wasm](/cells/python-net/aspose.cellsgridjs/gridjsoptions/is_wasm) | Gets/Sets whether GridJs runs inside a browser WebAssembly host instead of a server<br/>process. When true, no FileCacheDirectory / disk / interrupt-thread path is used, and<br/>the file cache must come from CacheImp, because a browser host has no local disk.<br/>It selects code paths at runtime, so one Aspose.Cells.GridJs.dll serves both hosts.<br/>the default value is false. |
| [save_html_as_zip](/cells/python-net/aspose.cellsgridjs/gridjsoptions/save_html_as_zip) | Gets/Sets  whether to save html file as zip archive,the default is false. |
| [skip_invisible_shapes](/cells/python-net/aspose.cellsgridjs/gridjsoptions/skip_invisible_shapes) | Gets/Sets  whether to skip shapes that are invisble to UI ,the default value is true. |
| [lazy_loading](/cells/python-net/aspose.cellsgridjs/gridjsoptions/lazy_loading) | Gets/Sets  whether to load active worksheet only,the default is false. |
| [same_image_detecting](/cells/python-net/aspose.cellsgridjs/gridjsoptions/same_image_detecting) | Gets/Sets  whether to check if images have same source,the default is true<br/>the default value is true. |
| [auto_optimize_for_large_cells](/cells/python-net/aspose.cellsgridjs/gridjsoptions/auto_optimize_for_large_cells) | Gets/Sets  whether to automatically optimize the load performance for worksheet with large cells.<br/>it will ignore some style /borders to reduce the load  time.<br/>the default value is true. |
| [islimit_shape_or_image](/cells/python-net/aspose.cellsgridjs/gridjsoptions/islimit_shape_or_image) | Gets/Sets  whether to limit the total display shape/image count in one worksheet ,if set to true,<br/>GridJs will limit the total count of the display shapes or images in one worksheet  to MaxShapeOrImageCount<br/>the default value is true. |
| [max_shape_or_image_count](/cells/python-net/aspose.cellsgridjs/gridjsoptions/max_shape_or_image_count) | Gets/Sets the total count of the display shapes or images in the active sheet,it takes effect  when IslimitShapeOrImage=true.<br/>the default value is 100. |
| [max_total_shape_or_image_count](/cells/python-net/aspose.cellsgridjs/gridjsoptions/max_total_shape_or_image_count) | Gets/Sets the total count of the display shapes or images  in the workbook,it takes effect  when IslimitShapeOrImage=true.<br/>the default value is 300. |
| [max_shape_or_image_width_or_height](/cells/python-net/aspose.cellsgridjs/gridjsoptions/max_shape_or_image_width_or_height) | Gets/Sets the  max width or height for a shape or an image ,GridJs will ignore the shape or image with the width or height larger than this, it takes effect when IslimitShapeOrImage=true.<br/>the default value is 10000. |
| [max_pdf_save_seconds](/cells/python-net/aspose.cellsgridjs/gridjsoptions/max_pdf_save_seconds) | Gets/Sets the max timed out seconds when save to PDF.<br/>the default value is 10. |
| [ignore_empty_content](/cells/python-net/aspose.cellsgridjs/gridjsoptions/ignore_empty_content) | Gets/Sets whether to show  the max range which includes data ,style, merged cells and shapes.<br/>if the last row or column contains cells with  no value and formula but has custom style <br/>then we will not show this row/column when this value is true.<br/>the default value is true . |
| [use_print_area](/cells/python-net/aspose.cellsgridjs/gridjsoptions/use_print_area) | Gets/Sets whether to use PageSetup.PrintArea for the UI display range when the worksheet has PageSetup setting for PrintArea.<br/>the default value is false . |
| [is_collaborative](/cells/python-net/aspose.cellsgridjs/gridjsoptions/is_collaborative) | Gets/Sets  whether to support collabrative editing,the default is false. |
| [enable_chart_client_rendering](/cells/python-net/aspose.cellsgridjs/gridjsoptions/enable_chart_client_rendering) | Gets/Sets whether to enable client-side chart rendering.<br/>If set to false, GridJs will emit chart images/shapes only and will not require client-side chart rendering.<br/>the default value is true. |
| [custom_pdf_save_options](/cells/python-net/aspose.cellsgridjs/gridjsoptions/custom_pdf_save_options) | Gets/Sets the custom PdfSaveOptions for PDF export. If set, this will be used instead of the default options.<br/>the default value is null. |
| [load_time_out](/cells/python-net/aspose.cellsgridjs/gridjsoptions/load_time_out) | Gets/Sets a timeout interrupt in milliseconds when loading a file; if loading takes longer than expected, an exception is raised.<br/>the default value is -1,which means no timeout interrupt is set . |
| [show_chart_sheet](/cells/python-net/aspose.cellsgridjs/gridjsoptions/show_chart_sheet) | Gets/Sets whether to show chart worksheet.<br/>the default value is false . |
| [empty_sheet_max_row](/cells/python-net/aspose.cellsgridjs/gridjsoptions/empty_sheet_max_row) | Gets/Sets default max row for an empty worksheet.<br/>the default value is 12. |
| [empty_sheet_max_col](/cells/python-net/aspose.cellsgridjs/gridjsoptions/empty_sheet_max_col) | Gets/Sets default max column for an empty worksheet.<br/>the default value is 15. |
| [picture_cache_directory](/cells/python-net/aspose.cellsgridjs/gridjsoptions/picture_cache_directory) | Gets/Sets the cache directory for pictures.(this takes effect when GridJsWorkbook.CacheImp is null)<br/>the default path will be "_piccache" inside the FileCacheDirectory. |
| [file_cache_directory](/cells/python-net/aspose.cellsgridjs/gridjsoptions/file_cache_directory) | Gets/Sets the cache directory for storing spreadsheet file.<br/>We need to set it to a specific path before we use GridJs. |
| [font_folders](/cells/python-net/aspose.cellsgridjs/gridjsoptions/font_folders) | Gets/Sets the fonts folders for fonts in the rendered pictures/shapes |
| [base_route_name](/cells/python-net/aspose.cellsgridjs/gridjsoptions/base_route_name) | Gets/Sets the route URL base name for GridJs controller.the default is GridJs2 |
| [message_topic](/cells/python-net/aspose.cellsgridjs/gridjsoptions/message_topic) | Gets/Sets the websocket destinations prefixed with "/topic". the default is "/topic/opr".used in collaborative mode only. |
| [auto_fit_rows_height_on_load](/cells/python-net/aspose.cellsgridjs/gridjsoptions/auto_fit_rows_height_on_load) | Indicates whether to autofit rows height  when loading the file,the default value is false. |
| [auto_fit_columns_on_load](/cells/python-net/aspose.cellsgridjs/gridjsoptions/auto_fit_columns_on_load) | Indicates whether to autofit columns width  when loading the file,the default value is false. |
| [json_cache](/cells/python-net/aspose.cellsgridjs/gridjsoptions/json_cache) | Gets/Sets JSON cache configuration options.<br/>Controls both memory (L1) and disk (L2) cache behavior for generated workbook JSON. |
| [ssrm](/cells/python-net/aspose.cellsgridjs/gridjsoptions/ssrm) | Gets or sets the SSRM behavior configuration. A BlockRowSize below SsrmOptions.MinBlockRowSize (200) disables SSRM.<br/>GridJsService applies these options to Config.Ssrm when it is constructed. |
| [cache_imp](/cells/python-net/aspose.cellsgridjs/gridjsoptions/cache_imp) | Custom  implemention for cache storage,If you want to store cache in stream way ,you  need to set and implement it.<br/>A WebAssembly host (IsWasm = true) must set it, because there is no local disk for the default file cache. |
| [redaction_use_client_generate_id](/cells/python-net/aspose.cellsgridjs/gridjsoptions/redaction_use_client_generate_id) | Indicates whether use client generate id instead of actual shape id in redaction related operations |



### See Also
* module [`aspose.cellsgridjs`](..)
