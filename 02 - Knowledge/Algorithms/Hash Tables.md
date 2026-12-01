# Hash Tables

Uma tabela hash associa chaves a valores. Uma função hash ajuda a localizar a posição de armazenamento; colisões ocorrem quando chaves diferentes disputam uma posição. Map oferece busca e inserção eficientes em média, sem garantia universal de O(1).

## Busca de pares
```js
function findPairIndices(numbers, target) {
  const complements = new Map();
  for (let i = 0; i < numbers.length; i++) {
    if (complements.has(numbers[i])) return [complements.get(numbers[i]), i];
    complements.set(target - numbers[i], i);
  }
  return [];
}
```
Exemplo didático: consultar antes de inserir evita reutilizar o mesmo índice. O(n) esperado em tempo e O(n) auxiliar, contra O(n²) tempo e O(1) auxiliar dos dois laços. Escolher conforme entrada e memória. Colisões: aprofundamento pendente.

## Recuperação ativa
- Por que consultar antes de inserir?
- Quando dois laços podem ser aceitáveis?
- Por que Map não garante custo constante universal?
