Here is a quick start to show you how easy it is to use this library.

After include the header file `logger.h`

You are provided the `LOGLEVEL` enum
```C
enum LOGLEVEL {
    TRACE, DEBUG, INFO, WARNING, ERROR, FATAL, OFF
};
```
Which is also defined with the alias `log_level_t`.

And the `DEFAULT_LOG_FORMAT` which is defined as
```C
#define DEFAULT_LOG_FORMAT "/[[REF]/]/[[LEVEL]/] - ([FILENAME]:[LINE])\n- [MSG]\n"
```

## Usage
Let just get started.

1. Declare a `LOGGER*` variable, this is the container for every configuration you put in including:
- Reference (`const char *`): How it get reference in the log messages 
- File (`FILE *`): The destination file that the log messages going to be
- Format (`Node *`): Format of the log messages print by this LOGGER
- Level (`int`): The lowest level that this LOGGER will print

For example you can just say:
```C
LOGGER *mylg;
```

The scope depends on what you want.

2. Then in a function that will get run, for example __attibute__((constructor)) on GNU C or your main function. Use `logger_create` to create a new logger.
```C
LOGGER *logger_create(const char *ref, const FILE *file, const char *format, const log_level_t level);
```

E.g 
```C
mylg = logger_create(...);
```

This function will allocate memory and initialize everything you need. Be careful and check for the return value of `NULL` because memory allocation might fail.

The function does not check nothing about what you provided, so if you give it `NULL`, nothing will happen until it get dereference and a segmentation fault occur, so be a good boy and do what you supposed to.

3. Configuration 

If you don't like the `DEFAULT_LOG_FORMAT` or just want to make it yourself, here's how you can do it.

I built-in a parser in the static function `logger_formatter` that will automatically call in `logger_create` and is hidden from outside. It will convert the string provided by `const char *format` into a linked list structure that can easily be access by `__logger_msg__` to print the appropriate infomations. The logic is quite simple. Example:
```
"[REF] - [LEVEL] | [MSG]"
```
It simply a normal string, except [ABC] will make ABC a `LABEL`, which is just a place holder for the actual value when it get print out. Here're all of them:
```C
const char *LOGGER_INFO_LABELS[] = {
    "REF", "LEVEL", "DATE", "TIME", "FILENAME", "LINE", "MSG"
};
```
Undefined labels simply get ignore. To escape the bracket, use /[ and /], the parser will not process it, any / not next to [ or ] will also be just a string, however you can do //[ to get it next to it as a string anyway, it resulted in "/[". If you use ANSI escape sequences here, you must prefix [ with / else they are just get process as label, `\033/[0m` instead of `\033[0m`.

For coloring, there are 3 main functions for this purpose.
```C
void logger_level_color(const log_level_t level, const char *ansi_code);
void logger_level_color_default(void);
void logger_level_color_reset(void);
```
They are self-explanatory are they? `logger_level_color` change the color of a level label into what provided in `ansi_code`. Technically, they are just prefix the label, so can be anything, if `ansi_code` is `level: `, it result in `level: INFO\[033`. So more flexible than you might think it is.

`logger_level_color_default` will set everything to the defined colors, by default without calling any coloring functions it is none, if you want to use the default set of colors, you have to call this.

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

4. Logging messages

To print out messages, here are some related functions and macros:
```C
void __logger_msg__(const char *fname, int line, const LOGGER *logger, const log_level_t level, const char *msg, ...);
```
`__logger_msg__` is the main function to print messages, but you usually don't call this, I provide for use some useful macros as follow
```C
#define logger_log(logger, level, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, level, msg, ##__VA_ARGS__)
// automatic parameters for log call, you should use this instead
// of calling directly the __logger_msg__
// or use the following

/* Convinient macros for logging (automatic logging level) */
#define logger_trace(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, TRACE, msg, ##__VA_ARGS__)
#define logger_debug(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, DEBUG, msg, ##__VA_ARGS__)
#define logger_info(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, INFO, msg, ##__VA_ARGS__)
#define logger_warning(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, WARNING, msg, ##__VA_ARGS__)
#define logger_error(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, ERROR, msg, ##__VA_ARGS__)
#define logger_fatal(logger, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, FATAL, msg, ##__VA_ARGS__)
```

You can use those by call it as if they are functions, give `level`(in case of `logger_msg`) or simply `LOGGER *` and then `msg` string, you can use formatted string as if it is `printf`.

And that is it, you can use the library easily now. I will update the docs for more details on the functions, but for usage, this should be enough.