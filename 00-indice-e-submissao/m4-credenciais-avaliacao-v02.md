# Credenciais e acesso para avaliação do sistema — m4

| Campo              | Valor                                                                                                                                                                                                                                                                                                                                                                         |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Projeto            | Katch — LDS, LEI, 2026/2027, turma LEI3T2, grupo 11                                                                                                                                                                                                                                                                                                                           |
| Documento          | `m4-credenciais-avaliacao-v02.md`                                                                                                                                                                                                                                                                                                                                             |
| Componentes        | Backend (API ASP.NET Core e base de dados PostgreSQL), publicado no Railway; frontend web (React) e app mobile (Flutter), executados pelo avaliador e ligados ao backend publicado                                                                                                                                                                                            |
| Versão publicada   | **m4**, sem tag Git. Backend: commit `796f81e99ef9d955eab4d27095443accf821f171` (PR #47, I136), publicação Railway `12fd118a-bbe5-4a95-b70b-8f448bbafdf7` de 2026-11-26 (I085). Frontend web: commit `bc87dbccb5b306db37392d7c61c40aff8bef829e`. App mobile: commit `c74df812f4cfe13030f269b20476e36c6a086a20`, com a mesma árvore do merge `2849e27` na `main` (PR #9, I135) |
| Estado considerado | 2026-11-29, às 10:00 UTC                                                                                                                                                                                                                                                                                                                                                      |
| Issue              | I129 (versões anteriores: I137 e I119)                                                                                                                                                                                                                                                                                                                                        |

> **Documento com credenciais temporárias de avaliação.** As palavras-passe constam só da cópia deste documento entregue na submissão de m4 (`projeto/00-indice-e-submissao`). O repositório `katch-docs` é público, por isso esta versão não as inclui (secção 2). Não publique nem reencaminhe a cópia da submissão. As contas existem só para avaliar o projeto e são revogadas depois da avaliação (secção 6).

## Histórico de versões

| Versão           | Data       | Alteração                                                                                                                                                                                                                                                                                                                                                                                                              | Issue |
| ---------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| v01              | 2026-11-04 | Primeira versão: URL público, contas de avaliação e instruções de acesso (backend m3-v01, tag `v0.3.0`). Conservada em `m3-credenciais-avaliacao-v01.md`.                                                                                                                                                                                                                                                              | I119  |
| v02              | 2026-11-23 | Atualização ao backend com as correções da I136: palavras-passe das contas a preencher (secção 2); limites de pedidos e bloqueio de início de sessão (secções 3.1 e 5); verificações de saúde (secção 1); período máximo dos indicadores (secção 3.6); base sem os dados de demonstração (secção 4); limitação L-1 retirada e novas L-6 a L-8 (secção 5).                                                              | I137  |
| v02 (completada) | 2026-11-29 | Documento completado para a entrega de m4: versão publicada pela I085 (cabeçalho); palavras-passe na cópia da submissão (secção 2); acesso pelo frontend web e pela app mobile (secções 3.4 e 3.5); dados publicados corrigidos, porque a base mantém os dados de demonstração da m3 (secção 4); limitações L-9 e L-10 (secção 5); revogação das contas (secção 6); testes de cada conta à data da entrega (secção 7). | I129  |

## 1. URL público

| O quê                             | Endereço                                                                                                            |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| API (base)                        | `https://katch-backend-production.up.railway.app`                                                                   |
| Swagger (documentação interativa) | `https://katch-backend-production.up.railway.app/swagger`                                                           |
| Especificação OpenAPI (JSON)      | `https://katch-backend-production.up.railway.app/swagger/v1/swagger.json`                                           |
| Estado da API                     | `https://katch-backend-production.up.railway.app/health` (`200` com `Healthy`)                                      |
| Estado da API e da base de dados  | `https://katch-backend-production.up.railway.app/health/ready` (`200` com `Healthy`; `503` com a base indisponível) |

O acesso é por HTTPS e não é preciso instalar nada para usar a API. Não há página inicial em `/`: a API só tem os caminhos listados no Swagger e os dois de estado. Os frontends não estão alojados: correm no computador do avaliador e ligam-se a este URL (secções 3.4 e 3.5).

## 2. Contas de avaliação

Todas as contas e todos os dados são fictícios. Há uma conta por perfil, e cada perfil usa um ponto de acesso diferente.

| Perfil                                                       | Correio eletrónico                   | Palavra-passe         | Ponto de acesso (`X-Client-App`) | Onde se usa                                   |
| ------------------------------------------------------------ | ------------------------------------ | --------------------- | -------------------------------- | --------------------------------------------- |
| Candidato                                                    | `candidato.avaliacao@demo.katch.pt`  | Na cópia da submissão | `mobile`                         | App mobile, Swagger, curl                     |
| Recrutador (Empresa «Empresa de Avaliacao Lda», já aprovada) | `recrutador.avaliacao@demo.katch.pt` | Na cópia da submissão | `web`                            | Frontend web (`/entrar`), Swagger, curl       |
| Administrador                                                | `admin@katch.pt`                     | Na cópia da submissão | `web`                            | Frontend web (`/admin/entrar`), Swagger, curl |

As três contas são as da publicação da m3 (I119), que a atualização da base para a m4 (I085) manteve com as mesmas palavras-passe. Cada palavra-passe foi gerada só para esta avaliação, não é usada em nenhum outro serviço e não coincide com nenhuma conta pessoal dos elementos do grupo. A do Administrador é a que foi definida em `Katch__AdminPassword` na publicação da m3.

Limites de cada conta:

- **Candidato** e **Recrutador:** só têm as permissões do respetivo perfil. O Recrutador só gere a sua Empresa e as suas vagas; o Candidato só vê as vagas, a sua quota de interesses, os seus matches e as suas conversas. Uma rota de outro perfil responde `403` (`ERR-06`), e cada conta só entra pelo seu ponto de acesso: o Candidato com `X-Client-App: web` recebe `403` (`ERR-05`).
- **Administrador:** a API só tem um papel de Administrador, sem forma de limitar os seus privilégios. A conta `admin@katch.pt` é a conta de Administrador do sistema, com uma palavra-passe exclusiva desta avaliação e que será alterada depois dela. Veja a limitação L-3.

As credenciais emitidas antes da publicação m4 deixaram de ser aceites: é preciso iniciar sessão outra vez, mesmo com uma conta que já existisse.

## 3. Como aceder

### 3.1. No Swagger

1. Abra `https://katch-backend-production.up.railway.app/swagger`.
2. Em `POST /api/auth/login`, escolha **Try it out**, preencha o cabeçalho `X-Client-App` com o ponto de acesso da conta (tabela da secção 2) e o corpo com o correio e a palavra-passe:

   ```json
   {
     "email": "candidato.avaliacao@demo.katch.pt",
     "password": "<palavra-passe da secção 2>"
   }
   ```

3. Execute e copie o valor de `token` da resposta (`200`).
4. Clique em **Authorize** (cadeado, no topo), cole o `token` **sem** o prefixo `Bearer` e confirme.
5. Experimente os endpoints do perfil. As credenciais expiram ao fim de 8 horas. Terminar a sessão (`POST /api/auth/logout`) ou alterar a palavra-passe termina também todas as credenciais da conta, e é preciso repetir o início de sessão.

### 3.2. Com curl

```text
curl -s -X POST https://katch-backend-production.up.railway.app/api/auth/login \
  -H "Content-Type: application/json" -H "X-Client-App: mobile" \
  -d '{"email":"candidato.avaliacao@demo.katch.pt","password":"<palavra-passe>"}'

curl -s https://katch-backend-production.up.railway.app/api/candidate/jobs/quota \
  -H "Authorization: Bearer <token>"
```

### 3.3. Limites do início de sessão

Cinco inícios de sessão falhados seguidos bloqueiam a conta durante 1 minuto (o prazo dobra a cada novo bloqueio, até 15 minutos), e a resposta é a mesma de uma palavra-passe errada, mesmo com a palavra-passe certa. Mais de 10 inícios de sessão por minuto, do mesmo IP, devolvem `429`. Se acontecer, espere o tempo do cabeçalho `Retry-After`. Estes limites valem também para os frontends, que usam a mesma API.

### 3.4. No frontend web (Recrutador e Administrador)

O frontend web corre no computador do avaliador, com a Node.js 24, e liga-se ao URL público. O CORS do serviço só autoriza a origem `http://localhost:4173`, por isso o frontend tem de ser compilado para produção e servido exatamente nesse endereço (não em `127.0.0.1` nem noutro porto). O procedimento completo, com os pré-requisitos e os erros comuns, está no manual de instalação e configuração (`m4-manual-instalacao-configuracao-v02.pdf`, secções 3.4, 9 e 11.2, pasta `04.17`).

1. Obtenha o código do commit `bc87dbc` do `katch-lds/katch-frontend-web` (ou a cópia `04-artefactos-tecnicos/04.14-frontend-web/m4-v01` da submissão) e, na raiz, instale as dependências com `npm ci`.
2. Crie o ficheiro com o endereço da API, compile e sirva:

   ```text
   Set-Content -Encoding ascii .env.production.local -Value "VITE_API_BASE_URL=https://katch-backend-production.up.railway.app"
   npm run build
   npm run preview -- --port 4173 --strictPort
   ```

3. Abra `http://localhost:4173/entrar` e inicie sessão com a conta de Recrutador: abre a página **Vagas**, com a vaga «Programador de Avaliacao».
4. Abra `http://localhost:4173/admin/entrar` e inicie sessão com a conta de Administrador: abre o **Painel de indicadores**.

Se aparecer «Não foi possível contactar o servidor», o endereço do browser não é exatamente `http://localhost:4173` ou o ficheiro `.env.production.local` não tinha o URL público quando correu o `npm run build` (repita-o depois de o corrigir).

### 3.5. Na app mobile (Candidato)

A app mobile é a aplicação do Candidato, para Android. Corre como APK de depuração num emulador, compilado pelo avaliador com o endereço do URL público. O procedimento completo (Flutter, JDK 17, SDK Android e emulador) está no manual de instalação e configuração, secções 3.5 a 3.8, 10 e 11.3.

1. Obtenha o código do commit `c74df81` do `katch-lds/katch-frontend-mobile` (a `main` em `2849e27` tem a mesma árvore) ou a cópia `04-artefactos-tecnicos/04.15-frontend-mobile/m4-v01` da submissão, numa pasta cujo caminho só tenha caracteres ASCII.
2. Compile com o URL público, instale e abra a app no emulador:

   ```text
   flutter pub get
   flutter build apk --debug --dart-define=API_BASE_URL=https://katch-backend-production.up.railway.app
   adb install -r build\app\outputs\flutter-apk\app-debug.apk
   adb shell monkey -p pt.ipp.estg.katch.katch_mobile -c android.intent.category.LAUNCHER 1
   ```

3. No ecrã «Katch — Inicie sessão para explorar vagas», inicie sessão com a conta de Candidato: abre o separador **Explorar**, com os interesses disponíveis e um cartão de vaga.

Se a app disser «Sem ligação ao servidor», veja a limitação L-10.

### 3.6. Sugestão de percurso de avaliação

| Perfil        | Onde                | O que experimentar                                                                                                                                                                                                 |
| ------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Candidato     | App mobile ou API   | Explorar vagas (`GET /api/candidate/jobs/next`), quota de interesses (`GET /api/candidate/jobs/quota`), manifestar interesse (`POST /api/candidate/jobs/{jobId}/interest`)                                         |
| Recrutador    | Frontend web ou API | Estado da Empresa (`GET /api/recruiter/company/status`), vagas (`GET /api/recruiter/jobs`), criar e publicar uma vaga (`POST /api/recruiter/jobs`)                                                                 |
| Administrador | Frontend web ou API | Empresas pendentes (`GET /api/admin/companies/pending`), indicadores (`GET /api/admin/indicators?from=aaaa-mm-dd&to=aaaa-mm-dd`; o `to` não pode ser posterior à data atual e o período não pode exceder 366 dias) |
| Sem conta     | Frontends ou API    | Registo (`POST /api/auth/candidates` e `POST /api/auth/recruiters`), localidades (`GET /api/reference-lists/locations`), `GET /health` e `GET /health/ready`                                                       |

A vaga «Programador de Avaliacao» do Recrutador ainda não está publicada e tem a data-limite de 2026-12-04. Para a publicar depois dessa data, edite primeiro a data-limite.

Erros esperados, para verificar a validação: palavra-passe errada (`401`, `ERR-02`), cabeçalho `X-Client-App` em falta (`400`), conta Candidato no ponto de acesso `web` (`403`, `ERR-05`), pedido sem credencial (`401`, `ERR-01`), rota de outro perfil (`403`, `ERR-06`), credencial de antes de terminar a sessão (`401`, `ERR-01`), palavra-passe comum no registo (`400`, `ERR-10`), rota inexistente com sessão (`404`, `ERR-20`) e mais de 10 inícios de sessão por minuto do mesmo IP (`429`, `ERR-14`).

## 4. Dados publicados

A base de dados é uma PostgreSQL 18 gerida no Railway, com as 11 migrations do backend (a última é `20261121195748_AddLoginSecurity`) e as listas pré-definidas do script `database/02-seed-reference-data.sql`. Tem 17 tabelas. A publicação m4 atualizou a base da m3, que manteve os dados de demonstração e as contas de avaliação. Na verificação da I085 (2026-11-26) tinha 21 Candidatos ativos, 6 Empresas aprovadas, 2 pendentes, 50 vagas publicadas e 1 Administrador. Todos os dados são fictícios.

As contas de demonstração (`candidato01@demo.katch.pt`, `recrutador1@demo.katch.pt` e semelhantes) partilham uma palavra-passe conhecida do grupo e não se destinam à avaliação: use só as contas da secção 2.

## 5. Limitações

| Id   | Limitação                                                                                                                                                                                                                                         | Efeito                                                                                                                                                                                                                                                                                |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| L-1  | Retirada na m4. Na m3 o backend corria com `ASPNETCORE_ENVIRONMENT=Development`, porque o Swagger só se ativava nesse ambiente.                                                                                                                   | Com a I136, o backend corre com `ASPNETCORE_ENVIRONMENT=Production` e o Swagger publica-se com `Swagger__Enabled=true`. As respostas `500` já não incluem detalhe técnico.                                                                                                            |
| L-2  | Os ficheiros carregados (logótipos e fotografias) ficam no disco do contentor e perdem-se quando o serviço é publicado de novo.                                                                                                                   | Os dados iniciais não referenciam ficheiros, por isso não se perde nada que a avaliação precise. Basta carregar o ficheiro outra vez.                                                                                                                                                 |
| L-3  | Só existe um papel de Administrador, sem privilégios limitáveis.                                                                                                                                                                                  | A avaliação usa `admin@katch.pt` com uma palavra-passe temporária, a alterar depois.                                                                                                                                                                                                  |
| L-4  | O serviço corre num plano de crédito limitado do Railway.                                                                                                                                                                                         | A disponibilidade depende do crédito restante; o grupo acompanha o consumo.                                                                                                                                                                                                           |
| L-5  | Os tipos enumerados da base de dados são lidos pela API no arranque e ficam em cache (Npgsql). Se as migrations forem aplicadas ou alteradas com a API já em execução, os pedidos que usam esses tipos falham com `500` (`InvalidCastException`). | Depois de qualquer migration, reiniciar o serviço (`railway redeploy`).                                                                                                                                                                                                               |
| L-6  | Os limites de pedidos e o bloqueio de início de sessão (I136) contam por IP e por conta.                                                                                                                                                          | Quem errar a palavra-passe 5 vezes seguidas fica 1 minuto sem poder iniciar sessão, e mais de 10 inícios de sessão por minuto do mesmo IP recebem `429`. Esperar o tempo de `Retry-After`.                                                                                            |
| L-7  | A publicação m4 aplica a migration `AddLoginSecurity`, que invalida as credenciais emitidas antes.                                                                                                                                                | Todos os utilizadores iniciam sessão outra vez uma vez.                                                                                                                                                                                                                               |
| L-8  | O `AllowedHosts` aceita só o domínio do Railway.                                                                                                                                                                                                  | Um pedido com outro cabeçalho `Host` recebe `400`. Acesso apenas pelo URL da secção 1.                                                                                                                                                                                                |
| L-9  | Os frontends não estão alojados. O frontend web serve-se localmente e a app mobile é um APK de depuração.                                                                                                                                         | O avaliador compila e executa os dois frontends (secções 3.4 e 3.5). O frontend web só funciona em `http://localhost:4173`, a única origem autorizada no CORS (`Cors__AllowedOrigins`).                                                                                               |
| L-10 | Um antivírus com análise de HTTPS (Norton, Kaspersky, ESET, Avast…) refaz os certificados do URL público. O Windows confia no certificado do antivírus; o Android do emulador, não.                                                               | A app mobile mostra «Sem ligação ao servidor» e o pedido não chega à API, por isso a conta não acumula falhas de início de sessão. Desligar a análise de HTTPS do antivírus enquanto usa o emulador (manual de instalação, secção 11.3). O frontend web e o Swagger não são afetados. |

## 6. Disponibilidade e revogação

A API e a base de dados estão publicadas e foram verificadas à data da entrega (secção 7). Mantêm-se acessíveis durante o período de avaliação de m4. Se o URL não responder, contacte o grupo 11.

As contas são temporárias e limitadas ao projeto: não dão acesso a contas pessoais, ao Railway, ao GitHub nem a outras ferramentas do grupo. Depois da avaliação de m4, o administrador da base de dados e do `katch-backend` (João Coelho) revoga-as:

- bloqueia as contas `candidato.avaliacao@demo.katch.pt` e `recrutador.avaliacao@demo.katch.pt` com a conta de Administrador (frontend web, **Contas de utilizador**, ou `POST /api/admin/accounts/{userId}/block`), que deixam de conseguir iniciar sessão;
- altera a palavra-passe de `admin@katch.pt`, o que termina também todas as credenciais emitidas para essa conta.

## 7. Verificação

Cada conta foi testada à data da entrega (2026-11-29), com início de sessão contra o backend público e no frontend respetivo. O registo, com as capturas sem palavras-passe visíveis, é o `m4-registo-teste-credenciais-avaliacao-v01.md` (pasta `04-artefactos-tecnicos/04.19-releases-e-deployment`, Issue I129). A verificação completa do URL público da m4 está em `m4-registo-verificacao-url-publico-v02.md`, na mesma pasta (Issue I085).
