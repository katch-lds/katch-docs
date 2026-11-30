# Relatório de Evidências da Pipeline CI/CD — Katch

**Unidade curricular:** Laboratório de Desenvolvimento de Software — LDS  
**Milestone:** `m4`  
**Ficheiro:** `m4-relatorio-evidencias-pipeline-ci-cd-v02.md`  
**Pasta de arquivo:** `04-artefactos-tecnicos/04.16-ci-cd`

---

## 1. Identificação do documento

| Campo | Informação |
| --- | --- |
| Grupo | G11 |
| Sistema | Katch |
| Ano letivo | 2026/2027 |
| Curso | LEI — Licenciatura em Engenharia Informática |
| Turma | LEI3T2 |
| Versão do documento | v02 |
| Issue | `I125` — Atualizar a descrição da pipeline CI/CD e o relatório de evidências para m4 (Sprint 10) |
| Executor / Revisor / Auditor | João Borguem / João Coelho / Miguel Santos |
| Documentos de origem | `m4-descricao-pipeline-ci-cd-v02.md`; `m3-relatorio-evidencias-pipeline-ci-cd-v01.md` (backend, `I066`); `m4-relatorio-evidencias-pipeline-ci-cd-frontends-v01.md` (frontends, `I120`); resultados dos testes de sistema do frontend web (`I079`) e do frontend mobile (`I080`) |
| Repositórios | `katch-lds/katch-backend`, `katch-lds/katch-frontend-web` e `katch-lds/katch-frontend-mobile`, workflow `CI` (`.github/workflows/ci.yml`) |
| Capturas | `04-artefactos-tecnicos/04.16-ci-cd/evidencias` |

### 1.1. Histórico de versões

| Versão | Data | Descrição das alterações | Issue |
| --- | --- | --- | --- |
| v01 | 2026-11-03 e 2026-11-05 | `m3-relatorio-evidencias-pipeline-ci-cd-v01.md` (backend: uma execução de sucesso e quatro bloqueadas) e `m4-relatorio-evidencias-pipeline-ci-cd-frontends-v01.md` (frontends: uma execução de sucesso e três bloqueadas por repositório). | `I066`, `I120` |
| v02 | 2026-11-30 | Relatório único dos três componentes: execuções de sucesso dos frontends na `main` de m4, com os testes de sistema; execuções de bloqueio por build, testes unitários, cobertura, análise estática e testes de sistema em cada frontend; remissão para as evidências do backend de m3, com a execução atual da `main` do backend; regras de proteção verificadas a 2026-11-30. | `I125` |

---

## 2. Objeto

Este relatório demonstra o funcionamento das pipelines descritas em `m4-descricao-pipeline-ci-cd-v02.md`. Em cada frontend, mostra uma execução na `main` de m4 em que todos os quality gates passam e uma execução bloqueada por cada causa: build falhado (QG-01), teste unitário falhado, cobertura inferior a 40%, análise estática falhada (QG-05) e teste de sistema falhado (QG-06 no web, QG-07 no mobile). No backend, remete para as execuções de m3, que continuam válidas (secção 4), e acrescenta a execução atual da `main`.

As execuções de bloqueio foram feitas em ramos de teste, cada um com uma única alteração intencional e com o seu Merge Request para a `main`, fechado sem merge depois do registo das evidências. Nenhuma alteração intencional chegou à `main`.

---

## 3. Resumo das execuções

| N.º | Repositório | Execução | Merge Request | Commit | Alteração | Resultado | Ligação |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B0 | backend | Sucesso na `main` atual (CI n.º 150) | push (merge do [#47](https://github.com/katch-lds/katch-backend/pull/47), `I136`) | `796f81e99ef9d955eab4d27095443accf821f171` | — | Três jobs com sucesso | [45228779571](https://github.com/katch-lds/katch-backend/actions/runs/45228779571) |
| E1 a E5 | backend | Sucesso e bloqueios por build, teste falhado, cobertura e análise estática (`I066`) | #40 a #44 | Ver `m3-relatorio-evidencias-pipeline-ci-cd-v01.md` | — | Ver secção 4 | — |
| W1 | web | Sucesso na `main` de m4 (CI n.º 44) | push (merge do [#17](https://github.com/katch-lds/katch-frontend-web/pull/17), `I079`) | `bc87dbccb5b306db37392d7c61c40aff8bef829e` | — | Dois jobs com sucesso, com os 40 testes de sistema; Quality Gate OK | [45518041425](https://github.com/katch-lds/katch-frontend-web/actions/runs/45518041425) |
| W2 | web | Bloqueio por build falhado (QG-01; CI n.º 3) | [#3](https://github.com/katch-lds/katch-frontend-web/pull/3) | `c487c25ea5c4508f00db4a5e3b4f4687963cb718` | `const erroDeCompilacao: number = 'I120';` em `App.tsx` | `build-and-test` falha no QG-01; merge bloqueado | [42116725708](https://github.com/katch-lds/katch-frontend-web/actions/runs/42116725708) |
| W3 | web | Bloqueio por teste unitário falhado (CI n.º 45) | [#19](https://github.com/katch-lds/katch-frontend-web/pull/19) | `b221bc8e2029e24af65599f9868997005cce4a95` | Teste Jest com uma asserção errada em `src/utils/i125-teste-falhado.test.ts` | `build-and-test` e `static-analysis` falham nos testes; merge bloqueado | [46333314476](https://github.com/katch-lds/katch-frontend-web/actions/runs/46333314476) |
| W4 | web | Bloqueio por cobertura inferior a 40% (CI n.º 4) | [#4](https://github.com/katch-lds/katch-frontend-web/pull/4) | `d13c1eb9818092d2f9c780c2a3095852555cb52b` | Retirados 5 dos 7 ficheiros de testes | `build-and-test` e `static-analysis` falham nos testes com cobertura; merge bloqueado | [42116777547](https://github.com/katch-lds/katch-frontend-web/actions/runs/42116777547) |
| W5 | web | Bloqueio por análise estática falhada (QG-05; CI n.º 6) | [#5](https://github.com/katch-lds/katch-frontend-web/pull/5) | `9516a4f93cdcd0809fdd1025bc8336b1bc17085a` | `HttpApiClientCopia.ts`, cópia integral do cliente da API | `static-analysis` falha no Quality Gate (duplicação acima de 3%); merge bloqueado | [42123724658](https://github.com/katch-lds/katch-frontend-web/actions/runs/42123724658) |
| W6 | web | Bloqueio por teste de sistema falhado (QG-06; CI n.º 41) | [#18](https://github.com/katch-lds/katch-frontend-web/pull/18) | `f75eed1` | SW-01a espera o endereço `/vagas-inexistente` depois do início de sessão | `build-and-test` falha no QG-06; merge bloqueado | [45383354516](https://github.com/katch-lds/katch-frontend-web/actions/runs/45383354516) |
| M1 | mobile | Sucesso na `main` de m4 (CI n.º 28) | push (merge do [#11](https://github.com/katch-lds/katch-frontend-mobile/pull/11), `I080`) | `2b28d7d` | — | Dois jobs com sucesso, com os 21 testes de sistema | [46283668128](https://github.com/katch-lds/katch-frontend-mobile/actions/runs/46283668128) |
| M2 | mobile | Bloqueio por build falhado (QG-01; CI n.º 3) | [#3](https://github.com/katch-lds/katch-frontend-mobile/pull/3) | `7afc7edec242caf2e7955bd23e21dfe2864c82ac` | `final int erroDeCompilacao = 'I120';` em `main.dart` | `build-and-test` falha no QG-01; `static-analysis` também, pela mesma causa; merge bloqueado | [42116440559](https://github.com/katch-lds/katch-frontend-mobile/actions/runs/42116440559) |
| M3 | mobile | Bloqueio por teste unitário falhado (CI n.º 29) | [#13](https://github.com/katch-lds/katch-frontend-mobile/pull/13) | `4e88a199b9b59e80782b2f85c96e8a625d9dee7e` | Teste com uma asserção errada em `test/i125_teste_falhado_test.dart` | `build-and-test` falha nos testes; merge bloqueado | [46333511603](https://github.com/katch-lds/katch-frontend-mobile/actions/runs/46333511603) |
| M4 | mobile | Bloqueio por cobertura inferior a 40% (CI n.º 5) | [#5](https://github.com/katch-lds/katch-frontend-mobile/pull/5) | `090ec6434fb5efd50b4c832f84fc792d5b908252` | Retirados os testes do cliente da API, dos modelos, do monitor, da consulta periódica e da configuração | `build-and-test` falha no passo da cobertura; merge bloqueado | [42116616608](https://github.com/katch-lds/katch-frontend-mobile/actions/runs/42116616608) |
| M5 | mobile | Bloqueio por análise estática falhada (QG-05; CI n.º 4) | [#4](https://github.com/katch-lds/katch-frontend-mobile/pull/4) | `8d6d313428aca59b3229b964689f274eea8d0858` | `print('Prova de bloqueio da I120');` em `main.dart` | `static-analysis` falha no `flutter analyze` (`avoid_print`); merge bloqueado | [42116557654](https://github.com/katch-lds/katch-frontend-mobile/actions/runs/42116557654) |
| M6 | mobile | Bloqueio por teste de sistema falhado (QG-07; CI n.º 26) | [#12](https://github.com/katch-lds/katch-frontend-mobile/pull/12) | `5a9c93bb3ff313447be39392b681e73da4fbb621` | SM-17a com o limite de 1 ms em vez de 10 s | `build-and-test` falha no QG-07; merge bloqueado | [45996991753](https://github.com/katch-lds/katch-frontend-mobile/actions/runs/45996991753) |

As execuções W2, W4, W5, M2, M4 e M5 são da `I120` (evento `pull_request` de 2026-11-05) e continuam a representar a pipeline atual: os passos que bloquearam e as suas condições não mudaram desde então. As alterações posteriores só acrescentaram passos: no mobile, a `I075` acrescentou o teste gerado de todos os ficheiros de `lib/` e o filtro do âmbito da cobertura, e a versão do Flutter foi fixada em 3.47.x; a `I079` e a `I080` acrescentaram os testes de sistema e, no mobile, a pasta `integration_test` ao `dart format`. A W6 e a M6 são das execuções de bloqueio da `I079` e da `I080`, e a W3 e a M3 foram feitas nesta Issue. Os Merge Requests de prova (web #3 a #5, #18 e #19; mobile #3 a #5, #12 e #13) foram fechados sem merge.

---

## 4. Backend

As evidências de `m3-relatorio-evidencias-pipeline-ci-cd-v01.md` (`I066`) continuam válidas e não são repetidas aqui: a execução de sucesso E1 (PR #40) e as execuções bloqueadas E2 (erro de build, QG-01), E3 (teste unitário falhado, QG-02), E4 (cobertura inferior a 70%, QG-04) e E5 (análise estática falhada, QG-05), com as capturas `01-execucao-sucesso.png` a `07-regra-protecao-main.png` da pasta `evidencias`.

Desde então, a pipeline do backend só mudou na `I136`: as ações passaram a estar fixadas pelo SHA do commit (sem alterar o que cada passo faz), o job `database-scripts` passou a verificar que os dados de demonstração são recusados sem `-v demo=1`, e o Dependabot passou a propor as atualizações das ações. Os passos e as condições dos quality gates QG-01 a QG-05 são os mesmos, por isso as execuções E2 a E5 continuam a demonstrar os bloqueios.

**B0 — execução atual da `main`.** A execução n.º 150 do workflow `CI` (<https://github.com/katch-lds/katch-backend/actions/runs/45228779571>), no push do merge da `I136` (`796f81e`, 2026-11-23 17:32), terminou com os três jobs com sucesso:

| Job | Resultado |
| --- | --- |
| `build-and-test` | Build sem avisos; 1 398 testes unitários e 826 testes de integração passados (1 ignorado); cobertura de linhas de 99,7% no âmbito do QG-04 (mínimo de 70%) |
| `static-analysis` | «QUALITY GATE STATUS: PASSED» (Quality Gate «Katch QG-05») |
| `database-scripts` | Dados de demonstração recusados sem `-v demo=1`; esquema e dados criados duas vezes; 17 tabelas e volumes do P18 verificados; reposição e nova criação |

É a versão do backend usada pelos testes de sistema dos dois frontends (secções 5.6 e 6.6).

**Merge Requests do Dependabot.** Os quatro Merge Requests abertos pelo Dependabot a 2026-11-23 (#48 a #51, execuções n.º 151 a 154) falham no passo «Configurar a instância SonarQube» com «Defina SONAR_ADMIN_PASSWORD»: o GitHub não passa os secrets do repositório às execuções do Dependabot. É o bloqueio previsto quando falta o secret (descrição da pipeline, secção 10); as atualizações das ações não foram integradas.

---

## 5. Frontend web

### 5.1. W1 — execução de sucesso

| Campo | Informação |
| --- | --- |
| Evento | Push na `main` (merge do PR [#17](https://github.com/katch-lds/katch-frontend-web/pull/17), `I079`), 2026-11-25 00:26 |
| Execução | CI n.º 44: <https://github.com/katch-lds/katch-frontend-web/actions/runs/45518041425> |
| Commit | `bc87dbc` — merge da `I079` sobre a refatoração da `I134` |
| `build-and-test` | Sucesso (3 min 33 s): build, ESLint e Prettier sem ocorrências; 64 suites e 660 testes Jest passados, cobertura de linhas de 99,62% (mínimo de 40%); 40 testes de sistema Playwright passados (QG-06) |
| `static-analysis` | Sucesso (2 min 25 s): «QUALITY GATE STATUS: PASSED»; 7 485 linhas de código, fiabilidade A, segurança A, manutenção A, duplicação 0,0%, 0 problemas e 0 security hotspots (relatório de análise estática do frontend web, `I124`) |

![W1 — execução de sucesso](evidencias/i125-web-01-execucao-sucesso.png)

A execução de sucesso da `I120` (PR #2, [42114963370](https://github.com/katch-lds/katch-frontend-web/actions/runs/42114963370)) e a captura do Quality Gate dessa altura (`i120-web-02-quality-gate-sonarqube.png`) continuam no relatório da `I120`.

### 5.2. W2 — build falhado (QG-01)

| Campo | Informação |
| --- | --- |
| Merge Request | <https://github.com/katch-lds/katch-frontend-web/pull/3> (fechado sem merge) |
| Execução | <https://github.com/katch-lds/katch-frontend-web/actions/runs/42116725708> |
| Commit | `c487c25` — «[I120] test(ci): prova de bloqueio QG-01, erro de build intencional no frontend web (não integrar)» (2026-11-05 21:46) |
| Alteração | `const erroDeCompilacao: number = 'I120';` em `src/App.tsx` |
| Causa do bloqueio | `build-and-test` falha no passo «QG-01 Build (tsc e Vite)» e os passos seguintes não correm. O `static-analysis` passa: os testes usam o Babel, que não verifica os tipos. |

![W2 — bloqueio por build falhado](evidencias/i120-web-03-bloqueio-erro-build.png)

### 5.3. W3 — teste unitário falhado

| Campo | Informação |
| --- | --- |
| Merge Request | <https://github.com/katch-lds/katch-frontend-web/pull/19> (fechado sem merge) |
| Execução | CI n.º 45: <https://github.com/katch-lds/katch-frontend-web/actions/runs/46333314476> |
| Commit | `b221bc8e2029e24af65599f9868997005cce4a95` — «[I125] test(ci): prova de bloqueio dos testes unitários, teste falhado no frontend web (não integrar)» (2026-11-30 01:09), sobre a `main` `bc87dbc` |
| Alteração | `src/utils/i125-teste-falhado.test.ts`: um teste que espera que `trimTrailingSlashes('http://exemplo.pt/')` devolva o endereço com a barra final |
| Causa do bloqueio | O build, o ESLint e o Prettier passam; o Jest termina com 1 teste falhado e 660 passados (esperado `"http://exemplo.pt/"`, recebido `"http://exemplo.pt"`), e `build-and-test` falha no passo «Testes unitários e cobertura de linhas ≥ 40% (Jest)»; os passos dos testes de sistema não correm. O `static-analysis` falha também, no passo «QG-05 Testes para a cobertura importada», que corre os mesmos testes (como na W4), e a análise SonarQube não chega a correr. O PR mostra os checks obrigatórios falhados e *Merging is blocked*. |

![W3 — bloqueio por teste unitário falhado](evidencias/i125-web-02-bloqueio-teste-falhado.png)

### 5.4. W4 — cobertura inferior a 40%

| Campo | Informação |
| --- | --- |
| Merge Request | <https://github.com/katch-lds/katch-frontend-web/pull/4> (fechado sem merge) |
| Execução | <https://github.com/katch-lds/katch-frontend-web/actions/runs/42116777547> |
| Commit | `d13c1eb` — «[I120] test(ci): prova de bloqueio da cobertura, testes retirados no frontend web (não integrar)» (2026-11-05 21:47) |
| Alteração | Retirados `ApiError.test.ts`, `ConnectionMonitor.test.ts`, `HttpApiClient.test.ts`, `PollingLoop.test.ts` e `SessionStore.test.ts` |
| Causa do bloqueio | Os testes que restam passam, mas o Jest termina sem sucesso porque a cobertura de linhas fica abaixo de 40% (`coverageThreshold`). O `static-analysis` falha também, no passo que corre os mesmos testes para a cobertura importada. |

![W4 — bloqueio por cobertura inferior a 40%](evidencias/i120-web-04-bloqueio-cobertura.png)

### 5.5. W5 — análise estática falhada (QG-05)

| Campo | Informação |
| --- | --- |
| Merge Request | <https://github.com/katch-lds/katch-frontend-web/pull/5> (fechado sem merge) |
| Execução | <https://github.com/katch-lds/katch-frontend-web/actions/runs/42123724658> |
| Commit | `9516a4f` — «[I120] test(ci): prova de bloqueio QG-05, cópia atualizada para a versão entregue (não integrar)» (2026-11-05 22:42) |
| Alteração | `src/api/HttpApiClientCopia.ts`: cópia integral do `HttpApiClient.ts`, com outro nome de classe |
| Causa do bloqueio | `build-and-test` passa. O `static-analysis` falha no passo «QG-05 Análise SonarQube e Quality Gate»: a densidade de linhas duplicadas ultrapassa os 3% da condição do Quality Gate. |

![W5 — bloqueio por análise estática falhada](evidencias/i120-web-05-bloqueio-analise-estatica.png)

### 5.6. W6 — teste de sistema falhado (QG-06)

| Campo | Informação |
| --- | --- |
| Merge Request | <https://github.com/katch-lds/katch-frontend-web/pull/18> (fechado sem merge a 2026-11-24) |
| Execução | CI n.º 41: <https://github.com/katch-lds/katch-frontend-web/actions/runs/45383354516> |
| Commit | `f75eed1` — «[I079] test(web): teste de sistema falhado para demonstrar o bloqueio do QG-06» (2026-11-24), no ramo `joao-borguem/test/i079-web-qg06-teste-falhado` |
| Alteração | `e2e/sw-01-sessao.spec.ts`: o SW-01a espera o endereço `/vagas-inexistente` depois do início de sessão |
| Causa do bloqueio | O build, o ESLint, o Prettier e os testes Jest passam; `build-and-test` falha no passo «QG-06 Testes de sistema (Playwright)», com o SW-01a falhado. O `static-analysis` passa. O PR mostra o check obrigatório falhado e *Merging is blocked*. |

![W6 — bloqueio por teste de sistema falhado](evidencias/i125-web-03-bloqueio-testes-sistema.png)

---

## 6. Frontend mobile

### 6.1. M1 — execução de sucesso

| Campo | Informação |
| --- | --- |
| Evento | Push na `main` (merge do PR [#11](https://github.com/katch-lds/katch-frontend-mobile/pull/11), `I080`), 2026-11-29 16:22 |
| Execução | CI n.º 28: <https://github.com/katch-lds/katch-frontend-mobile/actions/runs/46283668128> |
| Commit | `2b28d7d` — merge da `I080` sobre a refatoração da `I135` |
| `build-and-test` | Sucesso (11 min 6 s), com o Flutter 3.47.9: 321 testes unitários e de widget passados; cobertura de linhas de 98,7% (2 941 de 2 981 linhas; mínimo de 40%); APK de depuração construído (QG-01); 21 testes de sistema passados no emulador (QG-07) |
| `static-analysis` | Sucesso (53 s): «Formatted 175 files (0 changed)» e «No issues found!» |

![M1 — execução de sucesso](evidencias/i125-mobile-01-execucao-sucesso.png)

A execução de sucesso da `I120` (PR #2) e a captura dessa altura (`i120-mobile-01-execucao-sucesso.png`) continuam no relatório da `I120`.

### 6.2. M2 — build falhado (QG-01)

| Campo | Informação |
| --- | --- |
| Merge Request | <https://github.com/katch-lds/katch-frontend-mobile/pull/3> (fechado sem merge) |
| Execução | <https://github.com/katch-lds/katch-frontend-mobile/actions/runs/42116440559> |
| Commit | `7afc7ed` — «[I120] test(ci): prova de bloqueio QG-01, erro de build intencional no frontend mobile (não integrar)» (2026-11-05 21:48) |
| Alteração | `final int erroDeCompilacao = 'I120';` em `lib/main.dart` |
| Causa do bloqueio | Os testes passam (não carregam o `main.dart`), mas `build-and-test` falha no passo «QG-01 Build (APK de depuração)». O `static-analysis` falha também no `flutter analyze`, que assinala o mesmo erro de tipos. |

![M2 — bloqueio por build falhado](evidencias/i120-mobile-02-bloqueio-erro-build.png)

### 6.3. M3 — teste unitário falhado

| Campo | Informação |
| --- | --- |
| Merge Request | <https://github.com/katch-lds/katch-frontend-mobile/pull/13> (fechado sem merge) |
| Execução | CI n.º 29: <https://github.com/katch-lds/katch-frontend-mobile/actions/runs/46333511603> |
| Commit | `4e88a199b9b59e80782b2f85c96e8a625d9dee7e` — «[I125] test(ci): prova de bloqueio dos testes unitários, teste falhado no frontend mobile (não integrar)» (2026-11-30 01:12), sobre `2849e27` (a `main` antes do merge da `I080`; por isso a captura mostra também o ramo desatualizado face à `main`, o que não altera a causa do bloqueio) |
| Alteração | `test/i125_teste_falhado_test.dart`: um teste que espera que `trimTrailingSlashes('http://exemplo.pt/')` devolva o endereço com a barra final |
| Causa do bloqueio | `build-and-test` falha no passo «Testes unitários e de widget, com cobertura»: 321 testes passados e 1 falhado (esperado `'http://exemplo.pt/'`, obtido `'http://exemplo.pt'`); a cobertura, o build e os testes de sistema não correm. O `static-analysis` passa. O PR mostra o check obrigatório falhado e *Merging is blocked*. |

![M3 — bloqueio por teste unitário falhado](evidencias/i125-mobile-02-bloqueio-teste-falhado.png)

### 6.4. M4 — cobertura inferior a 40%

| Campo | Informação |
| --- | --- |
| Merge Request | <https://github.com/katch-lds/katch-frontend-mobile/pull/5> (fechado sem merge) |
| Execução | <https://github.com/katch-lds/katch-frontend-mobile/actions/runs/42116616608> |
| Commit | `090ec64` — «[I120] test(ci): prova de bloqueio da cobertura, testes retirados no frontend mobile (não integrar)» (2026-11-05 21:49) |
| Alteração | Retirados os testes do `ApiErrorDto`, do `ConnectionMonitor`, do `PollingLoop` e do `AppConfig`; o teste do cliente da API fica reduzido à criação do cliente |
| Causa do bloqueio | Os testes que restam passam, mas `build-and-test` falha no passo «Cobertura de linhas ≥ 40%», com a anotação «Cobertura insuficiente». O `static-analysis` passa. |

![M4 — bloqueio por cobertura inferior a 40%](evidencias/i120-mobile-03-bloqueio-cobertura.png)

### 6.5. M5 — análise estática falhada (QG-05)

| Campo | Informação |
| --- | --- |
| Merge Request | <https://github.com/katch-lds/katch-frontend-mobile/pull/4> (fechado sem merge) |
| Execução | <https://github.com/katch-lds/katch-frontend-mobile/actions/runs/42116557654> |
| Commit | `8d6d313` — «[I120] test(ci): prova de bloqueio QG-05, print no código do frontend mobile (não integrar)» (2026-11-05 21:50) |
| Alteração | `print('Prova de bloqueio da I120');` em `lib/main.dart` |
| Causa do bloqueio | `build-and-test` passa, mas o `static-analysis` falha no passo «QG-05 Análise estática (Dart analyzer com flutter_lints)»: a regra `avoid_print` gera uma ocorrência de nível info, tratada como erro por `--fatal-infos`. |

![M5 — bloqueio por análise estática falhada](evidencias/i120-mobile-04-bloqueio-analise-estatica.png)

### 6.6. M6 — teste de sistema falhado (QG-07)

| Campo | Informação |
| --- | --- |
| Merge Request | <https://github.com/katch-lds/katch-frontend-mobile/pull/12> (fechado sem merge a 2026-11-27) |
| Execução | CI n.º 26: <https://github.com/katch-lds/katch-frontend-mobile/actions/runs/45996991753> |
| Commit | `5a9c93b` — «[I080] test(mobile): teste falhado para demonstrar o bloqueio do QG-07 (não integrar)» (2026-11-27), no ramo `joao-borguem/test/i080-mobile-qg07-teste-falhado` |
| Alteração | `integration_test/scenarios/sm_17_falha_ligacao.dart`: o SM-17a passa a exigir a indicação da falha de ligação em 1 ms, em vez de 10 s |
| Causa do bloqueio | Os testes unitários, a cobertura e o build passam; `build-and-test` falha no passo «QG-07 Testes de sistema (integration_test)», com 20 testes passados e o SM-17a falhado. O `static-analysis` passa. O PR mostra o check obrigatório falhado e *Merging is blocked*. |

![M6 — bloqueio por teste de sistema falhado](evidencias/i125-mobile-03-bloqueio-testes-sistema.png)

---

## 7. Regras de proteção da `main`

Os rulesets foram consultados na API do GitHub a 2026-11-30: cada repositório tem o ruleset «Protect main», ativo e aplicado ao ramo predefinido, com «Restrict deletions», «Block force pushes», Pull Request obrigatório com 1 aprovação e revisão do code owner, e os checks obrigatórios do GitHub Actions com o ramo atualizado antes do merge: `build-and-test`, `static-analysis` e `database-scripts` no backend; `build-and-test` e `static-analysis` nos frontends. São as regras das capturas da `I066` e da `I120`, que continuam válidas:

![Regra de proteção da main do katch-backend](evidencias/07-regra-protecao-main.png)

![Ruleset «Protect main» do katch-frontend-web](evidencias/i120-web-06-regra-protecao-main.png)

![Ruleset «Protect main» do katch-frontend-mobile](evidencias/i120-mobile-05-regra-protecao-main.png)

Em todas as execuções de bloqueio dos frontends, o Merge Request mostra o check obrigatório falhado com a marca *Required* e *Merging is blocked*, com o botão de merge indisponível. A mensagem refere também a revisão do code owner, que é outra condição da mesma regra; mesmo com essa aprovação, o merge continuaria impedido enquanto um check obrigatório falhasse.

---

## 8. Credenciais e limitações

- **Credenciais:** os secrets (`SONAR_ADMIN_PASSWORD` no backend e no web; `E2E_DEMO_PASSWORD` e `E2E_ADMIN_PASSWORD` no web) e os valores gerados em cada execução (token SonarQube, segredo JWT e, no mobile, a palavra-passe do Administrador) ficam mascarados nos registos. Nenhuma captura nem nenhum ficheiro da pasta `m4-v02` contém segredos; a palavra-passe `postgres` das bases dos jobs é a dos contentores temporários do runner.
- **Backend:** as execuções E1 a E5 são de m3 (secção 4); a pipeline do backend não mudou nos quality gates desde então.
- **Dependabot:** os Merge Requests do Dependabot no backend falham na configuração do SonarQube por não terem acesso ao secret (secção 4); estão abertos e não foram integrados.
- **Capturas:** as capturas da `I066` e da `I120` são reutilizadas para as execuções e as regras que não mudaram; as capturas `i125-*` são desta Issue.
