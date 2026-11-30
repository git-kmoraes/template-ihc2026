# Entrega 13 — Avaliação de IHC por inspeção heurística

**Data:** 29/11/2026
**Status:** ⬜ não iniciada  
**Responsabilidade:** 1 avaliação completa por integrante, sobre todas as telas/estados relevantes do projeto.

## Objetivo da atividade

Encontrar problemas de usabilidade por inspeção sistemática da interface com as **10 heurísticas de Nielsen**. Cada avaliador trabalha individualmente primeiro; depois a equipe consolida problemas duplicados e prioridades.

> **Parte de violações:** registre somente problemas reais. Não invente uma violação para “preencher” cada heurística. Para provar que todas foram exercitadas, use a **matriz de cobertura H1–H10**. Para heurísticas sem violação, a disciplina solicita um exemplo didático de boa prática.

## 1. Heurísticas adotadas

1. Visibilidade do status do sistema
2. Compatibilidade entre o sistema e o mundo real
3. Controle e liberdade do usuário
4. Consistência e padrões
5. Prevenção de erros
6. Reconhecimento em vez de memorização
7. Flexibilidade e eficiência de uso
8. Estética e design minimalista
9. Ajudar usuários a reconhecer, diagnosticar e recuperar-se de erros
10. Ajuda e documentação

## Cobertura especial para interfaces administrativas e analíticas

Quando existirem, não limite a avaliação às “telas principais”. Inspecione também:

- dashboard em estados normal, vazio e erro;
- filtros sem resultado e filtros combinados;
- relatórios e exportação;
- histórico/listas longas;
- formulários CRUD (criação, edição, exclusão, validação);
- alteração de perfil/permissão;
- confirmações de ações destrutivas;
- processamento/loading/progresso;
- falha e recuperação;
- comparação de resultados;
- mensagens de termos técnicos, métricas e recomendações;
- ajuda/documentação contextual.

Em TCCs técnicos, observe especialmente se a interface comunica o estado do processamento e traduz informações técnicas para o vocabulário do usuário escolhido.

## 2. Escopo da inspeção

| Item | Definição |
|---|---|
| Versão avaliada | Protótipo desenvolvido no Figma e documentado na Entrega 11, de 29/11/2026 |
| Telas/estados | F01 a F20 e tela inicial da funcionária, totalizando 21 telas |
| Fluxos | M01: Recuperação de uma mochila perdida, contemplando T01, T02 e T03 |
| Dispositivo/viewport | Interface de aplicativo móvel |
| Avaliadores | Karen Moraes |

A inspeção considera os fluxos de busca, registro, solicitação de recuperação, acompanhamento, análise de correspondências e devolução de objetos, incluindo estados alternativos de carregamento, erro, ausência de resultados e recuperação

## 3. Procedimento individual

Cada avaliador deve:

1. percorrer os fluxos/telas ao menos uma vez para familiarização;
2. inspecionar novamente aplicando sistematicamente H1–H10;
3. registrar cada problema com evidência e contexto;
4. atribuir severidade **depois de compreender bem o problema**, justificando a decisão;
5. não discutir achados com os demais antes de terminar a inspeção individual, quando o objetivo for preservar independência.

### Escala de severidade (0–4)

| Grau | Interpretação |
|---:|---|
| 0 | não é considerado problema de usabilidade |
| 1 | problema cosmético; corrigir se houver tempo |
| 2 | problema menor; baixa prioridade |
| 3 | problema maior; alta prioridade |
| 4 | catástrofe de usabilidade; correção imperativa antes de disponibilizar |

Ao justificar, considere **frequência, impacto e persistência** do problema no contexto real de uso.

---

## Avaliador A01 — {{nome}}

### 4. Matriz de cobertura das 10 heurísticas

| ID | Heurística | Aplicação no protótipo | Telas e tarefas | Contribuição para a usabilidade | Cobertura |
|---|---|---|---|---|---|
| H01 | Visibilidade do estado do sistema | Estados de carregamento, resultados, ausência de resultados, acompanhamento da solicitação e confirmação de ações. | T01: F03, F04, F11; T02: F14; T03: F18. | Permite compreender o estado atual do sistema e o resultado das ações realizadas. | Evidenciada |
| H02 | Correspondência entre o sistema e o mundo real | Utilização de termos familiares, como buscar item perdido, registrar item encontrado, solicitar recuperação e confirmar devolução. | T01, T02 e T03: F01, F07, F12 e F17. | Aproxima a linguagem da interface do contexto real de perda, localização e devolução de objetos. | Evidenciada |
| H03 | Controle e liberdade do usuário | Possibilidade de editar a busca, corrigir informações, retornar à comparação e continuar um preenchimento interrompido. | T01: F02, F04; T02: F12, F13, F20; T03: F16. | Permite revisar decisões e retornar a etapas anteriores sem concluir uma ação indesejada. | Parcial |
| H04 | Consistência e padrões | Organização da navegação em ações recorrentes, como buscar, registrar, retornar e confirmar. | T01, T02 e T03: navegação global e botões de ação. | Favorece a previsibilidade das interações e a transferência de aprendizado entre tarefas. | Parcial |
| H05 | Prevenção de erros | Revisão das informações antes do registro definitivo, comparação de itens e confirmação de propriedade e devolução. | T02: F13; T03: F15, F16 e F17. | Reduz a possibilidade de registros incorretos, associações indevidas e devoluções equivocadas. | Evidenciada |
| H06 | Reconhecimento em vez de memorização | Exibição das opções de navegação, filtros, resultados de busca, detalhes dos objetos e possíveis correspondências. | T01: F01, F02, F04 e F07; T02 e T03: F14, F15 e F16. | Reduz a carga cognitiva ao disponibilizar informações necessárias à tomada de decisão. | Evidenciada |
| H07 | Flexibilidade e eficiência de uso | Acesso direto às tarefas principais, utilização de filtros, consulta a solicitações e possibilidade de salvar rascunhos. | F01, F02, F11, F12, F19 e F20. | Reduz etapas desnecessárias e permite adequar a interação à disponibilidade e às necessidades do usuário. | Parcial |
| H08 | Design estético e minimalista | Organização das tarefas em telas dedicadas e apresentação progressiva das informações ao longo dos fluxos. | T01, T02 e T03. | Busca concentrar a atenção do usuário nas informações e ações relevantes para cada etapa. | Requer validação visual |
| H09 | Auxílio no reconhecimento, diagnóstico e recuperação de erros | Tratamento de conexão instável, opção de tentar novamente, ausência de resultados e possibilidade de editar os critérios de busca. | T01: estados alternativos de busca. | Oferece alternativas para recuperar a interação diante de falhas ou resultados insatisfatórios. | Evidenciada |
| H10 | Ajuda e documentação | Orientações contextuais durante a execução das tarefas e disponibilização de informações de apoio ao usuário. | T01, T02 e T03. | Auxilia a compreensão dos procedimentos e das ações necessárias à conclusão das tarefas. | Requer validação |


### 5. Declaração de violações

| ID | Heurística | Tela/estado | Problema observado | Evidência | Severidade | Justificativa da severidade | Recomendação |
|---|---|---|---|---|---:|---|---|
| V01 | H1 | {{F02}} | {{o que ocorre, em que ação e qual consequência}} | ![print](../assets/13_heuristica/v01.svg) | 3 | {{frequência/impacto/persistência}} | {{correção específica}} |

**Qualidade do relato:** o problema deve ser observável e localizado. Evite “interface confusa” sem dizer **o que**, **onde**, **quando** e **para quem**.

### 6. Boas práticas — heurísticas não violadas (atividade didática)

| Heurística sem violação | Exemplo no sistema | Evidência | Por que atende |
|---|---|---|---|
| {{H4}} | {{...}} | {{print}} | {{...}} |

> Repita a seção para A02, A03... um avaliador por integrante.

## 7. Consolidação da equipe

Problemas iguais ou muito semelhantes encontrados por avaliadores diferentes devem ser consolidados, preservando quem os encontrou.

| ID consolidado | Achados individuais | Heurística | Problema | Severidade final | Prioridade | Responsável pela correção |
|---|---|---|---|---:|---|---|
| HC01 | V01(A01), V04(A02) | H1 | {{...}} | {{...}} | alta | {{...}} |

## 8. Síntese e plano de melhoria

- Quantidade de problemas por heurística e severidade.
- Problemas críticos/graves que bloqueiam teste ou release.
- Padrões recorrentes entre telas.
- Correções que serão feitas antes/para a avaliação com usuários.

## Checklist

- [ ] Cada integrante fez uma inspeção completa e identificada.
- [ ] Todas as telas/estados relevantes foram examinados.
- [ ] Estados administrativos, filtros, relatórios, históricos, processamento e erros foram incluídos quando existentes.
- [ ] A inspeção avaliou a interface/protótipo, não o mérito técnico do algoritmo/modelo.
- [ ] H1–H10 aparecem na matriz de cobertura de cada avaliador.
- [ ] Parte de violações contém apenas violações, sem “forçar” exemplos.
- [ ] Todo problema tem print/localização e contexto.
- [ ] Severidade possui justificativa, não apenas número.
- [ ] Recomendação resolve a causa ou reduz o impacto.
- [ ] Achados duplicados foram consolidados ao final.
