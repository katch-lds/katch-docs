# Descrição da Pipeline CI/CD — Katch

**Unidade curricular:** Laboratório de Desenvolvimento de Software — LDS  
**Milestone:** `m4`  
**Ficheiro:** `m4-descricao-pipeline-ci-cd-v02.md`  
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
| Documentos de origem | Regulamento Interno do Grupo v02 (secções 10.4, 11, 11.4 e 11.6; QG-01 a QG-07); `m2-convencoes-codigo-quality-gates-v01.md` (secções 5 a 7); `m3-descricao-pipeline-ci-cd-v01.md` (backend, `I066`); `m4-relatorio-evidencias-pipeline-ci-cd-frontends-v01.md` (frontends, `I120`); `m4-plano-testes-frontend-web-v01.md` e `m4-plano-testes-frontend-mobile-v01.md` (secções 5 e 12) |
| Ficheiros descritos | `.github/workflows/ci.yml` da `main` de cada repositório: `katch-lds/katch-backend` em `796f81e` (merge da `I136`), `katch-lds/katch-frontend-web` em `bc87dbc` (merge da `I079`) e `katch-lds/katch-frontend-mobile` em `2b28d7d` (merge da `I080`) |
| Cópia arquivada | `04-artefactos-tecnicos/04.16-ci-cd/m4-v02`, com os ficheiros de cada repositório nas mesmas posições (secção 12) |
| Evidências | `m4-relatorio-evidencias-pipeline-ci-cd-v02.md` |

### 1.1. Histórico de versões

| Versão | Data | Descrição das alterações | Issue |
| --- | --- | --- | --- |
| v01 | 2026-11-03 | `m3-descricao-pipeline-ci-cd-v01.md`: gatilhos, ambientes, etapas, testes, análise estática, quality gates QG-01 a QG-05, artefactos, bloqueios, tratamento de falhas e credenciais da pipeline do backend. | `I066` |
| v02 | 2026-11-30 | Pipelines dos três componentes (backend, frontend web e frontend mobile): alterações do backend desde a v01 (`I136`: ações fixadas por SHA, Dependabot e recusa dos dados de demonstração sem `-v demo=1`); pipelines dos frontends (`I120`), com os testes de sistema QG-06 (`I079`) e QG-07 (`I080`); QG-05 do mobile sem SonarQube (Regulamento Interno v02); regras de proteção da `main`; cópia arquivada `m4-v02` reorganizada com os ficheiros nas posições dos repositórios. | `I125` |

---

## 2. Objeto

Cada repositório de código tem um workflow `CI` (`.github/workflows/ci.yml`) que verifica automaticamente cada Merge Request para a `main` contra os quality gates do Regulamento Interno aplicáveis ao componente e impede a integração quando algum falha. Os três seguem o mesmo modelo: a pipeline do backend (`I066`) serviu de base às dos frontends (`I120`), que a `I079` e a `I080` completaram com os testes de sistema.

| Componente | Repositório | Jobs obrigatórios | Quality gates |
| --- | --- | --- | --- |
| Backend (.NET 10) | `katch-lds/katch-backend` | `build-and-test`, `static-analysis`, `database-scripts` | QG-01 a QG-05 e os scripts da base de dados |
| Frontend web (React e TypeScript) | `katch-lds/katch-frontend-web` | `build-and-test`, `static-analysis` | QG-01, QG-05, QG-06 e cobertura mínima de 40% |
| Frontend mobile (Flutter) | `katch-lds/katch-frontend-mobile` | `build-and-test`, `static-analysis` | QG-01, QG-05, QG-07 e cobertura mínima de 40% |

A pipeline é de integração contínua (CI). Não há entrega contínua (CD): nenhuma execução publica automaticamente a aplicação num servidor. A instalação e a publicação estão descritas no manual de instalação (`I082`) e na documentação de deployment e release (`I085`). Os artefactos de cada execução ficam disponíveis no GitHub Actions (secção 9).

---

## 3. Gatilhos

Os três workflows têm os mesmos gatilhos:

| Evento | Quando | Objetivo |
| --- | --- | --- |
| `pull_request` para a `main` | Ao abrir, atualizar ou reabrir um Merge Request | Verificar o resultado da integração antes do merge (Regulamento Interno, secção 10.4). É este o evento que bloqueia a integração. |
| `push` na `main` | Depois de cada merge | Confirmar que a `main` continua a cumprir os quality gates. |
| `workflow_dispatch` | Manualmente, em *Actions* | Repetir a verificação sem alterar o código. |

Execuções concorrentes do mesmo ramo são canceladas pela mais recente (`concurrency: ci-${{ github.ref }}`), e as pipelines só têm permissão de leitura do repositório (`permissions: contents: read`).

No backend, o Dependabot (`.github/dependabot.yml`, `I136`) abre uma vez por semana um Merge Request com a nova versão de cada ação do GitHub Actions, que segue a revisão e a pipeline como qualquer outro (secção 10).

---

## 4. Ambientes

Todos os jobs correm em runners `ubuntu-latest` do GitHub Actions, com serviços em contentores criados para cada execução e apagados no fim.

| Repositório | Job | Serviços | Ferramentas |
| --- | --- | --- | --- |
| backend | `build-and-test` | — | .NET SDK do `global.json` (10.0.401, `rollForward: latestFeature`); ferramentas locais do `.config/dotnet-tools.json` (`dotnet-reportgenerator-globaltool` 5.5.11) |
| backend | `static-analysis` | `sonarqube:26.10.0.133078-community` (porto 9000) | .NET SDK, Java 21 (Temurin), `dotnet-sonarscanner` 11.3.0 |
| backend | `database-scripts` | `postgres:18` | `psql` |
| web | `build-and-test` | `postgres:18` (base da API dos testes de sistema) | Node.js 24 (com a cache do npm); .NET SDK 10.0.x e o `katch-backend` em `796f81e` (API dos testes de sistema); Playwright com o Chromium |
| web | `static-analysis` | `sonarqube:26.10.0.133078-community` (porto 9000) | Node.js 24; `SonarSource/sonarqube-scan-action@v5` (SonarScanner CLI) |
| mobile | `build-and-test` | `postgres:18` (base da API dos testes de sistema) | Flutter 3.47.x do canal stable (`subosito/flutter-action@v2`, com cache; 3.47.9 na última execução), Java 17 (Temurin) para o Gradle; .NET SDK 10.0.x e o `katch-backend` em `796f81e`; emulador Android API 34, `x86_64`, com KVM (`reactivecircus/android-emulator-runner@v2`) |
| mobile | `static-analysis` | — | Flutter 3.47.x (Dart analyzer e `dart format`) |

As instâncias SonarQube são self-hosted pelo grupo e efémeras: são configuradas em cada execução por `scripts/sonarqube/configure.sh` (secção 6.2), o que torna a configuração reproduzível e versionada com o código. No backend, a mesma imagem pode ser usada localmente com `scripts/sonarqube/docker-compose.yml`.

**API nos testes de sistema dos frontends.** O job `build-and-test` de cada frontend obtém o `katch-backend` numa versão fixa (`796f81e`, a `main` da `I136`), cria a base no PostgreSQL 18 com os scripts `01-create-schema.sql`, `02-seed-reference-data.sql` e `03-seed-demo-data.sql` (com `-v demo=1`) e arranca a API com `dotnet run` (perfil `http`, porto 5180). A versão fixa evita que uma alteração no backend faça falhar a pipeline de um frontend que não mudou; para testar outra versão, define-se a variável do repositório `KATCH_BACKEND_REF`. Os limites de pedidos por IP da API (`Limits__*`) são alargados só nesta instância de teste, porque os cenários criam contas e iniciam sessão a partir do mesmo IP em poucos minutos (ERR-14, `I136`). O segredo JWT é gerado em cada execução (`openssl rand -hex 32`).

---

## 5. Etapas

### 5.1. Backend

**Job `build-and-test` (QG-01 a QG-04)**

| N.º | Passo | Comando | Quality gate |
| --- | --- | --- | --- |
| 1 | Obter o código e instalar o .NET | `actions/checkout` e `actions/setup-dotnet` com o `global.json` | — |
| 2 | Restore | `dotnet restore` e `dotnet tool restore` | — |
| 3 | QG-01 Build (analisadores como erro) | `dotnet build --no-restore --configuration Release -warnaserror` | QG-01; QG-05 (Roslyn Analyzers e StyleCop) |
| 4 | QG-01 Verificar formatação | `dotnet format --verify-no-changes --no-restore` | QG-01 |
| 5 | QG-02 Testes unitários | `dotnet test tests/Katch.Backend.UnitTests` com o logger `trx` (`unitarios.trx`) e a recolha de cobertura (`coverlet.runsettings`) | QG-02 |
| 6 | QG-03 Testes de integração | `dotnet test tests/Katch.Backend.IntegrationTests` com o logger `trx` (`integracao.trx`) e a recolha de cobertura | QG-03 |
| 7 | QG-04 Relatório de cobertura | `reportgenerator` sobre os relatórios Cobertura dos dois projetos, com os filtros do âmbito do QG-04 (`COVERAGE_FILE_FILTERS`) | QG-04 |
| 8 | QG-04 Cobertura de linhas ≥ 70% | Lê `linecoverage` do `Summary.json` e falha se for inferior a `COVERAGE_THRESHOLD` (70) | QG-04 |
| 9 | Publicar resultados e cobertura | Artefactos `test-results` e `coverage-report` (sempre, mesmo com falhas) | — |

**Job `static-analysis` (QG-05)**

| N.º | Passo | Comando | Quality gate |
| --- | --- | --- | --- |
| 1 | Obter o código e instalar o .NET e o Java | `actions/checkout` com `fetch-depth: 0` (atribuição das linhas); `actions/setup-dotnet`; `actions/setup-java` (Temurin 21) | — |
| 2 | Restore | `dotnet restore` e `dotnet tool restore` | — |
| 3 | Configurar a instância SonarQube | `bash scripts/sonarqube/configure.sh` (secção 6.2) | — |
| 4 | QG-05 Iniciar a análise | `dotnet-sonarscanner begin` com a chave `katch-backend`, os relatórios de cobertura (OpenCover) e de testes (`trx`), as exclusões de cobertura, os falsos positivos justificados (secção 6.4) e `sonar.qualitygate.wait=true` | QG-05 |
| 5 | QG-05 Build analisado e testes para a cobertura importada | `dotnet build` e `dotnet test` dos dois projetos | QG-05 |
| 6 | QG-05 Concluir a análise e verificar o Quality Gate | `dotnet-sonarscanner end`: falha se o Quality Gate falhar | QG-05 |
| 7 | Exportar e publicar o relatório SonarQube | `bash scripts/sonarqube/export-report.sh` e artefacto `sonarqube-report` (sempre) | — |

**Job `database-scripts`**

| N.º | Passo | O que verifica |
| --- | --- | --- |
| 1 | Recusar os dados de demonstração sem `-v demo=1` (`I136`) | O `03-seed-demo-data.sql` falha se não receber `-v demo=1` e não cria utilizadores além do Administrador (SEG-014) |
| 2 | Criar o esquema e carregar os dados iniciais duas vezes | Idempotência dos scripts `01` a `03` |
| 3 | Verificar tabelas e volumes do P18 | `04-verify.sql`; 17 tabelas; sem a tabela `notification`; pelo menos 50 vagas publicadas |
| 4 | Repor e criar de novo | `00-reset-schema.sql` deixa o esquema vazio; os scripts `01` a `03` voltam a criá-lo |

Desde a v01, as ações do backend estão fixadas pelo SHA do commit, com a versão em comentário (por exemplo, `actions/checkout@11d5960… # v4.4.0`), porque uma tag pode ser movida (SEG-017, `I136`); o Dependabot propõe as atualizações (secção 3).

### 5.2. Frontend web

**Job `build-and-test` (QG-01, QG-05, cobertura e QG-06)**

| N.º | Passo | Comando | Quality gate |
| --- | --- | --- | --- |
| 1 | Obter o código e instalar o Node.js | `actions/checkout@v4`; `actions/setup-node@v4` (Node.js 24, cache do npm) | — |
| 2 | Instalar dependências | `npm ci` (versões do `package-lock.json`) | — |
| 3 | QG-01 Build (tsc e Vite) | `npm run build`: `tsc -b` (tipos da aplicação e dos testes) e `vite build` | QG-01 |
| 4 | QG-05 ESLint | `npm run lint`: `eslint . --max-warnings 0` | QG-05 |
| 5 | QG-05 Prettier | `npm run format:check`: `prettier --check .` | QG-05 |
| 6 | Testes unitários e cobertura de linhas ≥ 40% (Jest) | `npm run test:coverage -- --ci`; o Jest falha com um teste falhado ou com a cobertura de linhas abaixo de 40% (`coverageThreshold`) | Cobertura (Regulamento Interno, secção 11.5) |
| 7 | Resumo da cobertura | Escreve a cobertura de linhas no resumo da execução (sempre) | — |
| 8 | QG-06 Obter o `katch-backend` | `actions/checkout@v4` do `katch-backend` em `796f81e` (ou `KATCH_BACKEND_REF`), na pasta `katch-backend`; instala o .NET 10 | QG-06 |
| 9 | QG-06 Base de dados com os dados de demonstração | Scripts `01` a `03` com `-v demo=1` | QG-06 |
| 10 | QG-06 Palavras-passe das contas de teste | As contas `@demo.katch.pt` e o Administrador recebem resumos novos (formato V3 do ASP.NET Core Identity) das palavras-passe dos secrets `E2E_DEMO_PASSWORD` e `E2E_ADMIN_PASSWORD`; o ficheiro SQL temporário é apagado | QG-06 |
| 11 | QG-06 Arrancar a API | `dotnet run` em segundo plano, com o CORS para `http://localhost:4173`, os limites alargados e o segredo JWT gerado; espera até 3 minutos pelo Swagger | QG-06 |
| 12 | QG-06 Testes de sistema (Playwright) | `npx playwright install --with-deps chromium` e `npx playwright test`: o Playwright constrói o frontend com a API local e serve-o com `vite preview` (porto 4173); os cenários SW-01 a SW-21 (40 testes) correm por ordem num só worker | QG-06 |
| 13 | Publicar relatórios e registo da API | Artefactos `playwright-report` e `coverage-report`; últimas 200 linhas do `api.log` no registo (sempre) | — |

**Job `static-analysis` (QG-05)**

| N.º | Passo | Comando | Quality gate |
| --- | --- | --- | --- |
| 1 | Obter o código e instalar dependências | `actions/checkout@v4` com `fetch-depth: 0`; Node.js 24; `npm ci` | — |
| 2 | Configurar a instância SonarQube | `bash scripts/sonarqube/configure.sh`, com `SONAR_LANGUAGES='ts js'` | — |
| 3 | QG-05 Testes para a cobertura importada | `npm run test:coverage -- --ci` (relatório `coverage/lcov.info`) | QG-05 |
| 4 | QG-05 Análise SonarQube e Quality Gate | `SonarSource/sonarqube-scan-action@v5` com o `sonar-project.properties` (`sonar.qualitygate.wait=true`) e a versão `github.sha` | QG-05 |
| 5 | Exportar e publicar o relatório SonarQube | `export-report.sh` (resumo também no resumo da execução) e artefacto `sonarqube-report` (sempre) | — |

### 5.3. Frontend mobile

**Job `build-and-test` (cobertura, QG-01 e QG-07)**

| N.º | Passo | Comando | Quality gate |
| --- | --- | --- | --- |
| 1 | Obter o código e instalar o Flutter | `actions/checkout@v4`; `subosito/flutter-action@v2` (3.47.x, stable, cache); `flutter --version` | — |
| 2 | Instalar dependências | `flutter pub get` (versões do `pubspec.lock`) | — |
| 3 | Teste de todos os ficheiros de `lib/` atualizado | `dart run tool/coverage_all_files.dart --check`: falha se o `test/coverage_all_files_test.dart` gerado não importar todos os ficheiros do âmbito da cobertura | Cobertura |
| 4 | Testes unitários e de widget, com cobertura | `flutter test --coverage`: falha com um teste falhado | Cobertura (testes) |
| 5 | Retirar do `lcov.info` os ficheiros excluídos | `dart run tool/filter_lcov.dart coverage/lcov.info` (âmbito do plano de testes, secção 10, em `tool/coverage_scope.dart`) | Cobertura |
| 6 | Cobertura de linhas ≥ 40% | Soma `LF` e `LH` do `lcov.info`; falha abaixo de `COVERAGE_THRESHOLD` (40), com a anotação «Cobertura insuficiente» | Cobertura (Regulamento Interno, secção 11.5) |
| 7 | Publicar relatório de cobertura | Artefacto `coverage-report` (sempre) | — |
| 8 | QG-01 Build (APK de depuração) | Java 17; `flutter build apk --debug --dart-define=API_BASE_URL=…` | QG-01 |
| 9 | QG-07 Obter o `katch-backend`, base de dados e API | Como no web (passos 8, 9 e 11), sem o CORS | QG-07 |
| 10 | QG-07 Palavra-passe do Administrador | Gerada em cada execução (`openssl`), mascarada (`::add-mask::`), passada ao passo seguinte por `GITHUB_ENV` e aplicada ao Administrador como resumo V3; o ficheiro SQL temporário é apagado | QG-07 |
| 11 | QG-07 Ativar o KVM | Regra `udev` para o `/dev/kvm`, necessária ao emulador `x86_64` | QG-07 |
| 12 | QG-07 Testes de sistema (`integration_test`) | Emulador Android API 34 sem janela, animações desligadas; `flutter test integration_test --dart-define=API_BASE_URL=http://10.0.2.2:5180 --dart-define=E2E_ADMIN_PASSWORD=… --file-reporter json:integration-test-report.json` (cenários SM-01 a SM-17, 21 testes) | QG-07 |
| 13 | Resumo e relatório dos testes de sistema | Contagem de testes passados e falhados no resumo da execução; artefacto `integration-test-report` com o relatório JSON e o `api.log` (sempre) | — |

O emulador chega à API do runner por `http://10.0.2.2:5180`; a variante de depuração da app permite HTTP sem TLS só para esse endereço (`android/app/src/debug/res/xml/network_security_config.xml`), e a variante de produção continua a exigir HTTPS.

**Job `static-analysis` (QG-05)**

| N.º | Passo | Comando | Quality gate |
| --- | --- | --- | --- |
| 1 | Obter o código, instalar o Flutter e as dependências | Como no `build-and-test` (passos 1 e 2) | — |
| 2 | QG-05 Formatação (`dart format`) | `dart format --output=none --set-exit-if-changed lib test tool integration_test` | QG-05 |
| 3 | QG-05 Análise estática (Dart analyzer com `flutter_lints`) | `flutter analyze --fatal-infos --fatal-warnings` | QG-05 |

### 5.4. Dependências entre jobs

Em cada repositório, os jobs correm em paralelo e são independentes: um job que falha não impede os outros de correr, para que cada execução mostre todos os quality gates que falham. Dentro de um job, um passo que falha termina o job; os passos seguintes não correm, exceto os de resumo e de publicação de artefactos (`if: always()`). Os tempos máximos são de 30 e 40 minutos no backend, 45 e 30 no web e 75 e 15 no mobile (`build-and-test` e `static-analysis`).

---

## 6. Testes, cobertura e análise estática

### 6.1. Testes e cobertura

| Componente | Testes | Cobertura | Limiar |
| --- | --- | --- | --- |
| Backend | Unitários e de integração (xUnit v3), em passos separados, com relatório `trx` (QG-02 e QG-03); os de integração usam SQLite em memória (`WebApplicationFactory`) | coverlet (`coverlet.runsettings`: Cobertura e OpenCover) e reportgenerator; âmbito `Controllers`, `Services`, `Repositories` e `Domain` (`COVERAGE_FILE_FILTERS` e `sonar.coverage.exclusions`) | 70% de linhas (QG-04) |
| Frontend web | Unitários e de componentes (Jest 30 e Testing Library); de sistema (Playwright, QG-06) | Jest (`coverageThreshold`), sobre `src/**/*.{ts,tsx}` sem o arranque, a leitura do ambiente e os tipos (plano de testes, secção 10) | 40% de linhas |
| Frontend mobile | Unitários e de widget (`flutter test`); de sistema (`integration_test` no emulador, QG-07) | `flutter test --coverage`, com o teste gerado que importa todos os ficheiros de `lib/` e o filtro do `tool/filter_lcov.dart` (plano de testes, secção 10) | 40% de linhas |

Na pipeline, os testes de sistema (QG-06 e QG-07) correm sobre a API real e os dados de demonstração; os cenários criam, pela API, os dados de que precisam, com sufixos únicos.

### 6.2. Configuração do SonarQube (`scripts/sonarqube/configure.sh`)

O script do web parte do script do backend; os dois fazem o mesmo, exceto no passo 4:

1. Espera que a instância responda `UP` em `/api/system/status`.
2. Substitui a palavra-passe inicial do administrador pela do secret `SONAR_ADMIN_PASSWORD` (mascarada).
3. Cria o Quality Gate «Katch QG-05» só com as condições do grupo e define-o como predefinido.
4. Define como predefinido o Quality Profile «Sonar way» de cada linguagem, se existir com esse nome, e confirma que o predefinido pertence à família «Sonar way». No backend, a linguagem é o C#; no web, as linguagens vêm de `SONAR_LANGUAGES` (`ts js`) e o script falha se a instância não as analisar. Na Community Build 26.10, o perfil base chama-se «Sonar way core».
5. Gera um token, mascarado, e guarda-o em `SONAR_TOKEN` para os passos seguintes (localmente, em `.sonar-token`).

O `export-report.sh` exporta o Quality Gate, as medidas, os Quality Profiles, os problemas e os security hotspots em JSON e um resumo em Markdown, que também vai para o resumo da execução.

### 6.3. Quality Gate «Katch QG-05» (backend e web)

As condições aplicam-se ao código total, porque a instância é nova em cada execução; as classificações são as do modo MQR.

| Métrica | Condição de falha |
| --- | --- |
| `software_quality_reliability_rating` | Pior do que B |
| `software_quality_security_rating` | Pior do que A |
| `software_quality_maintainability_rating` | Pior do que A |
| `duplicated_lines_density` | Acima de 3% |

A cobertura não é condição do Quality Gate: é verificada no job `build-and-test` (QG-04 no backend; limiar de 40% nos frontends), para que cada causa de bloqueio apareça num só quality gate.

### 6.4. Falsos positivos e exclusões

As instâncias são efémeras, por isso os falsos positivos não podem ser marcados no painel. No backend estão registados no `ci.yml` (`sonar.issue.ignore.multicriteria`), por regra e por ficheiro concreto, e justificados no relatório de análise estática do backend: S6964 nos cinco pedidos com propriedades de tipo valor, S6932 nos três controladores com envio de ficheiros e S2068 no `FieldReasons`. O web não tem falsos positivos registados nem supressões no código; as exclusões (testes declarados como código de teste e exclusões da cobertura) estão no `sonar-project.properties` e justificadas no relatório de análise estática do frontend web (`I124`).

### 6.5. QG-05 do frontend mobile

O SonarQube Community Build não analisa Dart. O QG-05 do mobile é o Dart analyzer com `flutter_lints` (`analysis_options.yaml`, com `strict-casts` e `strict-raw-types`), executado com `--fatal-infos --fatal-warnings`, e o `dart format`, sem SonarQube (Regulamento Interno v02, secções 11.4 e 11.6; decisão de 2026-11-05 na `I120`; NC-033). Qualquer ocorrência do analisador, de nível info, warning ou error, ou qualquer ficheiro por formatar bloqueia o merge.

---

## 7. Quality gates e bloqueios

| Quality gate | Backend | Frontend web | Frontend mobile | Evidência na execução |
| --- | --- | --- | --- | --- |
| QG-01 Construção | «QG-01 Build» (`-warnaserror`) e «QG-01 Verificar formatação» | «QG-01 Build (tsc e Vite)» | «QG-01 Build (APK de depuração)» | Registo do passo |
| QG-02 Testes unitários (nos frontends, testes unitários sem código próprio) | «QG-02 Testes unitários» | Passo dos testes Jest (teste falhado) | «Testes unitários e de widget, com cobertura» | Registo do passo; `unitarios.trx` no backend |
| QG-03 Testes de integração | «QG-03 Testes de integração» | — | — | Registo e `integracao.trx` |
| QG-04 Cobertura (nos frontends, cobertura mínima de 40%) | «QG-04 Cobertura de linhas ≥ 70%» | Passo dos testes Jest (`coverageThreshold` de 40%) | «Cobertura de linhas ≥ 40%» | Anotação de cobertura insuficiente, resumo da execução e artefacto `coverage-report` |
| QG-05 Linter e análise estática | Analisadores no QG-01; «QG-05 Concluir a análise e verificar o Quality Gate» | «QG-05 ESLint», «QG-05 Prettier» e «QG-05 Análise SonarQube e Quality Gate» | «QG-05 Formatação (dart format)» e «QG-05 Análise estática» | Registo; no backend e no web, «QUALITY GATE STATUS: FAILED», resumo e artefacto `sonarqube-report` |
| QG-06 Testes de sistema web | — | «QG-06 Testes de sistema (Playwright)» | — | Registo e artefacto `playwright-report` |
| QG-07 Testes de sistema mobile | — | — | «QG-07 Testes de sistema (integration_test)» | Registo, resumo e artefacto `integration-test-report` |
| Scripts da base de dados | Job `database-scripts` | — | — | Registo do passo |

Os gates QG-02, QG-03 e QG-04 do Regulamento Interno são do backend. Nos frontends, os testes unitários e a cobertura mínima de 40% não têm código próprio na secção 11.6, mas bloqueiam como os gates codificados (planos de testes, secção 12).

**Bloqueio da integração.** Cada repositório tem o ruleset «Protect main», ativo e aplicado ao ramo predefinido:

| Regra | Backend | Web | Mobile |
| --- | --- | --- | --- |
| Checks obrigatórios (GitHub Actions), com o ramo atualizado antes do merge | `build-and-test`, `static-analysis`, `database-scripts` | `build-and-test`, `static-analysis` | `build-and-test`, `static-analysis` |
| Pull Request obrigatório | 1 aprovação e revisão do code owner | Igual | Igual |
| Code owner (`.github/CODEOWNERS`) | `@djDARKWAY` (João Coelho) | `@RobertoBatista28` (Roberto Baptista) | `@djDARKWAY` (João Coelho) |
| «Restrict deletions» e «Block force pushes» | Sim | Sim | Sim |

Com um check obrigatório falhado, o GitHub mostra *Merging is blocked* e o botão de merge fica indisponível. A aprovação pelo Revisor, a Autorização de Aceitação do Auditor e o merge por Merge Commit pelo Revisor seguem o Regulamento Interno (secção 10.4); o ruleset permite os três métodos de merge, e o Merge Commit é regra do grupo.

---

## 8. Execução local

| Componente | Comandos |
| --- | --- |
| Backend | `dotnet tool restore`; `dotnet build -warnaserror`; `dotnet format --verify-no-changes`; `dotnet test`; SonarQube com `docker compose -f scripts/sonarqube/docker-compose.yml up -d` e `configure.sh` |
| Web | `npm ci`; `npm run build`; `npm run lint`; `npm run format:check`; `npm run test:coverage`; `npm run test:e2e` com a API local e as variáveis `E2E_*` (README do `e2e`) |
| Mobile | `flutter pub get`; `dart format --output=none --set-exit-if-changed lib test tool integration_test`; `flutter analyze --fatal-infos --fatal-warnings`; `flutter test --coverage`; `flutter test integration_test` com um emulador e a API local (README do `integration_test`) |

---

## 9. Artefactos

| Repositório | Artefacto | Job | Conteúdo |
| --- | --- | --- | --- |
| backend | `test-results` | `build-and-test` | `unitarios.trx`, `integracao.trx` e relatórios de cobertura de cada projeto |
| backend | `coverage-report` | `build-and-test` | Relatório HTML, `Summary.json`, `Cobertura.xml` e `SummaryGithub.md` (também no resumo) |
| backend, web | `sonarqube-report` | `static-analysis` | `quality-gate.json`, `medidas.json`, `quality-profiles.json`, `problemas.json`, `hotspots.json`, `instancia.json` e `resumo.md` (também no resumo) |
| web | `coverage-report` | `build-and-test` | Relatório de cobertura do Jest (`lcov`, `coverage-summary.json` e HTML) |
| web | `playwright-report` | `build-and-test` | Relatório HTML do Playwright, com capturas, vídeo e trace dos testes falhados |
| mobile | `coverage-report` | `build-and-test` | `lcov.info` filtrado |
| mobile | `integration-test-report` | `build-and-test` | `integration-test-report.json` (resultado de cada teste) e `api.log` |

Os artefactos ficam na execução do GitHub Actions durante o período de retenção do repositório (90 dias por omissão).

---

## 10. Tratamento de falhas

| Situação | O que acontece | O que fazer |
| --- | --- | --- |
| Quality gate falhado | O job termina com erro; o Merge Request fica bloqueado | Corrigir no ramo e fazer push: a pipeline corre de novo. |
| Quality Gate do SonarQube falhado | O passo do Quality Gate termina com erro | Consultar o resumo da execução ou o `problemas.json`; corrigir, ou justificar um falso positivo (no backend, nova entrada em `sonar.issue.ignore.multicriteria`), aprovado na revisão. |
| Teste de sistema falhado (QG-06 ou QG-07) | O passo dos testes de sistema termina com erro | Abrir o `playwright-report` (capturas, vídeo e trace) ou o `integration-test-report` e o `api.log`; distinguir um defeito da aplicação de um problema do teste ou do ambiente. |
| A API dos testes de sistema não arranca | O passo «Arrancar a API» falha ao fim de 3 minutos e mostra o `api.log` | Verificar a versão do `katch-backend` (`KATCH_BACKEND_REF`) e os scripts da base de dados. |
| A instância SonarQube não arranca | O passo «Configurar a instância SonarQube» falha | Repetir a execução (*Re-run jobs*); se repetir, verificar a imagem e o estado do GitHub Actions. |
| Secret em falta ou fraco | O `configure.sh` termina com «Defina SONAR_ADMIN_PASSWORD», ou o SonarQube recusa a palavra-passe | Pedir ao administrador do repositório que crie ou corrija o secret (secção 11). Os Merge Requests do Dependabot no backend falham por isto: o GitHub não passa os secrets do repositório às execuções do Dependabot. Atualizar a ação num ramo do grupo, que corre com os secrets, ou definir o secret também em *Dependabot secrets*. |
| Falha transitória (rede, runner, emulador) | Um passo falha sem relação com o código | Repetir a execução; o histórico fica registado no Merge Request. |

Uma falha nunca é contornada desativando um quality gate ou alterando um limiar no Merge Request: qualquer alteração a ferramentas, regras, exclusões ou limiares exige uma nova versão do Regulamento Interno e das convenções de código.

---

## 11. Credenciais

| Credencial | Repositório | Onde está | Uso |
| --- | --- | --- | --- |
| `SONAR_ADMIN_PASSWORD` | backend, web | Secret do repositório (*Settings → Secrets and variables → Actions*) | Palavra-passe do administrador da instância SonarQube efémera; mascarada |
| Token SonarQube | backend, web | Gerado em cada execução pelo `configure.sh`, só no ambiente do job | Análise e exportação; deixa de existir com a instância |
| `E2E_DEMO_PASSWORD`, `E2E_ADMIN_PASSWORD` | web | Secrets do repositório | Palavras-passe das contas de demonstração e do Administrador nos testes de sistema; só os resumos chegam à base |
| Palavra-passe do Administrador dos testes de sistema | mobile | Gerada em cada execução e mascarada | Ações do Administrador nos cenários do QG-07 |
| Segredo JWT da API de teste | web, mobile | Gerado em cada execução (`openssl rand -hex 32`) | Assinatura dos tokens da API do job |
| `KATCH_BACKEND_TOKEN` (opcional) | web, mobile | Secret do repositório, se existir; senão, `github.token` | Obter o `katch-backend` |
| Base de dados dos jobs | os três | Variáveis do próprio job (`postgres`/`postgres`) | Contentor temporário do runner, sem dados reais nem acesso externo |

As variáveis do repositório (`VITE_API_BASE_URL` no web, `API_BASE_URL` no mobile e `KATCH_BACKEND_REF` nos dois) não contêm segredos. Nenhuma credencial está nos repositórios, na cópia arquivada ou nos documentos (Regulamento Interno, secção 14.2).

---

## 12. Ficheiros e cópia arquivada (`m4-v02`)

A pasta `04-artefactos-tecnicos/04.16-ci-cd/m4-v02` tem uma subpasta por repositório, com cada ficheiro na mesma posição relativa que no repositório, tal como está na `main` indicada na secção 1. Copiar o conteúdo de uma subpasta para a raiz do repositório repõe a pipeline e a sua configuração.

| Ficheiro em `m4-v02` | Uso na pipeline |
| --- | --- |
| `katch-backend/.github/workflows/ci.yml` | Pipeline do backend |
| `katch-backend/.github/dependabot.yml` | Atualização semanal das ações |
| `katch-backend/.github/CODEOWNERS` | Code owner da regra de proteção |
| `katch-backend/.config/dotnet-tools.json` | Ferramentas locais (reportgenerator, dotnet-sonarscanner, dotnet-ef), com versões fixas |
| `katch-backend/coverlet.runsettings` | Recolha de cobertura (Cobertura e OpenCover) |
| `katch-backend/global.json` | Versão do .NET SDK |
| `katch-backend/Directory.Build.props`, `Directory.Packages.props`, `.editorconfig`, `stylecop.json` | Analisadores Roslyn e StyleCop como erro, versões dos pacotes e convenções de código (QG-01 e QG-05) |
| `katch-backend/scripts/sonarqube/configure.sh`, `export-report.sh`, `docker-compose.yml` | Configuração da instância SonarQube, exportação do relatório e instância local |
| `katch-frontend-web/.github/workflows/ci.yml`, `.github/CODEOWNERS` | Pipeline do web e code owner |
| `katch-frontend-web/scripts/sonarqube/configure.sh`, `export-report.sh`, `sonar-project.properties` | SonarQube do web |
| `katch-frontend-web/package.json`, `package-lock.json` | Scripts (`build`, `lint`, `format:check`, `test:coverage`, `test:e2e`) e versões fixas das dependências |
| `katch-frontend-web/eslint.config.js`, `.prettierrc.json`, `.prettierignore`, `.editorconfig` | ESLint, Prettier e editor (QG-05) |
| `katch-frontend-web/tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`, `tsconfig.test.json`, `tsconfig.e2e.json`, `vite.config.ts` | Build com verificação de tipos (QG-01) |
| `katch-frontend-web/jest.config.cjs`, `babel.config.cjs` | Testes unitários e cobertura mínima de 40% |
| `katch-frontend-web/playwright.config.ts` | Testes de sistema (QG-06) |
| `katch-frontend-web/.env.example` | Configuração por ambiente, sem segredos |
| `katch-frontend-mobile/.github/workflows/ci.yml`, `.github/CODEOWNERS` | Pipeline do mobile e code owner |
| `katch-frontend-mobile/analysis_options.yaml`, `.editorconfig` | Dart analyzer com `flutter_lints` e editor (QG-05) |
| `katch-frontend-mobile/pubspec.yaml`, `pubspec.lock` | Dependências e versões fixas |
| `katch-frontend-mobile/tool/coverage_all_files.dart`, `coverage_scope.dart`, `filter_lcov.dart` | Âmbito e cálculo da cobertura de linhas |
| `katch-frontend-mobile/android/app/src/debug/AndroidManifest.xml`, `res/xml/network_security_config.xml` | HTTP sem TLS só para `10.0.2.2` na variante de depuração (QG-07) |

Na versão anterior da pasta (`I120`), os ficheiros dos frontends estavam todos na raiz de `m4-v02`, com prefixos (`web-ci.yml`, `mobile-ci.yml`, …), e os do backend só existiam em `m3-v01`, também sem as pastas do repositório (por exemplo, `dotnet-tools.json` em vez de `.config/dotnet-tools.json`), o que o docente assinalou na sessão de acompanhamento de m3 de 2026-11-17. A `m4-v02` passa a ter os três repositórios nas posições usadas pela pipeline. A pasta `m3-v01` fica como estava, como registo da entrega de m3.
