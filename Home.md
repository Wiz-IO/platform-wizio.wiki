# Welcome to the platform-wizio wiki!

## Create New Project

## Serial
By default Serial is declared without COM Port name - used for debug console (simple **printf**).

If you want to use Serial as COM Port: 

`  
#include <HardwareSerial.h>

  Serial.setName("\\\\.\\COM1"); 

  Serial.begin(...);
`

or declare own:

`
HardwareSerial Serial1("\\\\.\\COM1");
`

If name is NULL -> console