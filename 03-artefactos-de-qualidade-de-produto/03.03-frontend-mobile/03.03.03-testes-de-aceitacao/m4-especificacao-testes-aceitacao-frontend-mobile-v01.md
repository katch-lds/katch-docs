# Especificação dos testes de aceitação do frontend mobile — Katch

## 1. Identificação do documento

| Campo | Valor |
| --- | --- |
| Projeto | Katch |
| Grupo | G11 |
| Milestone | m4 |
| Issue | `I081` — Simular os testes de aceitação, Sprint 10 |
| Executor / Revisor / Auditor | Miguel Santos / João Borguem / João Coelho |
| Documentos de origem | `m4-plano-testes-frontend-mobile-v01.md` (secções 3.1, 5, 6, 8 e 13); `m4-especificacao-requisitos-v03.md`; `m3-declaracao-ambito-v04.pdf`; `m4-especificacao-testes-sistema-frontend-mobile-v01.md` |
| Relatório da simulação | `m4-relatorio-simulacao-testes-aceitacao-frontend-mobile-v01.pdf` (mesma pasta) |
| Pasta de destino | `/projeto/03-artefactos-de-qualidade-de-produto/03.03-frontend-mobile/03.03.03-testes-de-aceitacao/` |

### 1.1. Histórico de versões

| Versão | Data | Descrição das alterações | Issue |
| --- | --- | --- | --- |
| v01 | 2026-11-30 | Criação do documento: regras da simulação, participantes, dados e cenários AM-F001 a AM-RNF, com o guião de utilização e o critério de aceitação de cada requisito. | `I081` |

## 2. Natureza da simulação

Esta é uma **simulação** dos testes de aceitação, e não uma aceitação por utilizadores reais: os participantes são elementos do grupo que representam o cliente (secção 8 do plano de testes). Os resultados mostram que o produto satisfaz o âmbito aprovado e os critérios de aceitação da especificação de requisitos v03; não substituem a avaliação por utilizadores reais.

Cada cenário é um guião de utilização, escrito do ponto de vista do utilizador, e é verificado contra o **critério de aceitação** de cada requisito da especificação v03, copiado sem alteração para a tabela do cenário. Cada funcionalidade com âmbito no frontend (secção 3.1 do plano de testes) tem um cenário, e há um cenário para os requisitos não funcionais.

## 3. Ambiente e versão testada

- Objeto: a aplicação móvel construída da `main` do `katch-frontend-mobile` (depois da I135), com o `katch-backend` da mesma data, instalada num dispositivo ou emulador Android (`--dart-define=API_BASE_URL` do ambiente de demonstração). O relatório regista o commit, o dispositivo e a versão do Android.
- Backend: `katch-backend` no ambiente de demonstração ou no URL público da `I119`.
- Base de dados: PostgreSQL 18 com os dados de demonstração e os volumes mínimos do P18.
- Para os passos do Recrutador e do Administrador, a área de gestão web construída da `main`, usada por um segundo participante.
- Medições: cronómetro (RNF002, RNF014 e RF029); contagem das interações (RNF010, RNF011); a falha de ligação é provocada desligando a rede do dispositivo.

## 4. Participantes e independência

Regra do plano de testes (secção 8): um elemento no papel de Candidato, que não tenha sido Executor das Issues de implementação da funcionalidade em causa; um elemento que executa na área de gestão web as ações do Recrutador e do Administrador necessárias; e um observador que regista os resultados; todos identificados no relatório. A tabela mostra, por cenário, quem pode ser o Candidato.

Executores das Issues de implementação, segundo os Merge Requests integrados na `main`: `I075` Roberto Baptista, `I076` João Coelho, `I077` Roberto Baptista, `I078` João Borguem, `I120` João Borguem.

| Cenário | Issues de implementação | Executores (não podem ser participantes) | Elementos elegíveis |
| --- | --- | --- | --- |
| AM-F001 | I075 | Roberto Baptista | João Borguem, João Coelho, Miguel Santos |
| AM-F002 | I075 | Roberto Baptista | João Borguem, João Coelho, Miguel Santos |
| AM-F003 | I076 | João Coelho | Roberto Baptista, João Borguem, Miguel Santos |
| AM-F004 | I077 | Roberto Baptista | João Borguem, João Coelho, Miguel Santos |
| AM-F006 | I076 | João Coelho | Roberto Baptista, João Borguem, Miguel Santos |
| AM-F008 | I078 | João Borguem | Roberto Baptista, João Coelho, Miguel Santos |
| AM-F010 | I078 | João Borguem | Roberto Baptista, João Coelho, Miguel Santos |
| AM-RNF | I075, I076, I077, I078, I120 | João Borguem, João Coelho, Roberto Baptista | Miguel Santos |

## 5. Dados de teste

Todos os dados são fictícios (Regulamento Interno, secção 14.3); é proibido usar dados pessoais reais. As contas de demonstração e as contas temporárias de cada perfil vêm das credenciais de avaliação; as palavras-passe ficam fora do repositório e do relatório. Cada cenário usa Candidatos com correio e telefone únicos. Os dados que dependem do tempo (Candidato com a quota esgotada há mais de 24 horas e Candidato com 3 interesses consumidos, RF020 e RF021) e as vagas de cada caso do RF014 são preparados por script antes da sessão, que o relatório identifica. Os ficheiros de teste (PNG de 4 MB, GIF, JPEG de 6 MB, PDF de 3 MB, DOCX, PDF de 6 MB) são gerados antes da sessão.

## 6. Registo e resultado de cada cenário

Para cada cenário, o relatório regista: data e hora; versão testada (commit da `main`, dispositivo e versão do Android); participantes e papel simulado, e o observador; os passos executados; o resultado; os desvios observados e a decisão sobre cada um; e a evidência (captura de ecrã de cada passo relevante).

| Resultado | Quando se aplica |
| --- | --- |
| Aceite | Todos os passos têm o resultado esperado e o critério de aceitação de cada requisito do cenário está satisfeito. |
| Aceite com desvio | O critério de aceitação de cada requisito está satisfeito, mas há uma diferença que não o afeta (texto, aspeto ou ordem). O desvio e a decisão ficam no relatório. |
| Não aceite | O critério de aceitação de pelo menos um requisito não está satisfeito. Um requisito obrigatório «não aceite» exige decisão registada e impede o critério de saída da secção 11.2 do plano de testes. |

Os desvios que sejam defeitos são registados na Issue correspondente e no registo de defeitos do frontend (`03.03.07-defeitos`), quando existam. Não são usados dados pessoais reais (Regulamento Interno, secção 14.3).

## 7. Limites da simulação

Os guiões só usam a interface do utilizador. Os casos de rejeição que só se provocam por pedido direto à API (por exemplo, usar uma credencial de sessão anterior ao fim da sessão, aceitar sem abrir o perfil, enviar uma mensagem sem match) não fazem parte dos guiões. Para cada um, o relatório indica se foi verificado por teste automático (cenário `SW-nn`/`SM-nn` ou coleção Postman) ou se fica por verificar, e não o declara «aceite» sem essa referência.

## 8. Cenários

Cada cenário tem o código da secção 13 do plano de testes. Os passos são numerados `P1`, `P2`… e cada um indica os requisitos que verifica.

### AM-F001 — Autenticação e controlo de acesso (Candidato)

| Campo | Conteúdo |
| --- | --- |
| Perfil | Candidato (e o Administrador, na área de gestão web, para bloquear e suspender contas) |
| Funcionalidade (Declaração de Âmbito v04) | F001 — Autenticação e controlo de acesso: início e fim de sessão do Candidato e alteração da própria palavra-passe. |
| Requisitos | RF001, RF002, RF105 |
| Issues de implementação | I075 (Executores: Roberto Baptista) |
| Participantes elegíveis (secção 4) | João Borguem, João Coelho, Miguel Santos |
| Precondições | Candidato registado e ativo (conta de demonstração ou criada no AM-F002); aplicação instalada no dispositivo; Administrador com sessão iniciada em /admin/contas. |
| Dados fictícios | Palavra-passe errada; «katch» (curta); «password1» (comum); «katch2026» (nova palavra-passe válida); um segundo Candidato ativo para o bloqueio e outro para a suspensão. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Abre a aplicação e inicia sessão com as credenciais corretas. | A sessão é iniciada e aparece o ecrã principal com os separadores. | RF001 |
| P2 | Termina a sessão e tenta entrar com a palavra-passe errada. | «O endereço de correio eletrónico ou a palavra-passe estão incorretos.»; não entra. | RF001 |
| P3 | O Administrador bloqueia a conta de um Candidato; o Candidato tenta entrar. O Administrador suspende a conta de outro Candidato; este tenta entrar. | Em ambos o início de sessão é recusado com indicação do motivo («A conta está bloqueada.» no bloqueio). | RF001 |
| P4 | Falha 5 inícios de sessão seguidos e, logo a seguir, entra com a palavra-passe correta; repete depois de passados 60 segundos. | Dentro dos 60 segundos o início de sessão correto é rejeitado com o mesmo motivo da palavra-passe errada; depois desse prazo é aceite. (O limite de 10 inícios de sessão por minuto e por IP aplica-se.) | RF001 |
| P5 | Em Conta, escolhe «Alterar palavra-passe» e tenta: com a atual errada; com a nova «katch»; com a nova «password1»; com a atual correta e a nova «katch2026». Termina a sessão e tenta entrar com a antiga e com a nova. | As três primeiras alterações são rejeitadas; a última é aceite («A palavra-passe foi alterada.»); o início de sessão seguinte só é aceite com a nova. | RF002 |
| P6 | Em Conta, termina a sessão; abre a aplicação e tenta aceder à exploração de vagas. | A aplicação volta ao início de sessão: a exploração exige novo início de sessão. | RF105 |

**Nota.** A rejeição da credencial de sessão usada antes de terminar a sessão (RF105) só se verifica por pedido direto à API; é registada no relatório conforme a secção 7.

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF001 | Iniciar sessão na aplicação móvel | Obrigatório | P1, P2, P3, P4 | Com credenciais corretas e conta no estado ativa, a sessão é iniciada; com palavra-passe errada, ou com a conta no estado bloqueada ou suspensa, a sessão não é iniciada e é apresentado o motivo; após 5 inícios de sessão falhados seguidos, um início de sessão com a palavra-passe correta feito nos 60 segundos seguintes é rejeitado com o mesmo motivo e um feito depois desse prazo é aceite. |
| RF002 | Alterar a própria palavra-passe (Candidato) | Obrigatório | P5 | Com a palavra-passe atual correta e a nova palavra-passe «katch2026», o início de sessão seguinte só é aceite com a nova palavra-passe; com a palavra-passe atual errada, ou com a nova palavra-passe «katch» ou «password1», a alteração é rejeitada. |
| RF105 | Terminar sessão na aplicação móvel | Obrigatório | P6 | Após terminar a sessão, a abertura da área de exploração de vagas exige novo início de sessão e a credencial de sessão usada antes é rejeitada em qualquer operação reservada. |

### AM-F002 — Registo e ativação de candidatos

| Campo | Conteúdo |
| --- | --- |
| Perfil | Candidato |
| Funcionalidade (Declaração de Âmbito v04) | F002 — Registo e ativação de candidatos: formulário de registo, com a localidade da lista pré-definida, apresentação dos erros da validação automática e confirmação da ativação. |
| Requisitos | RF003, RF004, RF005 |
| Issues de implementação | I075 (Executores: Roberto Baptista) |
| Participantes elegíveis (secção 4) | João Borguem, João Coelho, Miguel Santos |
| Precondições | Sem sessão iniciada; um Candidato já registado (para o correio repetido). |
| Dados fictícios | Nome, correio e telefone fictícios únicos; localidade «Bragança (Bragança)»; palavra-passe válida (P05) e «password1»; telefone de 8 algarismos (`91234567`); correio do Candidato já registado. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Escolhe «Criar conta», preenche todos os campos com dados conformes, escolhe a localidade da lista, aceita as condições e escolhe «Criar conta». | O registo é aceite e é apresentado «A sua conta está ativa». | RF003 |
| P2 | Repete o registo com a palavra-passe «password1». | O registo é rejeitado com o campo e o motivo. | RF003, RF004 |
| P3 | Repete o registo com o correio já registado; depois com o telefone de 8 algarismos; depois sem localidade. | Cada tentativa é rejeitada com o campo e o motivo («O endereço de correio eletrónico já está registado.», «O contacto telefónico tem de ter 9 algarismos.», «O campo é obrigatório.»). | RF004 |
| P4 | Imediatamente depois do registo válido, escolhe «Começar a explorar», termina a sessão e inicia sessão com as credenciais do registo; depois confirma no perfil a localidade escolhida. | O Candidato entra sem qualquer ação do Administrador; a conta está «Ativa» e o perfil mostra a localidade selecionada. | RF005, RF003 |

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF003 | Registar-se como Candidato | Obrigatório | P1, P2, P4 | Um registo com todos os campos preenchidos e conformes com a validação automática é aceite e fica associado à localidade selecionada e às respetivas coordenadas; um registo com a palavra-passe «password1» é rejeitado. |
| RF004 | Impedir registo de Candidato sem validação automática | Obrigatório | P2, P3 | Um registo com o endereço de correio eletrónico já existente, com o contacto telefónico com 8 algarismos ou com a localidade por preencher, ou com a palavra-passe «password1», é rejeitado e são apresentados o campo e o motivo. |
| RF005 | Ativar de imediato a conta do Candidato | Obrigatório | P4 | Imediatamente após um registo válido, o Candidato inicia sessão com as credenciais indicadas e a conta tem o estado ativa, sem qualquer ação do Administrador. |

### AM-F003 — Página de apresentação da Empresa

| Campo | Conteúdo |
| --- | --- |
| Perfil | Candidato (e o Recrutador, na área de gestão web, para comparar o que registou) |
| Funcionalidade (Declaração de Âmbito v04) | F003 — Registo de empresas e aprovação administrativa: consulta da página de apresentação da Empresa a partir do detalhe da vaga. |
| Requisitos | RF017 |
| Issues de implementação | I076 (Executores: João Coelho) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Borguem, Miguel Santos |
| Precondições | Candidato com sessão iniciada; vaga de uma Empresa aprovada com logótipo, descrição da atividade, endereço do sítio e galeria de fotografias registados em /empresa. |
| Dados fictícios | Dados fictícios da Empresa de demonstração. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | No cartão ou no detalhe da vaga, escolhe «Ver página da Empresa». | A página apresenta o logótipo, a descrição da atividade, o endereço do sítio na Internet e a galeria de fotografias, iguais aos registados pelo Recrutador em /empresa. | RF017 |

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF017 | Consultar a página de apresentação da Empresa | Obrigatório | P1 | A página apresentada contém os quatro elementos registados pelo Recrutador da Empresa da vaga. |

### AM-F004 — Perfil do candidato e competências

| Campo | Conteúdo |
| --- | --- |
| Perfil | Candidato |
| Funcionalidade (Declaração de Âmbito v04) | F004 — Perfil do candidato e competências: criação e alteração do perfil: dados, preferências de procura, competências da lista e opção «Outro», fotografia, hiperligações e curriculum vitae. |
| Requisitos | RF006, RF007, RF008, RF009, RF010, RF011, RF012 |
| Issues de implementação | I077 (Executores: Roberto Baptista) |
| Participantes elegíveis (secção 4) | João Borguem, João Coelho, Miguel Santos |
| Precondições | Candidato com sessão iniciada. |
| Dados fictícios | Função «Programador Flutter», localidade «Bragança (Bragança)», disponibilidade «15 dias» e resumo; resumo de 1001 caracteres; distância de 120 km, de 0 e de 501 km; competências da lista; «C#», «A», uma de 41 caracteres e «C@»; PNG de 4 MB, GIF, JPEG de 6 MB; PDF de 3 MB, DOCX e PDF de 6 MB; «https://portefolio.pt», «portefolio» e quatro hiperligações. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | No Perfil, grava a função, a localidade, a disponibilidade e o resumo; sai do ecrã e volta a abri-lo; tenta gravar um resumo de 1001 caracteres. | «O perfil foi gravado.»; os quatro campos aparecem com o mesmo conteúdo; o resumo de 1001 caracteres é rejeitado. | RF006 |
| P2 | Em Preferências, define as preferências de procura e grava; volta a abrir; tenta distâncias de 0 e de 501 km. | «As preferências foram gravadas.» e ficam apresentadas na consulta seguinte; as distâncias de 0 e de 501 km são rejeitadas. | RF007 |
| P3 | Em Competências, seleciona competências da lista; procura escolher uma que não conste da lista. | As competências selecionadas ficam associadas ao perfil e aparecem como etiquetas; não é possível escolher uma competência fora da lista. | RF008 |
| P4 | Pela opção «Outro», acrescenta «C#»; depois uma competência de 1 carácter, uma de 41 caracteres e outra com «@». | «C#» é aceite; as outras três são rejeitadas com indicação do motivo. | RF009 |
| P5 | Em «Fotografia, CV e hiperligações», escolhe uma fotografia PNG de 4 MB; depois um GIF e um JPEG de 6 MB. | O PNG de 4 MB é aceite e aparece no perfil; o GIF e o JPEG de 6 MB são rejeitados com indicação do motivo. | RF010 |
| P6 | Escolhe um PDF de 3 MB como curriculum vitae; depois um DOCX e um PDF de 6 MB. | O PDF de 3 MB é aceite («Curriculum vitae enviado.») e fica associado ao perfil; o DOCX e o PDF de 6 MB são rejeitados com indicação do motivo. | RF011 |
| P7 | Acrescenta a hiperligação «https://portefolio.pt»; depois «portefolio»; depois uma quarta hiperligação. | «https://portefolio.pt» é aceite e apresentada sem alteração; «portefolio» e a quarta hiperligação são rejeitadas. | RF012 |

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF006 | Gravar os dados do perfil profissional | Obrigatório | P1 | Os quatro campos gravados são apresentados com o mesmo conteúdo na consulta seguinte do perfil profissional; um resumo com 1001 caracteres é rejeitado. |
| RF007 | Definir as preferências de procura | Obrigatório | P2 | As preferências gravadas são apresentadas na consulta seguinte; uma distância máxima de 0 ou de 501 quilómetros é rejeitada. |
| RF008 | Selecionar competências da lista pré-definida | Obrigatório | P3 | As competências selecionadas ficam associadas ao perfil e são apresentadas como etiquetas; não é possível selecionar uma competência que não conste da lista. |
| RF009 | Introduzir competência através da opção Outro | Obrigatório | P4 | A competência "C#" é aceite; uma competência com 1 carácter, com 41 caracteres ou com o carácter "@" é rejeitada com indicação do motivo. |
| RF010 | Carregar fotografia de perfil | Obrigatório | P5 | Uma fotografia PNG de 4 MB é aceite e apresentada no perfil profissional; um ficheiro GIF ou um JPEG de 6 MB é rejeitado com indicação do motivo. |
| RF011 | Enviar curriculum vitae | Obrigatório | P6 | Um PDF de 3 MB é aceite e fica associado ao perfil profissional; um ficheiro DOCX ou um PDF de 6 MB é rejeitado com indicação do motivo. |
| RF012 | Indicar hiperligações profissionais externas | Obrigatório | P7 | O endereço "https://portefolio.pt" é aceite e apresentado sem alteração; o endereço "portefolio" e uma quarta hiperligação são rejeitados. |

### AM-F006 — Exploração de vagas e manifestação de interesse

| Campo | Conteúdo |
| --- | --- |
| Perfil | Candidato (e o Recrutador e o Administrador, na área de gestão web, para preparar e confirmar) |
| Funcionalidade (Declaração de Âmbito v04) | F006 — Exploração de vagas e manifestação de interesse: cartões de vaga segundo as preferências, distância, detalhe, recusa, manifestação de interesse, quota e bloqueio, ajuste das preferências na área de exploração. |
| Requisitos | RF013, RF014, RF015, RF016, RF018, RF019, RF020, RF021, RF022, RF023 |
| Issues de implementação | I076 (Executores: João Coelho) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Borguem, Miguel Santos |
| Precondições | Candidato com perfil e preferências definidos (distância máxima de 20 km e pretensão mínima de 1200 euros); vagas preparadas: presencial a 30 km, remota a 300 km, de 900 a 1100 euros, com regime ou contrato fora das preferências, suspensa, de Empresa suspensa, de Empresa com Recrutador bloqueado ou suspenso, já recusada, e uma sem fotografias; um Candidato com a quota esgotada há mais de 24 horas e outro com 3 interesses consumidos, ambos preparados por script antes da sessão. |
| Dados fictícios | Localidades com coordenadas conhecidas para a distância; quota de 10 interesses (P11). |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Abre «Explorar» e observa os cartões, incluindo o de uma vaga sem fotografias. | Cada cartão tem a função, a Empresa, o logótipo, o intervalo salarial, a localidade, a distância, o tipo de contrato, o regime de trabalho, a indicação de urgência e as fotografias, no que estiver registado; o cartão sem fotografias tem os restantes dados. | RF013 |
| P2 | Percorre os cartões até esgotar as vagas compatíveis, com as preferências de 20 km e 1200 euros. | A vaga presencial a 30 km, a de 900 a 1100 euros, a de regime ou contrato fora das preferências, a suspensa, a de Empresa suspensa, a de Recrutador bloqueado ou suspenso e a já recusada não aparecem; a vaga remota a 300 km aparece. | RF014 |
| P3 | Compara a distância de dois cartões com a distância em linha reta entre as localidades. | A distância apresentada difere da calculada em linha reta, no máximo, 1 km. | RF015 |
| P4 | Num cartão, escolhe «Ver detalhe». | O detalhe tem a descrição, as competências, os benefícios e o acesso à página da Empresa. | RF016 |
| P5 | Recusa 15 vagas seguidas; verifica «Interesses disponíveis». | As 15 recusas ficam registadas (as vagas não voltam a aparecer) e o número de interesses disponíveis não muda. | RF018 |
| P6 | Escolhe «Tenho interesse» numa vaga; o Recrutador abre /candidatos para essa vaga; o Candidato volta a procurar a mesma vaga. | O Candidato aparece na lista de candidatos em espera da vaga; a mesma vaga não volta a ser apresentada, e uma segunda manifestação de interesse na mesma vaga é rejeitada. | RF019 |
| P7 | Manifesta interesse em 4 vagas desde a última reposição. | «Interesses disponíveis» apresenta 6. | RF022 |
| P8 | Manifesta interesse até esgotar a quota. | É apresentado «Esgotou os 10 interesses. Poderá voltar a manifestar interesse dentro de … (às …)», com o tempo em falta; «Tenho interesse» fica desativado e a recusa continua possível. | RF020 |
| P9 | Com o Candidato preparado, cuja quota se esgotou há mais de 24 horas, abre «Explorar»; com o Candidato que consumiu 3 interesses, observa o número disponível ao fim do tempo. | Decorridas 24 horas sobre o último interesse, os interesses disponíveis são 10 e a manifestação de interesse é aceite; com 3 interesses consumidos o número não aumenta com o decurso do tempo. | RF021, RF020 |
| P10 | Num cartão, escolhe «Preferências», reduz a distância máxima de 50 para 10 km e grava; volta à exploração. | «As preferências foram gravadas.» e a vaga seguinte está a 10 km ou menos, ou é remota. | RF023 |

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF013 | Consultar vagas sob a forma de cartões | Obrigatório | P1 | Cada cartão apresentado contém os dez dados enumerados que estejam registados para a vaga correspondente; o cartão de uma vaga sem fotografias contém os restantes dados. |
| RF014 | Selecionar vagas segundo as preferências de procura | Obrigatório | P2 | Com distância máxima de 20 km e pretensão salarial mínima de 1200 euros: uma vaga presencial a 30 km não é apresentada; uma vaga remota a 300 km é apresentada; uma vaga com intervalo salarial de 900 a 1100 euros não é apresentada; uma vaga com regime de trabalho ou tipo de contrato não incluído nas preferências não é apresentada; uma vaga suspensa, uma vaga de Empresa suspensa, uma vaga de Empresa cujo Recrutador tem a conta bloqueada ou suspensa e uma vaga já recusada não são apresentadas. |
| RF015 | Calcular a distância em linha reta | Obrigatório | P3 | Para duas localidades com coordenadas conhecidas, a distância apresentada coincide, com diferença máxima de 1 km, com a distância em linha reta calculada a partir dessas coordenadas. |
| RF016 | Consultar o detalhe de uma vaga | Obrigatório | P4 | O detalhe de uma vaga apresenta a descrição, as competências e os benefícios registados pelo Recrutador e um acesso que abre a página da Empresa. |
| RF018 | Recusar uma vaga | Obrigatório | P5 | Após 15 recusas consecutivas, as 15 recusas ficam registadas e o número de interesses disponíveis mantém-se inalterado. |
| RF019 | Manifestar interesse numa vaga | Obrigatório | P6 | Após o interesse, o Candidato surge na lista de candidatos em espera dessa vaga; uma segunda manifestação de interesse na mesma vaga é rejeitada. |
| RF020 | Bloquear novos interesses após esgotar a quota | Obrigatório | P8, P9 | Com a quota esgotada há menos de vinte e quatro horas, uma tentativa de manifestar interesse é rejeitada e é apresentado o tempo em falta; decorridas vinte e quatro horas sobre o último interesse registado, a mesma tentativa é aceite. |
| RF021 | Repor integralmente a quota de interesses | Obrigatório | P9 | Decorridas vinte e quatro horas sobre o último interesse, o número de interesses disponíveis é 10; com 3 interesses consumidos, o número não aumenta com o decurso do tempo. |
| RF022 | Consultar os interesses disponíveis na quota | Obrigatório | P7 | Com 4 interesses manifestados desde a última reposição, é apresentado o número 6. |
| RF023 | Ajustar preferências na área de exploração | Obrigatório | P10 | Após reduzir a distância máxima de 50 para 10 km na área de exploração, a vaga seguinte apresentada está a 10 km ou menos, ou é remota. |

### AM-F008 — Confirmação de match e disponibilização de contacto

| Campo | Conteúdo |
| --- | --- |
| Perfil | Candidato (e o Recrutador, na área de gestão web) |
| Funcionalidade (Declaração de Âmbito v04) | F008 — Confirmação de match e disponibilização de contacto: lista dos matches e dados de contacto depois do match. |
| Requisitos | RF024, RF025, RF068 |
| Issues de implementação | I078 (Executores: João Borguem) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Coelho, Miguel Santos |
| Precondições | Candidato com sessão iniciada; vaga de uma Empresa aprovada, com interesse do Candidato; uma segunda Empresa com interesse do Candidato mas sem aceitação. |
| Dados fictícios | Correio de contacto e telefone da Empresa registados em /empresa. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | O Candidato manifesta interesse na vaga; o Recrutador abre o perfil e aceita-o; o Candidato abre o separador «Matches». | O match aparece na lista com a identificação da vaga e da Empresa. | RF024 |
| P2 | O Recrutador encerra a vaga; o Candidato volta a abrir «Matches». | O match da vaga encerrada continua na lista. | RF024 |
| P3 | No match, escolhe «Ver contacto»; procura os contactos da Empresa em que só há interesse, sem match. | Com match, o correio eletrónico e o contacto telefónico da Empresa são apresentados; sem match, os contactos não são apresentados. | RF025 |
| P4 | Abre «Conversas». | Existe exatamente uma conversa associada ao match e à vaga. | RF068 |

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF024 | Consultar a lista de matches | Obrigatório | P1, P2 | A lista apresenta todos os matches do Candidato; um match cuja vaga foi encerrada continua na lista. |
| RF025 | Consultar os dados de contacto após match | Obrigatório | P3 | Com match, os contactos da Empresa são apresentados; sem match com essa Empresa, os contactos não são apresentados. |
| RF068 | Criar automaticamente a conversa do match | Obrigatório | P4 | Após a confirmação de um match, existe exatamente uma conversa associada ao match e à vaga. |

### AM-F010 — Comunicação entre as partes (Candidato)

| Campo | Conteúdo |
| --- | --- |
| Perfil | Candidato (e o Recrutador e o Administrador, na área de gestão web) |
| Funcionalidade (Declaração de Âmbito v04) | F010 — Comunicação entre as partes: conversas do Candidato, com lista de mensagens por ler, histórico, envio, consulta periódica de 3 em 3 segundos, marcação como lidas, encerramento e modo apenas de consulta. |
| Requisitos | RF026, RF027, RF028, RF029, RF030, RF068, RF070, RF075, RF108 |
| Issues de implementação | I078 (Executores: João Borguem) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Coelho, Miguel Santos |
| Precondições | Candidato com dois matches (A e B) com Empresas diferentes, o de A com 2 mensagens do Recrutador por ler; um Candidato sem matches; Recrutador com a área de gestão aberta. |
| Dados fictícios | Mensagens de 20 caracteres, vazia e de 1001 caracteres; cronómetro. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Abre o separador «Conversas». | A conversa de A apresenta o número 2 de mensagens por ler. | RF027, RF068 |
| P2 | Abre a conversa de A; o Recrutador consulta a mesma conversa na área de gestão. | O histórico mostra as mensagens por ordem de envio, com data, hora e indicação de leitura; antes da abertura as mensagens apareciam ao Recrutador como não lidas e depois como lidas. | RF028, RF108 |
| P3 | Envia uma mensagem de 20 caracteres; tenta enviar uma vazia e uma de 1001 caracteres. | A de 20 caracteres é entregue e fica no histórico; a vazia e a de 1001 caracteres são rejeitadas (o campo fica nos 1000 caracteres). | RF026 |
| P4 | Com a conversa aberta, o Recrutador envia uma mensagem na área de gestão (cronómetro no envio); depois, com a lista de conversas aberta, envia outra. | A mensagem surge na conversa em 5 segundos, no máximo, sem qualquer ação do Candidato; na lista, o número de mensagens por ler é atualizado em 5 segundos, no máximo. | RF029 |
| P5 | Abre a conversa de A e escolhe «Encerrar»; o Recrutador tenta enviar uma mensagem. | A conversa mostra que foi encerrada, com o histórico visível para as duas partes; o campo de mensagem fica desativado e o envio é rejeitado. | RF030, RF026 |
| P6 | O Administrador suspende a Empresa da conversa B; o Candidato abre a conversa B; o Administrador reativa a Empresa. | A conversa mostra «A conversa foi encerrada porque a conta da Empresa foi suspensa.», com o histórico visível e o envio rejeitado, também depois da reativação. | RF075 |
| P7 | Com o Candidato sem matches, abre «Conversas». | «Ainda não tem conversas.»: não existe conversa nem envio possível sem match. | RF070 |

**Nota.** A rejeição de envios sem match ou em modo apenas de consulta (RF070, RF075) por pedido direto à API é registada no relatório conforme a secção 7.

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF026 | Enviar mensagem ao Recrutador | Obrigatório | P3, P5 | Uma mensagem com 20 caracteres é entregue e fica no histórico; uma mensagem vazia, com 1001 caracteres ou numa conversa no modo apenas de consulta é rejeitada. |
| RF027 | Consultar a lista de conversas (Candidato) | Obrigatório | P1 | Com 2 mensagens recebidas e não abertas numa conversa, essa conversa apresenta o número 2. |
| RF028 | Consultar o histórico de uma conversa (Candidato) | Obrigatório | P2 | O histórico apresenta todas as mensagens trocadas por ordem de envio, com data, hora e indicação de leitura. |
| RF029 | Receber mensagens sem atualização manual (Candidato) | Obrigatório | P4 | Com a conversa aberta, a aplicação móvel consulta o servidor de 3 em 3 segundos e uma mensagem enviada pelo Recrutador surge na conversa na primeira consulta seguinte ao envio, no máximo 5 segundos depois do envio, sem qualquer ação do Candidato. Com a lista de conversas aberta, o número de mensagens por ler dessa conversa é atualizado na primeira consulta seguinte ao envio, no máximo 5 segundos depois do envio. |
| RF030 | Encerrar uma conversa (Candidato) | Obrigatório | P5 | Após o encerramento, o histórico continua visível para as duas partes e qualquer tentativa de envio de mensagem é rejeitada. |
| RF068 | Criar automaticamente a conversa do match | Obrigatório | P1 | Após a confirmação de um match, existe exatamente uma conversa associada ao match e à vaga. |
| RF070 | Impedir comunicação sem match | Obrigatório | P7 | Uma tentativa de envio de mensagem sem match é rejeitada. |
| RF075 | Passar conversa a consulta por bloqueio ou suspensão | Obrigatório | P6 | Após a suspensão da conta de um Candidato ou da Empresa, as conversas afetadas permitem a consulta do histórico e rejeitam o envio de mensagens, também depois da reativação. |
| RF108 | Marcar como lidas as mensagens ao abrir a conversa (Candidato) | Obrigatório | P2 | Antes de o Candidato abrir a conversa, a mensagem surge ao Recrutador como não lida; depois da abertura, surge como lida. |

### AM-RNF — Requisitos não funcionais do frontend mobile

| Campo | Conteúdo |
| --- | --- |
| Perfil | Candidato |
| Funcionalidade (Declaração de Âmbito v04) | Requisitos não funcionais do frontend mobile: cartão seguinte em 2 segundos; uma interação por ação sobre o cartão; áreas a 3 interações; falha de ligação em 10 segundos. |
| Requisitos | RNF002, RNF010, RNF011, RNF014 |
| Issues de implementação | I075, I076, I077, I078, I120 (Executores: João Borguem, João Coelho, Roberto Baptista) |
| Participantes elegíveis (secção 4) | Miguel Santos |
| Precondições | Candidato com sessão iniciada na área de exploração, com pelo menos 6 vagas que cumprem as suas preferências; dispositivo Android com a versão registada; cronómetro. |
| Dados fictícios | Cronómetro iniciado no toque e parado quando o cartão seguinte aparece; contagem de toques e gestos; rede do dispositivo desligada (ou rede que não responde). |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Faz 5 recusas ou interesses consecutivos, cronometrando cada um. | Cada cartão seguinte aparece em 2 segundos ou menos depois da ação anterior. | RNF002 |
| P2 | A partir de um cartão, conta as interações necessárias para recusar, para manifestar interesse e para abrir o detalhe. | Cada uma das três ações conclui-se com 1 interação. | RNF010 |
| P3 | A partir da exploração, abre as áreas «Perfil», «Explorar», «Matches» e «Conversas», contando as interações. | Cada área abre com 3 interações, no máximo. | RNF011 |
| P4 | Com a rede do dispositivo desligada, tenta manifestar interesse num cartão, cronometrando. | A indicação de falha de ligação («Sem ligação ao servidor. Verifique a ligação e tente novamente.») aparece em 10 segundos, no máximo. | RNF014 |

**Nota.** O RNF011 e o RNF014 são «Importante»; os outros dois são «Obrigatório». As Issues de implementação do mobile são de três dos quatro elementos; o participante elegível para este cenário é o que não implementou nenhuma delas (secção 4).

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RNF002 | Apresentar o cartão de vaga seguinte em 2 segundos | Obrigatório | P1 | Em 5 recusas ou interesses consecutivos, cada cartão de vaga seguinte é apresentado em 2 segundos ou menos após a ação anterior. |
| RNF010 | Exigir uma interação por ação sobre o cartão de vaga | Obrigatório | P2 | A partir de um cartão de vaga apresentado, a recusa, o interesse e a abertura do detalhe são, cada uma, concluídas com 1 interação. |
| RNF011 | Aceder às áreas da aplicação móvel em 3 interações | Importante | P3 | A partir da área de exploração de vagas, cada uma das quatro áreas enumeradas é aberta com 3 interações ou menos. |
| RNF014 | Indicar falha de ligação na aplicação móvel em 10 segundos | Importante | P4 | Com o servidor desligado, uma tentativa de manifestar interesse apresenta a indicação de falha de ligação em 10 segundos ou menos. |

## 9. Rastreabilidade dos requisitos

Os 39 requisitos da especificação v03 com âmbito no frontend mobile têm pelo menos um passo, como exige a secção 13 do plano de testes.

| Requisito | Título | Prioridade | Cenário | Passos |
| --- | --- | --- | --- | --- |
| RF001 | Iniciar sessão na aplicação móvel | Obrigatório | AM-F001 | AM-F001: P1, P2, P3, P4 |
| RF002 | Alterar a própria palavra-passe (Candidato) | Obrigatório | AM-F001 | AM-F001: P5 |
| RF003 | Registar-se como Candidato | Obrigatório | AM-F002 | AM-F002: P1, P2, P4 |
| RF004 | Impedir registo de Candidato sem validação automática | Obrigatório | AM-F002 | AM-F002: P2, P3 |
| RF005 | Ativar de imediato a conta do Candidato | Obrigatório | AM-F002 | AM-F002: P4 |
| RF006 | Gravar os dados do perfil profissional | Obrigatório | AM-F004 | AM-F004: P1 |
| RF007 | Definir as preferências de procura | Obrigatório | AM-F004 | AM-F004: P2 |
| RF008 | Selecionar competências da lista pré-definida | Obrigatório | AM-F004 | AM-F004: P3 |
| RF009 | Introduzir competência através da opção Outro | Obrigatório | AM-F004 | AM-F004: P4 |
| RF010 | Carregar fotografia de perfil | Obrigatório | AM-F004 | AM-F004: P5 |
| RF011 | Enviar curriculum vitae | Obrigatório | AM-F004 | AM-F004: P6 |
| RF012 | Indicar hiperligações profissionais externas | Obrigatório | AM-F004 | AM-F004: P7 |
| RF013 | Consultar vagas sob a forma de cartões | Obrigatório | AM-F006 | AM-F006: P1 |
| RF014 | Selecionar vagas segundo as preferências de procura | Obrigatório | AM-F006 | AM-F006: P2 |
| RF015 | Calcular a distância em linha reta | Obrigatório | AM-F006 | AM-F006: P3 |
| RF016 | Consultar o detalhe de uma vaga | Obrigatório | AM-F006 | AM-F006: P4 |
| RF017 | Consultar a página de apresentação da Empresa | Obrigatório | AM-F003 | AM-F003: P1 |
| RF018 | Recusar uma vaga | Obrigatório | AM-F006 | AM-F006: P5 |
| RF019 | Manifestar interesse numa vaga | Obrigatório | AM-F006 | AM-F006: P6 |
| RF020 | Bloquear novos interesses após esgotar a quota | Obrigatório | AM-F006 | AM-F006: P8, P9 |
| RF021 | Repor integralmente a quota de interesses | Obrigatório | AM-F006 | AM-F006: P9 |
| RF022 | Consultar os interesses disponíveis na quota | Obrigatório | AM-F006 | AM-F006: P7 |
| RF023 | Ajustar preferências na área de exploração | Obrigatório | AM-F006 | AM-F006: P10 |
| RF024 | Consultar a lista de matches | Obrigatório | AM-F008 | AM-F008: P1, P2 |
| RF025 | Consultar os dados de contacto após match | Obrigatório | AM-F008 | AM-F008: P3 |
| RF026 | Enviar mensagem ao Recrutador | Obrigatório | AM-F010 | AM-F010: P3, P5 |
| RF027 | Consultar a lista de conversas (Candidato) | Obrigatório | AM-F010 | AM-F010: P1 |
| RF028 | Consultar o histórico de uma conversa (Candidato) | Obrigatório | AM-F010 | AM-F010: P2 |
| RF029 | Receber mensagens sem atualização manual (Candidato) | Obrigatório | AM-F010 | AM-F010: P4 |
| RF030 | Encerrar uma conversa (Candidato) | Obrigatório | AM-F010 | AM-F010: P5 |
| RF068 | Criar automaticamente a conversa do match | Obrigatório | AM-F008, AM-F010 | AM-F008: P4; AM-F010: P1 |
| RF070 | Impedir comunicação sem match | Obrigatório | AM-F010 | AM-F010: P7 |
| RF075 | Passar conversa a consulta por bloqueio ou suspensão | Obrigatório | AM-F010 | AM-F010: P6 |
| RF105 | Terminar sessão na aplicação móvel | Obrigatório | AM-F001 | AM-F001: P6 |
| RF108 | Marcar como lidas as mensagens ao abrir a conversa (Candidato) | Obrigatório | AM-F010 | AM-F010: P2 |
| RNF002 | Apresentar o cartão de vaga seguinte em 2 segundos | Obrigatório | AM-RNF | AM-RNF: P1 |
| RNF010 | Exigir uma interação por ação sobre o cartão de vaga | Obrigatório | AM-RNF | AM-RNF: P2 |
| RNF011 | Aceder às áreas da aplicação móvel em 3 interações | Importante | AM-RNF | AM-RNF: P3 |
| RNF014 | Indicar falha de ligação na aplicação móvel em 10 segundos | Importante | AM-RNF | AM-RNF: P4 |
