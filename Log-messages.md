Log messages are the primary part of the whole library of course, here is how you can start logging, assume that everything are configured.

## Why don't use __logger_msg__?
`__logger_msg__` is the main function that use for logging, but it is not intended to be call directly unless you have mental issues. The signature is;
```C
void __logger_msg__(const char *fname, int line, const LOGGER *logger, const log_level_t level, const char *msg, ...);
```
This function is really important because it gather informations from any source file that called it to get dynamic infomations. Such as file names and line number. That make it very long and absolutely unpractical to call directly.

## Do what instead?
Instead of directly call `__logger_msg__`, some macros are defined for easy logging.

### logger_msg macro
The `logger_msg` macro is simply a macro that call `__logger_msg__` with file name and line number. Defined as:
```C
#define logger_log(logger, level, msg, ...) \
__logger_msg__(__FILE__, __LINE__, logger, level, msg, ##__VA_ARGS__)
```
Calling this, you can simply put the logger, level of log message and the message itself, which support formatted strings, make it a better printf!

### logger_[level] macros
Liblogger also defined a set of macros that make it even simpler! Those macro itself contain level infomations, meaning you can just put the logger and the message, which also support formatted strings.
```C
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
And that are everything about logging messages, as intended, the library focus on ease of use and no fancy things, simply a better way to use printf.