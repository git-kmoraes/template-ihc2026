# Entrega 12 — Planejamento da avaliação de usabilidade (DECIDE)

**Data:** 29/11/2026
**Status:** parcialmente concluido
**Responsabilidade:** 1 solução por equipe

## Objetivo da atividade

Planejar a avaliação antes de executá-la, ligando perguntas de avaliação a métodos, participantes, tarefas, métricas, aspectos práticos, ética e forma de análise.

## O que está sendo avaliado

Em projetos cuja interface foi criada ou ampliada para a disciplina, o plano deve declarar explicitamente que a avaliação investiga **a qualidade da interação/protótipo**, não a validade científica ou o desempenho técnico do algoritmo/modelo do TCC.

Exemplos de perguntas:

- o DBA consegue localizar e comparar duas execuções?
- o analista entende o significado de um indicador?
- o administrador consegue alterar uma permissão sem risco de erro não percebido?
- o usuário compreende que o processamento está em andamento e consegue recuperar-se de uma falha?
- os filtros ajudam a localizar o histórico relevante?
- um relatório permite identificar a informação necessária para a decisão?

Se o protótipo utiliza dados ou resultados simulados, documente isso no plano.

## A. Método DECIDE

| Etapa | Aplicação no projeto |
|---|---|
| **D — Determine the goals** | Avaliar a eficácia, eficiência, satisfação, prevenção de erros e facilidade de aprendizagem, conforme as metas MU01 a MU05 |
| **E — Explore the questions** | Investigar se os usuarios conseguem localizar objetos, registrar itens encontrados, solicitar sua recuperação, acompanhar solicitações e verificar a propriedade dos objetos |
| **C — Choose the evaluation paradigm and techniques** | Baseado nas dez heuristicas de Nielsen, planejar a avaliação por observação de usuarios |
| **I — Identify the practical issues** | Definir participantes, ambiente, equipamentos, tarefas, roteiro de avaliação e instrumentos de coleta de dados, utilizando o protótipo desenvolvido no Figma. |
| **D — Decide how to deal with ethical issues** | Obter consentimento dos participantes, preservar sua identidade, utilizar dados fictícios e garantir a participação voluntária |
| **E — Evaluate, interpret and present the data** | Consolidar os problemas identificados, classificar sua severidade e comparar os resultados coletados com as metas de usabilidade estabelecidas na Entrega 8 |

## B. Perguntas de avaliação

| ID | Pergunta | Método | Métrica/evidência | Critério esperado |
|---|---|---|---|---|
| QA01 | Os usuários conseguem concluir as tarefas sem ajuda? | Observação | Taxa de conclusão sem ajuda | MU01 — ≥ 80% |
| QA02 | Os usuários conseguem localizar e identificar um objeto em tempo adequado? | Observação | Tempo mediano de busca e identificação | MU02 — ≤ 3 minutos |
| QA03 | Os usuários estão satisfeitos com a interação? | Observação e questionário | Média das avaliações pós-tarefa | MU03 — ≥ 3,5 de 5 |
| QA04 | A interface permite prevenir e recuperar erros? | Inspeção heurística e observação | Quantidade e gravidade dos erros | MU04 — ≤ 2 erros por tarefa, em média, e nenhum erro crítico |
| QA05 | Os usuários conseguem utilizar o aplicativo no primeiro contato? | Observação | Taxa de conclusão sem treinamento | MU05 — ≥ 70% |
| QA06 | O sistema comunica adequadamente os estados das operações e solicitações? | Inspeção heurística | Violações relacionadas à visibilidade do estado do sistema | Ausência de problemas graves de feedback |
| QA07 | As funcionalidades são consistentes com os objetivos de cada perfil? | Inspeção heurística | Violações de consistência, prevenção de erros e controle do usuário | Ausência de problemas graves de navegação e diferenciação de perfis |

## C. Escopo e participantes

| Item | Planejamento |
|---|---|
| Perfis | Estudantes da FEI representativos das personas P01 e P02. O papel P03 será simulado durante a execução da T03 |
| Critérios de inclusão/exclusão | Participantes familiarizados com o contexto academico da FEI |
| Nº de participantes | De 5 a 10 participantes seria o mínimo ideal para o teste |
| Ambiente | Ambiente controlado, com acesso ao protótipo e condições adequadas para observação |
| Dispositivo | Smartphone ou computador com apresentação do protótipo em dimensões equivalentes às de um dispositivo móvel |
| Protótipo/versão | Protótipo desenvolvido no Figma, contemplando as tarefas T01, T02 e T03 |
| Teste piloto | Validação prevista do roteiro, das instruções, da navegabilidade e dos instrumentos de coleta |

## D. Lista de tarefas de avaliação

## D. Lista de tarefas de avaliação

| ID | Cenário neutro entregue ao usuário | Objetivo oculto da avaliação | Critério de sucesso | Tempo-limite (se houver) |
|---|---|---|---|---|
| UT01 | Você perdeu sua mochila nas dependências da FEI e deseja localizá-la e solicitar sua recuperação | T01 — O03, O04, O05, O06 e O09 | Identificar o item correspondente, enviar a solicitação de recuperação e compreender seu estado | Meta de até 3 minutos para busca e identificação (MU02) |
| UT02 | Você encontrou uma mochila no campus e deseja disponibilizar suas informações para que o proprietário possa recuperá-la | T02 — O01 e O02 | Preencher, revisar e confirmar o registro do item encontrado | Meta de até 5 minutos |
| UT03 | Imagine que você é responsável pela devolução dos objetos encontrados no campus, analise os relatos disponíveis e determine se o item pode ser devolvido | T03 — O07 e O08 | Comparar os relatos, examinar as evidências de propriedade e confirmar a devolução | Sem limite definido. |

> Uma boa instrução descreve o objetivo do participante sem dizer **onde clicar** ou usar o rótulo exato do controle que está sendo testado.

## E. Instrumentos

- [Modelo de termo de consentimento](../instrumentos/termo_consentimento_modelo.md)
- [Roteiro de teste](../instrumentos/roteiro_teste_usabilidade.md)
- [Planilha de observação](../instrumentos/planilha_observacao_modelo.md)
- [Formulário de avaliação heurística](../instrumentos/formulario_heuristica_modelo.md)
- {{questionário pré/pós-teste}}

## F. Plano de análise

| Elemento | Critério de análise |
|---|---|
| Sucesso total | Conclusão correta da tarefa sem auxílio do avaliador |
| Sucesso parcial | Conclusão da tarefa com auxílio ou cumprimento parcial do objetivo |
| Falha | Não conclusão da tarefa ou obtenção de resultado incorreto |
| Erro | Ação inadequada que exige correção ou compromete o objetivo da tarefa |
| Dúvida | Hesitação ou manifestação de incerteza durante a interação |
| Ajuda | Intervenção do avaliador necessária para permitir a continuidade da tarefa |
| Abandono | Interrupção da tarefa antes de sua conclusão |
| Tempo | Intervalo entre o início da execução e a conclusão ou interrupção da tarefa |
| Satisfação | Avaliação pós-tarefa em escala de 1 a 5 |
| Observações qualitativas | Classificação das dificuldades relacionadas à navegação, compreensão, feedback, consistência e recuperação de erros |
| Priorização dos problemas | Classificação considerando frequência, impacto, persistência e severidade |
| Comparação dos resultados | Comparação dos indicadores obtidos com as metas MU01 a MU05 da Entrega 8 |


Os resultados quantitativos e qualitativos da observação de usuários serão consolidados por tarefa e comparados com as metas de usabilidade após a realização dos testes

## Checklist

- [x] As seis etapas DECIDE foram contextualizadas, não apenas expandidas por sigla
- [x] Perguntas de avaliação têm método e evidência correspondentes
- [x] O plano distingue avaliação de IHC de avaliação técnica/científica do TCC
- [x] Dados ou processamentos simulados no protótipo estão declarados
- [x] Tarefas vêm de objetivos/cenários relevantes
- [x] Critérios de sucesso foram definidos antes da coleta
- [ ] Questões práticas e éticas estão resolvidas
- [ ] Instrumentos estão prontos antes da Entrega 13/14
- [x] Plano diz como dados serão analisados e apresentados
