This is the metric's documentation, a set of macros to make unit-tests and benchmarks in C language.
These macros have been tested at C99 and work properly, I have not intended to make it compatible with C90 (but it's is really simple to do it, if you need).

At the inclusion of the header `metric.h`, the following macros have the definition verified:

* If NDEBUG is defined, all macros are defined to expand to nothing.
* If ANSI_COLORS is defined, the macros use ANSI escape to coloring the output.

## Benchmarking code

If you need to measure the performance of a routine or part of the code, these macros will be useful for you. It measures the processor's clocks and the time in seconds that has elapsed since the measurement started.

* [[METRIC_CALL|en-metric_call]] (times, funcname, ...) -- Call a function repeating it *n* times.
* [[METRIC_START|en-metric_start]] () -- Start a new block to measure.
* [[METRIC_STOP|en-metric_start]] (name) -- Stop the measurement and show the results.

## Useful macros
Some useful macros were created to any other usage.

* [[METRIC_LOG|en-metric_log]] (format, ...) -- Display a log message.

## Unit tests' macros
The libc have the `<assert.h>` header file and this has the `assert` function-like macro, but it is too simple to do unit tests.

* [[METRIC_TEST|en-metric_test]] (test_name) -- Run a test function.
* [[METRIC_TEST_FAIL|en-metric_test]] (message) -- Inside a test function, stop it with the fail status.
* [[METRIC_TEST_OK|en-metric_test]] (message) -- Like above, but with success status.
* [[METRIC_ASSERT|en-metric_assert]] (expression) -- Fail the test function if the expression is false.
* [[METRIC_ASSERT_ARRAY|en-metric_assert]] (array1, array2, size) -- Fail if the arrays are not equal.
* [[METRIC_ASSERT_STRING|en-metric_assert]] (string1, string2) -- Fail if the strings are not equal.

> The `metric.h` header define the type `test_t` that should be used as the return type of a test function.

Any assert macro can only be used inside a test function. The prototype of a test function is:

    test_t test_name(void);