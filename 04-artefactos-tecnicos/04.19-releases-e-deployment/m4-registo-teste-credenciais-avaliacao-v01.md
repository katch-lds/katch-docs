# Registo do teste das contas de avaliação de m4 (I129)

| Campo              | Valor                                                                                                                                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Projeto            | Katch — LDS, LEI, 2026/2027, turma LEI3T2, grupo 11                                                                                                                                                                      |
| Documento          | `m4-registo-teste-credenciais-avaliacao-v01.md`                                                                                                                                                                          |
| Issue              | I129 — Elaborar as credenciais de avaliação de m4                                                                                                                                                                        |
| Documento testado  | `m4-credenciais-avaliacao-v02.md` (`00-indice-e-submissao`)                                                                                                                                                              |
| Estado considerado | 2026-11-29, às 10:00 UTC                                                                                                                                                                                                 |
| Ambiente           | PC do Executor (Windows 11, rede do grupo): curl 8 do Windows; Node.js 24.22.3 e Microsoft Edge (Playwright, sem janela) para o frontend web; Flutter e emulador Android 16 (AVD `katch_i082`, x86_64) para a app mobile |

As palavras-passe foram lidas do documento de credenciais da submissão (fora dos repositórios) por scripts que não as mostram. Não constam deste registo, nem os tokens. Nas capturas, só aparece o formulário vazio ou o ecrã depois do início de sessão.

## 1. Versões testadas

| Componente   | Versão                                                                                                                                                                                                                                           |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Backend      | `https://katch-backend-production.up.railway.app`, publicação `12fd118a-bbe5-4a95-b70b-8f448bbafdf7` (I085), commit `796f81e`                                                                                                                    |
| Frontend web | Commit `bc87dbccb5b306db37392d7c61c40aff8bef829e`, sem alterações locais, compilado com `VITE_API_BASE_URL=https://katch-backend-production.up.railway.app` e servido em `http://localhost:4173` (`npm run preview -- --port 4173 --strictPort`) |
| App mobile   | Commit `2849e27a1bb5225aaf63d8aa45aa1ba4d6c730fa` (`main`; mesma árvore de `c74df81`, o commit entregue), APK de depuração compilado com `--dart-define=API_BASE_URL=https://katch-backend-production.up.railway.app`                            |

## 2. Resultado

| Conta                                             | Backend público                                                      | Frontend                                                                                                                  | Resultado             |
| ------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| Candidato (`candidato.avaliacao@demo.katch.pt`)   | Início de sessão `200`; quota e vaga seguinte `200`                  | App mobile: o início de sessão leva ao separador **Explorar**, com «Interesses disponíveis: 10 de 10» e um cartão de vaga | Conforme (secção 5.3) |
| Recrutador (`recrutador.avaliacao@demo.katch.pt`) | Início de sessão `200`; estado da Empresa (`APPROVED`) e vagas `200` | Frontend web: `/entrar` leva a **Vagas** (`/vagas`)                                                                       | Conforme              |
| Administrador (`admin@katch.pt`)                  | Início de sessão `200`; Empresas pendentes e indicadores `200`       | Frontend web: `/admin/entrar` leva ao **Painel de indicadores** (`/admin/indicadores`)                                    | Conforme              |

Os limites das contas também se confirmaram: cada conta recebe `403` (`ERR-06`) numa rota de outro perfil, e o Candidato recebe `403` (`ERR-05`) no ponto de acesso `web`.

## 3. Backend público

```text
I129 - teste das contas de avaliacao contra o backend publico
URL: https://katch-backend-production.up.railway.app
Inicio: 2026-11-29 09:59:41 UTC

GET /health -> 200 Healthy
GET /health/ready -> 200 Healthy

== Candidato (candidato.avaliacao@demo.katch.pt, X-Client-App: mobile)
POST /api/auth/login -> 200 | token recebido: True
GET /api/candidate/jobs/quota -> 200 | {"available":10,"total":10,"blockedUntil":null}
GET /api/candidate/jobs/next -> 200 | {"jobId":"429068d8-6d9d-588a-8125-df0db1ac8471","title":"Técnico de contabilidade","companyName":"Contas Certas Consultores, Lda.",...

== Recrutador (recrutador.avaliacao@demo.katch.pt, X-Client-App: web)
POST /api/auth/login -> 200 | token recebido: True
GET /api/recruiter/company/status -> 200 | {"companyId":"499fc45d-b695-494b-a1be-f0505e7d59d7","status":"APPROVED","rejectionReason":null,"submittedAt":"2026-11-04T22:11:30.565736Z"}
GET /api/recruiter/jobs -> 200 | [{"jobId":"778ca963-1be7-4e47-9553-9bcec9a334ba","title":"Programador de Avaliacao","description":"Vaga ficticia criada para a avaliacao da milestone m3.",...

== Administrador (admin@katch.pt, X-Client-App: web)
POST /api/auth/login -> 200 | token recebido: True
GET /api/admin/companies/pending -> 200 | [{"companyId":"daff30f4-2485-5ce0-a790-fd25b4f60008","companyName":"Minho Metalomecânica, Lda.",...
GET /api/admin/indicators?from=2026-11-01&to=2026-11-29 -> 200 | {"activeCandidates":21,"approvedCompanies":6,"pendingCompanies":2,"jobsFirstPublished":0,"interestsExpressed":0,"matchesConfirmed":3,"conversationsStarted":3}

== Limites das contas
Candidato em GET /api/admin/companies/pending -> 403 | {"code":"ERR-06",...}
Candidato em GET /api/recruiter/jobs -> 403 | {"code":"ERR-06",...}
Recrutador em GET /api/admin/companies/pending -> 403 | {"code":"ERR-06",...}
Administrador em GET /api/candidate/jobs/quota -> 403 | {"code":"ERR-06",...}
Candidato no ponto de acesso web: POST /api/auth/login -> 403 | token recebido: False | {"code":"ERR-05","message":"Esta conta não tem acesso por este ponto de acesso.",...}

Fim: 2026-11-29 09:59:54 UTC
```

## 4. Frontend web

```text
I129 - frontend web contra o URL publico; inicio 2026-11-29 10:01:20 UTC
commit: bc87dbccb5b306db37392d7c61c40aff8bef829e | alteracoes locais:
node v24.22.3
.env.production.local: VITE_API_BASE_URL=https://katch-backend-production.up.railway.app
 ✓ built in 214ms
== Recrutador (recrutador.avaliacao@demo.katch.pt) em http://localhost:4173/entrar - 2026-11-29 10:01:35 UTC
campo da palavra-passe do tipo password: True
pagina depois do inicio de sessao: /vagas
titulo visivel: Vagas
API: POST https://katch-backend-production.up.railway.app/api/auth/login 200
API: GET https://katch-backend-production.up.railway.app/api/recruiter/company/status 200
API: GET https://katch-backend-production.up.railway.app/api/conversations 200
API: GET https://katch-backend-production.up.railway.app/api/recruiter/jobs 200
erros na consola: ['Failed to load resource: the server responded with a status of 404 (Not Found)']
== Administrador (admin@katch.pt) em http://localhost:4173/admin/entrar - 2026-11-29 10:01:40 UTC
campo da palavra-passe do tipo password: True
pagina depois do inicio de sessao: /admin/indicadores
titulo visivel: Painel de indicadores
API: POST https://katch-backend-production.up.railway.app/api/auth/login 200
API: GET https://katch-backend-production.up.railway.app/api/admin/companies/pending 200
API: GET https://katch-backend-production.up.railway.app/api/admin/indicators?from=2026-10-31&to=2026-11-29 200
API: GET https://katch-backend-production.up.railway.app/api/admin/companies/pending 200
erros na consola: []
fim 2026-11-29 10:01:44 UTC
```

O único erro na consola é o `404` de `http://localhost:4173/favicon.ico` (confirmado ao abrir `/entrar` sem iniciar sessão): o frontend web não tem ícone. Não afeta o início de sessão nem os pedidos à API, que responderam todos `200`.

| Captura                                                                                                           | Conteúdo                                                              |
| ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| [web-recrutador-1-inicio-sessao.png](m4-teste-credenciais-avaliacao-v01/web-recrutador-1-inicio-sessao.png)       | Formulário de início de sessão do Recrutador, vazio                   |
| [web-recrutador-2-depois-sessao.png](m4-teste-credenciais-avaliacao-v01/web-recrutador-2-depois-sessao.png)       | Página **Vagas** do Recrutador, com a vaga «Programador de Avaliacao» |
| [web-administrador-1-inicio-sessao.png](m4-teste-credenciais-avaliacao-v01/web-administrador-1-inicio-sessao.png) | Formulário de início de sessão do Administrador, vazio                |
| [web-administrador-2-depois-sessao.png](m4-teste-credenciais-avaliacao-v01/web-administrador-2-depois-sessao.png) | **Painel de indicadores** do Administrador                            |

## 5. App mobile

### 5.1. Com o APK compilado para o URL público

A primeira tentativa usou o APK compilado com `--dart-define=API_BASE_URL=https://katch-backend-production.up.railway.app`, como indica a secção 3.5 do documento de credenciais. A app respondeu «Sem ligação ao servidor», e o registo da app mostrou que o pedido não chegou à API:

```text
I129 - app mobile contra o URL publico; inicio 2026-11-29 10:03:49 UTC
dispositivo: emulator-5554 device | Android 16
install: Performing Streamed Install Success
conta: candidato.avaliacao@demo.katch.pt (palavra-passe escrita por adb, nao registada)
fim 2026-11-29 10:04:15 UTC

logcat (flutter): [API] POST /api/auth/login -> sem resposta (falha de ligação)
```

A causa é a análise de HTTPS do antivírus do PC do Executor (Norton), já registada pela I082 (manual de instalação, secção 11.3). O certificado que o PC recebe do URL público é emitido pelo antivírus e não por uma autoridade pública:

```text
openssl s_client -connect katch-backend-production.up.railway.app:443
issuer=OU=generated by Norton Antivirus for SSL/TLS scanning, O=Norton Web/Mail Shield, CN=Norton Web/Mail Shield Root
```

O Windows confia nesse certificado; o Android do emulador, não. Como o pedido não chegou à API, a conta não acumulou falhas de início de sessão. A limitação consta do documento de credenciais (L-10). Parar o serviço do antivírus pela linha de comandos não foi possível (exige privilégios de administrador), por isso fez-se primeiro o teste da secção 5.2 e, depois de desligar a análise na interface do antivírus, o da secção 5.3.

### 5.2. Através de um reencaminhador local para o URL público

Para testar a conta contra o mesmo backend público, a app foi compilada sem `--dart-define` (endereço por omissão `http://10.0.2.2:5180`, o computador visto do emulador). No computador, um reencaminhador em `127.0.0.1:5180` (Node.js 24 com `--use-system-ca`, para confiar nos certificados do Windows) reenviou cada pedido, por HTTPS, para `https://katch-backend-production.up.railway.app`. O reencaminhador só regista o método, o caminho e o estado; nunca os corpos.

```text
I129 - app mobile (reencaminhador para o URL publico); inicio 2026-11-29 10:11:47 UTC
dispositivo: emulator-5554 device | Android 16
install: Performing Streamed Install Success
conta: candidato.avaliacao@demo.katch.pt (palavra-passe escrita por adb, nao registada)
fim 2026-11-29 10:12:12 UTC

Reencaminhador:
2026-11-29T10:11:18.379Z reencaminhador a ouvir em 127.0.0.1:5180
2026-11-29T10:11:20.480Z GET /health -> 200 (https://katch-backend-production.up.railway.app)
2026-11-29T10:12:04.929Z POST /api/auth/login -> 200 (https://katch-backend-production.up.railway.app)
2026-11-29T10:12:05.603Z GET /api/conversations -> 200 (https://katch-backend-production.up.railway.app)
2026-11-29T10:12:05.748Z GET /api/candidate/jobs/quota -> 200 (https://katch-backend-production.up.railway.app)
2026-11-29T10:12:05.760Z GET /api/reference-lists/locations -> 200 (https://katch-backend-production.up.railway.app)
2026-11-29T10:12:05.807Z GET /api/candidate/jobs/next -> 200 (https://katch-backend-production.up.railway.app)
2026-11-29T10:12:05.854Z GET /api/candidate/profile -> 200 (https://katch-backend-production.up.railway.app)
```

O início de sessão e os pedidos seguintes chegaram ao backend público e responderam `200`, mas a app não se ligou diretamente ao URL público. Esse caminho foi testado a seguir (secção 5.3).

### 5.3. Com o APK compilado para o URL público, sem a análise de HTTPS

O Executor desligou temporariamente a análise de HTTPS do antivírus (Norton, **Web Segura**). O certificado passou a ser o do servidor:

```text
openssl s_client -connect katch-backend-production.up.railway.app:443
issuer=C=US, O=Let's Encrypt, CN=YE2
```

A app foi compilada outra vez com `--dart-define=API_BASE_URL=https://katch-backend-production.up.railway.app`, como na secção 3.5 do documento de credenciais, e instalada sem o reencaminhador:

```text
commit: 2849e27a1bb5225aaf63d8aa45aa1ba4d6c730fa | 2026-11-29 10:21:09 UTC
√ Built build\app\outputs\flutter-apk\app-debug.apk

I129 - app mobile contra o URL publico; inicio 2026-11-29 10:21:42 UTC
dispositivo: emulator-5554 device | Android 16
install: Performing Streamed Install Success
conta: candidato.avaliacao@demo.katch.pt (palavra-passe escrita por adb, nao registada)
fim 2026-11-29 10:22:31 UTC

logcat (flutter):
11-29 10:22:23.833 I flutter : [API] POST /api/auth/login -> 200
11-29 10:22:24.816 I flutter : [API] GET /api/conversations -> 200
11-29 10:22:25.108 I flutter : [API] GET /api/reference-lists/locations -> 200
11-29 10:22:25.153 I flutter : [API] GET /api/candidate/jobs/next -> 200
11-29 10:22:25.174 I flutter : [API] GET /api/candidate/jobs/quota -> 200
11-29 10:22:25.526 I flutter : [API] GET /api/candidate/profile -> 200
```

A app ligou-se diretamente ao URL público: o início de sessão do Candidato respondeu `200` e abriu o separador **Explorar**. É este o resultado que conta para a conta Candidato. Depois do teste, o Executor voltou a ligar a análise de HTTPS do antivírus (confirmado com o mesmo `openssl s_client`, de novo com o emissor «Norton Web/Mail Shield Root»).

| Captura                                                                                                                             | Conteúdo                                                                                                |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| [mobile-candidato-0-url-publico-sem-ligacao.png](m4-teste-credenciais-avaliacao-v01/mobile-candidato-0-url-publico-sem-ligacao.png) | Secção 5.1: «Sem ligação ao servidor» com o APK do URL público (a palavra-passe aparece só como pontos) |
| [relay-mobile-candidato-2-depois-sessao.png](m4-teste-credenciais-avaliacao-v01/relay-mobile-candidato-2-depois-sessao.png)         | Secção 5.2: separador **Explorar** depois do início de sessão através do reencaminhador                 |
| [mobile-candidato-1-inicio-sessao.png](m4-teste-credenciais-avaliacao-v01/mobile-candidato-1-inicio-sessao.png)                     | Secção 5.3: ecrã de início de sessão, vazio                                                             |
| [mobile-candidato-2-depois-sessao.png](m4-teste-credenciais-avaliacao-v01/mobile-candidato-2-depois-sessao.png)                     | Secção 5.3: separador **Explorar** depois do início de sessão, com «Interesses disponíveis: 10 de 10»   |

## 6. Scripts usados

Os scripts ficaram fora dos repositórios, no PC do Executor (`C:\k129`), porque leem o documento de credenciais da submissão: `backend-test.ps1` (secção 3), `web-test.ps1` e `web_login.py` (secção 4), `mobile-build.ps1`, `mobile-build-relay.ps1`, `mobile-login.ps1` e `relay.mjs` (secção 5). Nenhum mostra palavras-passe nem tokens.
