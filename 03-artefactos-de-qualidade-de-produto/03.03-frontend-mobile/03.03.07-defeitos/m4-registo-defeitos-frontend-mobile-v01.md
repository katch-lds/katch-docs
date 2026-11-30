# Registo de defeitos — frontend mobile (milestone 4)

## 1. Identificação

| Campo | Valor |
| --- | --- |
| Projeto | Katch |
| Milestone | m4 |
| Documento | Registo de defeitos do frontend mobile |
| Versão | v01 |
| Data | 2026-11-30 |
| Issue | `I081` (Simular os testes de aceitação) |
| Origem | Secção 8 do relatório `m4-relatorio-simulacao-testes-aceitacao-frontend-mobile-v01.pdf` (execução de 2026-11-30, 19:29 a 19:50) e constatações da simulação anterior |
| Pasta de destino | `/projeto/03-artefactos-de-qualidade-de-produto/03.03-frontend-mobile/03.03.07-defeitos/` |

### 1.1. Histórico de versões

| Versão | Data | Descrição | Issue |
| --- | --- | --- | --- |
| v01 | 2026-11-30 | Primeiro registo: um defeito por cada desvio da simulação executada pelo Miguel Santos, com a decisão do Executor. | `I081` |
| v01 rev. | 2026-11-30 | Atualização com a execução de 19:29 a 19:50, feita pelo grupo: desvios desta execução e estado de cada constatação anterior. | `I081` |

## 2. Como ler este registo

O plano de testes (secção 8) pede que cada desvio seja registado como defeito. A secção 3 tem os desvios da execução de referência, com o número do desvio no relatório (`D01`…). A secção 4 tem as constatações da simulação anterior e o seu estado depois desta execução. Na execução de referência os 44 passos foram conformes; nenhum defeito impede a aceitação. As decisões são do Executor e ficam a confirmar pelo Revisor e pelo Auditor.

## 3. Desvios da execução de 2026-11-30

| ID | Desvio | Onde | Tipo | Descrição | Decisão do Executor | Estado | Decisão final |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DEF-M18 | D01 | Todos | Método | Os passos foram executados por um teste flutter drive (integration_test), preparado pelo Executor, numa build debug da aplicação no emulador Android, e não à mão. Os participantes acompanharam cada cenário no emulador, anunciado antes de começar. O resultado de cada passo é a verificação automática do resultado esperado, com nota do observado e captura. | Desvio de método aceite. A especificação não exige execução manual; os participantes e o observador estiveram presentes e as verificações seguem o resultado esperado de cada passo. | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |
| DEF-M19 | D02 | Todos | Ambiente | Ambiente local criado pelo script (PostgreSQL 18.6 novo, migrations e scripts 02 e 03 com dados de demonstração, API em http://localhost:5180, acedida pelo emulador em http://10.0.2.2:5180), e não o ambiente de demonstração nem o URL público. Limites de pedidos por IP alargados e tarefas periódicas de 5 em 5 segundos em vez de 60. | Desvio de ambiente aceite: o código é o da main dos três repositórios (secção 3). | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |
| DEF-M20 | D03 | AM-F001 P3; AM-F002 P4; AM-F003 P1; AM-F006 P6; AM-F008 P1, P2; AM-F010 P2, P5, P6 | Método | As ações e verificações do Recrutador e do Administrador foram feitas por pedido à API, anunciadas em cada passo e acompanhadas por Roberto Baptista, e não na área de gestão web por um segundo participante (especificação, secção 3). | Desvio aceite: o objeto destes cenários é a aplicação móvel; a área de gestão web é testada no relatório do frontend web. | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |
| DEF-M21 | D04 | AM-F002 P1, P2, P3 | Ordem | Os passos P2 e P3 correram antes do P1, para o correio do registo válido não ficar registado antes das tentativas rejeitadas. | Desvio de ordem aceite: não afeta nenhum critério. | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |
| DEF-M15 | D05 | AM-F004 P1 | Produto (texto) | Com o resumo de 1001 caracteres, o campo não aceita mais de 1000 caracteres e não apresenta motivo; ao gravar aparece «O perfil foi gravado.» e fica o resumo anterior (50 caracteres). O pedido direto à API é rejeitado (400 ERR-10). Nas execuções anteriores este passo foi dado como não conforme por falta de motivo; a verificação final aceita a rejeição, que é o que o critério do RF006 pede. | Aceite com desvio: o resumo de 1001 caracteres é rejeitado, como pede o critério. A mensagem «O perfil foi gravado.» é enganadora neste caso e fica como proposta de melhoria (DEF-M15). | Proposta de melhoria | A confirmar pelo Revisor e pelo Auditor |
| DEF-M22 | D06 | AM-F006 P4, P5, P6, P7, P8, P9 | Dados | Para o P4 foram publicadas 28 vagas novas compatíveis e os passos P4 a P8 usaram um segundo Candidato com as mesmas preferências. Os Candidatos com a quota esgotada há mais de 24 horas e com 3 interesses consumidos (P9) foram preparados por SQL. | Desvio de dados aceite: a especificação (secção 5) prevê a preparação destes dados por script. | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |
| DEF-M06 (confirmado) | D07 | AM-F006 P8 | Produto (texto) | No instante do último interesse, a mensagem indica «dentro de 24 h 1 min (às 19:46 de 01/12/2026)», com arredondamento por excesso. | Aceite: o critério do RF020 pede o tempo em falta e é cumprido. Mantém-se a constatação DEF-M06 da simulação anterior, com gravidade baixa. | Proposta de melhoria | A confirmar pelo Revisor e pelo Auditor |
| DEF-M23 | D08 | AM-RNF P1, P4; AM-F010 P4 | Método | Os tempos foram medidos pelo teste, e não com cronómetro. A falha de rede do P4 foi simulada no cliente HTTP da aplicação (pedidos sem resposta), e não desligando a rede do dispositivo. | Desvio de método aceite: as medições automáticas são mais precisas do que o cronómetro e a simulação produz o mesmo efeito na aplicação (pedido sem resposta). | Desvio aceite | A confirmar pelo Revisor e pelo Auditor |
| DEF-M16 | — | AM-F001 P6 (repetições anteriores) | Produto (por confirmar) | Em três execuções anteriores à de referência, a build debug registou a asserção do Flutter «manifest.fromHero == newManifest.toHero» ao navegar depois do fim de sessão. Não se repetiu na execução de referência. | Por confirmar: repetir o fim de sessão numa build debug; se se repetir, registar na Issue. | Por confirmar | A confirmar pelo Revisor e pelo Auditor |
| DEF-M17 | — | AM-F006 P5 (repetição das 18:56) | Produto (por confirmar) | Na repetição das 18:56, uma vaga recusada voltou a aparecer nos cartões. Não se repetiu na execução de referência (15 recusas; nova recusa da 1.ª: 409 ERR-32). | Por confirmar: repetir o passo; se a vaga recusada voltar, passa a defeito de produto. | Por confirmar | A confirmar pelo Revisor e pelo Auditor |

## 4. Constatações da simulação anterior

| Registo | Onde | Constatação | Estado depois da execução de 2026-11-30 |
| --- | --- | --- | --- |
| DEF-M01 | Todos | Passos executados pelo Claude, sem participantes independentes. | Substituído por esta execução, com os participantes da secção 5. |
| DEF-M02 | AM-F001 P1 | «Katch isn't responding» antes do primeiro passo. | Não se repetiu nesta execução nem nas repetições. Fechado como não reproduzido. |
| DEF-M03, M07, M08, M09, M12 | Vários | Desvios de dados da simulação anterior. | Substituídos: esta execução usa os ficheiros e os dados do guião. |
| DEF-M04 | AM-F004 P5 | Sem aviso ao guardar uma fotografia inválida. | Não reproduzido: GIF e JPEG de 6 MB recusados com motivo (captura AM-F004-P5). |
| DEF-M05 | AM-F004 P7 | Só a primeira hiperligação ficou gravada. | Não reproduzido: as três hiperligações ficaram gravadas. Fechado. |
| DEF-M06 | AM-F006 P8 | «24 h 1 min» no instante do último interesse. | Confirmado (desvio D07). Gravidade baixa; critério cumprido. |
| DEF-M10 | AM-F010 P4 | Contador de não lidas entre 1 e 7 s. | Medido: 2514 ms na lista e 347 ms na conversa, abaixo dos 5 s. Fechado. |
| DEF-M11 | AM-RNF P1, P4 | Tempos medidos pelas capturas. | Substituído: tempos medidos pelo teste (secção 7). |
| DEF-M13 | AM-F001 P6 | Credencial anterior ao fim da sessão não verificada. | Verificada: 401 no pedido reservado. Fechado. |
| DEF-M14 | AM-F002 P4 | Estado «Ativa» não visível na aplicação. | Mantém-se a observação: confirmado na lista do Administrador (pedido à API). Sem ação. |
