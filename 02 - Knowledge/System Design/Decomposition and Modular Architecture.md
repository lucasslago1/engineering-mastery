# Decomposição e arquitetura modular

## Conceitos
- Separação de responsabilidades: dividir o sistema por propósitos distintos.
- Encapsulamento: esconder implementação e expor contratos públicos.
- Coesão: agrupar responsabilidades relacionadas.
- Acoplamento: controlar dependências; contratos não eliminam dependências lógicas.
- Inversão de dependência: depender de abstrações; injeção é um mecanismo possível.
- Camadas: apresentação, aplicação, domínio e infraestrutura; direção das dependências varia conforme a arquitetura.
- Decomposição lógica: módulos em uma aplicação. Física: componentes implantados separadamente.
- Orquestração: coordenar operações delegando regras aos módulos responsáveis.

## CineGraph — HLD didático
```mermaid
flowchart TD
 U[Usuário] --> F[React]
 F <-->|HTTP JSON| B[Backend modular]
 B <-->|SQL| D[(PostgreSQL)]
```
Módulos: Auth, Users, Movies, Favorites, Ratings, Recommendations. Recommendations consome contratos públicos de Favorites e Ratings. PostgreSQL é hipótese, não decisão definitiva.

Favoritos: frontend evita cliques repetidos; backend aplica regras e trata conflitos; banco garante unicidade com UNIQUE (user_id, movie_id). Consultar antes de inserir não basta sob concorrência.

## E-commerce
Users: perfis; Auth: identidade e sessões; Catalog: produtos e pesquisa; Cart: intenção de compra; Orders: ciclo de vida do pedido; Payments: cobranças e estornos; Inventory: disponibilidade e reservas; Shipping: entrega e rastreamento.

```mermaid
sequenceDiagram
 participant F as Frontend
 participant O as Orders
 participant C as Cart
 participant I as Inventory
 participant P as Payments
 participant S as Shipping
 F->>O: Finalizar compra
 O->>C: Recuperar itens
 C-->>O: Itens e quantidades
 O->>I: Reservar estoque
 alt Estoque indisponível
 I-->>O: Indisponível
 O-->>F: Conflito
 else Reserva bem-sucedida
 I-->>O: Reservado
 Note over O: Registrar pedido pendente
 O->>P: Solicitar pagamento
 alt Confirmado
 P-->>O: Confirmado
 O->>I: Efetivar reserva
 O->>S: Solicitar entrega
 O-->>F: Sucesso
 else Recusado
 P-->>O: Recusado
 O->>I: Liberar reserva
 O-->>F: Pagamento recusado
 else Pendente
 P-->>O: Pendente
 O-->>F: Aguardando confirmação
 end
 end
```
Modelo introdutório, não especificação de produção: faltam recuperação de falhas, expiração, idempotência e tratamento de confirmações tardias. Reserva de todos os itens deve preservar integridade.

## Avaliação — 29/11/2026, D2 bloco 05
| Competência | Nível |
|---|---|
| Separação de responsabilidades | 4/5 |
| Encapsulamento | 4/5 |
| Coesão e acoplamento | 4/5 |
| Decomposição | 4/5 |
| Níveis de abstração | 3/5 |
| Orquestração | 4/5 |
| Modelagem de fluxos | 3/5 |
| Antecipação de falhas | 2/5 |

Identificou oito módulos autonomamente. Após orientação, identificou Orders como coordenador e descreveu sucesso e indisponibilidade. Lacunas: confundir responsabilidade com implementação, omitir recuperação do carrinho, reserva de estoque e estados de pagamento. Revisar fluxos alternativos e níveis de abstração. Avaliação introdutória, não certificação de domínio.

## Referência
[Microsoft — Princípios de arquitetura](https://learn.microsoft.com/pt-br/dotnet/architecture/modern-web-apps-azure/architectural-principles)
