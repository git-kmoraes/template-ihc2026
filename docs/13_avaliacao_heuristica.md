# Entrega 13 — Avaliação de IHC por inspeção heurística

**Data:** 29/11/2026
**Status:** parcialmente concluido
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
| Versão avaliada | Protótipo desenvolvido no Figma|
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

## Avaliador A01 — Karen Moraes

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
| H08 | Design estético e minimalista | Organização das tarefas em telas dedicadas e apresentação progressiva das informações ao longo dos fluxos. | T01, T02 e T03. | Busca concentrar a atenção do usuário nas informações e ações relevantes para cada etapa. | Parcial — violação V01 identificada |
| H09 | Auxílio no reconhecimento, diagnóstico e recuperação de erros | Tratamento de conexão instável, opção de tentar novamente, ausência de resultados e possibilidade de editar os critérios de busca. | T01: estados alternativos de busca. | Oferece alternativas para recuperar a interação diante de falhas ou resultados insatisfatórios. | Evidenciada |
| H10 | Ajuda e documentação | Orientações contextuais durante a execução das tarefas e disponibilização de informações de apoio ao usuário. | T01, T02 e T03. | Auxilia a compreensão dos procedimentos e das ações necessárias à conclusão das tarefas. | Requer validação |


### 5. Declaração de violações

| ID | Heurística | Tela/estado | Problema observado | Evidência | Severidade | Justificativa da severidade | Recomendação |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | H8 — Estética e design minimalista | F01 e início da funcionária | O texto “opções do protótipo de papel” faz referência ao trabalho acadêmico, e não ao contexto de uso do aplicativo | [F01](../assets/11_figma/F01_inicio_revisada.png) e [início da funcionária](../assets/11_figma/inicio_funcionaria.png) | 1 | Prejudica a naturalidade da interface, mas não interfere na execução das tarefas | Substituir por “Escolha o que deseja fazer” |
| V02 | H1 — Visibilidade do estado do sistema | F03 — Carregamento da busca | A tela apresenta avisos sobre instabilidade na conexão durante o carregamento normal, mesmo sem ocorrência de erro | [F03](../assets/11_figma/F03_carregando.png) | 2 | Pode levar o usuário a interpretar o carregamento como uma falha, embora a busca continue normalmente | Exibir avisos de instabilidade somente em situações de falha ou demora excepcional |
| V03 | H1 — Visibilidade do estado do sistema | F05 → F11 — Salvar busca | A opção “Salvar busca e acompanhar” direciona o usuário para um pedido de complemento sem confirmar o salvamento da busca ou explicar sua associação ao pedido AP-2026-118 | [F05](../assets/11_figma/F05_sem_resultados.png) e [F11](../assets/11_figma/F11_status_complemento.png) | 2 | O usuário precisa deduzir o resultado da ação realizada | Confirmar o salvamento, informar o código da solicitação e indicar onde acompanhá-la |
| V04 | H6 — Reconhecimento em vez de memorização | F15 — Análise de correspondência | Os cartões dos relatos são clicáveis, mas não apresentam indicação visual de que permitem acessar a comparação | [F15](../assets/11_figma/F15_fila_t03.png) e [F16](../assets/11_figma/F16_comparacao_t03.png) | 2 | Dificulta a identificação da próxima ação e pode atrasar o início da comparação | Incluir a ação “Comparar relatos” ou outro indicador visual de navegação |
| V05 | H5 — Prevenção de erros | F16 — Comparação dos relatos | A confirmação de propriedade está disponível mesmo com um sinal pendente de verificação, sem opção para solicitar informações complementares | [F16](../assets/11_figma/F16_comparacao_t03.png) e [F17](../assets/11_figma/F17_confirmar_devolucao.png) | 3 | Pode resultar na confirmação incorreta da propriedade e na devolução do item à pessoa errada | Impedir a confirmação enquanto houver pendências e disponibilizar a opção “Solicitar complemento” |
| V06 | H5 — Prevenção de erros | F17 — Conclusão da devolução | É possível confirmar a devolução sem identificar o responsável institucional pela entrega | [F17](../assets/11_figma/F17_confirmar_devolucao.png) e [F18](../assets/11_figma/F18_fim_t03.png) | 3 | Compromete a segurança e a rastreabilidade da devolução | Exigir a identificação do responsável institucional antes de permitir a confirmação |
| V07 | H1 — Visibilidade do estado do sistema | F13 e F14 — Encaminhamento do item | O registro é apresentado como concluído, embora o local de guarda e o responsável pelo recebimento ainda estejam indefinidos | [F13](../assets/11_figma/F13_revisao_t02.png) e [F14](../assets/11_figma/F14_sucesso_t02.png) | 3 | O usuário conclui o registro, mas não recebe as informações necessárias para encaminhar o item encontrado | Informar o local e o responsável pelo recebimento ou diferenciar o registro concluído do encaminhamento pendente |
| V08 | H4 — Consistência e padrões | F19 — Histórico | O histórico apresenta o caso AP-024 com o status “Possível correspondência”, enquanto as telas de origem apresentam o pedido AP-2026-118, inclusive após a conclusão da devolução | [F11](../assets/11_figma/F11_status_complemento.png), [F18](../assets/11_figma/F18_fim_t03.png) e [F19](../assets/11_figma/F19_historico.png) | 3 | A divergência entre os identificadores e os estados dos pedidos compromete a confiabilidade das informações | Apresentar o histórico correspondente ao pedido consultado, mantendo seu identificador e status atualizados |
| V09 | H3 — Controle e liberdade do usuário | F20 — Rascunho salvo | O botão “Continuar preenchendo” não responde, impedindo a retomada do formulário após o salvamento do rascunho | [F20](../assets/11_figma/F20_rascunho.png) e [F12](../assets/11_figma/F12_registrar.png) | 3 | Impede a continuidade da tarefa pelo caminho previsto e pode levar ao abandono do registro | Permitir o retorno à F12 com os dados preenchidos e disponibilizar o rascunho em “Minhas solicitações” |

**Qualidade do relato:** o problema deve ser observável e localizado. Evite “interface confusa” sem dizer **o que**, **onde**, **quando** e **para quem**.

### 6. Boas práticas — heurísticas não violadas (atividade didática)

| Heurística sem violação registrada | Exemplo no sistema | Evidência | Por que atende |
|---|---|---|---|
| H2 — Correspondência entre o sistema e o mundo real | Uso de expressões como “Buscar item perdido”, “Registrar item encontrado” e “Confirmar devolução” | F01, F12 e F17 | Utiliza uma linguagem familiar ao usuário e adequada ao contexto de perda e recuperação de objetos |
| H7 — Flexibilidade e eficiência de uso | Acesso direto às principais tarefas pela tela inicial e utilização de filtros na busca | F01 e F02 | Facilita o acesso às funcionalidades e permite direcionar a busca conforme a necessidade do usuário |
| H9 — Reconhecimento, diagnóstico e recuperação de erros | Disponibilização da opção “Tentar novamente” após falha de conexão | F06 | Permite recuperar a operação após uma falha |


## 7. Consolidação da equipe

Problemas iguais ou muito semelhantes encontrados por avaliadores diferentes devem ser consolidados, preservando quem os encontrou.

| ID consolidado | Achados individuais | Heurística | Problema | Severidade final | Prioridade | Responsável pela correção |
|---|---|---|---|---:|---|---|
| HC01 | V05 (A01) | H5 | Confirmação de propriedade com pendência de verificação | 3 | Alta | A definir |
| HC02 | V06 (A01) | H5 | Confirmação da devolução sem identificação do responsável institucional | 3 | Alta | A definir |
| HC03 | V07 (A01) | H1 | Registro concluído sem definição do local de guarda e do responsável pelo recebimento | 3 | Alta | A definir |
| HC04 | V08 (A01) | H4 | Divergência entre os dados do histórico e os dados da solicitação consultada | 3 | Alta | A definir |
| HC05 | V09 (A01) | H3 | Impossibilidade de retomar o preenchimento do rascunho salvo | 3 | Alta | A definir |
| HC06 | V02 (A01) | H1 | Exibição de aviso de conexão instável durante o carregamento normal | 2 | Baixa | A definir |
| HC07 | V03 (A01) | H1 | Ausência de confirmação do salvamento da busca | 2 | Baixa | A definir |
| HC08 | V04 (A01) | H6 | Ausência de indicação visual de interação nos cartões de relatos | 2 | Baixa | A definir |
| HC09 | V01 (A01) | H8 | Uso de linguagem acadêmica nas telas iniciais do aplicativo | 1 | Baixa | A definir |

A consolidação preliminar reúne nove problemas de usabilidade, sendo cinco de severidade 3, três de severidade 2 e um de severidade 1

## 8. Síntese e plano de melhoria

### Distribuição dos problemas por heurística e severidade

| Heurística | Severidade 1 | Severidade 2 | Severidade 3 | Severidade 4 | Total |
|---|---:|---:|---:|---:|---:|
| H1 — Visibilidade do estado do sistema | 0 | 2 | 1 | 0 | 3 |
| H2 — Correspondência entre o sistema e o mundo real | 0 | 0 | 0 | 0 | 0 |
| H3 — Controle e liberdade do usuário | 0 | 0 | 1 | 0 | 1 |
| H4 — Consistência e padrões | 0 | 0 | 1 | 0 | 1 |
| H5 — Prevenção de erros | 0 | 0 | 2 | 0 | 2 |
| H6 — Reconhecimento em vez de memorização | 0 | 1 | 0 | 0 | 1 |
| H7 — Flexibilidade e eficiência de uso | 0 | 0 | 0 | 0 | 0 |
| H8 — Estética e design minimalista | 1 | 0 | 0 | 0 | 1 |
| H9 — Reconhecimento, diagnóstico e recuperação de erros | 0 | 0 | 0 | 0 | 0 |
| H10 — Ajuda e documentação | 0 | 0 | 0 | 0 | 0 |
| **Total** | **1** | **3** | **5** | **0** | **9** |

Foram registradas nove violações, com maior concentração nas heurísticas de visibilidade do estado do sistema e prevenção de erros

Não foram registrados problemas de severidade 4, e a H10 permanece pendente de validação

### Problemas de maior impacto

Os problemas de severidade 3 estão relacionados à confirmação de propriedade, à devolução do item, à definição do local de guarda, à consulta ao histórico e à retomada do rascunho

Esses problemas devem ser priorizados antes da avaliação com usuários, pois comprometem a continuidade das tarefas, a confiabilidade das informações e a segurança da devolução dos objetos

### Padrões recorrentes

- Ausência de confirmação ou de informações suficientes sobre o resultado das ações realizadas
- Possibilidade de concluir etapas com informações pendentes
- Inconsistência entre os dados apresentados em diferentes telas
- Dificuldade para identificar ou executar determinadas ações da interface

### Plano de melhoria

| Prioridade | Achados | Correção prevista | Telas |
|---|---|---|---|
| Alta | V05 | Impedir a confirmação de propriedade enquanto houver pendências e permitir a solicitação de complemento | F16 |
| Alta | V06 | Exigir a identificação do responsável institucional antes da confirmação da devolução | F17 |
| Alta | V07 | Informar o local de guarda e o responsável pelo recebimento ou indicar que o encaminhamento permanece pendente | F13 e F14 |
| Alta | V08 | Corrigir os identificadores e os estados apresentados no histórico de acordo com a solicitação consultada | F11, F18 e F19 |
| Alta | V09 | Corrigir a interação de retomada do rascunho, preservando os dados preenchidos | F12 e F20 |
| Baixa | V02 | Exibir mensagens de instabilidade somente quando houver falha ou demora excepcional | F03 |
| Baixa | V03 | Apresentar a confirmação do salvamento da busca e o código da solicitação | F05 e F11 |
| Baixa | V04 | Incluir uma indicação visual de que os cartões permitem acessar a comparação dos relatos | F15 |
| Baixa | V01 | Substituir as referências ao protótipo de papel por orientações relacionadas às tarefas do aplicativo | F01 e início da funcionária |

Após as correções, deverão ser executados novamente os fluxos T01, T02 e T03, incluindo os estados alternativos, para verificar se os problemas identificados foram resolvidos e se as alterações não comprometeram as interações existentes

## Checklist

- [x] Cada integrante fez uma inspeção completa e identificada.
- [x] Todas as telas/estados relevantes foram examinados.
- [x] Estados administrativos, filtros, relatórios, históricos, processamento e erros foram incluídos quando existentes.
- [x] A inspeção avaliou a interface/protótipo, não o mérito técnico do algoritmo/modelo.
- [x] H1–H10 aparecem na matriz de cobertura de cada avaliador.
- [x] Parte de violações contém apenas violações, sem “forçar” exemplos.
- [x] Todo problema tem print/localização e contexto.
- [x] Severidade possui justificativa, não apenas número.
- [x] Recomendação resolve a causa ou reduz o impacto.
- [x] Achados duplicados foram consolidados ao final.
