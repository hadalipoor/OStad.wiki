## Context.h - OStad ESP32 Arduino Library Documentation

---

### Overview

`Context.h` is an essential component of the OStad ESP32 Arduino library. It plays a pivotal role in managing various modules like configurations, logging, error handling, validation, and more.

---

### File Details

| Attribute | Description |
| --------- | ----------- |
| **File** | Context.h |
| **Description** | Manages components such as configurations, logging, error handling, validation, and more |
| **Author** | hadalipoor@gmail.com |

---

### Class: Context

The `Context` class is a central point for accessing and managing different system modules.

#### Properties and Methods

| Method | Return Type | Description | Parameters |
| ------ | ----------- | ----------- | ---------- |
| `Context()` | Constructor | Initializes a new instance of the Context class. | None |
| `getConfig()` | `IConfigs*` | Retrieves the Config object. | None |
| `setConfig()` | void | Sets the Config object. | `IConfigs* config` |
| `getLogger()` | `ILog*` | Retrieves the Logger object. | None |
| `setLogger()` | void | Sets the Logger object. | `ILog* log` |
| `getErrorHandler()` | `IErrorHandler*` | Retrieves the Error Handler object. | None |
| `setErrorHandler()` | void | Sets the Error Handler object. | `IErrorHandler* handler` |
| `getValidation()` | `IValidation*` | Retrieves the Validation object. | None |
| `setValidation()` | void | Sets the Validation object. | `IValidation* val` |
| `getClock()` | `IClock*` | Retrieves the Clock object. | None |
| `setClock()` | void | Sets the Clock object. | `IClock* clk` |
| `getLittleFS()` | `IEBPFile*` | Retrieves the LittleFS file system interface. | None |
| `setLittleFS()` | void | Sets the LittleFS file system interface. | `IEBPFile* ebpsp` |
| `getSD()` | `IEBPFile*` | Retrieves the SD file system interface. | None |
| `setSD()` | void | Sets the SD file system interface. | `IEBPFile* ebpsd` |
| `getNetwork()` | `INetwork*` | Retrieves the Network interface. | None |
| `setNetwork()` | void | Sets the Network interface. | `INetwork* network` |
| `getModules()` | `IModules*` | Retrieves the Modules interface. | None |
| `setModules()` | void | Sets the Modules interface. | `IModules* modules` |
| `getSystemMonitor()` | `ISystemMonitor*` | Retrieves the System Monitor interface. | None |
| `setSystemMonitor()` | void | Sets the System Monitor interface. | `ISystemMonitor* systemMonitor` |
| `getSecurity()` | `ISecurity*` | Retrieves the Security interface. | None |
| `setSecurity()` | void | Sets the Security interface. | `ISecurity* security` |

#### Static Variables

- `StorageType storageType` - Stores the storage type.
- `bool _https_enabled` - Flag to enable/disable HTTPS support.

---

### Usage

The `Context` class is used to provide a unified interface for accessing various components of the system like configurations, logging, error handlers, and more. It simplifies the process of managing these components and ensures consistency throughout the application.
