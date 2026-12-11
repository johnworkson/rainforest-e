# Consertos baratos do fork antes da comparação de construções

## Objetivo
Baixar o custo fixo do rainforest-e sem mudar nenhum comportamento: cada gate `PreToolUse` passa a disparar só nas ferramentas que ele de fato lê, e os comandos que só repetem uma skill homônima saem da listagem. É a linha de base "A" (poda + consertos baratos) contra a qual a comparação de construções de plugin vai medir; a comparação em si mora fora deste repositório (D1).

## Decisões fechadas
- **D1 — Este fluxo, no fork, só faz os consertos baratos; a comparação A/B/C mora num repositório privado local, com fluxo próprio** — porquê: o fork é público e a comparação junta conteúdo interno de outro time; a decisão de 2026-12-10 manda os protótipos ficarem só locais e a publicação ser decidida depois, com esse time. Este design não cita conteúdo de domínio.
- **D2 — Cada um dos 8 gates `PreToolUse` sem matcher ganha o matcher igual ao conjunto de `tool_name` que o código dele compara** — porquê: hoje os 8 disparam em toda chamada de ferramenta (Read, Grep, Glob, Agent, Skill, MCP), 8 processos `node` para nada; cada gate já sai 0 para ferramenta fora do conjunto, então o matcher igual ao conjunto não muda decisão nenhuma. Conjuntos lidos do código em 2026-12-10:
  - `gate-worktree.cjs`: Write, Edit, MultiEdit, NotebookEdit, Bash, PowerShell (`FERRAMENTAS_DE_ESCRITA`, linhas 78 e 2216-2220);
  - `gate-staging-total.cjs`: Bash, PowerShell (linha 326);
  - `gate-git-verificacao.cjs`: Bash (linha 1069);
  - `gate-verificador-staged.cjs`: Bash, PowerShell (linha 262);
  - `gate-mensagem-commit.cjs`: Bash, PowerShell (linha 317);
  - `gate-publicacao-destino.cjs`: Bash, PowerShell, Write, Edit, MultiEdit (linhas 45 e 1650-1653);
  - `gate-repo-alheio.cjs`: Write, Edit, MultiEdit, NotebookEdit (linhas 32 e 175);
  - `gate-fechar-issue.cjs`: Bash, PowerShell (linha 2133).
  O plano confere cada conjunto de novo contra o código antes de escrever; divergência para o plano, não vira suposição.
- **D3 — A bateria passa a provar o matcher, não a ausência dele** — porquê: `hooks/testa-config.sh` hoje exige "os oito gates sem matcher" (contagem herdada, sem decisão por trás: commit `d0a3af00` só atualizou o número). Ela passa a exigir zero gate `PreToolUse` sem matcher e, para cada gate, que todo nome de ferramenta comparado com `tool_name` no código-fonte esteja no matcher do `hooks.json` (conferência estática). Tirar `PowerShell` de um matcher reprova.
- **D4 — Os 7 comandos que só carregam a skill homônima saem: `commands/{arqueologia,brainstorm,ponte,regua,semear,setup,vigiar}.md`** — porquê: cada um é um atalho de poucas linhas ("Carregue `Skill(<nome>)` e aplique sobre `$ARGUMENTS`") e a skill de mesmo nome já é invocável por `/rainforest-mind:<nome>`; os dois na listagem são entrada em dobro num orçamento que já corta descrições. O que o comando tem a mais que a skill (o `argument-hint`, frases de abertura) entra na skill antes de o arquivo sair, para nada se perder. Referências conferidas: `scripts/testa-semear.sh:169` cita a documentação de argumento do `commands/semear.md` (o plano ajusta); as de `vigiar` apontam para outro plugin, não para este.
- **D5 — Modelo de ameaça: contra quem os gates protegem, e o que esta mudança deixa de fora** — porquê: o design mexe em quando um gate roda. Os gates protegem contra o agente que escreve, faz staging, commita, publica ou fecha Issue por Bash, PowerShell ou ferramenta de escrita. Com o matcher igual ao conjunto do código (D2), nenhuma dessas ferramentas deixa de passar pelo gate. Fica fora, e já ficava antes: ferramenta nova do harness ou de MCP que escreva arquivo — o código atual já sai 0 para nome desconhecido, então sem matcher ela também não era barrada. Se uma ferramenta nova precisar de gate, é mudança no código do gate e no matcher juntos.
- **D6 — Versão `2.27.2-e3`, PATCH** — porquê: nenhum contrato muda; o `conferir-versao` já compara o `-eN` (PR #15).
- **D7 — O custo fixo do A (processos por Bash e por Read, latência de um Bash simples medida 20 vezes) é medido com os consertos já integrados na branch do fluxo, e com a poda de 2026-12-10 aplicada** — porquê: medir antes viciaria a comparação contra a construção que menos muda.
- **D8 — `painelCompleto` declarado no contrato de tipos (`types/index.d.ts`)** — porquê: achado ao escrever o plano. `claude plugin validate .` sai com `✘ Validation failed`, porque `hooks/mod.tsx:70` usa o atom `rainforest-mind.painelCompleto` (entrou no fork na 2.3.1, o `/painel completo`) sem declará-lo em `interface PluginState`. É defeito do próprio fork e cabe neste PR; a mudança é só a linha do tipo, ao lado de `painelOculto: boolean`.

## Avaliado e descartado
- **Juntar os gates de Bash num único processo despachante, já neste fluxo.** Os gates encerram com `process.exit` e leem stdin uma vez cada; um despachante exigiria refatorar os 8 para módulo. É o maior ganho possível em Bash (hoje 17 processos antes de cada Bash), mas não é conserto barato. Fica para depois da medição do D7: se a latência medida justificar, vira fluxo próprio.

## Fora de escopo
- A comparação A/B/C, os protótipos dos plugins de método e de domínio e as tarefas de medição (D1).
- As skills duplicadas do projeto conciliador (`.claude/skills` e `.agents/skills`) e a linha do `CLAUDE.md` dele que afirma um registro inexistente: vão num worktree e PR do próprio conciliador.
- Servidores MCP registrados em dobro por plugins de terceiros: é configuração do usuário, decidida na comparação.
- Os atritos de forma medidos hoje (`gate-mensagem-commit` recusando `-F -`; `gate-fechar-issue` recusando `--body-file` gerado no mesmo comando e `gh pr merge` acompanhado): os gates recusam o que não conseguem resolver, por desenho. Entram na contagem de atrito da comparação, não aqui.
- As 6 baterias que falham só no Windows (Issue #17).

## Varredura
docs/rainforest/varredura/faxina-plugins-skills.txt — achou o commit `d0a3af00`, que conta "oito gates sem matcher" na `hooks/testa-config.sh`: virou o D3 (a bateria muda junto, ou o PR fica vermelho). Achou também o D9 do design `2026-08-25-catalogo-de-ferramentas`, que já registrava o custo do bloco sem matcher ("já dispara 3 processos por chamada de qualquer ferramenta") e por isso pôs matcher `Bash` no gate novo: este design estende o mesmo critério aos 8 que ficaram. `conferir-fluxo.cjs deriva` em `hooks/hooks.json`: 8 decisões com âncora, todas intactas, nenhuma sobre matcher dos gates; nos `commands/*.md` do D4, nenhuma âncora.

## Em aberto
