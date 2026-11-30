# Registo de defeitos — frontend web (milestone 4)

## 1. Identificação

| Campo | Valor |
| --- | --- |
| Projeto | Katch |
| Milestone | m4 |
| Documento | Registo de defeitos do frontend web |
| Versão | v01 |
| Data | 2026-11-30 |
| Issue | `I081` (Simular os testes de aceitação) |
| Origem | Secção 8 do relatório `m4-relatorio-simulacao-testes-aceitacao-frontend-web-v01.pdf` (execução de 2026-11-30, 19:29 a 19:50) e constatações da simulação anterior |
| Pasta de destino | `/projeto/03-artefactos-de-qualidade-de-produto/03.02-frontend-web/03.02.07-defeitos/` |

### 1.1. Histórico de versões

| Versão | Data | Descrição | Issue |
| --- | --- | --- | --- |
| v01 | 2026-11-30 | Primeiro registo: um defeito por cada desvio da simulação executada pelo Miguel Santos, com a decisão do Executor. | `I081` |
| v01 rev. | 2026-11-30 | Atualização com a execução de 19:29 a 19:50, feita pelo grupo: desvios desta execução e estado de cada constatação anterior. | `I081` |

## 2. Como ler este registo

O plano de testes (secção 8) pede que cada desvio seja registado como defeito. A secção 3 tem os desvios da execução de referência, com o número do desvio no relatório (`D01`…). A secção 4 tem as constatações da simulação anterior e o seu estado depois desta execução. Na execução de referência os 73 passos foram conformes; nenhum defeito impede a aceitação. As decisões são do Executor e ficam a confirmar pelo Revisor e pelo Auditor.

## 3. Desvios da execução de 2026-11-30

| ID | Desvio | Onde | Tipo | Descrição | Decisão do Executor | Estado | Decisão final |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DEF-W12 | D01 | Todos | Método | Os passos foram executados por scripts Playwright (Chromium, janela visível de 1280 × 800, pausa de 300 ms entre ações), preparados pelo Executor, e não à mão. Os participantes acompanharam cada cenário no ecrã, anunciado na consola antes de começar. O resultado de cada passo é a verificação automática do resultado esperado, com nota do observado e captura. | Desvio de método aceite. A especificação não exige execução manual; os participantes e o observador estiveram presentes e as verificações seguem o resultado esperado de cada passo. | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |
| DEF-W13 | D02 | Todos | Ambiente | Ambiente local criado pelo script (PostgreSQL 18.6 novo, migrations e scripts 02 e 03 com dados de demonstração, API em http://localhost:5180, perfil Development), e não o ambiente de demonstração nem o URL público. Limites de pedidos por IP alargados (como na pipeline do frontend web) e tarefas periódicas de 5 em 5 segundos em vez de 60. As palavras-passe das 27 contas de demonstração foram redefinidas pelo script. | Desvio de ambiente aceite: o código é o da main dos três repositórios (secção 3). Os limites alargados não afetam o bloqueio por conta (RF038, RF083), que foi verificado. | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |
| DEF-W14 | D03 | AW-F002 P2, P3; AW-F003 P11; AW-F005 P4, P5; AW-F009 P6; AW-F010 P2, P4, P5, P7 | Método | As ações e verificações do Candidato foram feitas por pedido à API da aplicação móvel, e não na aplicação móvel por um participante (especificação, secção 3). | Desvio aceite: o objeto destes cenários é a área de gestão web; as ações do Candidato só preparam ou confirmam o resultado. A aplicação móvel é testada no relatório do frontend mobile. | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |
| DEF-W02 (confirmado) | D04 | AW-F001 P2 | Produto (aspeto) | Com o Recrutador novo, sem pedido de registo, as páginas reservadas levam ao formulário «Registo da Empresa», sem indicação do estado atual da Empresa (ver captura AW-F001-P2). O critério do RF039 refere Empresas pendentes, recusadas ou suspensas, que este passo não tem. | Aceite com desvio: o critério do RF039 está satisfeito (nenhuma página reservada é apresentada). Mantém-se a constatação DEF-W02 da simulação anterior, como proposta de melhoria. | Proposta de melhoria | A confirmar pelo Revisor e pelo Auditor |
| DEF-W15 | D05 | AW-F005 P13 | Dados | A data-limite da vaga do RF057 foi passada para um minuto antes por SQL durante a sessão, para a tarefa periódica a encerrar. | Desvio de dados aceite: a especificação (secção 5) prevê a preparação destes dados por script. | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |
| DEF-W16 | D06 | AW-F001 P11 | Método | No fim do passo, a palavra-passe original do Administrador foi reposta por pedido à API, e não em /admin/conta. | Desvio aceite: a reposição é limpeza do ambiente, depois de verificado o critério do RF084 na interface. | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |
| DEF-W17 | D07 | AW-RNF P1, P2 | Participantes | Nenhum elemento cumpre a regra de independência (todos foram Executores de Issues do frontend web); o cenário foi acompanhado por João Borguem. A falha de ligação do P2 foi provocada deixando os pedidos à API sem resposta no browser, e os tempos foram medidos pelo script. | Limitação prevista na especificação (nota do AW-RNF), registada. Método de medição aceite: mede desde o clique em «Publicar» até à indicação de falha. | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |

## 4. Constatações da simulação anterior

| Registo | Onde | Constatação | Estado depois da execução de 2026-11-30 |
| --- | --- | --- | --- |
| DEF-W01 | AW-F001 P11 | A palavra-passe de demonstração do Administrador não cumpre a política e não pode ser reposta pela interface. | Não reavaliada: nesta execução a palavra-passe do Administrador foi gerada pelo script. Mantém-se em aberto para decisão. |
| DEF-W02 | AW-F001 P2 | Sem pedido de registo, o Recrutador não vê o estado da Empresa. | Confirmada (desvio D04). Proposta de melhoria; o critério do RF039 está cumprido. |
| DEF-W03 | Aspeto | Tema escuro ilegível no navegador integrado. | Não reproduzida em Chromium com o tema claro; o tema escuro não foi verificado. Fechada como não reproduzida. |
| DEF-W04 | AW-F001 P10 | A sessão termina depois de alterar a palavra-passe (comportamento não descrito). | Confirmada nesta execução; sem defeito. |
| DEF-W05 a W11 | Vários | Desvios de método, dados e ambiente da simulação anterior. | Substituídos por esta execução, que corre todos os passos com os dados do guião. |
