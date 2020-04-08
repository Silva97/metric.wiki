    METRIC_LOG(format, ...);

Este macro internamente usa a função `printf()` para imprimir uma mensagem de _log_. O uso é idêntico ao da função. Você deve passar no mínimo dois argumentos para este macro.

## Exemplo
```c
#include <stdio.h>
#include "metric.h"

int main(void)
{
  METRIC_LOG("%s\n", "Apenas um exemplo...");
  return 0;
}
```

Saída:

```
<LOG> Apenas um exemplo...
```