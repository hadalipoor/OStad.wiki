### Setting Up Database Classes in the OStad ESP32 Arduino Library

The implementation of database classes in the OStad ESP32 Arduino library involves creating entities and controllers for table management. This guide outlines how to set up these classes, providing code examples and explanations for each part.

#### Implementing a Table Entity Class

Entities in the OStad ESP32 Arduino library represent database tables. Below is an example of a `LightScheduleEntity` class, which inherits from the [`Entity`](https://github.com/hadalipoor/OStad/wiki/Entity_Class) class. This example demonstrates how to define a simple entity for a table with several conditions.

```cpp
#define OSTAD_NETWORK_DISABLE
#define OSTAD_MODULES_DISABLE
#ifndef LIGHTSCHEDULEENTITY_H
#define LIGHTSCHEDULEENTITY_H

#include <OStad.h>

class LightScheduleEntity : public Entity {
public:
    static const String COLUMN_TITLE;
    static const String COLUMN_RELAYID;
    static const String COLUMN_RELAYSTATUS;
    static const String COLUMN_ACTIONTIME;

    String Title;
    int RelayId;
    bool RelayStatus;
    EBPDateTime ActionTime;

    // Constructors
    LightScheduleEntity() : Entity() {}
    LightScheduleEntity(int id, String _Title, int _RelayId, bool _RelayStatus, EBPDateTime _ActionTime) : Entity() {
        this->id = id;
        setTitle(_Title);
        setRelayId(_RelayId);
        setRelayStatus(_RelayStatus);
        setActionTime(_ActionTime);
        
        addColumn(COLUMN_TITLE, String(Title), "String");
        addColumn(COLUMN_RELAYID, String(RelayId), "int");
        addColumn(COLUMN_RELAYSTATUS, String(RelayStatus), "bool");
        addColumn(COLUMN_ACTIONTIME, ActionTime.toDateTimeString(), "EBPDateTime");
    }
    LightScheduleEntity(String _Title, int _RelayId, bool _RelayStatus, EBPDateTime _ActionTime) : 
        LightScheduleEntity(0, _Title, _RelayId, _RelayStatus, _ActionTime) {}

    // Setters
    void setTitle(const String& title) {
        Title = title;
        SetValue(LightScheduleEntity::COLUMN_TITLE, title);
    }
    void setRelayId(int relayId) {
        RelayId = relayId;
        SetValue(LightScheduleEntity::COLUMN_RELAYID, String(relayId));
    }
    void setRelayStatus(bool relayStatus) {
        RelayStatus = relayStatus;
        SetValue(LightScheduleEntity::COLUMN_RELAYSTATUS, String(relayStatus));
    }
    void setActionTime(EBPDateTime actionTime) {
        ActionTime = actionTime;
        SetValue(LightScheduleEntity::COLUMN_ACTIONTIME, actionTime.toDateTimeString());
    }

    // Getters
    String getTitle() {
        return GetValue(LightScheduleEntity::COLUMN_TITLE);
    }
    int getRelayId() {
        return GetValue(LightScheduleEntity::COLUMN_RELAYID).toInt();
    }
    bool getRelayStatus() {
        return GetValue(LightScheduleEntity::COLUMN_RELAYSTATUS).toInt();
    }
    EBPDateTime getActionTime() {
        return EBPDateTime(GetValue(LightScheduleEntity::COLUMN_ACTIONTIME));
    }

    // Conversion from base Entity class
    static LightScheduleEntity fromEntity(Entity entity)
    {
        LightScheduleEntity lightscheduleentity = LightScheduleEntity();
        lightscheduleentity.fromString(entity.toString());
        return lightscheduleentity;
    }
};

// Static members initialization
const String LightScheduleEntity::COLUMN_TITLE = "Title";
const String LightScheduleEntity::COLUMN_RELAYID = "RelayId";
const String LightScheduleEntity::COLUMN_RELAYSTATUS = "RelayStatus";
const String LightScheduleEntity::COLUMN_ACTIONTIME = "ActionTime";

#endif // LIGHTSCHEDULEENTITY_H
```

**Key Components of the Entity Class:**

1. **Class Declaration**: Your entity class (`LightScheduleController` in this example) should inherit from the base `Entity` class provided by OStad.

2. **Static Constants**: Define static constants for each column name in your table. These constants are used when adding columns to the entity.

3. **Member Variables**: These variables represent the fields of your table. In the example, there are integers for various conditions.

4. **Constructors**: Define constructors for initializing the entity. You should have a default constructor and others as needed for your specific use case.

5. **addColumn Method**: This method is used to add columns to the entity, mapping the member variables to the database columns.

6. **fromEntity Function**: A static function to convert a generic `Entity` to your specific entity type, useful for database retrieval operations.

#### Implementing a Table Controller Class

Controllers manage interactions with the database. They extend the [`MainController`](https://github.com/hadalipoor/OStad/wiki/MainController_Class) class. Here's an example of a `LightScheduleController` class:

```cpp
#ifndef LIGHTSCHEDULECONTROLLER_H
#define LIGHTSCHEDULECONTROLLER_H

#include "LightScheduleEntity.h"
#include <OStad.h>

class LightScheduleController : public MainController<LightScheduleEntity> {
public:
    Context* context;
    LightScheduleController(Context* context, StorageType _storageType) : MainController<LightScheduleEntity>(context, "lightschedule", _storageType), context(context) {}

    bool IsTimeToActive(int id) {
        LightScheduleEntity lightScheduleEntity = GetById(id);
        return lightScheduleEntity.getActionTime().isInSameTime(context->getClock()->now());
    }

    std::vector<LightScheduleEntity> GetActiveHighRelaySchedule() {
        return Get(LightScheduleEntity::COLUMN_RELAYSTATUS + String("=" + 1));
    }

};

#endif // LIGHTSCHEDULECONTROLLER_H
```

**Essentials of the Controller Class:**

1. **Class Declaration**: Your controller class should extend [`MainController`](https://github.com/hadalipoor/OStad/wiki/MainController_Class), with your entity class as the template parameter.

2. **Constructor**: The constructor initializes the base [`MainController`](https://github.com/hadalipoor/OStad/wiki/MainController_Class) class and sets up any additional context needed for your controller.

3. **Custom Functions**: Although basic CRUD operations are provided by [`MainController`](https://github.com/hadalipoor/OStad/wiki/MainController_Class), you can add custom functions to your controller for specific behaviors.

#### Example Usage of Controller and Entity

Here is an example of how to use the `LightScheduleEntity` and `LightScheduleController` classes within an Arduino sketch:

```cpp
#define LOG_LEVEL_DEBUG
#define LOG_LEVEL_INFO
#define LOG_LEVEL_WARNING
#define LOG_LEVEL_ERROR
#define OSTAD_NETWORK_DISABLE
#define OSTAD_MODULES_DISABLE

#include <OStad.h>
#include "LightScheduleController.h"
#include "LightScheduleEntity.h"
OStad* ostad;

void setup() {
    Serial.begin(115200);
    LittleFS.begin();
    
    // Initialization code...
    ostad = new OStad(StorageType::SPIFFS_TYPE);

    // Initialize LightSchedule table controller
    LightScheduleController* lightScheduleController = new LightScheduleController(ostad->getContext(), StorageType::SPIFFS_TYPE);
    
    // Remove table if exists
    lightScheduleController->RemoveTable();
    
    // Add a new entity
    EBPDateTime exampleActionTime; // Assuming EBPDateTime has a way to set a specific time
    LightScheduleEntity* lightScheduleEntity = new LightScheduleEntity("Example Title", 1, true, exampleActionTime); // Example values
    int id = lightScheduleController->Add(*lightScheduleEntity);

    if (id != -1) {
        ostad->getContext()->getLogger()->log(LogLevel::DEBUG_LEVEL, LogTitles::USER_LOGS, "Entity added successfully.");
    } else {
        ostad->getContext()->getLogger()->log(LogLevel::ERROR_LEVEL, LogTitles::USER_LOGS, "Failed to add entity.");
    }

    // GetById - Retrieve the entity
    LightScheduleEntity retrievedEntity = lightScheduleController->GetById(id);
    if (&retrievedEntity != nullptr) {
        ostad->getContext()->getLogger()->log(LogLevel::DEBUG_LEVEL, LogTitles::USER_LOGS, retrievedEntity.getTitle());
    } else {
        ostad->getContext()->getLogger()->log(LogLevel::ERROR_LEVEL, LogTitles::USER_LOGS, "Failed to retrieve entity.");
    }

    // Update the entity
    retrievedEntity.setTitle("NewTitle"); // Example modification
    bool updateStatus = lightScheduleController->Update(retrievedEntity);
    if (updateStatus) {
        ostad->getContext()->getLogger()->log(LogLevel::DEBUG_LEVEL, LogTitles::USER_LOGS, "Entity updated successfully.");
        ostad->getContext()->getLogger()->log(LogLevel::DEBUG_LEVEL, LogTitles::USER_LOGS, retrievedEntity.getTitle());
    } else {
        ostad->getContext()->getLogger()->log(LogLevel::ERROR_LEVEL, LogTitles::USER_LOGS, "Failed to update entity.");
    }

    // Simulate Get by Id in query
    String query = String(LightScheduleEntity::COLUMN_TITLE + "=NewTitle AND ") + LightScheduleEntity::COLUMN_RELAYSTATUS + String("=1");
    
    std::vector<LightScheduleEntity> queriedEntity = lightScheduleController->Get(query);
    if (queriedEntity.size() > 0) {
        ostad->getContext()->getLogger()->log(LogLevel::DEBUG_LEVEL, LogTitles::USER_LOGS, "Entity retrieved via query successfully.");
    } else {
        ostad->getContext()->getLogger()->log(LogLevel::ERROR_LEVEL, LogTitles::USER_LOGS, "Failed to retrieve entity via query.");
    }

    // Delete the entity
    bool deleteStatus = lightScheduleController->Delete(id);
    if (deleteStatus) {
        ostad->getContext()->getLogger()->log(LogLevel::DEBUG_LEVEL, LogTitles::USER_LOGS, "Entity deleted successfully.");
    } else {
        ostad->getContext()->getLogger()->log(LogLevel::ERROR_LEVEL, LogTitles::USER_LOGS, "Failed to delete entity.");
    }

    ostad->begin();
}

void loop() {
  ostad->update();    
}

```

#### Note on OStad Code Generator

For users of the OStad code generator, it's important to note that separate entity and controller classes are automatically generated for each table. This means you don't need to implement these classes manually for each table, significantly simplifying the development process.

---
