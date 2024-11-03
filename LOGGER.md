## LOGGER
`LOGGER` is the primary struct in this library, act as a container that for all local configurations for messages, multiple `LOGGER` can coexist and have their own unique different configurations.

`LOGGER` is the opaque type, meaning its members are not defined for you, the users. Internally, the implementation is called `LOGGER_IMP` and typedef-ed as `lgimp_t` within the source `logger.c`, to encapsulate it with the users. The implementation is as follow:
```C
struct LOGGER_IMP {
    const char *ref; // the name it should appear as
    const FILE *file; // destination file
    const Node *format; // printing format
    unsigned char level; // lowest level to be print
};
```

## LOGGER creation and removal
Creating a `LOGGER` is straightforward, the function `logger_create` return a `LOGGER *` and `logger_remove` free everything that you don't have access to, such as `format` and the struct itself, the signatures are:
```C
LOGGER *logger_create(const char *ref, const FILE *file, const char *format, const log_level_t level);
void logger_remove(LOGGER *logger);
```
More technically, `logger_create` will allocate memory, assign what provided as initial value. Note that it can return `NULL` because of allocation failure.

When a `LOGGER` is no longer needed, `logger_remove` must be call to free every memory allocated with it. Internally, `logger_remove` call the function `linked_list_free` within the linked list implementation and the struct itself.

## Reassignments of values
If you want to change the configuration of a `LOGGER`, simply call those functions.
```C
void logger_change_file(LOGGER *logger, const FILE *file);
void logger_change_format(LOGGER *logger, const char *format);
void logger_change_level(LOGGER *logger, const int level);
void logger_change_ref(LOGGER *logger, const char *ref);
void logger_change_rffl(LOGGER *logger, const char *ref, const FILE *file, const char *format, const int level);
```
They are straightforward what they do, and pasting `NULL` for pointers or `-1` for integers will simply do nothing, give you the ability to keep something unchanged when using `logger_change_rffl`.