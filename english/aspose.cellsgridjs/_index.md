---
title: aspose.cellsgridjs
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 10
url: /aspose.cellsgridjs/
is_root: false
---

The **Aspose.Cells.GridJs**  namespace encapsulates all classes of GridJs, providing simple APIs for viewing or editing spreadsheet files through JSON operations.

### Classes
| Class | Description |
| :- | :- |
| [`CoWorkUserProvider`](/cells/python-net/aspose.cellsgridjs/coworkuserprovider) | Represents the user provider inerface in collabration mode.only available in java version now, will be available in .net/python version in future.<br/>Customer application can implement this interface to provide the user information. |
| [`Config`](/cells/python-net/aspose.cellsgridjs/config) | Represents all the static settings for GridJs |
| [`DefaultGridJsJsonCache`](/cells/python-net/aspose.cellsgridjs/defaultgridjsjsoncache) | Default JSON cache implementation with two levels: an in-memory L1 cache with LRU eviction and TTL,<br/>and an optional on-disk L2 cache with gzip storage, TTL, and a size budget. |
| [`GridAbstractCalculationEngine`](/cells/python-net/aspose.cellsgridjs/gridabstractcalculationengine) | Represents user's custom calculation engine to extend the default calculation engine of Aspose.Cells. |
| [`GridCacheForStream`](/cells/python-net/aspose.cellsgridjs/gridcacheforstream) | This class contains the cache operations for GridJs. User shall implement his own business logic for storage based on it.. |
| [`GridCalculationData`](/cells/python-net/aspose.cellsgridjs/gridcalculationdata) | Represents the required data when calculating one function, such as function name, parameters, ...etc. |
| [`GridCellException`](/cells/python-net/aspose.cellsgridjs/gridcellexception) | The exception that is thrown when GridJs specified error occurs. |
| [`GridJsLogger`](/cells/python-net/aspose.cellsgridjs/gridjslogger) | Provides a lightweight logging system for GridJs server.<br/>Supports console and file output with configurable log levels.<br/>Default level is None.<br/>In DEBUG build, the default level is Debug (outputs all messages).<br/>Supports log file rolling by day/week/month. |
| [`GridJsOptions`](/cells/python-net/aspose.cellsgridjs/gridjsoptions) | Represents  all the load options for GridJs |
| [`GridJsPermissionException`](/cells/python-net/aspose.cellsgridjs/gridjspermissionexception) | represents permission exception in collaboration mode.only available in java version now, will be available in .net/python version in future. |
| [`GridJsService`](/cells/python-net/aspose.cellsgridjs/gridjsservice) | Provides the basic operation apis used in controller actions. |
| [`GridJsWorkbook`](/cells/python-net/aspose.cellsgridjs/gridjsworkbook) | Represents the main entry class for GridJs |
| [`GridReferredArea`](/cells/python-net/aspose.cellsgridjs/gridreferredarea) | Represents a referred area by the formula. |
| [`GridUpdateMonitor`](/cells/python-net/aspose.cellsgridjs/gridupdatemonitor) | Monitor for user to track the change of update operation. |
| [`GridWarningInfo`](/cells/python-net/aspose.cellsgridjs/gridwarninginfo) | Represents warning information for GridJs. |
| [`GridWorkbookSettings`](/cells/python-net/aspose.cellsgridjs/gridworkbooksettings) | Represents the settings of the workbook. |
| [`IGridJsChatModel`](/cells/python-net/aspose.cellsgridjs/igridjschatmodel) | Performs one model call. Returns the assistant message as JSON, preserving tool call IDs. |
| [`IGridJsJsonCache`](/cells/python-net/aspose.cellsgridjs/igridjsjsoncache) | JSON cache interface - customers implement specific storage and invalidation strategies |
| [`IGridJsService`](/cells/python-net/aspose.cellsgridjs/igridjsservice) | Reprensents the basic operation apis interface used in controller actions. |
| [`ISsrmWorkbookAuthorizer`](/cells/python-net/aspose.cellsgridjs/issrmworkbookauthorizer) | Defines host policy for workbook-level SSRM access. Implement this interface whenever a user provider is configured. |
| [`ITextTranslator`](/cells/python-net/aspose.cellsgridjs/itexttranslator) | Defines a contract for text translation services used by GridJs.<br/>Consumers implement this interface to provide translation of worksheet cell strings<br/>into a specified target language. The implementation is injected into GridJsWorkbook<br/>and GridJsService to enable language localization of sheet data. |
| [`IWarningCallback`](/cells/python-net/aspose.cellsgridjs/iwarningcallback) | Public warning callback interface for GridJs.<br/>Use this interface instead of Aspose.Cells.IWarningCallback which is internal under PYTHONVIANET. |
| [`JsonCacheOptions`](/cells/python-net/aspose.cellsgridjs/jsoncacheoptions) | Configuration options for JSON caching in GridJs.<br/>Controls both memory (L1) and disk (L2) cache behavior. |
| [`PdfSaveOptions`](/cells/python-net/aspose.cellsgridjs/pdfsaveoptions) | Represents the options for saving pdf file. |
| [`PdfSecurityOptions`](/cells/python-net/aspose.cellsgridjs/pdfsecurityoptions) | Options for encrypting and access permissions for a PDF document.<br/>PDF/A does not allow security setting. |
| [`SheetSet`](/cells/python-net/aspose.cellsgridjs/sheetset) | Describes a set of sheets. |
| [`SsrmBlockResult`](/cells/python-net/aspose.cellsgridjs/ssrmblockresult) | One SSRM row block returned by [`IGridJsService.ssrm_block`](/cells/python-net/aspose.cellsgridjs/igridjsservice/ssrm_block),<br/>carrying the gzip-compressed block payload together with the generation and version information the<br/>client needs to validate and place the block. |
| [`SsrmEngine`](/cells/python-net/aspose.cellsgridjs/ssrmengine) | The server-side row model (SSRM) engine. SSRM stores large worksheets as gzip-compressed row<br/>blocks on disk so the grid can load, search and edit them without keeping the whole sheet in<br/>memory. The engine is a process-wide singleton shared by all GridJs services; it shuts down<br/>automatically when the process exits, and [`SsrmEngine.shutdown`](/cells/python-net/aspose.cellsgridjs/ssrmengine/shutdown) can be called earlier from the<br/>host application's stop hook to release builder tasks and workbook handles deterministically. |
| [`SsrmOptions`](/cells/python-net/aspose.cellsgridjs/ssrmoptions) | Configures server-side row model behavior. SSRM is disabled when [`SsrmOptions.block_row_size`](/cells/python-net/aspose.cellsgridjs/ssrmoptions#block_row_size) is below [`SsrmOptions.MinBlockRowSize`](/cells/python-net/aspose.cellsgridjs/ssrmoptions) or [`Config.is_wasm`](/cells/python-net/aspose.cellsgridjs/config#is_wasm) is enabled. |
| [`SsrmQueueFullException`](/cells/python-net/aspose.cellsgridjs/ssrmqueuefullexception) | Indicates that a builder demand queue has reached [`SsrmOptions.max_queued_tasks_per_builder`](/cells/python-net/aspose.cellsgridjs/ssrmoptions#max_queued_tasks_per_builder). The HTTP layer maps this exception to status 429 so clients can back off and retry. |
| [`SsrmReadOnlyException`](/cells/python-net/aspose.cellsgridjs/ssrmreadonlyexception) | Deterministic conflict returned by legacy workbook mutation APIs for SSRM-owned workbooks. |
| [`SsrmSearchMatch`](/cells/python-net/aspose.cellsgridjs/ssrmsearchmatch) | One search hit: the sheet, the absolute cell coordinate, the matched display text and the hit kind. |
| [`SsrmSearchResult`](/cells/python-net/aspose.cellsgridjs/ssrmsearchresult) | Result of a server-side SSRM search over the current generation. |
| [`SsrmSearchSheet`](/cells/python-net/aspose.cellsgridjs/ssrmsearchsheet) | A sheet participating in the search, with its display name and the generation that was scanned. |


### Enumerations
| Enumeration | Description |
| :- | :- |
| [`CoWorkOperationType`](/cells/python-net/aspose.cellsgridjs/coworkoperationtype) | Represents the action operation type in collabration mode.only available in java version now, will be available in .net/python version in future. |
| [`CoWorkUserPermission`](/cells/python-net/aspose.cellsgridjs/coworkuserpermission) | represent the user permission  in collaboration mode.only available in java version now, will be available in .net/python version in future. |
| [`DefaultEditLanguage`](/cells/python-net/aspose.cellsgridjs/defaulteditlanguage) | Represents the default edit language. |
| [`EmfRenderSetting`](/cells/python-net/aspose.cellsgridjs/emfrendersetting) | Setting for rendering Emf metafile. |
| [`GridExceptionType`](/cells/python-net/aspose.cellsgridjs/gridexceptiontype) | Represents custom exception code for GridJs. |
| [`GridJsLogLevel`](/cells/python-net/aspose.cellsgridjs/gridjsloglevel) | Specifies the log level for GridJs logging. |
| [`GridJsLogRolling`](/cells/python-net/aspose.cellsgridjs/gridjslogrolling) | Specifies the log file rolling strategy. |
| [`GridLoadFormat`](/cells/python-net/aspose.cellsgridjs/gridloadformat) | Represents the load file format. |
| [`GridWarningType`](/cells/python-net/aspose.cellsgridjs/gridwarningtype) | Represents the warning type for GridJs.<br/>Since Aspose.Cells.IWarningCallback is internal under PYTHONVIANET,<br/>these public types are provided as replacements. |
| [`GridlineType`](/cells/python-net/aspose.cellsgridjs/gridlinetype) | Enumerates grid line Type. |
| [`PdfCompliance`](/cells/python-net/aspose.cellsgridjs/pdfcompliance) | Allowing user to set PDF conversion's Compatibility |
| [`PdfCompressionCore`](/cells/python-net/aspose.cellsgridjs/pdfcompressioncore) | Specifies a type of compression applied to all content in the PDF file except images. |
| [`PdfCustomPropertiesExport`](/cells/python-net/aspose.cellsgridjs/pdfcustompropertiesexport) | Specifies the way of custom document properties are exported to PDF file. |
| [`PdfFontEncoding`](/cells/python-net/aspose.cellsgridjs/pdffontencoding) | Represents pdf embedded font encoding. |
| [`PdfOptimizationType`](/cells/python-net/aspose.cellsgridjs/pdfoptimizationtype) | Specifies a type of optimization. |
| [`PrintingPageType`](/cells/python-net/aspose.cellsgridjs/printingpagetype) | Indicates which pages will not be printed. |
| [`TextCrossType`](/cells/python-net/aspose.cellsgridjs/textcrosstype) | Enumerates displaying text type when the text width is larger than cell width. |


