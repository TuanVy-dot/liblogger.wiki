## Getting Started

Here’s a quick start to show you how easy it is to use this library.

After including the header file `logger.h`, you are provided with the `LOGLEVEL` enum:

```c
enum LOGLEVEL {
    TRACE, DEBUG, INFO, WARNING, ERROR, FATAL, OFF
};
``` 
This enum is also defined with the alias `log_level_t`.

You will also find the `DEFAULT_LOG_FORMAT `defined as:
```C
#define DEFAULT_LOG_FORMAT "/[[REF]/]/[[LEVEL]/] - ([FILENAME]:[LINE])\n- [MSG]\n"
```

## Usage

Let's get started!

1. Declare a `LOGGER` Variable

Declare a `LOGGER*` variable. This acts as a container for all your configurations, including:

- Reference (`const char *`): How it is referenced in log messages

- File (`FILE *`): The destination file for log messages

- Format (`Node *`): The format for log messages printed by this LOGGER

- Level (`int`): The lowest level that this LOGGER will print


For example, you can declare:
```C
LOGGER *mylg;
```

2. Create a Logger

In a function that will be executed, such as one with the `__attribute__((constructor))` in GNU C or your main function, use `logger_create` to create a new logger:

```C
LOGGER *logger_create(const char *ref, const FILE *file, const char *format, const log_level_t level);
```

Example usage:

```C
mylg = logger_create(...);
```

This function allocates memory and initializes everything you need. Always check for a return value of `NULL`, as memory allocation might fail. If you provide `NULL` parameters, the behavior is undefined, leading to potential ***segmentation faults***.

3. Configuration

If the `DEFAULT_LOG_FORMAT` does not suit your needs, you can customize it. The library includes a built-in parser in the static function logger_formatter, which converts the provided format string into a linked list structure. This allows easy access for printing. It is static and is not accessible outside, it is automatically called in the `logger_create` function, you only need to give it a valid string.

For instance, the format:
```
"[REF] - [LEVEL] | [MSG]"
```
uses placeholders like `[REF]`, `[LEVEL]`, and `[MSG]` that will be replaced with actual values at runtime. Here are the available labels:

```C
const char *LOGGER_INFO_LABELS[] = {
    "REF", "LEVEL", "DATE", "TIME", "FILENAME", "LINE", "MSG"
};
```

Undefined labels are ignored. To escape brackets, use /[ and /]. ANSI escape sequences must be prefixed with / to avoid being treated as labels.

4. Logging Messages

To print messages, use the following function and macros:

```C
void __logger_msg__(const char *fname, int line, const LOGGER *logger, const log_level_t level, const char *msg, ...);
```

Instead of calling `__logger_msg__` directly, use these convenient macros:

```C
#define logger_log(logger, level, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, level, msg, ##__VA_ARGS__)
```

Additional macros for each log level:

```C
#define logger_trace(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, TRACE, msg, ##__VA_ARGS__)
#define logger_debug(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, DEBUG, msg, ##__VA_ARGS__)
// Other level macros follow...
```
Can be formatted string similar to `printf`.

---
With these steps, you should be able to use the logging library easily. Further updates to the documentation will include more details about the functions, but this should be enough to get you started.
