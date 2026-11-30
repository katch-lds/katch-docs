# Especificação dos testes de aceitação do frontend web — Katch

## 1. Identificação do documento

| Campo | Valor |
| --- | --- |
| Projeto | Katch |
| Grupo | G11 |
| Milestone | m4 |
| Issue | `I081` — Simular os testes de aceitação, Sprint 10 |
| Executor / Revisor / Auditor | Miguel Santos / João Borguem / João Coelho |
| Documentos de origem | `m4-plano-testes-frontend-web-v01.md` (secções 3.1, 5, 6, 8 e 13); `m4-especificacao-requisitos-v03.md`; `m3-declaracao-ambito-v04.pdf`; `m4-especificacao-testes-sistema-frontend-web-v01.md` |
| Relatório da simulação | `m4-relatorio-simulacao-testes-aceitacao-frontend-web-v01.pdf` (mesma pasta) |
| Pasta de destino | `/projeto/03-artefactos-de-qualidade-de-produto/03.02-frontend-web/03.02.03-testes-de-aceitacao/` |

### 1.1. Histórico de versões

| Versão | Data | Descrição das alterações | Issue |
| --- | --- | --- | --- |
| v01 | 2026-11-30 | Criação do documento: regras da simulação, participantes, dados e cenários AW-F001 a AW-RNF, com o guião de utilização e o critério de aceitação de cada requisito. | `I081` |

## 2. Natureza da simulação

Esta é uma **simulação** dos testes de aceitação, e não uma aceitação por utilizadores reais: os participantes são elementos do grupo que representam o cliente (secção 8 do plano de testes). Os resultados mostram que o produto satisfaz o âmbito aprovado e os critérios de aceitação da especificação de requisitos v03; não substituem a avaliação por utilizadores reais.

Cada cenário é um guião de utilização, escrito do ponto de vista do utilizador, e é verificado contra o **critério de aceitação** de cada requisito da especificação v03, copiado sem alteração para a tabela do cenário. Cada funcionalidade com âmbito no frontend (secção 3.1 do plano de testes) tem um cenário, e há um cenário para os requisitos não funcionais.

## 3. Ambiente e versão testada

- Objeto: a área de gestão web construída a partir da `main` do `katch-frontend-web` (depois da I134), com o `katch-backend` da mesma data, no ambiente de demonstração (`VITE_API_BASE_URL` do ambiente) ou no URL público da `I119`. O relatório regista o commit de cada repositório.
- Navegador: Chromium (Google Chrome ou Microsoft Edge), nas larguras de 1280 e de 1920 píxeis (RNF012).
- Base de dados: PostgreSQL 18 com os dados de demonstração e os volumes mínimos do P18 (20 Candidatos ativos, 5 Empresas aprovadas, 2 Empresas pendentes, 50 vagas publicadas).
- Para os passos que envolvem o Candidato, a aplicação móvel construída da `main`, instalada num dispositivo ou emulador Android.
- Medições: cronómetro ou ferramentas do navegador (RNF018); larguras da janela (RNF012); relógio para os 5 segundos da consulta periódica (RF073).

## 4. Participantes e independência

Regra do plano de testes (secção 8): um elemento no papel de Recrutador e outro no de Administrador, que não tenham sido Executores das Issues de implementação da funcionalidade em causa, e um observador que regista os resultados; todos identificados no relatório. A tabela mostra, por cenário, quem pode participar.

Executores das Issues de implementação, segundo os Merge Requests integrados na `main`: `I069` Miguel Santos, `I070` Roberto Baptista, `I071` Miguel Santos, `I072` Miguel Santos, `I073` Miguel Santos, `I074` Miguel Santos, `I120` João Borguem, `I121` Miguel Santos, `I122` João Coelho.

| Cenário | Issues de implementação | Executores (não podem ser participantes) | Elementos elegíveis |
| --- | --- | --- | --- |
| AW-F001 | I069, I073 | Miguel Santos | Roberto Baptista, João Borguem, João Coelho |
| AW-F002 | I073 | Miguel Santos | Roberto Baptista, João Borguem, João Coelho |
| AW-F003 | I069, I073, I121 | Miguel Santos | Roberto Baptista, João Borguem, João Coelho |
| AW-F004 | I072 | Miguel Santos | Roberto Baptista, João Borguem, João Coelho |
| AW-F005 | I070, I073 | Miguel Santos, Roberto Baptista | João Borguem, João Coelho |
| AW-F007 | I071, I072 | Miguel Santos | Roberto Baptista, João Borguem, João Coelho |
| AW-F008 | I072, I122 | João Coelho, Miguel Santos | Roberto Baptista, João Borguem |
| AW-F009 | I073, I074, I122 | João Coelho, Miguel Santos | Roberto Baptista, João Borguem |
| AW-F010 | I073, I122 | João Coelho, Miguel Santos | Roberto Baptista, João Borguem |
| AW-RNF | I069, I070, I071, I072, I073, I074, I120, I121, I122 | João Borguem, João Coelho, Miguel Santos, Roberto Baptista | Nenhum (ver nota do cenário) |

## 5. Dados de teste

Todos os dados são fictícios (Regulamento Interno, secção 14.3); é proibido usar dados pessoais reais. As contas de demonstração (`recrutador1` com a Nortecode, `admin@katch.pt` e os Candidatos `candidato…`) e as contas temporárias de cada perfil vêm das credenciais de avaliação; as palavras-passe ficam fora do repositório e do relatório. Cada cenário cria as contas, Empresas e vagas de que precisa, com sufixo único. Os dados que dependem do tempo (vaga com data-limite ultrapassada, RF057) e as contagens conhecidas para os indicadores (RF096) são preparados por script antes da sessão, que o relatório identifica. Os ficheiros de teste (PNG de 1 MB e de 3 MB, JPEG de 6 MB, GIF) são gerados antes da sessão.

## 6. Registo e resultado de cada cenário

Para cada cenário, o relatório regista: data e hora; versão testada (commit da `main`); participantes e papel simulado, e o observador; os passos executados; o resultado; os desvios observados e a decisão sobre cada um; e a evidência (captura de ecrã de cada passo relevante).

| Resultado | Quando se aplica |
| --- | --- |
| Aceite | Todos os passos têm o resultado esperado e o critério de aceitação de cada requisito do cenário está satisfeito. |
| Aceite com desvio | O critério de aceitação de cada requisito está satisfeito, mas há uma diferença que não o afeta (texto, aspeto ou ordem). O desvio e a decisão ficam no relatório. |
| Não aceite | O critério de aceitação de pelo menos um requisito não está satisfeito. Um requisito obrigatório «não aceite» exige decisão registada e impede o critério de saída da secção 11.2 do plano de testes. |

Os desvios que sejam defeitos são registados na Issue correspondente e no registo de defeitos do frontend (`03.02.07-defeitos`), quando existam. Não são usados dados pessoais reais (Regulamento Interno, secção 14.3).

## 7. Limites da simulação

Os guiões só usam a interface do utilizador. Os casos de rejeição que só se provocam por pedido direto à API (por exemplo, usar uma credencial de sessão anterior ao fim da sessão, aceitar sem abrir o perfil, enviar uma mensagem sem match) não fazem parte dos guiões. Para cada um, o relatório indica se foi verificado por teste automático (cenário `SW-nn`/`SM-nn` ou coleção Postman) ou se fica por verificar, e não o declara «aceite» sem essa referência.

## 8. Cenários

Cada cenário tem o código da secção 13 do plano de testes. Os passos são numerados `P1`, `P2`… e cada um indica os requisitos que verifica.

### AW-F001 — Autenticação e controlo de acesso

| Campo | Conteúdo |
| --- | --- |
| Perfil | Recrutador e Administrador |
| Funcionalidade (Declaração de Âmbito v04) | F001 — Autenticação e controlo de acesso: início e fim de sessão do Recrutador e do Administrador, alteração da própria palavra-passe, consulta das contas e bloqueio e reativação pelo Administrador. |
| Requisitos | RF037, RF038, RF039, RF040, RF083, RF084, RF085, RF086, RF087, RF106, RF107 |
| Issues de implementação | I069, I073 (Executores: Miguel Santos) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Borguem, João Coelho |
| Precondições | Conta de demonstração de Recrutador com Empresa aprovada (recrutador1, Nortecode); conta de Administrador (admin@katch.pt); um Recrutador sem Empresa, criado no passo 1. |
| Dados fictícios | Correio e nome fictícios únicos para o Recrutador novo; palavra-passe «password1» (comum, recusada); «katch» (curta); «katch2026» (nova palavra-passe válida); palavra-passe errada; correio inexistente. As palavras-passe das contas de demonstração vêm das credenciais de avaliação, fora do repositório. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Abre /criar-conta e tenta criar a conta com a palavra-passe «password1»; depois com dados conformes; depois com o correio de recrutador1 (já registado). | Com «password1» a criação é recusada; com dados conformes a conta é criada e o Recrutador segue para o registo da Empresa; com o correio já registado é recusada, com indicação do motivo. | RF037 |
| P2 | Com o Recrutador novo (sem Empresa aprovada), abre por URL /vagas, /vagas/nova, /candidatos e /matches. | Nenhuma página reservada é apresentada; fica o registo da Empresa ou o estado do pedido, com indicação do estado atual da Empresa. | RF039 |
| P3 | Entra em /entrar como recrutador1 com as credenciais corretas. | A sessão é iniciada e o Recrutador fica em /vagas. | RF038 |
| P4 | Termina a sessão e tenta entrar com a palavra-passe errada e, depois, com um correio inexistente. | Aviso com o motivo, igual nos dois casos; continua em /entrar. | RF038 |
| P5 | Com a conta do Recrutador novo, falha o início de sessão 5 vezes seguidas e, de imediato, entra com a palavra-passe correta. | O início de sessão com a palavra-passe correta é rejeitado com o mesmo motivo da palavra-passe errada durante 60 segundos. (O limite de 10 inícios de sessão por minuto e por IP aplica-se; esperar um minuto antes de repetir.) | RF038 |
| P6 | Entra como recrutador1 e termina a sessão; depois abre /vagas por URL. | Volta a /entrar: a lista de vagas exige novo início de sessão. | RF106 |
| P7 | Abre /admin/entrar e tenta entrar como Administrador com a palavra-passe errada; falha 5 vezes seguidas e, de imediato, entra com a palavra-passe correta; passados 60 segundos, entra com as credenciais corretas. | Com a palavra-passe errada, aviso com o motivo e sem sessão; nos 60 segundos seguintes aos 5 falhanços, o início de sessão correto é rejeitado com o mesmo motivo; depois desse prazo, com as credenciais corretas, o Administrador fica em /admin/indicadores («Painel de indicadores»). | RF083 |
| P8 | Em /admin/contas (Contas), consulta a lista, pesquisa a conta do Recrutador novo e bloqueia-a; noutro separador tenta entrar com essa conta. | A lista mostra o correio, o tipo de conta e o estado de cada conta; a conta fica «Bloqueada» e o início de sessão é recusado com indicação do motivo. | RF085, RF086, RF038 |
| P9 | Reativa a conta e entra com ela. | A conta fica «Ativa» e o início de sessão é aceite. | RF087 |
| P10 | Como Recrutador, abre /conta e altera a palavra-passe: com a atual errada; com a nova «katch»; com a nova «password1»; com a atual correta e a nova «katch2026». Termina a sessão e tenta entrar com a antiga e com a nova. | As três primeiras alterações são rejeitadas; a última é aceite («Palavra-passe alterada.»); o início de sessão seguinte só é aceite com a nova. | RF040 |
| P11 | Como Administrador, abre /admin/conta e repete os quatro casos do passo anterior; no fim repõe a palavra-passe original. | O resultado é o mesmo do passo anterior. | RF084 |
| P12 | Como Administrador, termina a sessão e abre /admin/indicadores por URL. | Volta a /admin/entrar: a área de supervisão exige novo início de sessão. | RF107 |

**Nota.** A rejeição de uma credencial de sessão usada antes de terminar a sessão (RF106, RF107) só se verifica por pedido direto à API; fica fora do guião e é registada no relatório conforme a secção 7. Os inícios de sessão com a palavra-passe correta depois dos 60 segundos de bloqueio não fazem parte deste cenário.

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF037 | Criar conta de Recrutador | Obrigatório | P1 | Com dados conformes, a conta é criada; com um endereço de correio eletrónico já registado, a criação é rejeitada com indicação do motivo; com a palavra-passe «password1», a criação é rejeitada. |
| RF038 | Iniciar sessão na área de gestão web (Recrutador) | Obrigatório | P3, P4, P5, P8 | Com credenciais corretas e conta ativa, a sessão é iniciada; com conta bloqueada, a sessão não é iniciada e é apresentado o motivo; após 5 inícios de sessão falhados seguidos, um início de sessão com a palavra-passe correta feito nos 60 segundos seguintes é rejeitado com o mesmo motivo que a palavra-passe errada. |
| RF039 | Impedir operações reservadas sem Empresa aprovada | Obrigatório | P2 | Com a Empresa no estado pendente, recusada ou suspensa, a publicação de vaga e o acesso a candidatos são rejeitados e é apresentado o estado da Empresa. |
| RF040 | Alterar a própria palavra-passe (Recrutador) | Obrigatório | P10 | Com a palavra-passe atual correta e a nova palavra-passe «katch2026», o início de sessão seguinte só é aceite com a nova palavra-passe; com a palavra-passe atual errada, ou com a nova palavra-passe «katch» ou «password1», a alteração é rejeitada. |
| RF083 | Iniciar sessão na área de gestão web (Administrador) | Obrigatório | P7 | Com credenciais corretas e conta ativa, a sessão é iniciada; com palavra-passe errada, a sessão não é iniciada e é apresentado o motivo; após 5 inícios de sessão falhados seguidos, um início de sessão com a palavra-passe correta feito nos 60 segundos seguintes é rejeitado com o mesmo motivo. |
| RF084 | Alterar a própria palavra-passe (Administrador) | Obrigatório | P11 | Com a palavra-passe atual correta e a nova palavra-passe «katch2026», o início de sessão seguinte só é aceite com a nova palavra-passe; com a palavra-passe atual errada, ou com a nova palavra-passe «katch» ou «password1», a alteração é rejeitada. |
| RF085 | Consultar as contas de utilizador | Obrigatório | P8 | A lista apresenta todas as contas registadas com os três dados enumerados. |
| RF086 | Bloquear uma conta de utilizador | Obrigatório | P8 | Após o bloqueio, a conta tem o estado bloqueada e o início de sessão com essa conta é rejeitado com indicação do motivo. |
| RF087 | Reativar uma conta bloqueada | Obrigatório | P9 | Após a reativação, a conta tem o estado ativa e o início de sessão com essa conta é aceite. |
| RF106 | Terminar sessão na área de gestão web (Recrutador) | Obrigatório | P6 | Após terminar a sessão, a abertura da lista de vagas da Empresa exige novo início de sessão e a credencial de sessão usada antes é rejeitada em qualquer operação reservada. |
| RF107 | Terminar sessão na área de gestão web (Administrador) | Obrigatório | P12 | Após terminar a sessão, a abertura da área de supervisão exige novo início de sessão e a credencial de sessão usada antes é rejeitada em qualquer operação reservada. |

### AW-F002 — Registo e ativação de candidatos (supervisão pelo Administrador)

| Campo | Conteúdo |
| --- | --- |
| Perfil | Administrador (e um Candidato na aplicação móvel, para confirmar o início de sessão) |
| Funcionalidade (Declaração de Âmbito v04) | F002 — Registo e ativação de candidatos: lista dos Candidatos registados pelo Administrador, com suspensão e reativação. |
| Requisitos | RF088, RF089, RF090 |
| Issues de implementação | I073 (Executores: Miguel Santos) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Borguem, João Coelho |
| Precondições | Administrador com sessão iniciada em /admin/candidatos; um Candidato ativo, com conta de demonstração, que inicia sessão na aplicação móvel. |
| Dados fictícios | Conta de Candidato de demonstração (fictícia). |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Abre /admin/candidatos (Candidatos). | A lista mostra todos os Candidatos registados com o nome, o correio eletrónico, a localidade, a data de registo e o estado. | RF088 |
| P2 | Suspende a conta do Candidato; na aplicação móvel, o Candidato tenta iniciar sessão. | O estado passa a «Suspensa» e o início de sessão é recusado com indicação do motivo. | RF089 |
| P3 | Reativa a conta do Candidato; o Candidato inicia sessão na aplicação móvel. | O estado apresentado é «Ativa» e o Candidato entra. | RF090 |

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF088 | Consultar a lista de Candidatos | Obrigatório | P1 | A lista apresenta todos os Candidatos registados com os cinco dados enumerados. |
| RF089 | Suspender a conta de um Candidato | Obrigatório | P2 | Após a suspensão, a conta tem o estado suspensa e o início de sessão do Candidato é rejeitado com indicação do motivo. |
| RF090 | Reativar a conta de um Candidato suspensa | Obrigatório | P3 | Após a reativação, o Candidato consegue iniciar sessão e o estado apresentado é ativa. |

### AW-F003 — Registo de empresas e aprovação administrativa

| Campo | Conteúdo |
| --- | --- |
| Perfil | Recrutador e Administrador (e um Candidato na aplicação móvel, para os passos de visibilidade) |
| Funcionalidade (Declaração de Âmbito v04) | F003 — Registo de empresas e aprovação administrativa: registo da Empresa, estado do pedido e motivo de recusa, correção e nova submissão; página de apresentação, logótipo e galeria; aprovação, recusa, suspensão e reativação pelo Administrador. |
| Requisitos | RF041, RF042, RF043, RF044, RF045, RF046, RF047, RF048, RF049, RF091, RF092, RF093, RF094, RF095, RF116 |
| Issues de implementação | I069, I073, I121 (Executores: Miguel Santos) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Borguem, João Coelho |
| Precondições | Recrutador novo, sem Empresa (o do passo 1 do AW-F001); uma Empresa já registada para o teste do NIF repetido; uma Empresa aprovada com vaga publicada (para o passo 11). |
| Dados fictícios | Os oito campos do registo da Empresa conformes com P04; NIF já existente e NIF com 8 algarismos; motivo de recusa com 5 e com 30 caracteres; imagens PNG de 1 MB e de 3 MB; seis fotografias e uma sétima; um GIF; endereço sem «http://» ou «https://»; contacto telefónico alternativo com 9 algarismos. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Com o Recrutador novo, preenche o registo da Empresa com os oito campos conformes e escolhe «Pedir aprovação». | O registo é aceite e o Recrutador vê «A Empresa aguarda aprovação.» com o estado «Pendente». | RF041, RF043 |
| P2 | Tenta registar uma Empresa com um NIF já existente e outra com um NIF de 8 algarismos. | Os dois registos são rejeitados e é apresentado o campo (NIF) e o motivo. | RF042 |
| P3 | Como Administrador, abre /admin/pendentes e depois os dados da Empresa pendente (/admin/pendentes/…). | A lista só tem Empresas pendentes, com a designação social, o NIF e a data de submissão; os oito dados do pedido coincidem com os submetidos. | RF091, RF092 |
| P4 | Tenta recusar o registo sem motivo e com um motivo de 5 caracteres; depois recusa com um motivo de 30 caracteres. | Sem motivo e com 5 caracteres a recusa é rejeitada; com 30 caracteres a Empresa passa a «Recusada». | RF094 |
| P5 | Como Recrutador, abre /empresa/estado; corrige um campo e submete de novo. | O Recrutador vê o estado «Recusada» e o texto do motivo; depois de submeter, a Empresa passa a «Pendente». | RF044, RF045, RF043 |
| P6 | Como Administrador, aprova a Empresa; o Recrutador abre /vagas/nova. | A Empresa fica «Aprovada» e o Recrutador consegue publicar vagas. | RF093 |
| P7 | Em /empresa, grava a descrição e o endereço do sítio; tenta gravar um endereço sem «http://» nem «https://». | A descrição e o endereço gravados são apresentados na página; o endereço sem protocolo é rejeitado. | RF046 |
| P8 | Carrega o logótipo com o PNG de 1 MB; depois tenta o PNG de 3 MB. | O PNG de 1 MB é aceite e apresentado na página; o de 3 MB é rejeitado com indicação do motivo. | RF047 |
| P9 | Carrega 6 fotografias para a galeria; tenta uma sétima e um ficheiro GIF. | As 6 fotografias entram («6/6»); a sétima e o GIF são rejeitados. | RF048 |
| P10 | Altera o contacto telefónico para outro número de 9 algarismos e grava; tenta alterar o NIF e grava. | O contacto é gravado e a Empresa mantém o estado «Aprovada»; a alteração do NIF é rejeitada e o valor anterior mantém-se. | RF049 |
| P11 | Como Administrador, abre /admin/empresas e suspende uma Empresa aprovada com vaga publicada; na aplicação móvel, um Candidato cujas preferências admitam a vaga procura-a; depois o Administrador reativa a Empresa. | Suspensa: nenhuma vaga da Empresa é apresentada ao Candidato e os matches existentes continuam registados. Reativada: a Empresa volta a «Aprovada» e as suas vagas publicadas voltam a ser apresentadas. | RF095, RF116 |

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF041 | Registar a Empresa | Obrigatório | P1 | Um registo com os oito campos preenchidos e conformes com P04 é aceite. |
| RF042 | Impedir registo de Empresa sem validação automática | Obrigatório | P2 | Um registo com número de identificação fiscal já existente ou com 8 algarismos é rejeitado e são apresentados o campo e o motivo. |
| RF043 | Colocar a Empresa registada em estado pendente | Obrigatório | P1, P5 | Após um registo válido, a Empresa tem o estado pendente até à aprovação ou à recusa do registo pelo Administrador. |
| RF044 | Consultar o estado do pedido de registo | Obrigatório | P5 | Após uma recusa do registo com motivo, o Recrutador consulta o estado recusada e o texto do motivo registado. |
| RF045 | Corrigir e submeter novamente o pedido | Obrigatório | P5 | Após correção e nova submissão válida, a Empresa passa de recusada a pendente. |
| RF046 | Gravar a página de apresentação da Empresa | Obrigatório | P7 | A descrição e o endereço gravados são apresentados na página; um endereço sem "http://" ou "https://" é rejeitado. |
| RF047 | Carregar o logótipo da Empresa | Obrigatório | P8 | Um PNG de 1 MB é aceite e apresentado na página; um PNG de 3 MB é rejeitado com indicação do motivo. |
| RF048 | Carregar fotografias da galeria da Empresa | Obrigatório | P9 | Com 6 fotografias na galeria, uma sétima é rejeitada; um ficheiro GIF é rejeitado. |
| RF049 | Alterar os dados de registo da Empresa aprovada | Obrigatório | P10 | Com a Empresa aprovada, a alteração do contacto telefónico para outro número com 9 algarismos é gravada e a Empresa mantém o estado aprovada; a alteração do número de identificação fiscal é rejeitada e o valor anterior mantém-se. |
| RF091 | Consultar as Empresas pendentes de aprovação | Obrigatório | P3 | A lista apresenta apenas as Empresas pendentes, com os três dados enumerados. |
| RF092 | Consultar os dados submetidos pela Empresa | Obrigatório | P3 | Os oito dados apresentados coincidem com os submetidos pelo Recrutador. |
| RF093 | Aprovar o registo de uma Empresa | Obrigatório | P6 | Após a aprovação, a Empresa tem o estado aprovada e o Recrutador consegue publicar vagas. |
| RF094 | Recusar o registo de uma Empresa com motivo | Obrigatório | P4 | Uma recusa do registo com motivo de 30 caracteres passa a Empresa ao estado recusada; uma recusa do registo sem motivo ou com motivo de 5 caracteres é rejeitada. |
| RF095 | Suspender uma Empresa aprovada | Obrigatório | P11 | Após a suspensão, nenhuma vaga da Empresa é apresentada aos Candidatos e os matches existentes continuam registados. |
| RF116 | Reativar uma Empresa suspensa | Obrigatório | P11 | Após a reativação, a Empresa tem o estado aprovada e as suas vagas no estado publicada voltam a ser apresentadas aos Candidatos cujas preferências de procura as admitam. |

### AW-F004 — Perfil do candidato consultado pelo Recrutador

| Campo | Conteúdo |
| --- | --- |
| Perfil | Recrutador |
| Funcionalidade (Declaração de Âmbito v04) | F004 — Perfil do candidato e competências: consulta do perfil profissional pelo Recrutador, com fotografia, hiperligações e curriculum vitae (no contexto da F007). |
| Requisitos | RF061, RF062 |
| Issues de implementação | I072 (Executores: Miguel Santos) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Borguem, João Coelho |
| Precondições | Recrutador com Empresa aprovada; vaga que pretende as competências Java e SQL; Candidato com SQL e Python, com fotografia, hiperligações e CV, com interesse na vaga; um Candidato de outra Empresa (sem interesse nas vagas desta). |
| Dados fictícios | Fotografia PNG, CV em PDF e hiperligações https:// do Candidato de demonstração (fictícios). |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Abre /candidatos, escolhe a vaga e abre o perfil completo do Candidato. | O perfil apresenta a fotografia, os dados profissionais, as hiperligações, as competências e o curriculum vitae («Abrir CV (PDF)»), no que estiver registado. | RF061 |
| P2 | Observa as competências do Candidato face às da vaga (Java e SQL). | Só a competência SQL aparece destacada (✓ e a legenda «Competência que coincide com as pretendidas na vaga.»). | RF062 |
| P3 | Tenta abrir por URL o perfil de um Candidato sem interesse nas vagas da Empresa. | O perfil não é apresentado (erro ou acesso negado). | RF061 |

**Nota.** A recusa de abrir o perfil de um Candidato com a conta bloqueada ou suspensa (RF061) é verificada no passo 2 do AW-F007.

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF061 | Abrir o perfil completo do Candidato | Obrigatório | P1, P3 | O perfil apresenta os dados enumerados que estejam registados; o perfil de um Candidato sem interesse nas vagas da Empresa, ou com a conta bloqueada ou suspensa, não pode ser aberto. |
| RF062 | Destacar competências coincidentes | Obrigatório | P2 | Com a vaga a pretender Java e SQL e o Candidato com SQL e Python, apenas SQL surge destacada. |

### AW-F005 — Publicação e gestão de vagas

| Campo | Conteúdo |
| --- | --- |
| Perfil | Recrutador e Administrador (e um Candidato na aplicação móvel, para ver o que lhe é apresentado) |
| Funcionalidade (Declaração de Âmbito v04) | F005 — Publicação e gestão de vagas: criação, publicação, alteração, suspensão, nova publicação, encerramento e eliminação das vagas da Empresa; fotografias; consulta global pelo Administrador. |
| Requisitos | RF050, RF051, RF052, RF053, RF054, RF055, RF056, RF057, RF058, RF059, RF098, RF114, RF115 |
| Issues de implementação | I070, I073 (Executores: Miguel Santos, Roberto Baptista) |
| Participantes elegíveis (secção 4) | João Borguem, João Coelho |
| Precondições | Recrutador com Empresa aprovada; Candidato cujas preferências de procura admitem a vaga; uma vaga com interesse registado; uma vaga sem interesses; uma vaga publicada com data-limite ultrapassada, preparada por script antes da sessão; uma vaga de outra Empresa. |
| Dados fictícios | Intervalos salariais 1500–1200 e 1200–1500 euros; 5 fotografias PNG ou JPEG de 5 MB no máximo, uma sexta e um JPEG de 6 MB; competências Java e SQL; um benefício; os identificadores da vaga de outra Empresa. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Em /vagas/nova, tenta criar uma vaga sem competências pretendidas; depois com todos os campos obrigatórios preenchidos. | Sem competências a criação é rejeitada com indicação do motivo; com todos os campos a vaga é criada «Não publicada» e a localidade surge preenchida com a da Empresa. | RF050 |
| P2 | Na criação, indica o intervalo de 1500 a 1200 euros; depois de 1200 a 1500 euros. | Com o mínimo superior ao máximo é rejeitado («O valor mínimo não pode ser superior ao máximo.»); 1200 a 1500 é aceite. | RF051 |
| P3 | Adiciona 5 fotografias à vaga; tenta uma sexta e um JPEG de 6 MB. | As 5 fotografias entram («5/5»); a sexta e o JPEG de 6 MB são rejeitados com indicação do motivo. | RF052 |
| P4 | Na aplicação móvel, o Candidato procura a vaga; no web, o Recrutador publica-a; o Candidato procura de novo. | Antes da publicação a vaga não é apresentada; depois de publicada tem o estado «Publicada» e é apresentada ao Candidato. | RF053 |
| P5 | Altera o intervalo salarial da vaga publicada e grava. | A alteração é gravada e apresentada ao Candidato. | RF054 |
| P6 | Suspende a vaga e abre /candidatos para essa vaga. | A vaga fica «Suspensa», deixa de ser apresentada ao Candidato e os interesses registados continuam consultáveis. | RF055 |
| P7 | Volta a publicar a vaga suspensa. | A vaga fica «Publicada» e volta a ser apresentada ao Candidato, se este não a recusou nem manifestou interesse nela. | RF115 |
| P8 | Encerra a vaga; abre /matches; tenta alterar a vaga encerrada. | A vaga fica «Encerrada», deixa de ser apresentada ao Candidato e os matches dessa vaga continuam registados; a alteração da vaga encerrada é rejeitada. | RF056, RF054 |
| P9 | Tenta eliminar a vaga que tem interesse registado. | A eliminação é rejeitada («Não é possível eliminar a vaga») e é indicado que a vaga apenas pode ser encerrada. | RF058 |
| P10 | Elimina uma vaga sem interesses; confere a lista da Empresa e, como Administrador, a lista global em /admin/vagas. | A vaga deixa de constar das duas listas. | RF114, RF098 |
| P11 | Abre por URL a edição de uma vaga de outra Empresa e tenta gravar uma alteração. | A tentativa é rejeitada e a vaga mantém-se inalterada. | RF059 |
| P12 | Abre /admin/vagas como Administrador. | A lista apresenta todas as vagas publicadas de todas as Empresas com a função, a Empresa, a data de publicação e o número de interesses. | RF098 |
| P13 | Abre a lista de vagas da Empresa depois de a data-limite da vaga preparada ter sido atingida; na aplicação móvel, o Candidato procura-a. | A vaga está «Encerrada» sem ação do Recrutador e deixou de ser apresentada ao Candidato. | RF057 |

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF050 | Criar uma vaga | Obrigatório | P1 | Uma vaga com os sete campos obrigatórios preenchidos é criada no estado não publicada e o campo localidade surge preenchido com a localidade da Empresa; uma vaga sem competências pretendidas é rejeitada com indicação do motivo. |
| RF051 | Validar o intervalo salarial da vaga | Obrigatório | P2 | Um intervalo de 1500 a 1200 euros é rejeitado com indicação do motivo; um intervalo de 1200 a 1500 euros é aceite. |
| RF052 | Carregar fotografias da vaga | Obrigatório | P3 | Com 5 fotografias na vaga, uma sexta é rejeitada; um JPEG de 6 MB é rejeitado. |
| RF053 | Publicar uma vaga | Obrigatório | P4 | Após a publicação, a vaga tem o estado publicada e é apresentada a um Candidato cujas preferências de procura a admitam; antes da publicação, não é apresentada. |
| RF054 | Alterar uma vaga | Obrigatório | P5, P8 | A alteração do intervalo salarial de uma vaga publicada é gravada e apresentada aos Candidatos; a alteração de uma vaga encerrada é rejeitada. |
| RF055 | Suspender uma vaga | Obrigatório | P6 | Após a suspensão, a vaga tem o estado suspensa, não é apresentada aos Candidatos e os interesses registados continuam consultáveis pelo Recrutador. |
| RF056 | Encerrar uma vaga | Obrigatório | P8 | Após o encerramento, a vaga tem o estado encerrada, não é apresentada aos Candidatos e os matches dessa vaga continuam registados. |
| RF057 | Encerrar automaticamente a vaga na data-limite | Obrigatório | P13 | Atingida a data-limite, a vaga passa ao estado encerrada sem ação do Recrutador e deixa de ser apresentada. |
| RF058 | Impedir eliminação de vaga com interesses | Obrigatório | P9 | A eliminação de uma vaga com um interesse registado é rejeitada e é indicado que a vaga apenas pode ser encerrada. |
| RF059 | Restringir a gestão às vagas da própria Empresa | Obrigatório | P11 | Uma tentativa de alterar uma vaga de outra Empresa é rejeitada e a vaga mantém-se inalterada. |
| RF098 | Consultar a lista global de vagas publicadas | Obrigatório | P10, P12 | A lista apresenta todas as vagas publicadas de todas as Empresas com os quatro dados enumerados. |
| RF114 | Eliminar uma vaga sem interesses registados | Obrigatório | P10 | Após a eliminação de uma vaga sem interesses, a vaga deixa de constar da lista de vagas da Empresa e da lista global de vagas publicadas. |
| RF115 | Voltar a publicar uma vaga suspensa | Obrigatório | P7 | Após a nova publicação, a vaga tem o estado publicada e volta a ser apresentada a um Candidato cujas preferências de procura a admitam e que não a tenha recusado nem manifestado interesse nela. |

### AW-F007 — Avaliação de candidatos interessados

| Campo | Conteúdo |
| --- | --- |
| Perfil | Recrutador (e o Administrador e um Candidato, para bloquear e reativar contas) |
| Funcionalidade (Declaração de Âmbito v04) | F007 — Avaliação de candidatos interessados: candidatos em espera por vaga, perfil completo, aceitação e recusa. |
| Requisitos | RF060, RF061, RF062, RF063, RF064, RF117 |
| Issues de implementação | I071, I072 (Executores: Miguel Santos) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Borguem, João Coelho |
| Precondições | Recrutador com Empresa aprovada e duas vagas, X e Y; os Candidatos A, B e C com interesse na vaga X, e o Candidato B também na vaga Y; o Candidato A tem a competência pretendida pela vaga X. |
| Dados fictícios | Candidatos de demonstração (fictícios) com interesses registados pela aplicação móvel. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Abre /candidatos e escolhe a vaga X. | A lista só tem os Candidatos com interesse na vaga e sem decisão, com a data do interesse, e não tem ações de decisão («Aceitar», «Recusar»). | RF060 |
| P2 | O Administrador bloqueia ou suspende a conta do Candidato C; o Recrutador atualiza a lista e tenta abrir o perfil de C; o Administrador reativa a conta. | C deixa de constar da lista e o seu perfil não pode ser aberto; depois da reativação volta a constar. | RF060, RF061 |
| P3 | Abre o perfil completo do Candidato A. | O perfil apresenta os dados registados (fotografia, dados profissionais, hiperligações, competências e CV); a competência de A que coincide com a vaga X aparece destacada. | RF061, RF062 |
| P4 | No perfil de A, escolhe «Aceitar». | A aceitação é registada e é apresentado «Match confirmado» com o contacto. | RF063 |
| P5 | Abre o perfil do Candidato B para a vaga X e escolhe «Recusar»; abre depois a vaga Y. | B deixa de constar da lista da vaga X e continua na lista da vaga Y. | RF064 |
| P6 | Volta aos perfis de A e de B já decididos e procura alterar a decisão. | Os perfis não têm ações de decisão e a decisão registada mantém-se. | RF117 |

**Nota.** Os casos de rejeição que só se provocam por pedido direto à API (aceitar ou recusar sem abertura prévia do perfil, de um Candidato bloqueado ou suspenso) não fazem parte do guião; ficam registados no relatório conforme a secção 7.

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF060 | Consultar candidatos em espera por vaga | Obrigatório | P1, P2 | A lista apresenta apenas Candidatos com interesse na vaga e sem decisão, com a data do interesse, e não contém ações de decisão; um Candidato cuja conta passe a bloqueada ou suspensa deixa de constar da lista e volta a constar quando a conta é reativada. |
| RF061 | Abrir o perfil completo do Candidato | Obrigatório | P2, P3 | O perfil apresenta os dados enumerados que estejam registados; o perfil de um Candidato sem interesse nas vagas da Empresa, ou com a conta bloqueada ou suspensa, não pode ser aberto. |
| RF062 | Destacar competências coincidentes | Obrigatório | P3 | Com a vaga a pretender Java e SQL e o Candidato com SQL e Python, apenas SQL surge destacada. |
| RF063 | Aceitar um Candidato após abrir o perfil | Obrigatório | P4 | Uma aceitação após a abertura do perfil é registada; um pedido de aceitação sem abertura prévia registada, ou de um Candidato com a conta bloqueada ou suspensa, é rejeitado. |
| RF064 | Recusar um Candidato após abrir o perfil | Obrigatório | P5 | Após a recusa, o Candidato não surge na lista dessa vaga e continua na lista de outra vaga da mesma Empresa em que manifestou interesse; um pedido de recusa de um Candidato com a conta bloqueada ou suspensa é rejeitado. |
| RF117 | Impedir a alteração de uma decisão registada | Obrigatório | P6 | Uma tentativa de alterar uma aceitação para recusa, ou uma recusa para aceitação, é rejeitada e a decisão registada mantém-se. |

### AW-F008 — Confirmação de match e disponibilização de contacto

| Campo | Conteúdo |
| --- | --- |
| Perfil | Recrutador (e um Candidato na aplicação móvel) |
| Funcionalidade (Declaração de Âmbito v04) | F008 — Confirmação de match e disponibilização de contacto: confirmação do match e consulta dos matches da Empresa com os dados de contacto. |
| Requisitos | RF066, RF067, RF068 |
| Issues de implementação | I072, I122 (Executores: João Coelho, Miguel Santos) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Borguem |
| Precondições | Vaga com interesse dos Candidatos A (a aceitar), B (a recusar) e C (em espera), manifestado pela aplicação móvel. |
| Dados fictícios | Candidatos de demonstração (fictícios). |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Aceita A, recusa B e deixa C por decidir (como no AW-F007); abre /matches. | Existe match com A; não existe match com B (recusado) nem com C (sem aceitação). | RF066 |
| P2 | Observa a lista de /matches; encerra a vaga em /vagas e volta a /matches. | A lista apresenta a vaga, o Candidato e os contactos; o match da vaga encerrada continua na lista. | RF067 |
| P3 | No match de A, escolhe «Abrir conversa»; sai e abre de novo a partir de /conversas. | Abre /conversas com a conversa do match, com a caixa de mensagem ativa; existe exatamente uma conversa associada ao match e à vaga. | RF068 |

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF066 | Confirmar o match após aceitação | Obrigatório | P1 | Após a aceitação, existe um match; sem interesse do Candidato ou sem aceitação, não existe match. |
| RF067 | Consultar os matches da Empresa | Obrigatório | P2 | A lista apresenta os matches com vaga, Candidato e contactos; um match de vaga encerrada continua na lista. |
| RF068 | Criar automaticamente a conversa do match | Obrigatório | P3 | Após a confirmação de um match, existe exatamente uma conversa associada ao match e à vaga. |

### AW-F009 — Supervisão da plataforma e indicadores

| Campo | Conteúdo |
| --- | --- |
| Perfil | Administrador (e um Recrutador, para o acesso reservado) |
| Funcionalidade (Declaração de Âmbito v04) | F009 — Supervisão da plataforma e indicadores: painel de indicadores por período, listas globais, listas pré-definidas, área reservada ao Administrador. |
| Requisitos | RF091, RF096, RF097, RF098, RF099, RF100, RF101, RF102, RF103, RF104 |
| Issues de implementação | I073, I074, I122 (Executores: João Coelho, Miguel Santos) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Borguem |
| Precondições | Administrador com sessão iniciada; dados de demonstração com os volumes mínimos do P18 e valores conhecidos (contagens preparadas antes da sessão); um Recrutador com sessão iniciada; um Candidato na aplicação móvel. |
| Dados fictícios | Período de 60 dias com valores conhecidos e período de 367 dias; competência e benefício com designação nova e única; designação repetida; contagens diretas à base de demonstração para os sete indicadores. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Abre /admin/pendentes. | A lista só tem as Empresas pendentes, com a designação social, o NIF e a data de submissão do pedido. | RF091 |
| P2 | Abre /admin/empresas. | A lista apresenta todas as Empresas, em qualquer estado, com a designação social, o estado e o número de vagas publicadas. | RF097 |
| P3 | Abre /admin/vagas. | A lista apresenta todas as vagas publicadas com a função, a Empresa, a data de publicação e o número de interesses. | RF098 |
| P4 | Abre /admin/indicadores, aplica o período de 60 dias e compara os sete valores com a contagem direta nos dados. | Os sete valores coincidem com os contados diretamente nesses dados. | RF096 |
| P5 | Aplica um período de 367 dias. | O período é rejeitado com indicação do motivo. | RF096 |
| P6 | Em /admin/listas acrescenta uma competência nova; tenta repetir a designação; na aplicação móvel, o Candidato procura-a na lista de competências do perfil. | A competência nova fica disponível para seleção pelo Candidato; a designação repetida é rejeitada. | RF099 |
| P7 | Altera a designação de uma competência já usada; tenta pôr a designação de outra competência. | A designação alterada é apresentada nos perfis e nas vagas que usam a competência; a designação repetida é rejeitada. | RF100 |
| P8 | Acrescenta um benefício novo e tenta repetir a designação; como Recrutador, abre /vagas/nova. | O benefício novo fica disponível para seleção pelo Recrutador; a designação repetida é rejeitada. | RF101 |
| P9 | Altera a designação de um benefício já usado; tenta pôr a designação de outro benefício. | A designação alterada é apresentada nas vagas que usam o benefício; a designação repetida é rejeitada. | RF102 |
| P10 | Como Administrador, abre /conversas por URL. | Não há ligação «Conversas» nem lista de conversas: o acesso ao histórico é rejeitado. | RF103 |
| P11 | Como Recrutador, abre /admin/pendentes e /admin/indicadores por URL. | Nenhuma página da área de supervisão é apresentada: o acesso é rejeitado. | RF104 |

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF091 | Consultar as Empresas pendentes de aprovação | Obrigatório | P1 | A lista apresenta apenas as Empresas pendentes, com os três dados enumerados. |
| RF096 | Consultar o painel de indicadores por período | Obrigatório | P4, P5 | Com dados fictícios conhecidos, os sete valores apresentados para o período coincidem com os contados diretamente nesses dados; um período de 367 dias é rejeitado com indicação do motivo. |
| RF097 | Consultar a lista global de Empresas | Obrigatório | P2 | A lista apresenta todas as Empresas, em qualquer estado, com os três dados enumerados. |
| RF098 | Consultar a lista global de vagas publicadas | Obrigatório | P3 | A lista apresenta todas as vagas publicadas de todas as Empresas com os quatro dados enumerados. |
| RF099 | Acrescentar competência à lista pré-definida | Obrigatório | P6 | Uma competência nova passa a estar disponível para seleção pelo Candidato; uma designação repetida é rejeitada. |
| RF100 | Alterar a designação de uma competência | Obrigatório | P7 | A designação alterada é apresentada nos perfis e vagas que usam essa competência; uma designação repetida é rejeitada. |
| RF101 | Acrescentar benefício à lista pré-definida | Obrigatório | P8 | Um benefício novo passa a estar disponível para seleção pelo Recrutador; uma designação repetida é rejeitada. |
| RF102 | Alterar a designação de um benefício | Obrigatório | P9 | A designação alterada é apresentada nas vagas que usam esse benefício; uma designação repetida é rejeitada. |
| RF103 | Impedir o acesso do Administrador às conversas | Obrigatório | P10 | Uma tentativa do Administrador de aceder ao histórico de uma conversa é rejeitada. |
| RF104 | Reservar a área de supervisão ao Administrador | Obrigatório | P11 | Uma tentativa de acesso à área de supervisão com uma conta do tipo Recrutador é rejeitada. |

### AW-F010 — Comunicação entre as partes (Recrutador)

| Campo | Conteúdo |
| --- | --- |
| Perfil | Recrutador (e um Candidato na aplicação móvel, o Administrador para bloquear e suspender) |
| Funcionalidade (Declaração de Âmbito v04) | F010 — Comunicação entre as partes: conversas do Recrutador, com lista de mensagens por ler, histórico, envio, consulta periódica de 3 em 3 segundos, marcação como lidas, encerramento e modo apenas de consulta. |
| Requisitos | RF068, RF069, RF070, RF071, RF072, RF073, RF074, RF075, RF103, RF109 |
| Issues de implementação | I073, I122 (Executores: João Coelho, Miguel Santos) |
| Participantes elegíveis (secção 4) | Roberto Baptista, João Borguem |
| Precondições | Recrutador com Empresa aprovada; três matches (Candidatos A, B e C), o de A com 2 mensagens do Candidato por ler; um Candidato D com interesse em espera, sem match; Candidato com a aplicação móvel aberta. |
| Dados fictícios | Mensagens de 20 caracteres, vazia e de 1001 caracteres; cronómetro. |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Abre /conversas. | A lista de conversas mostra o número 2 («2 por ler») na conversa de A. | RF071 |
| P2 | Abre a conversa de A; na aplicação móvel, o Candidato vê a mensagem antes e depois. | O histórico mostra todas as mensagens por ordem de envio, com data, hora e indicação de leitura; deixa de haver mensagens por ler; para o Candidato, a mensagem estava não lida antes de o Recrutador abrir a conversa e passa a lida depois. | RF072, RF109 |
| P3 | Envia uma mensagem de 20 caracteres; tenta enviar uma vazia e uma de 1001 caracteres. | A de 20 caracteres é entregue e fica no histórico; a vazia não é enviada e o campo não aceita mais de 1000 caracteres. | RF069 |
| P4 | Com a conversa aberta, o Candidato envia uma mensagem na aplicação móvel (cronómetro no envio); depois, com a lista de conversas aberta, envia outra. | A mensagem surge na conversa em 5 segundos, no máximo, sem qualquer ação do Recrutador; na lista, o número de mensagens por ler é atualizado em 5 segundos, no máximo. | RF073 |
| P5 | Escolhe «Encerrar» na conversa de B; o Candidato B abre a conversa na aplicação. | «Conversa encerrada. Apenas consulta.»; o histórico continua visível para as duas partes e o envio está desativado. | RF074 |
| P6 | O Administrador suspende a conta do Candidato C e, noutro match, suspende a Empresa; o Recrutador e o Candidato abrem as conversas afetadas; o Administrador reativa as contas. | As conversas afetadas permitem consultar o histórico e rejeitam o envio, também depois da reativação. | RF075 |
| P7 | Procura enviar uma mensagem ao Candidato D (interesse sem match). | Não existe conversa nem caixa de mensagem para D: o envio sem match não é possível. | RF070 |
| P8 | Aceita D e abre /conversas. | Existe exatamente uma conversa associada ao match e à vaga. | RF068 |
| P9 | Como Administrador, abre /conversas por URL. | Não há ligação «Conversas» nem lista de conversas. | RF103 |

**Nota.** A rejeição de envios sem match ou em modo apenas de consulta (RF070, RF075) por pedido direto à API é registada no relatório conforme a secção 7.

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RF068 | Criar automaticamente a conversa do match | Obrigatório | P8 | Após a confirmação de um match, existe exatamente uma conversa associada ao match e à vaga. |
| RF069 | Enviar mensagem ao Candidato | Obrigatório | P3 | Uma mensagem com 20 caracteres é entregue; uma mensagem vazia, com 1001 caracteres ou numa conversa no modo apenas de consulta é rejeitada. |
| RF070 | Impedir comunicação sem match | Obrigatório | P7 | Uma tentativa de envio de mensagem sem match é rejeitada. |
| RF071 | Consultar a lista de conversas (Recrutador) | Obrigatório | P1 | Com 2 mensagens recebidas e não abertas numa conversa, essa conversa apresenta o número 2. |
| RF072 | Consultar o histórico de uma conversa (Recrutador) | Obrigatório | P2 | O histórico apresenta todas as mensagens trocadas por ordem de envio, com data, hora e indicação de leitura. |
| RF073 | Receber mensagens sem atualização manual (Recrutador) | Obrigatório | P4 | Com a conversa aberta, a área de gestão web consulta o servidor de 3 em 3 segundos e uma mensagem enviada pelo Candidato surge na conversa na primeira consulta seguinte ao envio, no máximo 5 segundos depois do envio, sem qualquer ação do Recrutador. Com a lista de conversas aberta, o número de mensagens por ler dessa conversa é atualizado na primeira consulta seguinte ao envio, no máximo 5 segundos depois do envio. |
| RF074 | Encerrar uma conversa (Recrutador) | Obrigatório | P5 | Após o encerramento, o histórico continua visível para as duas partes e qualquer envio é rejeitado. |
| RF075 | Passar conversa a consulta por bloqueio ou suspensão | Obrigatório | P6 | Após a suspensão da conta de um Candidato ou da Empresa, as conversas afetadas permitem a consulta do histórico e rejeitam o envio de mensagens, também depois da reativação. |
| RF103 | Impedir o acesso do Administrador às conversas | Obrigatório | P9 | Uma tentativa do Administrador de aceder ao histórico de uma conversa é rejeitada. |
| RF109 | Marcar como lidas as mensagens ao abrir a conversa (Recrutador) | Obrigatório | P2 | Antes de o Recrutador abrir a conversa, a mensagem surge ao Candidato como não lida; depois da abertura, surge como lida. |

### AW-RNF — Requisitos não funcionais do frontend web

| Campo | Conteúdo |
| --- | --- |
| Perfil | Recrutador e Administrador |
| Funcionalidade (Declaração de Âmbito v04) | Requisitos não funcionais do frontend web: sem deslocamento horizontal entre 1280 e 1920 píxeis; indicação de falha de ligação em 10 segundos. |
| Requisitos | RNF012, RNF018 |
| Issues de implementação | I069, I070, I071, I072, I073, I074, I120, I121, I122 (Executores: João Borguem, João Coelho, Miguel Santos, Roberto Baptista) |
| Participantes elegíveis (secção 4) | Nenhum elemento cumpre a regra à letra (ver nota abaixo) |
| Precondições | Sessões do Recrutador (Empresa aprovada, com vaga) e do Administrador iniciadas; navegador Chromium (Google Chrome ou Microsoft Edge); ferramentas do navegador abertas. |
| Dados fictícios | Larguras da janela de 1280 e de 1920 píxeis; cronómetro; modo «Offline» das ferramentas do navegador (ou API local parada). |

**Guião de utilização**

| Passo | O participante… | Resultado esperado | Requisitos |
| --- | --- | --- | --- |
| P1 | Com a janela a 1280 píxeis, abre cada área do Recrutador (/vagas, /vagas/nova, /vagas/…/editar, /candidatos, /candidatos/…, /matches, /conversas, /empresa, /conta, /empresa/estado) e da supervisão (/admin/indicadores, /admin/pendentes, /admin/empresas, /admin/vagas, /admin/contas, /admin/candidatos, /admin/listas, /admin/conta), e repete a 1920 píxeis. | Em nenhuma área e em nenhuma das duas larguras há barra de deslocamento horizontal. | RNF012 |
| P2 | Com sessão iniciada e a área de gestão aberta, interrompe a ligação à API e tenta publicar uma vaga, com o cronómetro a contar desde o clique. | A indicação de falha de ligação aparece em 10 segundos, no máximo. | RNF018 |

**Nota.** O RNF012 e o RNF018 são requisitos «Importante», não «Obrigatório»; a falha em qualquer deles não impede o critério de saída da secção 11.2 do plano de testes, mas o desvio tem de ter decisão registada. As Issues de implementação cobrem todo o frontend web: nenhum elemento do grupo cumpre à letra a regra de independência; o relatório identifica quem executa e regista esta limitação.

**Critério de aceitação de cada requisito** (especificação v03)

| Requisito | Título | Prioridade | Passos | Critério de aceitação |
| --- | --- | --- | --- | --- |
| RNF012 | Apresentar a área de gestão web sem deslocamento horizontal | Importante | P1 | Com a janela a 1280 e a 1920 píxeis de largura, nenhuma área da área de gestão web apresenta barra de deslocamento horizontal. |
| RNF018 | Indicar falha de ligação na área web em 10 segundos | Importante | P2 | Com o servidor desligado, uma tentativa de publicar uma vaga apresenta a indicação de falha de ligação em 10 segundos ou menos. |

## 9. Rastreabilidade dos requisitos

Os 69 requisitos da especificação v03 com âmbito no frontend web têm pelo menos um passo, como exige a secção 13 do plano de testes.

| Requisito | Título | Prioridade | Cenário | Passos |
| --- | --- | --- | --- | --- |
| RF037 | Criar conta de Recrutador | Obrigatório | AW-F001 | AW-F001: P1 |
| RF038 | Iniciar sessão na área de gestão web (Recrutador) | Obrigatório | AW-F001 | AW-F001: P3, P4, P5, P8 |
| RF039 | Impedir operações reservadas sem Empresa aprovada | Obrigatório | AW-F001 | AW-F001: P2 |
| RF040 | Alterar a própria palavra-passe (Recrutador) | Obrigatório | AW-F001 | AW-F001: P10 |
| RF041 | Registar a Empresa | Obrigatório | AW-F003 | AW-F003: P1 |
| RF042 | Impedir registo de Empresa sem validação automática | Obrigatório | AW-F003 | AW-F003: P2 |
| RF043 | Colocar a Empresa registada em estado pendente | Obrigatório | AW-F003 | AW-F003: P1, P5 |
| RF044 | Consultar o estado do pedido de registo | Obrigatório | AW-F003 | AW-F003: P5 |
| RF045 | Corrigir e submeter novamente o pedido | Obrigatório | AW-F003 | AW-F003: P5 |
| RF046 | Gravar a página de apresentação da Empresa | Obrigatório | AW-F003 | AW-F003: P7 |
| RF047 | Carregar o logótipo da Empresa | Obrigatório | AW-F003 | AW-F003: P8 |
| RF048 | Carregar fotografias da galeria da Empresa | Obrigatório | AW-F003 | AW-F003: P9 |
| RF049 | Alterar os dados de registo da Empresa aprovada | Obrigatório | AW-F003 | AW-F003: P10 |
| RF050 | Criar uma vaga | Obrigatório | AW-F005 | AW-F005: P1 |
| RF051 | Validar o intervalo salarial da vaga | Obrigatório | AW-F005 | AW-F005: P2 |
| RF052 | Carregar fotografias da vaga | Obrigatório | AW-F005 | AW-F005: P3 |
| RF053 | Publicar uma vaga | Obrigatório | AW-F005 | AW-F005: P4 |
| RF054 | Alterar uma vaga | Obrigatório | AW-F005 | AW-F005: P5, P8 |
| RF055 | Suspender uma vaga | Obrigatório | AW-F005 | AW-F005: P6 |
| RF056 | Encerrar uma vaga | Obrigatório | AW-F005 | AW-F005: P8 |
| RF057 | Encerrar automaticamente a vaga na data-limite | Obrigatório | AW-F005 | AW-F005: P13 |
| RF058 | Impedir eliminação de vaga com interesses | Obrigatório | AW-F005 | AW-F005: P9 |
| RF059 | Restringir a gestão às vagas da própria Empresa | Obrigatório | AW-F005 | AW-F005: P11 |
| RF060 | Consultar candidatos em espera por vaga | Obrigatório | AW-F007 | AW-F007: P1, P2 |
| RF061 | Abrir o perfil completo do Candidato | Obrigatório | AW-F004, AW-F007 | AW-F004: P1, P3; AW-F007: P2, P3 |
| RF062 | Destacar competências coincidentes | Obrigatório | AW-F004, AW-F007 | AW-F004: P2; AW-F007: P3 |
| RF063 | Aceitar um Candidato após abrir o perfil | Obrigatório | AW-F007 | AW-F007: P4 |
| RF064 | Recusar um Candidato após abrir o perfil | Obrigatório | AW-F007 | AW-F007: P5 |
| RF066 | Confirmar o match após aceitação | Obrigatório | AW-F008 | AW-F008: P1 |
| RF067 | Consultar os matches da Empresa | Obrigatório | AW-F008 | AW-F008: P2 |
| RF068 | Criar automaticamente a conversa do match | Obrigatório | AW-F008, AW-F010 | AW-F008: P3; AW-F010: P8 |
| RF069 | Enviar mensagem ao Candidato | Obrigatório | AW-F010 | AW-F010: P3 |
| RF070 | Impedir comunicação sem match | Obrigatório | AW-F010 | AW-F010: P7 |
| RF071 | Consultar a lista de conversas (Recrutador) | Obrigatório | AW-F010 | AW-F010: P1 |
| RF072 | Consultar o histórico de uma conversa (Recrutador) | Obrigatório | AW-F010 | AW-F010: P2 |
| RF073 | Receber mensagens sem atualização manual (Recrutador) | Obrigatório | AW-F010 | AW-F010: P4 |
| RF074 | Encerrar uma conversa (Recrutador) | Obrigatório | AW-F010 | AW-F010: P5 |
| RF075 | Passar conversa a consulta por bloqueio ou suspensão | Obrigatório | AW-F010 | AW-F010: P6 |
| RF083 | Iniciar sessão na área de gestão web (Administrador) | Obrigatório | AW-F001 | AW-F001: P7 |
| RF084 | Alterar a própria palavra-passe (Administrador) | Obrigatório | AW-F001 | AW-F001: P11 |
| RF085 | Consultar as contas de utilizador | Obrigatório | AW-F001 | AW-F001: P8 |
| RF086 | Bloquear uma conta de utilizador | Obrigatório | AW-F001 | AW-F001: P8 |
| RF087 | Reativar uma conta bloqueada | Obrigatório | AW-F001 | AW-F001: P9 |
| RF088 | Consultar a lista de Candidatos | Obrigatório | AW-F002 | AW-F002: P1 |
| RF089 | Suspender a conta de um Candidato | Obrigatório | AW-F002 | AW-F002: P2 |
| RF090 | Reativar a conta de um Candidato suspensa | Obrigatório | AW-F002 | AW-F002: P3 |
| RF091 | Consultar as Empresas pendentes de aprovação | Obrigatório | AW-F003, AW-F009 | AW-F003: P3; AW-F009: P1 |
| RF092 | Consultar os dados submetidos pela Empresa | Obrigatório | AW-F003 | AW-F003: P3 |
| RF093 | Aprovar o registo de uma Empresa | Obrigatório | AW-F003 | AW-F003: P6 |
| RF094 | Recusar o registo de uma Empresa com motivo | Obrigatório | AW-F003 | AW-F003: P4 |
| RF095 | Suspender uma Empresa aprovada | Obrigatório | AW-F003 | AW-F003: P11 |
| RF096 | Consultar o painel de indicadores por período | Obrigatório | AW-F009 | AW-F009: P4, P5 |
| RF097 | Consultar a lista global de Empresas | Obrigatório | AW-F009 | AW-F009: P2 |
| RF098 | Consultar a lista global de vagas publicadas | Obrigatório | AW-F005, AW-F009 | AW-F005: P10, P12; AW-F009: P3 |
| RF099 | Acrescentar competência à lista pré-definida | Obrigatório | AW-F009 | AW-F009: P6 |
| RF100 | Alterar a designação de uma competência | Obrigatório | AW-F009 | AW-F009: P7 |
| RF101 | Acrescentar benefício à lista pré-definida | Obrigatório | AW-F009 | AW-F009: P8 |
| RF102 | Alterar a designação de um benefício | Obrigatório | AW-F009 | AW-F009: P9 |
| RF103 | Impedir o acesso do Administrador às conversas | Obrigatório | AW-F009, AW-F010 | AW-F009: P10; AW-F010: P9 |
| RF104 | Reservar a área de supervisão ao Administrador | Obrigatório | AW-F009 | AW-F009: P11 |
| RF106 | Terminar sessão na área de gestão web (Recrutador) | Obrigatório | AW-F001 | AW-F001: P6 |
| RF107 | Terminar sessão na área de gestão web (Administrador) | Obrigatório | AW-F001 | AW-F001: P12 |
| RF109 | Marcar como lidas as mensagens ao abrir a conversa (Recrutador) | Obrigatório | AW-F010 | AW-F010: P2 |
| RF114 | Eliminar uma vaga sem interesses registados | Obrigatório | AW-F005 | AW-F005: P10 |
| RF115 | Voltar a publicar uma vaga suspensa | Obrigatório | AW-F005 | AW-F005: P7 |
| RF116 | Reativar uma Empresa suspensa | Obrigatório | AW-F003 | AW-F003: P11 |
| RF117 | Impedir a alteração de uma decisão registada | Obrigatório | AW-F007 | AW-F007: P6 |
| RNF012 | Apresentar a área de gestão web sem deslocamento horizontal | Importante | AW-RNF | AW-RNF: P1 |
| RNF018 | Indicar falha de ligação na área web em 10 segundos | Importante | AW-RNF | AW-RNF: P2 |
