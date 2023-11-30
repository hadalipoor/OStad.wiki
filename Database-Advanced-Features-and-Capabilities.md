# Advanced Features and Capabilities: Database Querying in OStad Library

The OStad library offers sophisticated querying capabilities for interacting with database entities. This guide focuses on using the `Get(String query)` function in the `MainController` class for custom database queries.

## Overview of `MainController`

The `MainController` is a templated class that serves as the base for all specific entity controllers in the OStad framework. It provides various methods for interacting with entities, including adding, updating, deleting, and querying data.

```cpp
template<typename T>
class MainController : public IController<T> {
    // ...
    std::vector<T> Get(const String query);
    // ...
};
```

## Querying the Database with `Get(String query)`

The `Get(String query)` method allows for retrieving a collection of entities based on a specified query string. This method enables complex queries to be executed efficiently.

### How It Works

The `Get(String query)` method parses the provided query string and applies the specified conditions to retrieve the relevant entities from the database. Here's the general structure of how this method operates:

1. **Open File**: The method opens the file that stores the entities (based on the table name and storage type).
2. **Read and Filter**: It reads each line (representing an entity), converts it into an entity object, and applies the query conditions to determine whether the entity matches the criteria.
3. **Query Parsing**: The query string can include conditions using operators like `=`, `>`, and `<`. Conditions can be combined using `AND`. The method parses these conditions and applies them to each entity.
4. **Return Matching Entities**: Entities that meet all the specified conditions are added to a vector and returned.

### Query Syntax

- **Basic Condition**: `"ColumnName=Value"`.
- **Multiple Conditions**: Combine using `AND`, e.g., `"ColumnName1=Value1 AND ColumnName2=Value2"`.
- **Range Conditions**: Use `>` or `<`, e.g., `"ColumnName>Value"`.

### Example Usage

Consider an example where we have a `LightScheduleController` derived from `MainController`. To retrieve all light schedules that have a relay status of `1`:

```cpp
std::vector<LightScheduleEntity> activeSchedules = lightScheduleController.Get("RelayStatus=1");
```

## Benefits of Using `Get(String query)`

- **Flexibility**: Allows for complex queries using simple string syntax.
- **Efficiency**: Reduces the need for manual filtering in the application code.
- **Consistency**: Standardized way of querying across different controllers.

## Conclusion

The `Get(String query)` method in the `MainController` class is a powerful feature of the OStad library, enabling advanced and efficient querying capabilities. By understanding and utilizing this function, developers can significantly enhance their interactions with the database in the OStad framework.