    METRIC_CALL(times, function, args...)

Este macro chama uma função repetidas vezes e mede todo o tempo que levou para executar. Conforme o exemplo:

```c
#include <stdio.h>
#include "metric.h"

void example(char *msg, int n)
{
  sprintf(msg, "|%d|", n);
}

int main(void)
{
  char test[64];
  METRIC_CALL(10000, example, test, 456);
  return 0;
}
```

Saída:

```
<BENCH> tst.c: example(test, 456) x 10000
        2292 clocks, 0.00229000 secs
```