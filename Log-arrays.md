Liblogger v2.1.0 allow you to log an array easily without making loops several times just for logging.

## Functions and macros

The function
```C
void __logger_log_array__(const char *fname, const int line, const LOGGER *logger, const log_level_t level, void *array, size_t element_size, size_t len, void (*print_element)(FILE *, void *), const char *msg, ...);
```
is the responsible for this purpose, it does a pretty straightforward task, print the message as usual, then for each element in the array, it call `print_element` with it along with FILE pointer `fp` it got from the `LOGGER`. And just like `__logger_msg__`, you would never call this function, instead, you call it via those macros for automatic filename and line number, also cast the correct function parameters for you.

```C
#define logger_array(logger, level, array, element_size, len, func, msg) \
__logger_log_array__(__FILE__, __LINE__, logger, level, array, element_size, len, \
(void (*)(FILE *, void *))func, msg)
#define logger_arrayf(logger, level, array, element_size, len, func, msg, ...) \
__logger_log_array__(__FILE__, __LINE__, logger, level, array, element_size, len, \
(void (*)(FILE *, void *))func, msg, __VA_ARGS__)
```

## Printers

The library give you some default printers for common format such as `%c`, `%d`, `%f`, `%s`, `%p` via the default printers:
```C
void __logger_print_ch__(FILE *f, char *pCh); /* print as ASCII char %c specifier */
void __logger_print_i__(FILE *f, int *pI); /* print using %d specifier */
void __logger_print_f__(FILE *f, double *pF); /* print using %f specifier (same as %lf) */
void __logger_print_str__(FILE *f, char **pS); /* print using %s specifier */
void __logger_print_ptr__(FILE *f, void **pPtr); /* print using %p specifiers */
```
Those are nothing but fprintf, and the name is really verbose with namespace to prevent name conflict, but you might use the following macros
```C
#define PRINT_C __logger_print_ch__
#define PRINT_D __logger_print_i__
#define PRINT_F __logger_print_f__
#define PRINT_S __logger_print_s__
#define PRINT_P __logger_print_ptr__
```
You might as well find yourself work with some custom types and want to print it yourself, to do that, you can create a function that accept 2 parameters, `FILE *` and a pointer of that type. For example a printer for `struct Person` would be like:
```C
void print_person(FILE *f, struct Person *pPerson) {
   fprintf(f, "\nName: %s\nAge: %d\n", pPerson -> name, pPerson -> age);
}
```
Then you can use it like any other built-in printer. The format might be a little ugly, but there is more to come!