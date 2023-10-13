
# System Cleanup and Optimization Script Wiki

## Project Information

- Version:** 0.0.1
- Copyright:** © 2023 Sasprosko/Umut
- License:** MIT
- **License File:** [LICENSE](https://github.com/sasprosko590/SASCleaner/blob/main/LICENSE)

## Project Description

This project aims to bring back the performance of the computer as it was the day it was first purchased in a fast, pure and tidy way. The code is free of malicious intent and contains no malware. The usage and contribution processes for this project are described in detail below.

## Usage

#### 1. Installation

To install project dependencies, run the following command in the terminal:

```bash
npm install
```

### 2. Cleaning Operations

The project has the ability to clean certain folders on your computer and run system tools. Consider the following example usage to start these processes:

```js
const { clear } = require('./index');

// Start certain operations
clear({
  openDiskCleaner: true,
  openMRT: true,
  openSFC: true,
  // Other options...
});
```

### 3. Functions

The project contains the following basic functions:

- `clear(options)`: A function to clean specified folders, open tools and perform additional cleaning operations.

### 4. Example Of Use
```js
const cleaner = require("./index");

async function runExample() {
  try {
    console.log("Running system cleanup and optimization script...");

    const options = {
      openDiskCleaner: true,
      openMRT: true,
      openSFC: true,
      openDismRepair: true,
      openDismGetPackages: true,
      openDismAddPackages: true,
    };
    await cleaner.clear(options);

    console.log("System cleanup and optimization completed successfully!");
  } catch (error) {
    console.error("Error during system cleanup and optimization:", error.message);
  }
}

runExample();
```

## FAQ (Frequently Asked Questions)

**Q: How does the project work?**

A: The project contains a set of functions that provide the ability to clean up specific folders and run system tools. See [Usage](https://github.com/sasprosko590/SASCleaner/blob/main/README.md)' for more information.

**Q: What is the license of the project?**

A: The project is licensed under the MIT license. See [LICENSE](https://github.com/sasprosko590/SASCleaner/blob/main/LICENSE) for more information.