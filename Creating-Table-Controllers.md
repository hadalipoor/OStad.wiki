# Creating Table Controllers

This documentation guides you through the process of creating table controllers in the OStad Boilerplate, using `LightScheduleController` as an example. Controllers are crucial for managing the interaction between the database and the application logic.

## LightScheduleController Overview

`LightScheduleController` is a specific implementation of a table controller in the OStad Boilerplate. It extends the (https://github.com/hadalipoor/OStad/wiki/MainController_Class)[`MainController`] class, providing functionalities tailored to the `LightScheduleEntity`.

### Constructor

The constructor initializes the controller with the necessary context and storage type.

```cpp
LightScheduleController(Context* context, StorageType _storageType) :
    MainController<LightScheduleEntity>(context, "lightschedule", _storageType), context(context) {}
```

### Custom Functions

#### IsTimeToActive

This function checks whether it is time to activate a specific `LightScheduleEntity` based on its ID.

```cpp
bool IsTimeToActive(int id) {
    // Implementation details will be filled in by the developer
}
```

#### GetActiveHighRelaySchedule

This function retrieves a list of `LightScheduleEntity` objects that meet specific criteria (e.g., active high relay status).

```cpp
std::vector<LightScheduleEntity> GetActiveHighRelaySchedule() {
    // Implementation details will be filled in by the developer
}
```

## Full Example Code

Below is the full code for the `LightScheduleController` example:

```cpp
#ifndef LIGHTSCHEDULECONTROLLER_H
#define LIGHTSCHEDULECONTROLLER_H

#include "LightScheduleEntity.h"
#include <OStad.h>

class LightScheduleController : public MainController<LightScheduleEntity> {
public:
    Context* context;
    LightScheduleController(Context* context, StorageType _storageType) :
        MainController<LightScheduleEntity>(context, "lightschedule", _storageType), context(context) {}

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

## Utilizing OStad.py Code Generator

For efficiency and consistency, developers are encouraged to use the `OStad.py` code generator. This tool automates the creation of entities and controllers based on the specifications provided in a JSON file. By using `OStad.py`, developers can avoid manually implementing each table entity and controller, ensuring a streamlined and error-free development process.
