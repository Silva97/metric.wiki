    METRIC_TEST(test_name);
    METRIC_TEST_FAIL(message);
    METRIC_TEST_OK(message);

Executa uma função de teste e imprime o status no final. Uma função de teste retorna o seu status, e os macros `METRIC_TeST_FAIL` e `METRIC_TEST_OK` podem ser usados para definir este status. A execução destes macros faz a função parar a execução.

Uma função de teste deve ter o tipo de retorno `test_t` e não ter parâmetros.

## Exemplo

```c
#include <stdio.h>
#include "metric.h"

test_t test_go_fail(void)
{
  volatile int x = 3;

  if (x < 5) {
    METRIC_TEST_FAIL("x é menor que 5");
  }

  METRIC_TEST_OK("x é o maior \\o/");
}

test_t test_go_success(void)
{
  volatile int x = 9;
  
  if (x < 5) {
    METRIC_TEST_FAIL("x é menor que 5");
  }

  METRIC_TEST_OK("x é o maior \\o/");
}

int main(void)
{
  METRIC_TEST(test_go_fail);
  METRIC_TEST(test_go_success);
  return 0;
}
```

Saída:

```
<TEST> tst.c:28: test_go_fail
[FAIL] x é menor que 5
<TEST> tst.c:29: test_go_success
[ OK ] x é o maior \\o/
```