___
#### Table of Contents
1.  [`poplar.raw`](#raw)  
2.  [`poplar.constants`](#constants)
3.  [`poplar.functions`](#functions)
4.  [`poplar.classes`](#classes)
5.  [`poplar.legacy`](#legacy)

___
## 1. `poplar.raw` <a name="raw"/>

### **`poplar.raw.readers`**

### **`poplar.raw.doc`**
This module provides access to documentation of basic features of the Beiwe platform.  Documentation can be imported as dictionaries, for example:
```
from poplar.raw.doc import HEADERS
HEADERS[][]
>>>
```
Alternatively, documentation can be accessed in `CSV` or `JSON` format:
```
from poplar.raw.doc import DOCPATHS
print(DOCPATHS.keys())
>>>
DOCPATHS['headers.json']
>>>
```

___
## 2. `poplar.constants` <a name="constants"/>

### **`poplar.constants.time`**

Formats of dates and times found in raw Beiwe data; conversion factors for commonly used time units. 

### **`poplar.constants.misc`**

Miscellaneous constants used when processing raw Beiwe data.


___
## 3. `poplar.functions` <a name="functions"/>

### **`poplar.functions.io`**

Functions for reading/writing JSON files, and for writing to CSV files.  May need to be supplemented with corresponding functions for S3 buckets.

### **`poplar.functions.log`**

Functions for formatting and exporting logging messages.

### **`poplar.functions.helpers`**

Tools for common data processing tasks.

### **`poplar.functions.time`**

Functions for working with Beiwe time formats.

### **`poplar.functions.timezone`**

Tools for extracting timezone information from GPS data.  Isolated in a separate module to avoid unnecessary imports of the `timezonefinder` package.

### **`poplar.functions.holidays`**

Tools for identifying dates that are holidays.  Isolated in a separate module to avoid unnecessary imports of the `holidays` package.


___
## 4. `poplar.classes` <a name="classes"/>

These empty modules are placeholders for future software.

### **`poplar.classes.template`**

### **`poplar.classes.registry`**

### **`poplar.classes.history`**

### **`poplar.classes.trackers`**


___
## 5. `poplar.legacy` <a name="functions"/>

### **`poplar.legacy.common_funcs`**



