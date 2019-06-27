# Welcome to the platform-wizio wiki!

## Create New Project

## Serial
By default **Serial** is declared without COM Port name and is used for debug console (simple **printf**).

If you want to use Serial as COM Port: 

```c
    Serial.setName("\\\\.\\COM1"); // full path
    Serial.begin(...);
```

or declare own:

```c
#include <HardwareSerial.h>
HardwareSerial Serial1("\\\\.\\COM1");
```

If name is **NULL** -> console