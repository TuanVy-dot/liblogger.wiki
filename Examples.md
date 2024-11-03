Here are some example usages of the library that should help you know how to get started.

Usage:
```C
#include <logger.h> // include the header, assume in standard location
#include <stdio.h>

LOGGER *mylg; // declare with global scope

int main() {
    mylg = logger_create("MyLG", stdout, DEFAULT_LOG_FORMAT, INFO);
    if (!mylg) {
        return 1; // allocation failed
    }
    logger_level_color_default();

    logger_info(mylg, "This should be print!");
    logger_trace(mylg, "You will not see this");
    return 0;
}
```

Formatting:

Format string:
```
"/[[REF]/] - [LEVEL] | ([FILENAME]:[LINE]) - [MSG]\n"
```
Output example: [MyLG] - INFO | (test.c:27) - Hello, world!\n