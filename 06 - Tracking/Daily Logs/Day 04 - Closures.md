# Closures — Dia 04 (2026-12-01)

## Conceito
Uma closure é uma função associada ao ambiente léxico em que foi criada. Ela mantém acesso às variáveis desse ambiente mesmo após a função externa retornar. Cada chamada da função externa cria um ambiente independente.

Funções são valores: uma variável pode armazenar uma função retornada por outra função. A assinatura pertence à função armazenada.

```js
function createDiscountCalculator(discount) {
  return function (price) {
    return price * (1 - discount);
  };
}
const premium = createDiscountCalculator(0.2);
const standard = createDiscountCalculator(0.1);
premium(100); // 80
standard(100); // 90
premium(200); // 160
```

## Exercício validado pelo aluno
```js
function createCounter() {
  let count = 0;
  return function () {
    return (count += 1);
  };
}
const counterA = createCounter();
const counterB = createCounter();
console.log(counterA()); // 1
console.log(counterA()); // 2
console.log(counterB()); // 1
console.log(counterA()); // 3
console.log(counterB()); // 2
```
`count` é inicializado uma vez por chamada de `createCounter`, não por chamada do contador retornado. A closure mantém acesso à variável, não apenas a uma fotografia do valor inicial.

## Erro e debugging
A primeira tentativa retornava `count + 1`, um número, causando TypeError ao chamar `counterA()`. Inspecionar o valor retornado e `typeof` ajuda a distinguir função de resultado de cálculo. Após orientação, o aluno retornou uma função que incrementa o estado e confirmou todas as saídas.

## Avaliação formativa
Correção, qualidade e encapsulamento: 5/5; autonomia: 3/5 (orientação necessária). Compreensão demonstrada, retenção e aplicação independente ainda pendentes. Revisitar com exercício novo, sem pistas, na revisão espaçada.

## Aplicações
Encapsulamento, funções configuráveis, callbacks e captura de variáveis em React. Closures podem compartilhar estado quando capturam o mesmo ambiente; chamadas distintas da fábrica acima não compartilham `count`.
