# Metodologia
## Ciclo experimental
Problema inicial → estudo curto → recuperação sem consulta → implementação → feedback → registro. Testar blocos de 25–50 minutos, ajustando à atenção e energia.

## Rotina proposta (8h)
90 min algoritmos; 90 min formação principal; 60 min leitura ativa; 90 min projeto; 60 min System Design; 30 min revisão; 60 min carreira. Intervalos fora da carga. Um dia semanal de descanso.

## Retenção
Revisões nos dias 1, 3, 7, 14 e 30 após estudo, ajustadas pelo desempenho. Resolver variações inéditas antes de consultar material.

## Escala de domínio
0 desconhecido; 1 reconhecimento; 2 explicação; 3 aplicação familiar; 4 transferência inédita; 5 análise de trade-offs e depuração. Registrar evidência, não apenas nota.

Se a sonolência persistir, reduzir blocos e investigar causas com profissional de saúde quando necessário. Não compensar com privação de sono.

## Retrospectiva diária e melhoria contínua
Aprovada pelo aluno em 2026-11-26. Ao encerrar cada dia de formação, realizar uma retrospectiva breve, baseada em evidências, incluindo:

| Dimensão | Pergunta de avaliação |
|---|---|
| Aprendizado | Quais competências evoluíram e quais permanecem frágeis? |
| Didática da IA | As explicações, exemplos e exercícios foram claros, relevantes e eficientes? |
| Gestão do tempo | Os blocos foram respeitados? Houve repetição ou desvio desnecessário? |
| Autonomia | O que foi produzido independentemente e o que exigiu orientação? |
| Retenção | O que foi recuperado sem consulta em revisões posteriores? |

Solicitar feedback do aluno sem presumir sua opinião. Registrar no fechamento diário evidências, problemas, ações concretas, responsável e critério de verificação. Na próxima retrospectiva, verificar os efeitos dos ajustes anteriores e manter, adaptar ou abandonar cada ação conforme evidências. Atualizar CURRENT_STATE com a próxima ação. Ajustes didáticos dentro do plano aprovado podem ser aplicados e registrados; mudanças de escopo, ordem, carga ou critérios exigem aprovação explícita. Não inventar resultados, feedback ou tempos. Não transformar retrospectiva em burocracia.

### Ações iniciais — Dia 2
- IA: dividir blocos longos em sessões de 25–50 min; verificar duração registrada e feedback do aluno.
- IA: reduzir repetição sem propósito, exigir justificativas e priorizar implementação a partir de arquivo vazio; verificar evidências de autonomia e transferência.
- IA: respeitar o escopo de System Design e indicar leituras específicas antes da prática; verificar aderência ao Sprint 01 e confirmação de leitura.
- IA: priorizar fontes oficiais de vagas e evitar agregadores pagos; verificar disponibilidade antes de recomendar e registrar candidaturas confirmadas.
- Aluno: comunicar dúvidas, repetições percebidas e falta de clareza quando ocorrerem; feedback é voluntário e não deve ser presumido.

## Autonomia e ensino arquitetural — revisão aprovada em 2026-11-26
System Design parte de familiaridade inicial baixa declarada pelo aluno; não inferir domínio de backend/infraestrutura pela senioridade frontend. Ensinar conceitos e demonstrar diagramas antes de cobrar aplicação. Avaliações apenas sobre pré-requisitos ensinados, com casos inéditos e progressão; não transformar aula em bateria de perguntas. Registrar assistência separadamente da escala de domínio: A0 demonstração; A1 orientação/exemplos; A2 pistas sem solução; A3 pesquisa/documentação independente; A4 implementação integral sem IA. Em avaliações independentes permitir documentação, debugger, testes e ferramentas tradicionais, sem assistência generativa. Incluir code review, debugging, explicação a outros devs e defesa de escolhas. Revisar carga e prioridades diariamente sem alterar escopo material sem aprovação. Não contabilizar auditoria como estudo.

## Qualidade de código e rubrica — aprovada em 2026-11-27
Correção funcional 25%; qualidade de código 25%; autonomia 20%; compreensão técnica 15%; transferência de conhecimento 10%; depuração 5%. Aprovação >=80% e nenhuma lacuna crítica; diagnósticos sem aprovação/reprovação. Aplicar prospectivamente a partir da prática do Dia 2, sem recalcular notas anteriores.
Avaliar nomenclatura semântica, legibilidade, simplicidade, responsabilidade, imutabilidade quando pertinente, idiomatismo, manutenção, robustez conforme requisitos, testabilidade, performance e comentários úteis. SOLID, DRY, KISS e YAGNI conforme contexto, sem exigir abstrações desnecessárias. Evitar dupla penalização pelo mesmo problema. Distinguir evidência de execução de inspeção estática e preferências de estilo de problemas objetivos.
Code review: crítico (bugs, vulnerabilidades, violações de requisitos); importante (design, legibilidade, manutenção); melhoria (simplificação e boas práticas); nitpick (preferência ou detalhe menor). Incluir exercícios de revisão de código alheio e defesa de decisões conforme progressão curricular.

## Ciclo de prática — aprovado em 2026-11-30
Resolver → Validar → Refatorar → Comparar. Após tentativa autônoma, verificar requisitos e casos extremos, simplificar e comparar alternativas com trade-offs. Não antecipar soluções, não confundir concisão com qualidade e não alterar carga, escopo ou rubrica vigente. Revisitar código antigo para medir evolução. Incluir módulo guiado de testes conforme progressão curricular.

## Checklist obrigatório de encerramento — aprovado em 2026-12-01
- Retrospectiva e auditoria pedagógica.
- Registrar sessões individuais conforme Template - Session, sem duplicar minutos; explicitar incertezas e excluir auditoria quando mensurada separadamente.
- Atualizar notas técnicas e índices do Obsidian com exemplos, lacunas e recuperação ativa.
- Atualizar revisões espaçadas e evidências de avaliação.
- Conferir dados que alimentam o dashboard e aderência ao currículo.
- Atualizar CURRENT_STATE e realizar commits granulares no GitHub.
- Distinguir confirmação remota de sincronização local; não declarar sincronização sem evidência.

## Equilíbrio entre retenção e progressão — aprovado em 2026-12-01
Usar como referência flexível 20% de revisão e retenção, 40% de conteúdo novo e 40% de aplicação prática, sem alterar carga, currículo, projetos ou rubrica. Em 4h líquidas, referência de 48/96/96 minutos. Conteúdo dominado segue para revisão espaçada; corrigir lacunas específicas sem reiniciar assuntos; registrar dificuldades persistentes e retomar depois, salvo quando bloquearem pré-requisitos. Integrar revisão aos projetos. Manter Resolver → Validar → Refatorar → Comparar, sem forçar refatorações desnecessárias. Avaliar na retrospectiva se houve progressão suficiente e retenção demonstrada; ajustar a distribuição conforme evidências.
