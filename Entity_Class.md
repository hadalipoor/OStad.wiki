## Entity.h - OStad ESP32 Arduino Library Documentation

---

### Overview

`Entity.h` is a crucial file in the OStad ESP32 Arduino library, primarily used for defining data entities in the library's database module. It serves as a fundamental building block for the database functionalities, allowing the creation and management of various data entities.

---

### File Details

| Attribute | Description |
| --------- | ----------- |
| **File** | Entity.h |
| **Description** | Defines data entities for the library's database functionalities |
| **Author** | Hadi Alipoor |

---

### Class: Entity

The `Entity` class represents a data model for various entities within the library's database. It provides a structure for storing and managing data in a standardized way.

#### Properties and Methods

| Method | Return Type | Description | Parameters |
| ------ | ----------- | ----------- | ---------- |
| `Entity()` | Constructor | Initializes a new instance of the Entity class. | None |
| `getId()` | `int` | Retrieves the ID of the entity. | None |
| `setId()` | void | Sets the ID of the entity. | `int id` |
| `getName()` | `String` | Retrieves the name of the entity. | None |
| `setName()` | void | Sets the name of the entity. | `String name` |
| `getValue()` | `String` | Retrieves the value associated with the entity. | None |
| `setValue()` | void | Sets the value associated with the entity. | `String value` |
| `getCreatedAt()` | `time_t` | Retrieves the creation timestamp of the entity. | None |
| `setCreatedAt()` | void | Sets the creation timestamp of the entity. | `time_t createdAt` |
| `getUpdatedAt()` | `time_t` | Retrieves the last update timestamp of the entity. | None |
| `setUpdatedAt()` | void | Sets the last update timestamp of the entity. | `time_t updatedAt` |

---

### Usage

The `Entity` class is utilized for creating and managing data entities within the database module of the OStad ESP32 Arduino library. It allows for a standardized approach to data handling, including storing, retrieving, and updating entity information like IDs, names, values, and timestamps.
