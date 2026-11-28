# Uso de IA no desenvolvimento

Regras para o uso de agentes de IA no desenvolvimento do Centavo (no PC ou em sessões assíncronas na nuvem). As instruções e skills ficam no padrão aberto `AGENTS.md` e `.agents/skills/`, lidos por qualquer ferramenta compatível (com `CLAUDE.md` importando `@AGENTS.md` caso alguma sessão use Claude Code). A IA **dentro do produto** é outro assunto ([IA local](ia-local.md)). O porquê está no [registro de decisões](../decisoes/registro.md).

## Onde o agente age
- **No PC:** o Caio acompanha a sessão. O agente nunca faz commit, push nem PR sem perguntar; o padrão é entregar o texto da mensagem de commit.
- **Na nuvem (sessão assíncrona):** trabalha numa VM isolada da tarefa, cria a própria branch a partir da `develop` e abre o PR para revisão do Caio; não faz merge direto na `develop` nem na `main`.
- **Escolha de produto é do Caio:** o agente propõe e pergunta, não decide.
- **PRs pequenos quando o agente escreve o código,** com as mesmas exigências de teste do código do Caio ([testes](testes.md)).

## Co-autoria
- **Com a linha de co-autoria** (última linha da mensagem): um agente escreveu uma parte relevante do diff. **Sem a linha:** o Caio escreveu, e o agente só revisou, explicou ou redigiu a mensagem. O Caio é sempre o autor.
- **A linha leva o nome do modelo que escreveu, sem a versão e independente da ferramenta:**
  - Claude: `Co-Authored-By: Claude <noreply@anthropic.com>`;
  - Gemini: `Co-Authored-By: Gemini <noreply@google.com>`;
  - Outros modelos: o agente pergunta ao Caio antes do primeiro commit com co-autoria.
- **PRs separados:** trabalho relevante do Caio e do agente vai em PRs diferentes, mesmo na mesma Issue, porque com squash a linha de co-autoria marca o PR inteiro.
- **Squash:** quando o PR tem commits com co-autoria, a última linha da descrição do PR é a linha de co-autoria.
- **Sem rodapé de ferramenta** ("Generated with ...") nem outra atribuição: a co-autoria já cumpre esse papel.
- O passo a passo está na skill `preparar-commit-e-pr`.

## Dados bancários reais nunca vão para um agente
Os modelos usados no desenvolvimento rodam na nuvem, mesmo quando a ferramenta está no PC. Nada de colar numa conversa nem deixar o agente ler: JSON bruto da Pluggy, extratos, saldos reais, o `.env` ou backups. Para depurar, usar as fixtures anonimizadas ([testes](testes.md)). É a mesma regra da IA do produto ([IA local](ia-local.md)).

## Segurança no ambiente local (PC)
A configuração de permissões do agente usado no PC fica na máquina do Caio, fora do repositório, e precisa estar feita **antes** de existir dado real no PC:
- **Modo estrito** ligado (quando a ferramenta suportar): respeita o `.gitignore`, onde já estão `.env*` e `**/fixtures/pluggy-raw/`, e não lê fora do workspace.
- **Regras de negação explícitas:** leitura de `.env*`, `**/fixtures/pluggy-raw/**` e da pasta dos backups, quando ela existir.
- **Comandos do terminal com revisão:** aprovação antes de rodar comandos, e `psql`, `pg_dump`, `pg_restore` e `docker exec` negados.
- **Conferir depois de atualizar a ferramenta,** porque permissões costumam mudar de lugar entre versões.

## Sessões
- **Uma sessão por tarefa** (o tamanho de um PR). Tudo o que importa fica no repositório, e a sessão nova recomeça pelo `AGENTS.md`, pelas notas e pela Issue.
- **Ao parar no meio,** o estado (feito, falta, onde parou, branch) vai num comentário da Issue; no PC, publicado com o OK do Caio.

## Revisor e testador
Ficam como skills em `.agents/skills/`, versionadas como código, e **apontam** para o `AGENTS.md`, as ADRs e os fluxos, sem copiar as regras. Podem rodar na conversa ou em contexto isolado via subagente — usando, por exemplo, um modelo distinto para a revisão de código.

| Skill | Tarefa | Pode editar? | Quando usar |
|---|---|---|---|
| `revisor-de-regras` | Aponta no diff violações das regras que pedem julgamento (idempotência, soft delete, item sem sucesso, anotações, identidade da operação, valores, datas, transferências, segurança) | Não | Uma vez por PR com código, antes de propor o commit |
| `testador-do-core` | Testes Vitest do `@centavo/core`. **Modo casos** (padrão): lista os casos que faltam e roda a suíte. **Modo escrita**: escreve testes | Só no modo escrita, e só `packages/core/**/*.test.ts` | **Em avaliação:** depois dos primeiros PRs com código no `core`, decidir se fica ou se o revisor basta ([backlog](../roadmap/backlog.md)) |

- **Testes do código do Caio são escritos pelo Caio:** no código dele, o testador fica no modo casos. O modo escrita é só para código escrito por um agente ou para um PR próprio de cobertura (`test(core): ...`).
- **Complementam o lint:** o que dá para checar por máquina vai para ESLint e CI ([backlog](../roadmap/backlog.md)); a revisão por agente é para o que pede julgamento.
- **Custo:** cada execução consome tokens do plano; por isso, uma vez por PR.

## Skills
Procedimentos que se repetem, em `.agents/skills/`. Só o nome e a descrição ficam no contexto; o conteúdo é carregado quando a skill é usada.

| Skill | O que faz | Quando |
|---|---|---|
| `checar-links` | Script Node que confere links quebrados, wikilinks, links para seção e caminhos entre crases | Depois de mexer em notas; antes de commitar `.md` |
| `preparar-commit-e-pr` | Roteiro de branch, arquivos do commit, mensagem, co-autoria e descrição do PR, no PC e na nuvem | Ao commitar, propor mensagem, dar push ou abrir PR |

Skill nova só quando um procedimento se repetir pela terceira vez ([backlog](../roadmap/backlog.md)).
