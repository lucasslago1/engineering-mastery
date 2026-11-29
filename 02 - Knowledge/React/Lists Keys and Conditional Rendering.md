# Lists, Keys and Conditional Rendering

## Listas e dados derivados

`filter()` seleciona elementos; `map()` transforma elementos em JSX. O contador deve representar a coleção filtrada.

```jsx
const highRatedMovies = movies.filter(movie => movie.rating >= 8);
const cards = highRatedMovies.map(movie => (
  <MovieCard key={movie.id} title={movie.title} year={movie.year}
    rating={movie.rating} isPremium={movie.isPremium} />
));
```

## Identidade

Keys devem ser únicas entre irmãos e estáveis entre renderizações. Usar índices em listas mutáveis pode associar o estado de um componente ao filme errado após inserção, remoção ou reordenação. Prefira IDs persistentes. `key` não é uma prop comum recebida pelo componente.

## Responsabilidades

App importa e filtra dados, conta resultados e trata o estado vazio. MovieCard recebe props de um único filme e apresenta seus dados. Isso permite reutilização em favoritos e recomendações.

```jsx
<div>{highRatedMovies.length === 0 ? <p>Nenhum filme encontrado</p> : cards}</div>
```

## Erros observados

- Operador vírgula retorna a última expressão; não agrupa elementos JSX.
- `> 8` exclui a fronteira 8; o requisito pede `>= 8`.
- `isPremiun` não corresponde a `isPremium`; a prop ausente fica undefined. TypeScript com props tipadas pode detectar esse erro.
- Contagem fora do map evita repetição.

## Validação

Catálogo original: filtro >= 8 retorna cinco filmes (três premium e dois gratuitos); >= 7 retorna oito; >= 9 retorna zero. Testar também nota exatamente 8.

## Registro — 29/11/2026

Exercício CineGraph aceito pedagogicamente, condicionado à correção da prop. Correção final não confirmada; testes manuais dispensados pelo aluno, execução não validada. Renderização condicional resolvida com uma dica. Reforçar validação de requisitos e valores de fronteira na retrospectiva.

Fonte: [React — Rendering Lists](https://pt-br.react.dev/learn/rendering-lists).
