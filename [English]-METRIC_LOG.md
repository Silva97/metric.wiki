    METRIC_LOG(format, ...);

This internally use `printf()` function to print a log message. The usage is the same as the function. You should pass a minimum of 2 arguments to this macro.

## Example
```c
#include <stdio.h>
#include "metric.h"

int main(void)
{
  METRIC_LOG("%s\n", "Just a example...");
  return 0;
}
```

Output:

```
<LOG> Just a example...
```