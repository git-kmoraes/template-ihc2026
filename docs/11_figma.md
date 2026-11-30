# Entrega 11 — Protótipo no Figma

**Data:** 29/11/2026
**Status:** Protótipo elaborado **🟩**
**Responsabilidade:** 1 protótipo integrado por equipe cobrindo os fluxos MoLIC. Se a turma exigir divisão individual, identifique o responsável por cada fluxo/tela.

## Objetivo da atividade

Materializar o modelo de interação em um protótipo navegável, preservando a lógica dos objetivos, tópicos, signos, feedbacks, alternativas e recuperações definidos anteriormente.

## Biblioteca de possibilidades para projetos técnicos

O protótipo deve materializar os fluxos definidos nas entregas anteriores. Dependendo do escopo, podem fazer sentido:

1. **Dashboard:** indicadores, alertas, estado, tendências e atalhos para tarefas frequentes.
2. **Configuração/parametrização:** escolhas, presets, validação e explicação de opções técnicas.
3. **Entrada de dados:** upload, conexão, seleção, pré-visualização e validação.
4. **Processamento:** fila, status, progresso, cancelamento, falha e reexecução.
5. **Relatório/resultados:** síntese, métricas, gráficos, explicação, exportação e compartilhamento.
6. **Histórico:** busca, filtros, ordenação, paginação, detalhes e repetição de execução.
7. **Comparação:** antes/depois, modelo A/B, execução A/B, baseline ou períodos.
8. **Explicabilidade:** confiança, fatores, evidências, limitações e correção/contestação.
9. **Administração:** usuários, grupos, perfis, permissões, integrações e políticas.
10. **CRUDs de domínio:** somente quando criar/consultar/editar/excluir representa tarefa real.
11. **Auditoria/logs:** histórico de alterações e eventos em linguagem adequada.
12. **Alertas/ocorrências:** severidade, impacto, ação, responsável e resolução.
13. **Ajuda/documentação:** apoio contextual a tarefas complexas.

### Estados que não podem ser esquecidos

Quando aplicável, considere: vazio/sem dados; carregamento/processamento; sucesso; erro de entrada; erro de processamento; filtro sem resultados; permissão insuficiente; confirmação de ação destrutiva; cancelamento/desfazer/recuperação; dados desatualizados/conflito.

> Esta lista é repertório de design, **não uma exigência de quantidade de telas**. A rastreabilidade deve explicar por que cada tela existe.

## Link do Figma

**Protótipo e arquivo editável:** [Achados e Perdidos — FEI](https://www.figma.com/design/WLSF11nkFS2blntPAITe1m/Entrega-11-%E2%80%94-Achados-e-Perdidos-FEI?node-id=1-59&p=f&t=3S97lr68t6YeUWD7-0)
**Arquivo editável:** compartilhado com plinio.aquino@fei.edu.br, através de [Achados e Perdidos — FEI](https://www.figma.com/design/WLSF11nkFS2blntPAITe1m/Entrega-11-%E2%80%94-Achados-e-Perdidos-FEI?node-id=1-59&p=f&t=3S97lr68t6YeUWD7-0)

**Última verificação de permissão:** {{29/11/2026}}

> Teste o link em janela anônima. O avaliador deve conseguir abrir o protótipo sem solicitar permissão.

## Cobertura MoLIC → Figma

| MoLIC | Objetivo | Fluxo/telas no Figma | Estados de erro/recuperação | Responsável |
|---|---|---|---|---|
| M01 | O01, O02 — Registrar item encontrado e preencher informações solicitadas | `F01 → F12 → F13 → F14` | Correção de informações e salvamento de rascunho (F20) | Karen Moraes |
| M01 | O03, O04 — Buscar item perdido e consultar detalhes do item | `F01 → F02 → F03 → F04 → F07` | Carregamento, erro de conexão, nova tentativa, ausência de resultados e edição da busca | Karen Moraes |
| M01 | O05, O06 — Recuperar item e registrar solicitação de recuperação | `F07 → F08 → F09 → F10 → F11` | Complementação de informações e retorno | Karen Moraes |
| M01 | O07, O08 — Verificar propriedade do item e examinar comprovante de propriedade | `Início da funcionária → F15 → F16 → F17 → F18` | Solicitação de complemento e retorno à comparação | Karen Moraes |
| M01 | O09 — Acompanhar solicitação | `F11 → F19` | Consulta ao histórico e retorno à tela anterior | Karen Moraes |


## Catálogo de telas/estados

### F01 — Tela inicial

![F01](../assets/11_figma/F01_inicio_revisada.png)

**Objetivo do usuário:** Acessar as funcionalidades do sistema.  
**Signos principais:** Buscar item perdido, registrar item encontrado e minhas solicitações.  
**Origem no MoLIC:** M01 — Início.

### F02 — Busca de item perdido

![F02](../assets/11_figma/F02_busca_revisada.png)

**Objetivo do usuário:** Informar os critérios de busca do item perdido.  
**Signos principais:** Descrição, local da perda, data da perda e detalhes opcionais.  
**Origem no MoLIC:** M01 — Buscar Item Perdido.

### F03 — Carregamento

![F03](../assets/11_figma/F03_carregando.png)

**Objetivo do usuário:** Acompanhar o processamento da busca.  
**Signos principais:** Indicador de carregamento e mensagem de processamento.  
**Origem no MoLIC:** M01 — Processamento da busca.

### F04 — Resultados da busca

![F04](../assets/11_figma/F04_resultados_revisada.png)

**Objetivo do usuário:** Identificar possíveis correspondências com o item perdido.  
**Signos principais:** Foto, descrição, local do achado e resultados da busca.  
**Origem no MoLIC:** M01 — Buscar Item Perdido.

### F05 — Ausência de resultados

![F05](../assets/11_figma/F05_sem_resultados.png)

**Objetivo do usuário:** Compreender a ausência de resultados e reformular a busca.  
**Signos principais:** Mensagem de ausência de resultados e editar busca.  
**Origem no MoLIC:** M01 — Ruptura de busca sem resultados.

### F06 — Erro na busca

![F06](../assets/11_figma/F06_erro_busca.png)

**Objetivo do usuário:** Recuperar-se de uma falha durante a busca.  
**Signos principais:** Mensagem de erro e tentar novamente.  
**Origem no MoLIC:** M01 — Recuperação de falha na busca.

### F07 — Detalhes do item

![F07](../assets/11_figma/F07_detalhe_revisada.png)

**Objetivo do usuário:** Consultar os detalhes do item e iniciar uma solicitação de recuperação.  
**Signos principais:** Foto, descrição, local do achado e solicitar recuperação.  
**Origem no MoLIC:** M01 — Consultar Detalhes do Item.

### F08 — Solicitação de recuperação

![F08](../assets/11_figma/F08_recuperacao.png)

**Objetivo do usuário:** Preencher as informações necessárias para solicitar a recuperação do item.  
**Signos principais:** Dados do solicitante e comprovante de propriedade.  
**Origem no MoLIC:** M01 — Registrar Solicitação de Recuperação.

### F09 — Revisão da solicitação

![F09](../assets/11_figma/F09_revisao.png)

**Objetivo do usuário:** Conferir as informações antes do envio da solicitação.  
**Signos principais:** Informações fornecidas, revisão e confirmação.  
**Origem no MoLIC:** M01 — Registrar Solicitação de Recuperação.

### F10 — Solicitação enviada

![F10](../assets/11_figma/F10_sucesso_t01.png)

**Objetivo do usuário:** Receber a confirmação de envio da solicitação.  
**Signos principais:** Confirmação de envio e feedback de sucesso.  
**Origem no MoLIC:** M01 — Registrar Solicitação de Recuperação.

### F11 — Acompanhamento da solicitação

![F11](../assets/11_figma/F11_status_complemento.png)

**Objetivo do usuário:** Acompanhar a situação da solicitação e complementar informações quando necessário.  
**Signos principais:** Status da solicitação, complementar informações e histórico.  
**Origem no MoLIC:** M01 — Acompanhar Solicitação.

### F12 — Registrar item encontrado

![F12](../assets/11_figma/F12_registrar.png)

**Objetivo do usuário:** Informar os dados de um item encontrado.  
**Signos principais:** Foto, descrição, local, data e salvar rascunho.  
**Origem no MoLIC:** M01 — Registrar Item Encontrado.

### F13 — Revisão do registro

![F13](../assets/11_figma/F13_revisao_t02.png)

**Objetivo do usuário:** Revisar e corrigir as informações do item encontrado.  
**Signos principais:** Dados do item, confirmar registro e voltar e corrigir.  
**Origem no MoLIC:** M01 — Registrar Item Encontrado.

### F14 — Registro concluído

![F14](../assets/11_figma/F14_sucesso_t02.png)

**Objetivo do usuário:** Receber a confirmação do registro e orientações de encaminhamento.  
**Signos principais:** Código do item, confirmação de registro e local de guarda.  
**Origem no MoLIC:** M01 — Registrar Item Encontrado.

### Tela inicial da funcionária

![Início da funcionária](../assets/11_figma/inicio_funcionaria.png)

**Objetivo do usuário:** Acessar as funcionalidades destinadas à análise de correspondências.  
**Signos principais:** Analisar correspondências.  
**Origem no MoLIC:** M01 — Acesso à verificação de propriedade do item.

### F15 — Análise de correspondências

![F15](../assets/11_figma/F15_fila_t03.png)

**Objetivo do usuário:** Identificar relatos de itens perdidos e encontrados para análise.  
**Signos principais:** Relatos, afinidade e comparar relatos.  
**Origem no MoLIC:** M01 — Verificar Propriedade do Item.

### F16 — Comparação de relatos

![F16](../assets/11_figma/F16_comparacao_t03.png)

**Objetivo do usuário:** Comparar informações e examinar evidências de propriedade.  
**Signos principais:** Dados dos relatos, evidências, solicitar complemento e confirmar propriedade.  
**Origem no MoLIC:** M01 — Verificar Propriedade do Item.

### F17 — Confirmação da devolução

![F17](../assets/11_figma/F17_confirmar_devolucao.png)

**Objetivo do usuário:** Confirmar a devolução após a verificação da propriedade do item.  
**Signos principais:** Propriedade confirmada, orientação de retirada e confirmar devolução.  
**Origem no MoLIC:** M01 — Verificar Propriedade do Item.

### F18 — Devolução concluída

![F18](../assets/11_figma/F18_fim_t03.png)

**Objetivo do usuário:** Receber a confirmação de conclusão da devolução.  
**Signos principais:** Confirmação de devolução, resumo e histórico.  
**Origem no MoLIC:** M01 — Encerramento da interação de verificação de propriedade.

### F19 — Histórico

![F19](../assets/11_figma/F19_historico.png)

**Objetivo do usuário:** Consultar o histórico da solicitação ou da devolução.  
**Signos principais:** Identificação do caso, histórico e retorno à tela anterior.  
**Origem no MoLIC:** M01 — Acompanhar Solicitação e Verificar Propriedade do Item.

### F20 — Rascunho salvo

![F20](../assets/11_figma/F20_rascunho.png)

**Objetivo do usuário:** Interromper temporariamente o registro e retomar seu preenchimento.  
**Signos principais:** Rascunho salvo, item ainda não registrado, continuar preenchendo e voltar ao início.  
**Origem no MoLIC:** M01 — Registrar Item Encontrado.

### Estados alternativos e mecanismos de recuperação

O protótipo contempla estados de carregamento, ausência de resultados, erro de conexão, confirmação, sucesso, salvamento de rascunho, complementação e correção de informações.

Os fluxos do usuário comum e da funcionária possuem pontos de início separados, representando os diferentes perfis de interação.

Os mecanismos de autenticação, persistência de dados e processamento são simulados no protótipo, sem integração com sistemas reais.


> Documente também estados que muitas equipes esquecem: carregamento, vazio, confirmação, sucesso, erro, permissão negada, cancelamento, desfazer/voltar quando aplicável.

## Sistema visual e consistência

| Elemento | Regra adotada | Justificativa |
|---|---|---|
| Tipografia | Utilização de fontes sem serifa, com hierarquia entre títulos, subtítulos, textos informativos e rótulos. | Facilitar a leitura e a identificação das informações em dispositivos móveis. |
| Cores | Predominância de azul e branco, com cores específicas para comunicar sucesso, alertas e erros. | Estabelecer uma identidade visual consistente e facilitar o reconhecimento dos estados do sistema. |
| Componentes | Padronização de botões, campos de preenchimento, cartões, ícones e barras de navegação. | Facilitar a aprendizagem e reduzir o esforço necessário para reconhecer funcionalidades semelhantes. |
| Feedback | Utilização de mensagens de confirmação, indicadores de carregamento, mensagens de erro e orientações de recuperação. | Comunicar o estado do sistema e orientar o usuário sobre os próximos passos. |
| Navegação | Padronização dos mecanismos de retorno e separação dos fluxos do usuário comum e da funcionária. | Facilitar a orientação durante a interação e diferenciar as funcionalidades de cada perfil. |
| Hierarquia visual | Destaque das ações principais por meio de cores, posicionamento e tamanho dos elementos. | Facilitar a identificação das ações prioritárias em cada etapa da tarefa. |

## Verificação de acessibilidade básica

Para produto Web, considere critérios pertinentes da WCAG vigente (por exemplo, contraste, foco, tamanho de alvo, texto alternativo e navegação por teclado quando aplicáveis). Para outras plataformas, use as recomendações adequadas ao contexto.

## Checklist

- [x] Link do Figma está acessível.
- [x] Há screenshots representativos no repositório.
- [x] Todos os MoLIC relevantes estão cobertos.
- [x] Estados de erro, feedback e recuperação foram prototipados.
- [x] Terminologia/signos são consistentes com Entrega 9.
- [x] Componentes equivalentes se comportam de forma consistente.
- [x] Fluxos críticos são clicáveis do início ao fim.
- [x] O protótipo está pronto para inspeção e testes, sem “links mortos” nas tarefas avaliadas.
- [x] Dashboards, relatórios, históricos, filtros, administração e CRUDs presentes possuem justificativa rastreável.
- [x] Estados de vazio, processamento, erro e recuperação foram considerados quando pertinentes.
- [x] Resultados técnicos são apresentados de forma interpretável para o perfil de usuário.
- [x] A equipe distingue no protótipo o que é interação simulada e o que é funcionalidade técnica realmente integrada, quando necessário.
