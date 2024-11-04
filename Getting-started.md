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

Free a logger using `logger_remove`
```C
void logger_remove(LOGGER *logger);
```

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

To note that it is a label, simply enclose in brackets. Undefined labels are ignored. To escape brackets, use /[ and /]. ANSI escape sequences must be prefixed with / to avoid being treated as labels.

For coloring, there are 3 main functions for this purpose.
```C
void logger_level_color(const log_level_t level, const char *ansi_code);
void logger_level_color_default(void);
void logger_level_color_reset(void);
```
They are self-explanatory are they? `logger_level_color` change the color of a level label into what provided in `ansi_code`. Technically, they are just prefix the label, so can be anything, if `ansi_code` is `level: `, it result in `level: INFO\[033`. So more flexible than you might think it is.

`logger_level_color_default` will set everything to the default set of colors. Defined as:
```C
#define LOGGER_DEFAULT_TRACE   "\033[0;37m"  // Light Gray
#define LOGGER_DEFAULT_DEBUG   "\033[0;34m"  // Blue
#define LOGGER_DEFAULT_INFO    "\033[0;32m"  // Green
#define LOGGER_DEFAULT_WARNING "\033[0;33m"  // Yellow
#define LOGGER_DEFAULT_ERROR   "\033[0;31m"  // Red
#define LOGGER_DEFAULT_FATAL   "\033[1;31m"  // Bold Red
#define LOGGER_RESET           "\033[0m"      // Reset Color
```

`logger_level_color_reset` back to the original state, which mean nothing.

To change any value in the LOGGER, use those functions
```C
void logger_change_file(LOGGER *logger, const FILE *file);
void logger_change_format(LOGGER *logger, const char *format);
void logger_change_level(LOGGER *logger, const int level);
void logger_change_ref(LOGGER *logger, const char *ref);
void logger_change_rffl(LOGGER *logger, const char *ref, const FILE *file, const char *format, const int level);
```
It should be obvious how they are used, but you can paste `NULL` or `-1` to make them unchanged by the way. `logger_change_format` will free the format linked list for you, but `logger_change_ref` does not. `logger_change_rffl` change `ref, file, format, level` in a single call, and as I said, `NULL` and `-1` for unchanged.

4. Logging Messages

To print messages, use the following function and macros:

```C
void __logger_msg__(const char *fname, int line, const LOGGER *logger, const log_level_t level, const char *msg, ...);
```

Instead of calling `__logger_msg__` directly, use these convenient macros:

```C
#define logger_logf(logger, level, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, level, msg, __VA_ARGS__)

#define logger_tracef(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, TRACE, msg, __VA_ARGS__)
#define logger_debugf(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, DEBUG, msg, __VA_ARGS__)
#define logger_infof(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, INFO, msg, __VA_ARGS__)
#define logger_warningf(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, WARNING, msg, __VA_ARGS__)
#define logger_errorf(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, ERROR, msg, __VA_ARGS__)
#define logger_fatalf(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, FATAL, msg, __VA_ARGS__)

#define logger_log(logger, level, msg) \
__logger_msg__(__FILE__, __LINE__, logger, level, msg)

#define logger_trace(logger, msg) \
__logger_msg__(__FILE__, __LINE__, logger, TRACE, msg)
#define logger_debug(logger, msg) \
__logger_msg__(__FILE__, __LINE__, logger, DEBUG, msg)
#define logger_info(logger, msg) \
__logger_msg__(__FILE__, __LINE__, logger, INFO, msg)
#define logger_warning(logger, msg) \
__logger_msg__(__FILE__, __LINE__, logger, WARNING, msg)
#define logger_error(logger, msg) \
__logger_msg__(__FILE__, __LINE__, logger, ERROR, msg)
#define logger_fatal(logger, msg) \
__logger_msg__(__FILE__, __LINE__, logger, FATAL, msg)
```
An important note is that to avoid using any extensions beyond standard C, it necessary to have two seperated set of macros for printing log messages, using `logger_levelf` required you to put **at least one** variadic arguements, meaning that you have to use formatted string always, that's why this library provide the second set without f that just log the string. 

---
With these steps, you should be able to use the logging library easily. Further updates to the documentation will include more details about the functions, but this should be enough to get you started.
