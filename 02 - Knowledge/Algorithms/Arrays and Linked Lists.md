# Arrays e listas encadeadas

## Arrays

Em um array tradicional, os elementos ocupam posições contíguas na memória. O endereço de um elemento pode ser calculado diretamente a partir do índice, endereço inicial e tamanho do elemento.

- Acesso por índice: O(1).
- Busca por valor em array não ordenado: O(n) no pior caso.
- Inserção e remoção no início: O(n).
- Percurso completo: O(n).

## Arrays dinâmicos

Possuem tamanho e capacidade. Quando a capacidade é atingida, pode ser necessário alocar uma região maior de memória e copiar os elementos existentes.

Com crescimento geométrico da capacidade:
- Inserção ao final com espaço disponível: O(1).
- Inserção com realocação: O(n).
- Inserção ao final: O(1) amortizado.

O custo amortizado distribui o custo total de uma sequência de operações pela quantidade de operações, incluindo as mais caras. Não equivale à média probabilística dos casos.

## Listas encadeadas

Uma lista encadeada simples é composta por nós que armazenam um valor e uma referência para o próximo nó. A referência `head` aponta para o primeiro nó.

Para inserir no início:

```js
newNode.next = head;
head = newNode;
```

## Comparação

| Operação | Array dinâmico | Lista encadeada simples |
|---|---|---|
| Acesso por índice | O(1) | O(n) |
| Busca por valor | O(n) | O(n) |
| Inserção no início | O(n) | O(1) |
| Remoção no início | O(n) | O(1) |
| Inserção ao final | O(1) amortizado | O(1) com tail; O(n) sem tail |
| Percurso completo | O(n) | O(n) |

## Trade-offs

Arrays favorecem acesso por índice e geralmente possuem melhor localidade de cache. Listas encadeadas favorecem inserções e remoções quando as referências necessárias já são conhecidas, mas exigem memória adicional para armazenar referências.

A escolha deve considerar as operações predominantes do sistema.

## Aplicação no CineGraph

Um array é adequado ao catálogo inicial de filmes, pois predominam acesso por índice, percurso, renderização e inserção ocasional ao final.

```js
movies[500]; // acesso por índice: O(1)
movies.find(movie => movie.id === 500); // busca: O(n) no pior caso
```

## Particularidades do JavaScript

Arrays em JavaScript são objetos especializados. A representação interna e as estratégias de alocação dependem da engine. As complexidades estudadas representam modelos tradicionais, não garantias universais da especificação ECMAScript.

Fonte: Entendendo Algoritmos — leitura dirigida da Sprint 01, Dia 2.
