---
title: SsrmEngine class
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 280
url: /aspose.cellsgridjs/ssrmengine/
is_root: false
---

## SsrmEngine class

The server-side row model (SSRM) engine. SSRM stores large worksheets as gzip-compressed row
blocks on disk so the grid can load, search and edit them without keeping the whole sheet in
memory. The engine is a process-wide singleton shared by all GridJs services; it shuts down
automatically when the process exits, and [`SsrmEngine.shutdown`](/cells/python-net/aspose.cellsgridjs/ssrmengine/shutdown) can be called earlier from the
host application's stop hook to release builder tasks and workbook handles deterministically.



The SsrmEngine type exposes the following members:

### Methods
| Method | Description |
| :- | :- |
| [`is_enabled()`](/cells/python-net/aspose.cellsgridjs/ssrmengine/is_enabled/#) | Returns whether SSRM is enabled for this process. SSRM is enabled when<br/>[`SsrmOptions.block_row_size`](/cells/python-net/aspose.cellsgridjs/ssrmoptions#block_row_size) is at least [`SsrmOptions.MinBlockRowSize`](/cells/python-net/aspose.cellsgridjs/ssrmoptions)<br/>and the application is not running in WASM mode. |
| [`get_or_create()`](/cells/python-net/aspose.cellsgridjs/ssrmengine/get_or_create/#) | Gets the process-wide SSRM engine instance, creating it on first use. Existing block<br/>data on disk is recovered automatically. |
| [`shutdown(self)`](/cells/python-net/aspose.cellsgridjs/ssrmengine/shutdown/#) | Shuts the engine down: stops background maintenance, cancels and disposes all block<br/>builders and releases their workbook handles. Safe to call more than once; pending requests<br/>are cancelled. Register this from the host application's stop hook for deterministic cleanup;<br/>otherwise the engine shuts down automatically when the process exits. |
| [`is_workbook_ssrm(, uid)`](/cells/python-net/aspose.cellsgridjs/ssrmengine/is_workbook_ssrm/#system.string) | Returns whether the workbook identified by this uid is served by SSRM, either through<br/>a live in-memory context or through block data already persisted on disk. |
| [`assert_legacy_workbook_write_allowed(, uid)`](/cells/python-net/aspose.cellsgridjs/ssrmengine/assert_legacy_workbook_write_allowed/#system.string) | Guards legacy whole-workbook mutation APIs: throws [`SsrmReadOnlyException`](/cells/python-net/aspose.cellsgridjs/ssrmreadonlyexception)<br/>when the workbook is SSRM-owned and the call does not originate from the SSRM edit path. SSRM<br/>workbooks must be modified through [`SsrmEngine.apply_operations`](/cells/python-net/aspose.cellsgridjs/ssrmengine/apply_operations). |
| [`get_status(self, uid, sheet_id)`](/cells/python-net/aspose.cellsgridjs/ssrmengine/get_status/#system.string-system.string) | Returns a diagnostic JSON document describing the SSRM state of one sheet: current and<br/>historical generations, block readiness and builder activity. Returns `{"empty":true}` when<br/>the sheet has no SSRM state. |
| [`init(self, uid, sheet_id, locale)`](/cells/python-net/aspose.cellsgridjs/ssrmengine/init/#system.string-system.string-system.string) | Blocking counterpart of the asynchronous SSRM init pipeline for hosts without an async<br/>model, such as the Python via .NET API. The build work runs on the thread pool and no awaited<br/>task captures a synchronization context, so waiting here cannot deadlock; the calling thread is<br/>held until the generation is ready. |
| [`read_drawing_bundle(self, uid, sheet_id, generation_id)`](/cells/python-net/aspose.cellsgridjs/ssrmengine/read_drawing_bundle/#system.string-system.string-system.string) | Reads the drawing bundle (a zip archive) of a sheet generation for the<br/>SsrmBundle endpoint. The generation must be current. An empty generation id is<br/>rejected; a sheet without bundle bytes (for example a chart-only sheet) throws<br/>FileNotFoundException. |
| [`current_drawing_generation_id(self, uid, sheet_id)`](/cells/python-net/aspose.cellsgridjs/ssrmengine/current_drawing_generation_id/#system.string-system.string) | Returns the current generation id of a sheet, or null when it has none.<br/>Used to fill the currentGenerationId field of a 409 response body. |
| [`read_block(self, uid, sheet_id, generation_id, block_idx)`](/cells/python-net/aspose.cellsgridjs/ssrmengine/read_block/#system.string-system.string-system.string-int) | Blocking counterpart of the asynchronous block reader, for hosts without an async model<br/>such as the Python via .NET API. Blocks that are not built yet<br/>are still built on demand while this call waits. |
| [`search(self, uid, sheet_id, generation_id, query_text, lookin, within, search_by, is_case_sense, match_whole, max_results)`](/cells/python-net/aspose.cellsgridjs/ssrmengine/search/#system.string-system.string-system.string-system.string-system.string-system.string-system.string-bool-bool-int) | Blocking counterpart of the asynchronous search, for hosts without an async model such as<br/>the Python via .NET API. |
| [`apply_operations(self, uid, sheet_id, ops_json)`](/cells/python-net/aspose.cellsgridjs/ssrmengine/apply_operations/#system.string-system.string-system.string) | Blocking counterpart of the asynchronous edit pipeline, for hosts without an async model such<br/>as the Python via .NET API. Large batches still commit in<br/>the background after this call returns, and the response reports that pending state. |
| [`evict_lingering(self)`](/cells/python-net/aspose.cellsgridjs/ssrmengine/evict_lingering/#) | Evict Builders past the linger window (port of toy EvictLingering). Called by warmup-gated polling and Shutdown. |



### See Also
* module [`aspose.cellsgridjs`](..)
* class [`SsrmReadOnlyException`](/cells/python-net/aspose.cellsgridjs/ssrmreadonlyexception)
