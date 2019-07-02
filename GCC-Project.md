## Create New Project
* PlatformIO Home - New Project
* * Name: _HelloWorld_
* * Board: _GCC Project (search **wizio**)_
* * Framework: _gcc_

**View project INI file**
```ini
[env:gcc]
platform = wizio
board = gcc
framework = gcc
;build_flags = -D SOME_VAL=1024
```

**Source**
```c
#include <stdio.h>
#include <windows.h> // for Sleep()

int main()
{
    printf("GCC Hello World\n");
    while (1)
    {
        printf("Loop ");
        Sleep(5000);
    }
    return 0;
}

```
click **[ BUILD ]** or **[ UPLOAD ]** to **RUN** application