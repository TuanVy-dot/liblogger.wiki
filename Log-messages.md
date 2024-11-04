Log messages are the primary part of the whole library of course, here is how you can start logging, assume that everything are configured.

## Why don't use __logger_msg__?
`__logger_msg__` is the main function that use for logging, but it is not intended to be call directly unless you have mental issues. The signature is;
```C
void __logger_msg__(const char *fname, int line, const LOGGER *logger, const log_level_t level, const char *msg, ...);
```
This function is really important because it gather informations from any source file that called it to get dynamic infomations. Such as file names and line number. That make it very long and absolutely unpractical to call directly.

## Do what then?

For your convenience, liblogger provides two sets of macros for logging, one with formatted strings and one without, note that it is necessary to have two of them because standard C don't allow variadic macros to get 0 arguements. That's why you always have to provide at least one to actually use it. Making it necessary to have the second set of macros that simply log the normal string.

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
```

Those are the formatted logging macros, `logger_msg` give you the ability to give the level, and the others simply get the levels for you. You must provide the logger because it contain every configuration the logging process need. Coloring is automatic, and you must provide at least one variadic argument. The second set without variadic arguments is

```C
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

It pretty much the same except you don't have to provide any arguements, all you need is a string.

---
That is everything you need about logging.