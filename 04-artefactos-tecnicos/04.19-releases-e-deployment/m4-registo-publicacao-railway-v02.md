# Registo da publicação do backend m4 no Railway (I085)

```text
Registo da publicacao do backend m4 no Railway (I085)
Servico katch-backend, projeto easygoing-freedom, ambiente production
Estado considerado: 2026-11-26 as 18:30 UTC (igual a hora de Lisboa). Tudo o que segue foi feito com base no estado do
projeto nesse momento; o projeto ainda vai ter ajustes.
Nenhum segredo consta deste registo: as palavras-passe e a cadeia de ligacao da base ficam so em variaveis da sessao
(PGHOST, PGPORT, PGUSER, PGPASSWORD, PGDATABASE, lidas do servico Postgres) e nas variaveis do Railway.

=== 0. Versao e guia seguido ===
Guia:    m4-guia-deployment-v01.pdf (seccoes 3 a 7)
Commit:  796f81e99ef9d955eab4d27095443accf821f171 (main do katch-backend, PR #47, I136; inclui I130 e I138). Sem tag.
Origem:  confirmado com "git ls-remote https://github.com/katch-lds/katch-backend.git refs/heads/main" as 18:30:16 UTC
         (o mesmo para katch-frontend-web bc87dbccb5b306db37392d7c61c40aff8bef829e e
          katch-frontend-mobile: main 7eac590165331087e05996a6b72c382d59681938; entrega mobile = topo do ramo da I135
          (PR #9, nao esta na main) c74df812f4cfe13030f269b20476e36c6a086a20, igual ao headRefOid do PR)
CI:      execucao 45228779571 (push na main): build-and-test, static-analysis e database-scripts com sucesso

=== 1. Clone limpo (passos 1 e 2) ===
git init C:\k85
git -C C:\k85 remote add origin https://github.com/katch-lds/katch-backend.git
git -C C:\k85 fetch --depth 1 origin 796f81e99ef9d955eab4d27095443accf821f171
git -C C:\k85 checkout --detach FETCH_HEAD
HEAD: 796f81e99ef9d955eab4d27095443accf821f171 (igual ao commit fixado: True)
ficheiros versionados: 514
Dockerfile e .dockerignore copiados de 04.19-releases-e-deployment\m3-configuracao-publicacao-v01 (nao rastreados)
Verificacao de compilacao local do commit (dotnet publish ... -c Release, SDK 10.0.404): sem erros
Antes do envio, bin/ e obj/ removidos; "git status --short --ignored": so ?? .dockerignore e ?? Dockerfile

=== 2. Estado anterior (secao 4.2 do guia) ===
railway deployment list --service katch-backend
  c0d66b84-91ec-4564-a46f-d1e494f73efb | SUCCESS | 2026-11-12 15:52:48 +00:00   (ativa; m3 com o CORS da I130, commit 98aa228)
  5e1d4a32-8ffb-4f8e-ba57-870aaad28e73 | REMOVED | 2026-11-04 22:04:32 +00:00
  e3795759-8650-49cb-96a9-5e7c824dcdf2 | REMOVED | 2026-11-04 21:49:56 +00:00
Variaveis (valores secretos ocultos): ASPNETCORE_ENVIRONMENT=Development; ConnectionStrings__Katch=(oculto);
  Cors__AllowedOrigins=http://localhost:4173; Jwt__Secret=(oculto)
Respostas do URL publico as 18:13:00 UTC (versao anterior):
  GET /health                  -> 401 (sem X-Correlation-Id)
  GET /health/ready            -> 401
  OPTIONS /api/auth/login (Origin http://localhost:4173) -> 204, access-control-allow-origin: http://localhost:4173

=== 3. Tunel e pre-verificacao da base (passo 3; so leitura) ===
railway connect Postgres --tunnel-only -P 55432      (processo ssh em 127.0.0.1:55432)
psql -X -v ON_ERROR_STOP=1 -f precheck.sql   (18:30:56 UTC)
  migracoes = 10, ultima = 20261024180929_AddMessageAndOperationLog
  colunas novas de app_user = 0 linhas
  contas (app_user) = 30
  tabelas base em public = 18 (17 do modelo e __EFMigrationsHistory)
  server_version = 18.6 (Debian 18.6-1.pgdg13+2)

=== 4. Copia de seguranca (seccao 4.3 do guia) ===
pg_dump --format=custom --no-owner --file C:\k85bak\katch-antes-m4.dump   (18:31:05 UTC; exit 0)
  tamanho: 67992 bytes; indice: 117 entradas (pg_restore --list legivel); compressao gzip
  SHA-256: FAECED6B2D951A2739367A25EB09C77AE7B23FDE46F8244D7758D5D49B504984
  (fica fora dos repositorios e das entregas; apagar depois da avaliacao)

=== 5. Migration AddLoginSecurity (passos 4 a 6) ===
dotnet tool restore                        (dotnet-ef 10.0.13)
dotnet ef migrations script 20261024180929_AddMessageAndOperationLog 20261121195748_AddLoginSecurity --no-transactions --project src/Katch.Backend -o up.sql
SQL gerado (aditivo, sem DROP):
  ALTER TABLE app_user ADD failed_login_count integer NOT NULL DEFAULT 0;
  ALTER TABLE app_user ADD locked_until timestamp with time zone;
  ALTER TABLE app_user ADD token_version integer NOT NULL DEFAULT 0;
  INSERT INTO "__EFMigrationsHistory" (migration_id, product_version) VALUES ('20261121195748_AddLoginSecurity', '10.0.13');

5.1 Dry-run (18:31:44 UTC): BEGIN; SET LOCAL lock_timeout = '5s'; \i up.sql; verificacoes; ROLLBACK;
  BEGIN / SET / ALTER TABLE x3 / INSERT 0 1
  dentro da transacao: migracoes = 11, ultima = 20261121195748_AddLoginSecurity; colunas: failed_login_count, locked_until, token_version
  ROLLBACK (exit 0)
  nova ligacao (precheck.sql): migracoes = 10, ultima = ...AddMessageAndOperationLog, colunas novas = 0 linhas  -> nada ficou

5.2 Aplicacao (18:31:58 UTC): BEGIN; SET LOCAL lock_timeout = '5s'; \i up.sql; COMMIT;
  BEGIN / SET / ALTER TABLE x3 / INSERT 0 1 / COMMIT (exit 0)
  nova ligacao (verify-state.sql):
    migracoes = 11, ultima = 20261121195748_AddLoginSecurity
    failed_login_count | integer                  | NO  | 0
    locked_until       | timestamp with time zone | YES |
    token_version      | integer                  | NO  | 0
    contas = 30, soma_token_version = 0, soma_falhas = 0

5.3 Ensaio da reversao do esquema (18:32:09 UTC): SQL de retorno (down.sql: DROP COLUMN x3 e DELETE da linha do historico)
  BEGIN; SET LOCAL lock_timeout = '5s'; \i down.sql; verificacoes; ROLLBACK;
  dentro da transacao: migracoes = 10, ultima = 20261024180929_AddMessageAndOperationLog, colunas novas = 0
  ROLLBACK (exit 0)
  nova ligacao: migracoes = 11 e as 3 colunas continuam na base

5.4 Compatibilidade da versao anterior (ainda ativa) com o esquema novo (18:32 UTC):
  GET /api/reference-lists/locations -> 200
  POST /api/auth/login (conta inexistente) -> 401   (sem 500)

=== 6. Variaveis (passo 7; 18:32:19 UTC) ===
railway variable set ASPNETCORE_ENVIRONMENT=Production Swagger__Enabled=true ForwardedHeaders__Enabled=true AllowedHosts=katch-backend-production.up.railway.app --service katch-backend --skip-deploys
Resultado: "Set variables ASPNETCORE_ENVIRONMENT, Swagger__Enabled, ForwardedHeaders__Enabled, AllowedHosts"
Estado a seguir (valores secretos ocultos):
  ASPNETCORE_ENVIRONMENT = Production
  AllowedHosts = katch-backend-production.up.railway.app
  ConnectionStrings__Katch = (oculto)
  Cors__AllowedOrigins = http://localhost:4173
  ForwardedHeaders__Enabled = true
  Jwt__Secret = (oculto)
  Swagger__Enabled = true
Sem nova publicacao (a ativa continuava a c0d66b84).

=== 7. Publicacao (passo 8): railway up --service katch-backend --ci ===
INICIO railway up: 2026-11-26 18:32:38 UTC
Indexing...
Uploading...
  Deployment: https://railway.com/project/a2de1865-7332-47e5-a1cb-d97c5291c240/service/61429c4c-43a4-4b47-b9e8-c79f5c4357e9?id=12fd118a-bbe5-4a95-b70b-8f448bbafdf7
CI mode enabled
fetched snapshot sha256:f47ca44a348fc79380437769474daea62aadd2647bd3f712477502a1de9a35ac (618 kB bytes)
fetching snapshot
unpacking archive
[internal] load build definition from Dockerfile
[internal] load metadata for mcr.microsoft.com/dotnet/aspnet:10.0@sha256:de0ee358cdd672f7017a003bed21e9ac9ed48a27c922a59b18175b6e82fa7fee
[internal] load metadata for mcr.microsoft.com/dotnet/sdk:10.0@sha256:de4fe90a98845d75910b9769662465c84de1a934665c431279d1382b2bddc02b
[internal] load .dockerignore
importing cache manifest from s3:9030405925439967209
[stage-1 2/3] WORKDIR /app
[stage-1 1/3] FROM mcr.microsoft.com/dotnet/aspnet:10.0@sha256:de0ee358cdd672f7017a003bed21e9ac9ed48a27c922a59b18175b6e82fa7fee
[stage-1 3/3] COPY --from=build /app .
[build 4/4] RUN dotnet publish src/Katch.Backend/Katch.Backend.csproj -c Release -o /app
[build 3/4] COPY . .
[internal] load build context
[build 2/4] WORKDIR /src
[build 1/4] FROM mcr.microsoft.com/dotnet/sdk:10.0@sha256:de4fe90a98845d75910b9769662465c84de1a934665c431279d1382b2bddc02b
  Determining projects to restore...

  Restored /src/src/Katch.Backend/Katch.Backend.csproj (in 2.09 sec).

  Katch.Backend -> /src/src/Katch.Backend/bin/Release/net10.0/Katch.Backend.dll

  Katch.Backend -> /app/

exporting to image
exporting cache to Amazon S3
containerimage.descriptor: (descritor OCI em base64, omitido; o digest da imagem consta das linhas seguintes)
containerimage.config.digest: sha256:819725f029b352f92d5d71b2c43cf6a8efbe6915c724b4887a2f4e73097a067a
containerimage.digest: sha256:89fef1f4b51fde878ef32234ea7207d01025d30f920d49c4ee6f3c38f03056f5
image.name: production-dpsjc-b.railway-registry.com/61429c4c-43a4-4b47-b9e8-c79f5c4357e9:12fd118a-bbe5-4a95-b70b-8f448bbafdf7
railway.push.duration: 1.506982808s
Deploy complete
FIM railway up: 2026-11-26 18:33:22 UTC

railway deployment list --service katch-backend
  12fd118a-bbe5-4a95-b70b-8f448bbafdf7 | SUCCESS | 2026-11-26 18:32:37 +00:00
  c0d66b84-91ec-4564-a46f-d1e494f73efb | REMOVED | 2026-11-12 15:52:48 +00:00
  5e1d4a32-8ffb-4f8e-ba57-870aaad28e73 | REMOVED | 2026-11-04 22:04:32 +00:00

=== 8. Registo de arranque e das primeiras verificacoes (railway logs --service katch-backend --lines 120, 18:36 UTC) ===
Starting Container
warn: Microsoft.AspNetCore.DataProtection.Repositories.FileSystemXmlRepository[60]
      Storing keys in a directory '/root/.aspnet/DataProtection-Keys' that may not be persisted outside of the container. Protected data will be unavailable when container is destroyed. For more information go to https://aka.ms/aspnet/dataprotectionwarning
warn: Microsoft.AspNetCore.DataProtection.KeyManagement.XmlKeyManager[35]
      No XML encryptor configured. Key {26010082-cdd5-40d8-80de-2ec954021e77} may be persisted to storage in unencrypted form.
warn: Microsoft.AspNetCore.Hosting.Diagnostics[15]
      Overriding HTTP_PORTS '8080' and HTTPS_PORTS ''. Binding to values defined by URLS instead 'http://0.0.0.0:8080'.
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://0.0.0.0:8080
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Production
info: Microsoft.Hosting.Lifetime[0]
      Content root path: /app
Cannot load library libgssapi_krb5.so.2
Error: libgssapi_krb5.so.2: cannot open shared object file: No such file or directory
warn: Katch.Backend.Infrastructure.Hosting.RequestLoggingMiddleware[475788107]
      Pedido recusado: GET /api/candidate/jobs/quota -> 401 (conta -).
warn: Katch.Backend.Infrastructure.Hosting.RequestLoggingMiddleware[475788107]
      Pedido recusado: POST /api/auth/login -> 401 (conta -).
warn: Katch.Backend.Infrastructure.Hosting.RequestLoggingMiddleware[475788107]
      Pedido recusado: GET /api/admin/companies/pending -> 403 (conta a9bef0fc-5d87-423b-aeb1-905d93af4d52).

=== 9. Fecho ===
Tunel SSH fechado (processo ssh a escutar em 127.0.0.1:55432 terminado; porta livre) e variaveis PG* removidas da sessao.
A verificacao do URL publico esta em m4-registo-verificacao-url-publico-v02.md.
```
