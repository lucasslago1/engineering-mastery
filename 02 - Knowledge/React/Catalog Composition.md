# Composição de catálogo

MovieList recebe título e filmes; App decide quais subconjuntos exibir. Não duplicar filtros no filho. Keys estáveis identificam itens entre renderizações; índices podem associar estado ao item errado quando a ordem muda.

```js
const highRatedMovies = movies.filter(movie => movie.rating >= 8).sort((a, b) => b.rating - a.rating);
const freeMovies = movies.filter(movie => !movie.isPremium);
```
filter cria novo array superficial; sort modifica o array em que é chamado. Filtrar antes de ordenar reduz a quantidade a ordenar. Objetos internos continuam compartilhados.

## CatalogSummary
Contar premium/gratuitos e somar notas em um laço: O(n) tempo, O(1) espaço auxiliar. Calcular média depois do laço; proteger array vazio; manter média numérica e formatar na apresentação com toFixed(2), que retorna string. Média do catálogo estudado: 8.20. Evitar key em seção que não é item de lista.

## Recuperação ativa
- Por que calcular média fora do laço?
- Qual o risco de ordenar diretamente uma prop?
- Como tratar catálogo vazio e manter tipos consistentes?
