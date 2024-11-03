# Liblogger Home Page

Welcome to liblogger's wiki! Here, you can learn about how to use the liblogger library.

## What is liblogger?
liblogger is a lightweight and ease of use logging library that is configurable and flexible, however, it come with a cost of efficiency and threads safety which is not implemented.

## What in liblogger?

Key features:
1. Lightweight Logging: Designed to enhance the standard printf functionality with more structured logging capabilities.


2. Dynamic Formatting: Supports dynamic formatting using keywords (e.g., REF, LEVEL, FILENAME, LINE, DATE, TIME, MSG) to customize log messages with dynamic infomations.


3. Custom Log Levels: Offers multiple [[log levels|Log levels]] (TRACE, DEBUG, INFO, WARNING, ERROR, FATAL) to filter log messages based on importance.


4. ANSI Color Support: Allows ANSI escape codes for colored output in log messages, improving readability. Users can define custom colors for different log levels.


5. Automatic Context Information: Automatically includes the file name and line number in log messages using macros, enhancing debugging.


6. Memory Management: Provides functions to [[create|LOGGER#LOGGER creation and removal]] and [[remove loggers|LOGGER#LOGGER creation and removal]], with explicit memory management to avoid leaks.


7. Flexible Logger Configuration: Users can change the [[logger's format, file, reference, and log level|LOGGER#Reassignments of values]] dynamically through dedicated functions.


8. Convenient Macros: Offers convenient logging macros (logger_trace, logger_debug, logger_info, etc.) for quick logging without needing to specify parameters repeatedly.


9. [[Global Color Settings|Coloring]]: Color settings for log levels can be adjusted globally, affecting all loggers consistently.


10. No Multi-threading Safety: Simplicity comes at the cost of thread safety; the library is not designed for concurrent access.


11. Default Log [[Format|Formatting]]: Includes a default log format, which can be overridden by user-defined formats to meet specific requirements.