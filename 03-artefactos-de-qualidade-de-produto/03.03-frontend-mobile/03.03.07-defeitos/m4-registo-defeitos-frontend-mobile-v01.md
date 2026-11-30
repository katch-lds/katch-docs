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
| Origem | Desvios da secção 8 do relatório `m4-relatorio-simulacao-testes-aceitacao-frontend-mobile-v01.pdf` |
| Pasta de destino | `/projeto/03-artefactos-de-qualidade-de-produto/03.03-frontend-mobile/03.03.07-defeitos/` |

### 1.1. Histórico de versões

| Versão | Data | Descrição | Issue |
| --- | --- | --- | --- |
| v01 | 2026-11-30 | Primeiro registo: um defeito por cada desvio do relatório da simulação, como pede o plano de testes (secção 8), com a decisão do Executor para cada um. | `I081` |

## 2. Como ler este registo

O plano de testes pede que cada desvio seja registado como defeito. Cada linha corresponde a um desvio do relatório da simulação e mantém o seu número (`M` + o número do desvio). A coluna **Tipo** separa os que dizem respeito ao produto dos que dizem respeito à própria simulação (método, dados ou ambiente), porque só os primeiros se corrigem no código. A **Decisão do Executor** é a da Issue `I081` e está também na secção 8 do relatório; a **Gravidade** é uma proposta e a **Decisão final** (confirmar ou rejeitar) é do Revisor e do Auditor. Os defeitos de produto registam-se também na Issue, com o texto do ficheiro de apoio entregue com este registo.

## 3. Defeitos registados

| ID | Desvio | Onde | Tipo | Descrição | Decisão do Executor | Estado | Gravidade | Decisão final |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DEF-M01 | M01 | Todos | Simulação (método) | Os passos foram executados pelo Claude e não por participantes independentes; falta a validação (secção 4) | Desvio de participantes mantido (secção 4): nenhum elemento do grupo participou nos passos nem observou. Validar por elemento elegível | Desvio mantido | Não aplicável | A confirmar pelo Revisor e pelo Auditor |
| DEF-M02 | M02 | AM-F001 P1 | Produto (estabilidade) | Antes do primeiro passo a aplicação mostrou «Katch isn't responding» e teve de ser fechada e reaberta (build debug, emulador) | Defeito de produto por confirmar (gravidade média, proposta). Repetir noutro emulador ou numa build de release; se se repetir, registar na Issue | Por confirmar | Média (proposta) | A confirmar pelo Revisor e pelo Auditor |
| DEF-M03 | M03 | AM-F004 P5, P6 | Simulação (dados) | Os ficheiros do guião não existiam no emulador; usaram-se outros, de tamanhos diferentes. Os limites de 5 MB foram testados com 5 MiB e 5 MiB mais 1 byte; os tamanhos de 4 MB, 3 MB e 6 MB não | Desvio de dados aceite nesta simulação. Repetir com os ficheiros do guião na validação | Desvio aceite | Não aplicável | A confirmar pelo Revisor e pelo Auditor |
| DEF-M04 | M04 | AM-F004 P5 | Produto | Com uma fotografia inválida selecionada, «Guardar» não faz nada e não mostra aviso | Defeito de produto (gravidade baixa, proposta): falta um aviso ao guardar uma fotografia inválida. Registar na Issue | Defeito de produto | Baixa (proposta) | A confirmar pelo Revisor e pelo Auditor |
| DEF-M05 | M05 | AM-F004 P7 | Produto (por confirmar) | Só a primeira das três hiperligações ficou gravada; as outras duas ficaram no formulário (por confirmar se faltou «Guardar») | Por confirmar: repetir o passo carregando em «Guardar». Se só a primeira hiperligação ficar gravada, passa a defeito de produto | Por confirmar | Por classificar | A confirmar pelo Revisor e pelo Auditor |
| DEF-M06 | M06 | AM-F006 P8 | Produto | No instante do último interesse, a faixa indica «24 h 1 min» e não 24 h (arredondamento por excesso) | Defeito de produto (gravidade baixa, proposta): a faixa mostra «24 h 1 min». Registar na Issue | Defeito de produto | Baixa (proposta) | A confirmar pelo Revisor e pelo Auditor |
| DEF-M07 | M07 | AM-F006 P1 | Simulação (dados) | Nenhuma vaga de demonstração tem logótipo ou fotografias, por isso o cartão «sem fotografias» do guião não pôde ser comparado com um com fotografias | Desvio de dados aceite nesta simulação. Preparar vagas com logótipo e fotografias para a validação | Desvio aceite | Não aplicável | A confirmar pelo Revisor e pelo Auditor |
| DEF-M08 | M08 | AM-F006 P2, P9 | Simulação (dados) | Não foram preparadas as vagas do guião nem os Candidatos com a quota esgotada há mais de 24 horas | Desvio de dados aceite nesta simulação. Preparar as vagas do guião e os Candidatos com a quota esgotada | Desvio aceite | Não aplicável | A confirmar pelo Revisor e pelo Auditor |
| DEF-M09 | M09 | AM-F010 P6 | Simulação (dados) | Não há uma segunda Empresa nos dados de teste: a conversa B é de outro Candidato com a mesma Empresa | Desvio de dados aceite nesta simulação. Preparar uma segunda Empresa para a validação | Desvio aceite | Não aplicável | A confirmar pelo Revisor e pelo Auditor |
| DEF-M10 | M10 | AM-F010 P4 | Produto (por confirmar) | Com a lista de conversas aberta, o número de mensagens por ler surgiu entre 1 e 7 s depois do envio; não se pode excluir que passe os 5 s do critério (RF029) | Por confirmar: repetir com cronómetro. Se passar os 5 s do critério (RF029), passa a defeito de produto | Por confirmar | Por classificar | A confirmar pelo Revisor e pelo Auditor |
| DEF-M11 | M11 | AM-RNF P1, P4 | Simulação (método) e Produto (por confirmar) | Os tempos foram medidos com o relógio do computador e as capturas de ecrã (limite superior, cerca de 1,3 s por medição), e não com um cronómetro à mão. Sem rede, a aplicação perde o cartão ao voltar a «Explorar», e o gesto «manifestar interesse» sem rede não foi exercitado | Desvio de método mantido (medição com relógio do computador). Repetir com cronómetro. O comportamento sem rede fica por confirmar como possível defeito de produto | Desvio mantido | Não aplicável | A confirmar pelo Revisor e pelo Auditor |
| DEF-M12 | M12 | AM-F003 P1 | Simulação (dados) | A página da Empresa não foi comparada com o que o Recrutador registou (Empresa de demonstração, sem acesso ao Recrutador) | Desvio de dados aceite nesta simulação. Preparar o acesso ao Recrutador da Empresa para a validação | Desvio aceite | Não aplicável | A confirmar pelo Revisor e pelo Auditor |
| DEF-M13 | M13 | AM-F001 P6 | Produto (por confirmar) | Depois de terminar sessão, o botão Voltar do Android sai da aplicação; a rejeição de uma credencial anterior ao fim da sessão (por API) não foi verificada | Por confirmar: verificar se o botão Voltar do Android depois de terminar sessão é o comportamento pretendido, e verificar por API a rejeição da credencial anterior | Por confirmar | Por classificar | A confirmar pelo Revisor e pelo Auditor |
| DEF-M14 | M14 | AM-F002 P4 | Sem defeito (observação) | O estado «Ativa» não aparece na aplicação móvel; foi confirmado na lista de Candidatos do Administrador (web) | Sem ação: observação, o estado «Ativa» confirmou-se na lista do Administrador | Sem ação | Não aplicável | A confirmar pelo Revisor e pelo Auditor |

## 4. Como se fecha cada defeito

- Defeito de produto: o Revisor confirma ou rejeita; se confirmado, abre-se uma Issue de correção e o teste correspondente repete-se sobre o novo commit.
- Desvio da simulação: fecha-se quando o passo é repetido nas condições da especificação (por elemento elegível, em Chrome ou Edge no web, no emulador com cronómetro no mobile) ou quando o Revisor aceita o desvio por escrito.
