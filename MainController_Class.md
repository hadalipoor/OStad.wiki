## MainController.h - OStad ESP32 Arduino Library Documentation

---

### Overview

`MainController.h` is a key file in the OStad ESP32 Arduino library, responsible for managing the primary control functions in the library. It acts as the central interface for database operations, providing methods for creating, updating, and managing data in a streamlined manner.

---

### File Details

| Attribute    | Description |
| ------------ | ----------- |
| **File**     | MainController.h |
| **Description** | Manages primary control functions for database operations in the library |
| **Author**   | Hadi Alipoor |

---

### Class: MainController

The `MainController` class serves as a central controller within the OStad library, offering a range of functionalities for handling data entities in the library's database.

#### Properties and Methods

| Method | Return Type | Description | Parameters |
| ------ | ----------- | ----------- | ---------- |
| `MainController()` | Constructor | Initializes a new instance of the MainController class with specified parameters. | `Context* context, String tableName, StorageType _storageType` |
| `RemoveTable()` | void | Removes a table from the database. | None |
| `removeColumn()` | void | Removes a specified column from a table. | `const String column_name` |
| `Add()` | `int` | Adds a new entity to the database. | `T& entity` |
| `Update()` | `bool` | Updates an existing entity in the database. | `T& entity` |
| `Delete()` | `bool` | Deletes an entity from the database based on its ID. | `int id` |
| `GetById()` | `T` | Retrieves an entity by its ID. | `int id` |
| `GetAll()` | `std::vector<T>` | Retrieves all entities from a table. | None |
| `GetAllJson()` | `String` | Retrieves all entities in JSON format. | None |
| `GetJson()` | `String` | Retrieves entities based on a specific query in JSON format. | `String query` |
| `Get()` | `std::vector<T>` | Retrieves entities based on a formatted string query. | `const char* format, ...` |

---

### Usage

The `MainController` class is utilized in the OStad ESP32 Arduino library for comprehensive database management. It provides developers with a powerful and flexible tool for managing data, including adding, updating, and deleting entities, as well as retrieving them in various formats. This class is essential for developers working with data-intensive applications, offering an efficient and streamlined approach to database handling.