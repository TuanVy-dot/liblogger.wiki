Liblogger provides the ability to customize log messages format with very simple syntax rules. 

The default log format is defined as
```C
#define DEFAULT_LOG_FORMAT "/[[REF]/]/[[LEVEL]/] - ([FILENAME]:[LINE])\n- [MSG]\n"
```
and can be use in place of the string format in `logger_create` or `logger_change_format`. If you want customization, here is how you can do it.
## Syntax
To customize log formats, simply put a string in `logger_create` or `logger_change_format` in the appropriate position and follow these rules.
- Types of members
  - `LITERAL`: Simply a string, print out exactly how they are defined. Every non-label is literal.
  - `LABEL`: Act as a placeholder for the dynamic values, enclose in brackets `[]` make one a label.
- Syntax rules
  - Every normal string is a literal
  - Everything enclosed by `[]` is a label
  - Escape brackets using `/` (/[, /]), `/` not next to `[` or `]` is simply literal, use double if you want it to be next to brackets. `//[` results in `/[`.

These are all defined labels:
- REF: Expands to the `ref` member of `LOGGER`
- LEVEL: Expands to the message's log level
- DATE: Expands to the current date
- TIME: Expands to the current time

/* DATE and TIME are dynamic, meaning they expand to the date and time right now! */
- FILENAME: Expands to the file name that uses
- LINE: Expands to the line numbers within that file
- MSG: The messages itself

Please note that ANSI escape sequences are required to be escape by `/` within formatting. Meaning `\033/[0m` instead of `\033[0m`.