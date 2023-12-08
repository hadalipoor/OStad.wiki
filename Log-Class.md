## Log.h - OStad ESP32 Arduino Library Documentation

---

### Overview

`Log.h` is a crucial component of the OStad ESP32 Arduino library, dedicated to facilitating comprehensive logging functionalities. This class is integral to the library, offering developers a robust tool for tracking events, errors, and system behavior, which is essential for debugging and monitoring the health of applications developed using the OStad library.

---

### File Details

| Attribute    | Description |
| ------------ | ----------- |
| **File**     | Log.h |
| **Description** | Manages logging functionalities in the OStad ESP32 Arduino library |
| **Author**   | Hadi Alipoor |

---

### Class: Log

The `Log` class in the OStad library serves as a centralized logging mechanism, providing developers with the ability to record and retrieve log messages of varying severity levels.

#### Properties and Methods

| Method | Return Type | Description | Parameters |
| ------ | ----------- | ----------- | ---------- |
| `Log()` | Constructor | Initializes a new instance of the Log class. | None |
| `setLevel()` | void | Sets the logging level (e.g., DEBUG, INFO, WARNING, ERROR). | `LogLevel level` |
| `getLevel()` | `LogLevel` | Retrieves the current logging level. | None |
| `write()` | void | Writes a log message at a specified level. | `LogLevel level`, `String message` |
| `read()` | `String` | Reads the most recent log message. | None |
| `clear()` | void | Clears all stored log messages. | None |

---

### Usage

The `Log` class is utilized within the OStad ESP32 Arduino library to provide a consistent and flexible logging mechanism. It's typically used in scenarios where tracking the flow of the application, debugging, and recording system events are crucial. For instance, developers can use the `Log` class to record debug messages during the development phase, or to capture error messages in production. By setting different logging levels, developers can control the verbosity of the logs, ensuring that only relevant information is captured and stored.

Examples of using the `Log` class:

- Setting the log level to DEBUG for detailed logging during development.
- Writing informational messages to track the flow of the application.
- Capturing and reviewing error messages for troubleshooting.
- Clearing logs to reset the logging state or free up memory. 

This class is a key tool in ensuring that applications built with the OStad library are maintainable, debuggable, and robust.