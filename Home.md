# SASCleaner



**Version**: 0.0.1



**Copyright**: © 2023 Sasprosko/Umut



**License**: MIT



## Description



This project was coded with the goal of restoring the performance of the computer quickly, purely and regularly to what it was when it was first purchased. The code contains no malicious intent and is free of malware.



## Usage



The project includes a set of functions that perform various cleaning and maintenance operations. These functions focus in particular on the ability to clean up specific folders and run some system tools.



**Example Usage:**



```javascript
const { clear } = require('./index');



// Start certain operations
clear({
  openDiskCleaner: true,
  openMRT: true,
  openSFC: true,
  // Other options...
});
```



The example above shows an example use case that initiates certain cleaning and maintenance operations. You can call the function by selecting the desired operations and specifying options.



## Functions



### `clear(options)`



Cleans specific folders, runs selected tools and performs additional cleaning operations.



**Parameters:**



- `options` (Object): Options object for controlling cleanup and open tool operations.
  - `openDiskCleaner` (Boolean): Option to open the Disk Cleaner tool.
  - `openMRT` (Boolean): Option to open the Malware Removal Tool.
  - `openSFC` (Boolean): Option to run the System File Checker.
  - `openDismRepair` (Boolean): Option to run the DISM Repair tool.
  - `openDismGetPackages` (Boolean): Option to list the packages installed with DISM.
  - `openDismAddPackages` (Boolean): Option to add packages with DISM.



**Example Usage:**



```javascript
const { clear } = require('./index');



// Start certain operations
clear({
  openDiskCleaner: true,
  openMRT: true,
  openSFC: true,
  // Other options...
});
```