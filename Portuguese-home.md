Esta é a documentação do metric, um conjunto de macros para fazer testes unitários (_unit tests_) e testes de performance (_benchmarks_) na linguagem C.
Estes macros foram testados no C99 e funcionam adequadamente, eu não tenho nenhuma intenção de fazê-lo compatível com o C90 (embora seja realmente muito simples fazer isso, caso você precise).

No momento da inclusão do cabeçalho `metric.h`, os seguintes macros são verificados:

* Se NDEBUG estiver definido, todos os macros são definidos para expandir para nada.
* Se ANSI_COLORS estiver definido, os macros usarão _ANSI escapes_ para colorir a saída.

## Testando a performance do código

Se você precisa medir a performance de uma rotina ou parte do código, estes macros serão úteis para você. Eles medem o _clock_ do processador e o tempo em segundos que passou desde o ponto em que a medição começou.

* [[METRIC_CALL|[Portuguese]-METRIC_CALL]] (times, funcname, ...) -- Chama uma função a repetindo *n* vezes.
* [[METRIC_START|[Portuguese]-METRIC_START]] () -- Começa um novo bloco para medição.
* [[METRIC_STOP|[Portuguese]-METRIC_START]] (name) -- Para a medição e mostra os resultados.

## Macros úteis
Alguns macros úteis foram criados para qualquer outro uso.

* [[METRIC_LOG|[Portuguese]-METRIC_LOG]] (format, ...) -- Mostra uma mensagem de _log_.
* [[METRIC_LOG_ARRAY|[Portuguese]-METRIC_LOG]] (mask, array, length) -- Exibe o conteúdo da _array_.

## Macros de testes unitários

A libc tem o cabeçalho `<assert.h>` e ele tem o macro `assert`, mas isso é muito simples para fazer testes unitários.

* [[METRIC_TEST|[Portuguese]-METRIC_TEST]] (test_name) -- Executa uma função de teste.
* [[METRIC_TEST_END|[Portuguese]-METRIC_TEST]] () -- Exibe o status de falhas e sucessos.
* [[METRIC_TEST_FAIL|[Portuguese]-METRIC_TEST]] (message) -- Dentro de uma função de teste, a finaliza com o _status_ de falha.
* [[METRIC_TEST_OK|[Portuguese]-METRIC_TEST]] (message) -- Como o de cima, porém com o _status_ de sucesso.
* [[METRIC_ASSERT|[Portuguese]-METRIC_ASSERT]] (expression) -- Falha a função de teste se a expressão for falsa.
* [[METRIC_ASSERT_ARRAY|[Portuguese]-METRIC_ASSERT]] (array1, array2, size) -- Falha se as _arrays_ não forem iguais.
* [[METRIC_ASSERT_STRING|[Portuguese]-METRIC_ASSERT]] (string1, string2) -- Falha se as _strings_ não forem iguais.

> O cabeçalho `metric.h` define o tipo `test_t` que deve ser usado como o tipo de retorno de uma função de teste. As variáveis globais _static_ `metric_count_tests_fail` e `metric_count_tests_ok` podem ser usadas para ler o número de tests que falharam e foram bem-sucedidos, respectivamente.

Qualquer macro de _assert_ só pode ser usado dentro de uma função de teste. O protótipo de uma função de teste é:

```c
test_t test_name(void);
```