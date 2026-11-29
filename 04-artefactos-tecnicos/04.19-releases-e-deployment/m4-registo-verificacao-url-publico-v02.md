# Registo da verificação do backend m4 no URL público (I085)

```text
I085 - Evidencia da verificacao do backend m4 no URL publico

URL publico:       https://katch-backend-production.up.railway.app
Versao publicada:  commit 796f81e99ef9d955eab4d27095443accf821f171 (main do katch-backend, PR #47 / I136, com as I130 e I138), sem tag
Publicacao:        12fd118a-bbe5-4a95-b70b-8f448bbafdf7 (SUCCESS), criada em 2026-11-26 18:32:37 UTC
Estado considerado: 2026-11-26 as 18:30 UTC (igual a hora de Lisboa). Verificacao feita com base no estado do projeto nesse
                   momento, de 18:35:37 a 18:36:55 UTC, a partir do PC do Executor (rede do grupo).
Guia seguido:      m4-guia-deployment-v01.pdf, seccao 7 (verificacoes V-01 a V-14)
Contas usadas:     as tres contas de avaliacao da m3 (Candidato, Recrutador com a Empresa aprovada e Administrador), que a
                   atualizacao da base manteve. As palavras-passe vieram do documento de credenciais (fora dos repositorios) e
                   nao constam deste registo; os tokens tambem nao.

Pedido que so a versao m4 satisfaz (escolhido para provar a versao publicada):
  GET /health  ->  200 "Healthy" na m4; a versao anterior (m3 com o CORS da I130, medida as 18:13:00 UTC antes de
                   qualquer alteracao) respondia 401 e sem X-Correlation-Id.
  O CORS da I130 (preflight de http://localhost:4173) ja estava na versao anterior, por isso nao distingue as versoes;
  mantem-se na lista porque o frontend web depende dele.

V-01  Publicacao ativa: railway deployment list -> 12fd118a-bbe5-4a95-b70b-8f448bbafdf7 | SUCCESS | 2026-11-26 18:32:37 +00:00
V-07  Anfitriao aceite: GET /health no dominio publico -> 200 (AllowedHosts inclui o dominio). Com "Host: exemplo.invalid" (medido
      logo depois da execucao abaixo) o proxy do Railway responde 404 {"status":"error","code":404,"message":"Application
      not found"} e o pedido nao chega a API.
V-13  Base de dados: ver a seccao "V-13 base de dados" abaixo.
V-14  Registo da API: ver m4-registo-publicacao-railway-v02.md, seccao 8 (23 linhas, 0 com fail:/crit:/excecao).

=== Execucao de validate.ps1 (V-02 a V-06, V-08 a V-12) ===
Contas lidas do ficheiro de credenciais: Recrutador, Candidato, Administrador (palavras-passe nao mostradas)
== INICIO DA VALIDACAO: 2026-11-26 18:35:37 UTC

== V-02 GET /health
status: 200 | corpo: Healthy
x-correlation-id: 0HNQBTG823JA5:00000001

== V-04 cabecalhos (resposta de /health)
x-correlation-id: 0HNQBTG823JA5:00000001
x-content-type-options: nosniff
x-frame-options: DENY
referrer-policy: no-referrer
content-security-policy: default-src 'none'; frame-ancestors 'none'
strict-transport-security: max-age=2592000

== V-03 GET /health/ready
status: 200 | corpo: Healthy

== V-05 CORS: preflight, origem autorizada (http://localhost:4173)
status: 204
access-control-allow-origin: http://localhost:4173
access-control-allow-methods: GET,POST,PUT,DELETE
access-control-allow-headers: Authorization,Content-Type,X-Client-App

== V-06 CORS: preflight, origem nao autorizada (https://exemplo.invalid)
status: 204
(sem Access-Control-Allow-Origin)

== V-08 Swagger
status: 200
caminhos: 62 | operacoes: 72 | grupos (tags): 13
titulo: Katch.Backend 1.0
GET /swagger/index.html -> 200

== V-11 erros de autenticacao
pedido sem credencial: 401 | {"code":"ERR-01","message":"A sess\u00E3o expirou ou n\u00E3o \u00E9 v\u00E1lida. Inicie sess\u00E3o novamente.","blocke...
login com palavra-passe errada: 401 | {"code":"ERR-02","message":"O endereço de correio eletrónico ou a palavra-passe estão incorretos.","blockedUntil":null,"...
login sem X-Client-App: 400 | {"code":"ERR-10","message":"Os dados enviados não cumprem a validação automática.","blockedUntil":null,"fields":[{"field...

== V-09 inicio de sessao por perfil e V-10 credencial aceite
login Candidato (candidato.avaliacao@demo.katch.pt, X-Client-App: mobile): 200 | token recebido: True
login Recrutador (recrutador.avaliacao@demo.katch.pt, X-Client-App: web): 200 | token recebido: True
login Administrador (admin@katch.pt, X-Client-App: web): 200 | token recebido: True
GET /api/candidate/jobs/quota (Candidato): 200 | {"available":10,"total":10,"blockedUntil":null}
GET /api/recruiter/company/status (Recrutador): 200 | {"companyId":"499fc45d-b695-494b-a1be-f0505e7d59d7","status":"APPROVED","rejectionReason":null,"submittedAt":"2026-11-04...
GET /api/admin/companies/pending (Administrador): 200 | corpo: [{"companyId":"daff30f4-2485-5ce0-a790-fd25b4f60008","compan...
GET /api/admin/companies/pending com credencial de Candidato: 403 | {"code":"ERR-06","message":"A opera\u00E7\u00E3o n\u00E3o est\u00E1 dispon\u00EDvel para este tipo d...

== V-05b CORS num pedido real (login do Recrutador com Origin)
status: 200
access-control-allow-origin: http://localhost:4173
x-correlation-id: 0HNQBTG823JAG:00000001

== V-12 palavra-passe comum recusada no registo (I136)
GET /api/reference-lists/locations: 200 | primeira localidade obtida: True
POST /api/auth/candidates com palavra-passe comum: 400 | {"code":"ERR-10","message":"Os dados enviados não cumprem a validação automática.","blockedUntil":null,"fields":[{"field":"locationId","reason":"O valor não pertence à lista pré-definida."}]}

== FIM DA VALIDACAO: 2026-11-26 18:35:46 UTC

Nota sobre o V-12: na execucao acima o corpo do pedido levou um identificador de localidade invalido (o script juntou os
identificadores de todas as localidades), por isso a resposta mostra o erro do campo locationId e nao prova a regra da
palavra-passe. O V-12 foi repetido com a localidade correta (abaixo) e e esse o resultado que conta.

=== V-12 repetido com a localidade correta ===
== V-12 (repeticao com a localidade correta) 2026-11-26 18:36:19 UTC
localidades: 30 | primeira: Almada (Setúbal)
POST /api/auth/candidates com palavra-passe comum (password1): {"code":"ERR-10","message":"Os dados enviados não cumprem a validação automática.","blockedUntil":null,"fields":[{"field":"password","reason":"A palavra-passe é demasiado comum. Escolha outra."}]} HTTP 400

=== V-13 base de dados e V-14 registo da API ===
== V-13 base de dados 2026-11-26 18:36:33 UTC
 migracoes |             ultima
-----------+---------------------------------
        11 | 20261121195748_AddLoginSecurity
(1 row)

    column_name
--------------------
 failed_login_count
 locked_until
 token_version
(3 rows)

 tabelas_do_modelo
-------------------
                17
(1 row)

 contas_validacao_i085
-----------------------
                     0
(1 row)

 contas | soma_falhas_atual | com_bloqueio
--------+-------------------+--------------
     30 |                 0 |            0
(1 row)

 existe_notification
---------------------
 f
(1 row)


== V-14 registo da API (ultimas linhas do arranque e avisos)
linhas: 23
linhas com fail:/crit:/Unhandled/Exception: 0

=== database/04-verify.sql (so leitura) ===
== database/04-verify.sql (so leitura) 2026-11-26 18:36:55 UTC
 tabelas_do_modelo
-------------------
                17
(1 row)

 existe_notification
---------------------
 f
(1 row)

         tabela         | registos
------------------------+----------
 location               |       30
 app_user               |       30
 admin                  |        1
 recruiter              |        8
 candidate              |       21
 candidate_link         |       10
 skill                  |       30
 benefit                |       12
 candidate_skill        |       80
 candidate_custom_skill |        3
 company                |        8
 job                    |       51
 job_skill              |      122
 job_benefit            |      100
 match                  |        8
 message                |        9
 operation_log          |      115
(17 rows)

 candidatos_ativos | empresas_aprovadas | empresas_pendentes | vagas_publicadas | administradores
-------------------+--------------------+--------------------+------------------+-----------------
                21 |                  6 |                  2 |               50 |               1
(1 row)

 resumos_fora_do_formato
-------------------------
                       0
(1 row)
```
