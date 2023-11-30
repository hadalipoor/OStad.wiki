# Customizing Data for Tables

This page provides an in-depth look at customizing data for tables in the OStad Boilerplate, focusing on the `LightScheduleEntity` class as defined in [Setting Up Database Classes](https://github.com/hadalipoor/OStad/wiki/Setting-Up-Database-Classes).

## Understanding the `LightScheduleEntity` Class

The `LightScheduleEntity` class represents the structure and behavior of a specific table within the database. Below are key components of this class:

### Column Name Constants

```cpp
static const String COLUMN_TITLE;
static const String COLUMN_RELAYID;
static const String COLUMN_RELAYSTATUS;
static const String COLUMN_ACTIONTIME;
```

These constants are used to keep column names centralized, minimizing the risk of errors when referencing column names as strings in the code. They will be assigned appropriate string values representing the actual column names in the database.

### Member Variables

```cpp
String Title;
int RelayId;
bool RelayStatus;
EBPDateTime ActionTime;
```

These variables correspond to the columns in the database table and are used to store the values of each column.

### Inheritance and the ID Column

The `LightScheduleEntity` class inherits from the base [`Entity`](https://github.com/hadalipoor/OStad/wiki/Entity-Class) class, which already includes `id` and `timestamp` columns. Therefore, there is no need to reimplement these in the `LightScheduleEntity`.

### Adding Column Data

```cpp
addColumn(COLUMN_TITLE, String(Title), "String");
```

This method call adds column data into the entity. Internally, this is managed using an array structure to store the column metadata.

### Constructors

Two constructors are required:

1. One for creating a new entity (without an ID).
2. Another for updating or retrieving an existing entity (with an ID).

### Setters and Getters

```cpp
void setTitle(const String& title) {
    Title = title;
    SetValue(LightScheduleEntity::COLUMN_TITLE, title);
}
```

Setters use `SetValue` to ensure consistency and reduce coding errors. The column name constants, such as `LightScheduleEntity::COLUMN_TITLE`, are used instead of raw strings.

### Conversion from Base [`Entity`](https://github.com/hadalipoor/OStad/wiki/Entity-Class) Class

```cpp
static LightScheduleEntity fromEntity(Entity entity)
{
    LightScheduleEntity lightscheduleentity = LightScheduleEntity();
    lightscheduleentity.fromString(entity.toString());
    return lightscheduleentity;
}
```

This static method is essential for converting a base `Entity` class instance to a `LightScheduleEntity` instance, facilitating its use in the controller.

### Static Members Initialization

```cpp
const String LightScheduleEntity::COLUMN_TITLE = "Title";
const String LightScheduleEntity::COLUMN_RELAYID = "RelayId";
const String LightScheduleEntity::COLUMN_RELAYSTATUS = "RelayStatus";
const String LightScheduleEntity::COLUMN_ACTIONTIME = "ActionTime";
```

The static members for column names are initialized outside the class definition. This approach ensures that they are allocated and initialized before any instances of `LightScheduleEntity` are created.

### Code Generation with OStad.py

Developers can maintain this style for their entities, but they need not implement it manually. The `OStad.py` code generator can automate the creation of entities and controllers based on general table data provided in a JSON file.
