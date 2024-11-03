Liblogger provides coloring and styling using ANSI codes. Beside using it in formatting strings, this page shows you how to have different colors for each level labels. Changes are apply globally to all loggers.

There are 3 main functions for coloring levels.
```C
void logger_level_color(const log_level_t level, const char *ansi_code);
void logger_level_color_default(void);
void logger_level_color_reset(void);
```
By default, there are no colors, but you can use `logger_level_color_default` to apply the default colors set. They are defined as follow within `logger.c`
```C
#define LOGGER_DEFAULT_TRACE   "\033[0;37m"  // Light Gray
#define LOGGER_DEFAULT_DEBUG   "\033[0;34m"  // Blue
#define LOGGER_DEFAULT_INFO    "\033[0;32m"  // Green
#define LOGGER_DEFAULT_WARNING "\033[0;33m"  // Yellow
#define LOGGER_DEFAULT_ERROR   "\033[0;31m"  // Red
#define LOGGER_DEFAULT_FATAL   "\033[1;31m"  // Bold Red
#define LOGGER_RESET           "\033[0m"      // Reset Color
```
To change color of each individual level, use `logger_level_color` providing the level and the ANSI code for the color. Use `NULL` to set to no colors.

If you want to quickly set all to `NULL`, simply use `logger_level_color_reset`.

While I used the term colors, technically you can put any strings you want, the `color` is actually what prefix the label, it also automatically apply `\033[0m` to reset back to normal state if not `NULL`. Meaning `color` as `level: ` results in `level: INFO\033[0m`.