## O que é?

Modularizar é quebrar um problema em pequenas partes, sendo que cada uma dessas partes será responsável pela realização de uma etapa do problema. Por exemplo, se seu problema é criar um robô que simule um ônibus, você pode dividir as partes da programação em movimentação, rota, identificação de pessoas, mecanismos para embarcar os passageiros, e entre diversos outros.

## Motivação

* Divisão fisica do código de acordo com sua função
* Códigos curtos e mais gerenciáveis 
* Facilita o entendimento do código
* Facilita a reutilização do código

## Arquivos Headers

O _header_ (arquivo “.h”) em si contém apenas as estruturas necessárias, os protótipos (declarações) das funções a serem implementadas no arquivo “.nxc” (ambos devem ter o mesmo nome) e as bibliotecas padrões.

Arquivo teste.h:

```c
#ifndef TEST_HEADER
#define TEST_HEADER

#define WORD "Hello World"

void say_hello(int times);

#endif
```

## Arquivos de Biblioteca

O arquivo “.nxc”, é onde de fato se implementam (define) as funções, inclui apenas o “.h” (com aspas, indicando que se trata de um arquivo localizado na mesma pasta) criado, que por sua vez incluirá as bibliotecas padrões.

Arquivo teste.nxc:

```c
#include "include/teste.h"

void say_hello(int times){
  for(int i = 0; i < times; i++){
    print(WORD);
  }
}
```

## Incluindo a Modularização

E no arquivo principal contendo a função main() inclui-se o “.nxc” criado, também utilizando aspas.

```c
#ifndef INCTEST
  #include "lib/test.nxc"
  #define INCTEST
#endif

int main(){
  say_hello(3);
}
```

## Observações