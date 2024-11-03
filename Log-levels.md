## Log levels
Log levels categorize the severity of log messages, allowing developers to filter and manage logged information effectively.

liblogger provides different log levels as follow
```C
enum LOGLEVEL {
    TRACE, DEBUG, INFO, WARNING, ERROR, FATAL, OFF
};
```
Levels of messages that are less than the level of a logger will not get print.