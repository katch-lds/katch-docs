# Registo de defeitos — frontend web (milestone 4)

## 1. Identificação

| Campo | Valor |
| --- | --- |
| Projeto | Katch |
| Milestone | m4 |
| Documento | Registo de defeitos do frontend web |
| Versão | v01 |
| Data | 2026-11-30 |
| Issue | `I081` (Simular os testes de aceitação) |
| Origem | Desvios da secção 8 do relatório `m4-relatorio-simulacao-testes-aceitacao-frontend-web-v02.pdf` |
| Pasta de destino | `/projeto/03-artefactos-de-qualidade-de-produto/03.02-frontend-web/03.02.07-defeitos/` |

### 1.1. Histórico de versões

| Versão | Data | Descrição | Issue |
| --- | --- | --- | --- |
| v01 | 2026-11-30 | Primeiro registo: um defeito por cada desvio do relatório da simulação, como pede o plano de testes (secção 8). | `I081` |

## 2. Como ler este registo

O plano de testes pede que cada desvio seja registado como defeito. Cada linha corresponde a um desvio do relatório da simulação e mantém o seu número (`W` + o número do desvio). A coluna **Tipo** separa os que dizem respeito ao produto dos que dizem respeito à própria simulação (método, dados ou ambiente), porque só os primeiros se corrigem no código. A **Gravidade** e a **Decisão final** ficam por preencher: são do Revisor e do Auditor. O estado «Aberto» significa registado e ainda não decidido.

## 3. Defeitos registados

| ID | Desvio | Onde | Tipo | Descrição | Estado | Gravidade | Decisão final |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DEF-W01 | D01 | AW-F001 P11 | Produto | A palavra-passe do Administrador definida por variável de ambiente (a de demonstração) não cumpre a política de palavras-passe: ao tentar repô-la em `/admin/conta`, é rejeitada como «demasiado comum». Não é possível voltar ao valor original pela interface; a conta local ficou com outra palavra-passe | Aberto | Por classificar | Por decidir |
| DEF-W02 | D02 | AW-F001 P2 | Produto (especificação ou implementação) | Antes de existir o pedido de registo, o Recrutador sem Empresa não vê o estado da Empresa (só o formulário de registo). A especificação pede a indicação do estado atual | Aberto | Por classificar | Por decidir |
| DEF-W03 | D03 | Aspeto | Produto (aspeto) | No navegador integrado, com o tema escuro do sistema operacional, as páginas da área de gestão apresentam fundo preto e texto azul-escuro quase ilegível (visível nas capturas de `/admin/vagas` e `/admin/listas`). Por confirmar em Chrome ou Edge com tema claro e com tema escuro | Aberto | Por classificar | Por decidir |
| DEF-W04 | D04 | AW-F001 P10 | Especificação (comportamento não descrito) | Depois de alterar a palavra-passe em `/conta`, a sessão em curso deixa de ser válida e o utilizador tem de entrar de novo (comportamento coerente, mas a especificação não o descreve) | Aberto | Por classificar | Por decidir |
| DEF-W05 | D05 | AW-F007 P2, AW-F010 P6, AW-F002 P2 | Simulação (método) | O bloqueio e a suspensão de contas foram feitos por pedido à API em vez de pela interface do Administrador (no AW-F002 e no AW-F001 P8 foram feitos pela interface) | Aberto | Por classificar | Por decidir |
| DEF-W06 | D06 | AW-RNF P1 | Simulação (método) | A largura de 1920 px foi medida na janela real do Chrome; a de 1280 px só em iframes, porque a janela do Chrome está maximizada e não foi possível redimensioná-la | Aberto | Por classificar | Por decidir |
| DEF-W07 | D07 | Dados | Simulação (dados) | Os Candidatos de teste foram criados por API, sem fotografia, hiperligações nem CV, e só com a competência Java; os passos que dependem desses dados (AW-F004 P1, P2; AW-F007 P3) ficaram parciais | Aberto | Por classificar | Por decidir |
| DEF-W08 | D08 | AW-F009 P4 | Simulação (método) | Só três dos sete valores do painel foram contados diretamente; faltam interesses, matches e conversas por período | Aberto | Por classificar | Por decidir |
| DEF-W09 | D09 | Todos | Simulação (ambiente) | A primeira execução foi feita no navegador integrado da aplicação Claude (Chromium, janela de 1024 px) e **não** em Chrome nem Edge, como pede a especificação. Os passos AW-F001 P1 e P3, AW-F003 P2 a P5, P7 e P10 e AW-F005 P10 foram repetidos em Chrome 158, com a janela real de 1920 px; os restantes ficaram no navegador integrado | Aberto | Por classificar | Por decidir |
| DEF-W10 | D10 | Todos | Simulação (ambiente) | A área de gestão foi servida com `vite preview` e um ficheiro de configuração auxiliar (`vite.sim.config.mjs`) que **não está no repositório** e só acrescentava o encaminhamento de `/api` para `http://localhost:5180`. O ficheiro foi apagado no fim. Os testes de sistema da pipeline usam `vite preview` sem esse ficheiro | Aberto | Por classificar | Por decidir |
| DEF-W11 | D11 | AW-F003 P8, P9, AW-F005 P3, AW-RNF P2 | Simulação (método) | O carregamento de ficheiros não foi possível (a ferramenta do Chrome só envia ficheiros com a aprovação automática do chat ligada) e a falha de ligação (AW-RNF P2) depende de parar a API no terminal do utilizador | Aberto | Por classificar | Por decidir |

## 4. Como se fecha cada defeito

- Defeito de produto: o Revisor confirma ou rejeita; se confirmado, abre-se uma Issue de correção e o teste correspondente repete-se sobre o novo commit.
- Desvio da simulação: fecha-se quando o passo é repetido nas condições da especificação (por elemento elegível, em Chrome ou Edge no web, no emulador com cronómetro no mobile) ou quando o Revisor aceita o desvio por escrito.
