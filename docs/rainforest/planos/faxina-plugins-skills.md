# Plano: consertos baratos do fork antes da comparação de construções

Design: docs/rainforest/design/faxina-plugins-skills.md

## O que não pode quebrar
- Nenhum gate deixa de ver uma ferramenta que o código dele compara com `tool_name` (D5). A lista de cada gate está no D2 e é reconferida no código antes da edição.
- Todo `/rainforest-mind:<nome>` que funciona hoje continua funcionando depois que o comando homônimo sai: a skill de mesmo nome atende, com o mesmo argumento e com todo o texto que o comando tinha a mais.
- As baterias que falham hoje só no Windows (Issue #17) falham nos mesmos casos, e nenhuma bateria verde na base fica vermelha.
- O hook de memória e os demais blocos do `PreToolUse` com matcher (`Bash`, `Task|Agent`, `Bash|PowerShell`, `Write|Edit|MultiEdit|NotebookEdit`) não mudam.

## Tarefas

### 1. Matcher em cada um dos 8 gates e a bateria que o prova [tipo: implementar]
atende: D2, D3, D5
arquivos: `hooks/hooks.json`, `hooks/testa-config.sh`
depende de: nenhuma
busca:
- repo | git log -S matcher -- hooks/hooks.json | só o D9 de 2026-08-25, que deu matcher Bash ao ferramentas-consulta; nenhum gate tem matcher próprio
- catalogo | pulado: a tarefa reorganiza blocos de configuração, sem função nova
desfecho: estender
prova: `node -e "process.exit(require('./hooks/hooks.json').hooks.PreToolUse.some(b=>!b.matcher)?1:0)"`
mutacao:
  arquivo: `hooks/hooks.json`
  de: `"matcher": "Write|Edit|MultiEdit|NotebookEdit|Bash|PowerShell"`
  para: `"matcher": "Write|Edit|MultiEdit|NotebookEdit|Bash"`
  bateria: `bash hooks/testa-config.sh`
  fixture: `hooks/testa-config.sh, seção "hooks.json: cada gate com o matcher das ferramentas que o código dele lê"`
Como fazer:
- O bloco do `PreToolUse` sem matcher (hoje o primeiro, com os 8 gates) é substituído por blocos com matcher, cada um com estes matchers literais, nesta grafia e nesta ordem de ferramentas:
  - `gate-worktree.cjs`: `"matcher": "Write|Edit|MultiEdit|NotebookEdit|Bash|PowerShell"`, num bloco só dele;
  - `gate-publicacao-destino.cjs`: `"matcher": "Bash|PowerShell|Write|Edit|MultiEdit"`, num bloco só dele;
  - `gate-repo-alheio.cjs`: `"matcher": "Write|Edit|MultiEdit|NotebookEdit"`, num bloco novo só dele (não junte ao bloco do `aviso-fluxo.cjs`, que tem o mesmo matcher);
  - `gate-git-verificacao.cjs`: `"matcher": "Bash"`, num bloco novo só dele (não junte ao bloco do `ferramentas-consulta.cjs`, que a bateria exige único);
  - `gate-staging-total.cjs`, `gate-verificador-staged.cjs`, `gate-mensagem-commit.cjs` e `gate-fechar-issue.cjs`: um bloco novo com `"matcher": "Bash|PowerShell"`, nesta ordem (não junte ao bloco que já existe com esse matcher).
- Os blocos novos ficam no lugar do bloco antigo, antes dos blocos que já existem. Comando, `timeout` e demais campos de cada hook são copiados sem mudança.
- Antes de escrever, reconfira cada conjunto contra o código: `grep -oE '"(Bash|PowerShell|Write|Edit|MultiEdit|NotebookEdit|Read|Grep|Glob|Task|Agent|WebFetch|Skill)"' hooks/<gate>.cjs | sort -u`. Se der diferente do D2, pare e reporte; não ajuste por conta própria.
- Na `hooks/testa-config.sh`, o caso "os oito gates sem matcher estão presentes" é substituído por dois casos:
  - nenhum bloco do `PreToolUse` sem `matcher`;
  - para cada um dos 8 gates, todo nome de ferramenta entre aspas duplas no fonte (o mesmo `grep` acima) aparece como alternativa exata no `matcher` do bloco que registra aquele gate (dividir o matcher por `|` e comparar nome a nome).
  A seção ganha o título exato "hooks.json: cada gate com o matcher das ferramentas que o código dele lê". O comentário do bloco explica o porquê (design `faxina-plugins-skills`, D2 e D3). O caso do `ferramentas-consulta` continua como está.
pronto quando: com o evento real que o harness manda no stdin (`{"tool_name":"<nome>","tool_input":{...}}`), o conjunto de gates selecionado pelos matchers, lidos como regex inteira `^(?:<matcher>)$`, é exatamente este:
- `Read`, `Grep`, `Glob`, `Agent`, `Skill` e `mcp__x__y`: 0 dos 8;
- `Bash`: 7 (todos, menos `gate-repo-alheio`);
- `PowerShell`: 6 (menos `gate-git-verificacao` e `gate-repo-alheio`);
- `Write`, `Edit` e `MultiEdit`: 3 (`gate-worktree`, `gate-publicacao-destino`, `gate-repo-alheio`);
- `NotebookEdit`: 2 (`gate-worktree`, `gate-repo-alheio`).

Contorno que tem de falhar: tirar `PowerShell` do matcher do `gate-worktree` reprova a bateria (a mutação). Vizinho legítimo que tem de passar: o bloco do `ferramentas-consulta.cjs` continua único, com matcher `Bash`. Parada: matcher igual ao conjunto do código; ferramenta nova fora dele é decisão de código, não desta tarefa (D5).

Provado por `node -e "const h=require('./hooks/hooks.json').hooks.PreToolUse,g=['gate-worktree','gate-staging-total','gate-git-verificacao','gate-verificador-staged','gate-mensagem-commit','gate-publicacao-destino','gate-repo-alheio','gate-fechar-issue'];for(const t of ['Read','Grep','Glob','Agent','Skill','mcp__x__y','Bash','PowerShell','Write','Edit','MultiEdit','NotebookEdit']){const s=g.filter(n=>h.some(b=>b.matcher&&new RegExp('^(?:'+b.matcher+')$').test(t)&&b.hooks.some(x=>x.command.includes(n+'.cjs'))));console.log(t,s.length)}"`, que devolve `Read 0`, `Grep 0`, `Glob 0`, `Agent 0`, `Skill 0`, `mcp__x__y 0`, `Bash 7`, `PowerShell 6`, `Write 3`, `Edit 3`, `MultiEdit 3`, `NotebookEdit 2`, e por `bash hooks/testa-config.sh` sem nenhuma linha `FALHA`.

### 2. Os 7 comandos homônimos saem, e o texto deles entra na skill [tipo: configurar]
atende: D4
arquivos: `commands/arqueologia.md`, `commands/brainstorm.md`, `commands/ponte.md`, `commands/regua.md`, `commands/semear.md`, `commands/setup.md`, `commands/vigiar.md`, `skills/arqueologia/SKILL.md`, `skills/brainstorm/SKILL.md`, `skills/ponte/SKILL.md`, `skills/regua/SKILL.md`, `skills/semear/SKILL.md`, `skills/setup/SKILL.md`, `skills/vigiar/SKILL.md`, `scripts/testa-semear.sh`
depende de: nenhuma
mutacao: n/a
  motivo: remover arquivo e mover texto não tem linha de comportamento a inverter; o que se falsifica é a ausência do comando e a presença do texto dele na skill, e a bateria da skill semear continua rodando
Como fazer:
- Para cada um dos 7 nomes, compare `commands/<nome>.md` com `skills/<nome>/SKILL.md`. Os comandos não são só atalhos: o corpo vai de 8 a 79 linhas (o de `ponte`, por exemplo, tem 79).
- O `argument-hint` do comando entra no frontmatter da skill, copiado literalmente.
- Toda instrução do corpo do comando que a skill não tem entra na skill, numa seção `## Ao ser chamada pelo atalho /rainforest-mind:<nome>` ou no ponto do texto em que ela já trata o mesmo assunto. A frase "Carregue `Skill(<nome>)` e aplique sobre `$ARGUMENTS`" não entra, porque a skill já está carregada; `$ARGUMENTS` vira "o argumento recebido".
- Só depois o arquivo do comando é apagado (`git rm`).
- Em `scripts/testa-semear.sh:169`, o comentário que cita `commands/semear.md` passa a citar `skills/semear/SKILL.md`.
pronto quando: com o plugin como o Claude Code o lê (pastas `commands/` e `skills/` do repositório), os 7 nomes existem só como skill, cada skill tem o `argument-hint` que o comando tinha e nenhuma linha de instrução do comando se perdeu. Provado por:
- `bash -c 'for c in arqueologia brainstorm ponte regua semear setup vigiar; do test ! -e commands/$c.md || { echo "SOBROU $c"; exit 1; }; grep -qF "$(git show origin/main:commands/$c.md | grep -m1 "^argument-hint")" skills/$c/SKILL.md || { echo "SEM HINT $c"; exit 1; }; done; echo OK7'`, que devolve `OK7`;
- uma tabela, no relato, com cada linha não vazia do corpo de cada comando (de `git show origin/main:commands/<nome>.md`) e onde ela está agora na skill (`arquivo:linha`), ou o motivo de não entrar (só a frase de carregar a skill);
- `bash scripts/testa-semear.sh` sem nenhuma linha `FALHA`.

### 3. `painelCompleto` declarado no contrato de tipos [tipo: implementar]
atende: D8
arquivos: `types/index.d.ts`
depende de: nenhuma
busca:
- repo | grep -n painelOculto types/index.d.ts | a linha 133 declara painelOculto: boolean na interface PluginState; o irmão painelCompleto falta
- catalogo | pulado: uma linha de tipo, sem função
desfecho: estender
prova: `claude plugin validate .`
mutacao:
  arquivo: `types/index.d.ts`
  de: `painelCompleto: boolean`
  para: `painelCompletoX: boolean`
  bateria: `claude plugin validate .`
  fixture: `claude plugin validate ., seção "Validating hooks", erro "rainforest-mind.painelCompleto is not declared"`
Como fazer: acrescentar `painelCompleto: boolean` logo abaixo de `painelOculto: boolean` em `types/index.d.ts`, com a mesma indentação. Nada mais.
pronto quando: com o manifesto real do plugin (`.claude-plugin/plugin.json`, `types/index.d.ts` e `hooks/mod.tsx`), o validador do Claude Code aceita o plugin. Provado por `claude plugin validate .`, que sai 0 sem a linha `✘`. Avisos (`⚠`) da descrição do marketplace e do nome `/pr` podem ficar: são anteriores e não reprovam.

### 4. Versão 2.27.2-e3 [tipo: configurar]
atende: D6
arquivos: `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `README.md`, `CHANGELOG.md`, `FORK.md`
depende de: 1, 2, 3
mutacao: n/a
  motivo: subir número de versão não tem comportamento a inverter; quem confere é o `conferir-versao`, um sensor que já existe
Como fazer:
- `version` passa a `2.27.2-e3` nos dois `plugin.json`, e o badge do README a `2.27.2--e3`.
- No CHANGELOG, uma seção `## 2.27.2-e3 — <data> (fork rainforest-e)` acima da `2.27.2-e2`, do ponto de vista de quem usa: os 8 gates param de disparar em Read, Grep, Glob, Agent, Skill e MCP (0 processos em vez de 8 por chamada); os 7 atalhos saem e a skill de mesmo nome atende pelo mesmo `/rainforest-mind:<nome>`; o `claude plugin validate` volta a passar.
- No FORK.md, uma linha na tabela com o número do PR deste fluxo.
pronto quando: com o repositório e a `origin/main` reais, a versão declarada supera a publicada. Provado por `node scripts/conferir-versao.cjs`, que devolve `ok    versao 2.27.2-e3:` e `(origin/main: 2.27.2-e2)`, com exit 0.

### 5. Custo fixo dos gates antes e depois [tipo: pesquisar]
atende: D7, D1
arquivos: nenhum (o resultado vai para o relato e para fora do repositório; não se grava conteúdo de domínio no fork, D1)
depende de: 1
mutacao: n/a
  motivo: medição, sem código entregue
Como fazer:
- Para a base (`origin/main`) e para a branch do fluxo com a tarefa 1 integrada, leia o `hooks/hooks.json` e conte quantos comandos do `PreToolUse` e do `PostToolUse` casam com `Bash`, `PowerShell`, `Read`, `Grep`, `Edit`, `Write` e `Agent`. Use a mesma regra de casamento da tarefa 1, e conte bloco sem matcher como casa-tudo.
- Meça a latência da cadeia `PreToolUse` do rainforest para um `Bash` simples: para o evento real `{"hook_event_name":"PreToolUse","tool_name":"Bash","tool_input":{"command":"echo ok"},"cwd":"<raiz do worktree>","session_id":"medicao"}`, rode em série cada comando de hook que casa, trocando `${CLAUDE_PLUGIN_ROOT}` pela raiz do worktree. Repita 20 vezes, na base e na branch, e reporte média e mediana em ms. Faça o mesmo para `Read` (`{"tool_name":"Read","tool_input":{"file_path":"<raiz>/README.md"}}`).
- Nenhum hook pode escrever fora de uma pasta temporária: rode com `RFM_ROOT` e `RFM_ESTADO_ROOT` apontando para uma pasta temporária nova.
pronto quando: com o `hooks.json` real da base e da branch e o evento real do harness, a tabela de processos por ferramenta e as latências (média e mediana de 20 execuções, base e branch, Bash e Read) estão no relato, junto com o script usado e a saída bruta. Provado pela saída do script, colada no relato: `Read` na branch tem 0 processos dos 8 gates, e a latência de `Read` na branch é menor que a da base.
