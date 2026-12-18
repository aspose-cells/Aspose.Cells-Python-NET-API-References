---
title: add_image method
second_title: Aspose.Cells.GridJs for Python via .NET API References
description: 
type: docs
weight: 20
url: /aspose.cellsgridjs/gridjsservice/add_image/
is_root: false
---

## add_image(self, p, uid, iscontrol, file_bytes) {#System.String-System.String-System.String-bytes}

Applies the add image from local file operation (file bytes come from JS FormData or any host).


### Returns 


The JSON string result


```python

def add_image(self, p, uid, iscontrol, file_bytes):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| p | System.String | The JSON string parameter |
| uid | System.String | The unique id for the file cache. |
| iscontrol | System.String | Specify whether it is a control. |
| file_bytes | bytes | The raw bytes of the image file |


## add_image(self, p, uid, iscontrol, file_input_stream) {#System.String-System.String-System.String-io.RawIOBase}

Applies the add image from local file operation.


### Returns 


The JSON string result


```python

def add_image(self, p, uid, iscontrol, file_input_stream):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| p | System.String | The JSON string parameter |
| uid | System.String | The unique id for the file cache. |
| iscontrol | System.String | Specify whether it is a control. |
| file_input_stream | io.RawIOBase | The input stream form file of the image |



### See Also
* module [`aspose.cellsgridjs`](../../)
* class [`GridJsService`](/cells/python-net/aspose.cellsgridjs/gridjsservice)
