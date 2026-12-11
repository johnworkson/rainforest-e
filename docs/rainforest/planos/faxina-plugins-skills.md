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
- Os blocos novos ficam no lugar do bloco antigo, antes dos blocos que já existem, nesta sequência: (1) `gate-worktree`; (2) `gate-publicacao-destino`; (3) `gate-repo-alheio`; (4) `gate-git-verificacao`; (5) o bloco dos quatro `Bash|PowerShell`. Os hooks de um mesmo evento rodam em paralelo no Claude Code, então a ordem não muda comportamento; ela é fixada só para o diff ficar previsível. Comando, `timeout` e demais campos de cada hook são copiados sem mudança. O arquivo mantém a indentação de 2 espaços e o final de linha que já tem.
- Antes de escrever, reconfira cada conjunto contra o código: `grep -oE '"(Bash|PowerShell|Write|Edit|MultiEdit|NotebookEdit|Read|Grep|Glob|Task|Agent|WebFetch|Skill)"' hooks/<gate>.cjs | sort -u`. Se der diferente do D2, pare e reporte; não ajuste por conta própria.
- Na `hooks/testa-config.sh`, o caso "os oito gates sem matcher estão presentes" é substituído por dois casos:
  - nenhum bloco do `PreToolUse` sem `matcher`;
  - para cada um dos 8 gates, todo nome de ferramenta entre aspas duplas no fonte (o mesmo `grep` acima) aparece como alternativa exata no `matcher` do bloco que registra aquele gate (dividir o matcher por `|` e comparar nome a nome).
  A seção ganha o título exato "hooks.json: cada gate com o matcher das ferramentas que o código dele lê", impresso com `echo "== ... =="` como as outras seções. O comentário do bloco explica o porquê (design `faxina-plugins-skills`, D2 e D3). O caso do `ferramentas-consulta` continua como está.
- Forma dos dois casos novos: o mesmo molde do caso do `ferramentas-consulta` (linhas 236-247 da bateria). Um `node -e` chamado pela função `hjson` que já existe, com o caminho do `hooks.json` em `process.argv[1]`, imprime um texto; o bash compara e incrementa `ok` ou `falhou`.
  - Caso A: o `node -e` imprime o número de blocos do `PreToolUse` sem `matcher`. Esperado `0`. Mensagens: `ok   nenhum bloco do PreToolUse sem matcher` / `FALHA blocos do PreToolUse sem matcher: <n>, esperava 0`.
  - Caso B: o `node -e` percorre os 8 nomes de gate; para cada um acha o bloco cujo `hooks[].command` inclui `<gate>.cjs`, lê `hooks/<gate>.cjs` com `fs.readFileSync` (caminho a partir de `path.dirname(process.argv[1])`), extrai os nomes com a regex `/"(Bash|PowerShell|Write|Edit|MultiEdit|NotebookEdit|Read|Grep|Glob|Task|Agent|WebFetch|Skill)"/g`, e imprime `<gate>:<nome>` para cada nome que não está em `matcher.split("|")`, ou `<gate>:sem-bloco` se nenhum bloco registra o gate. Esperado: saída vazia. Mensagens: `ok   os 8 gates têm no matcher toda ferramenta que o código lê` / `FALHA ferramenta lida pelo gate e ausente do matcher: <saída>`.
pronto quando: com o evento real que o harness manda no stdin (`{"tool_name":"<nome>","tool_input":{...}}`), o conjunto de gates selecionado pelos matchers, lidos como regex inteira `^(?:<matcher>)$`, é exatamente este:
- `Read`, `Grep`, `Glob`, `Agent`, `Skill` e `mcp__x__y`: 0 dos 8;
- `Bash`: 7 (todos, menos `gate-repo-alheio`);
- `PowerShell`: 6 (menos `gate-git-verificacao` e `gate-repo-alheio`);
- `Write`, `Edit` e `MultiEdit`: 3 (`gate-worktree`, `gate-publicacao-destino`, `gate-repo-alheio`);
- `NotebookEdit`: 2 (`gate-worktree`, `gate-repo-alheio`).

Contorno que tem de falhar: tirar `PowerShell` do matcher do `gate-worktree` reprova a bateria (a mutação). Vizinho legítimo que tem de passar: o bloco do `ferramentas-consulta.cjs` continua único, com matcher `Bash`. Parada: matcher igual ao conjunto do código; ferramenta nova fora dele é decisão de código, não desta tarefa (D5).

Provado por `node -e "const h=require('./hooks/hooks.json').hooks.PreToolUse,g=['gate-worktree','gate-staging-total','gate-git-verificacao','gate-verificador-staged','gate-mensagem-commit','gate-publicacao-destino','gate-repo-alheio','gate-fechar-issue'];for(const t of ['Read','Grep','Glob','Agent','Skill','mcp__x__y','Bash','PowerShell','Write','Edit','MultiEdit','NotebookEdit']){const s=g.filter(n=>h.some(b=>b.matcher&&new RegExp('^(?:'+b.matcher+')$').test(t)&&b.hooks.some(x=>x.command.includes(n+'.cjs'))));console.log(t,s.length)}"`, que devolve `Read 0`, `Grep 0`, `Glob 0`, `Agent 0`, `Skill 0`, `mcp__x__y 0`, `Bash 7`, `PowerShell 6`, `Write 3`, `Edit 3`, `MultiEdit 3`, `NotebookEdit 2`, e por `bash hooks/testa-config.sh` com exit 0 e sem nenhuma linha `FALHA`.

### 2. Os 7 comandos homônimos saem, e o texto deles entra na skill [tipo: configurar]
atende: D4
arquivos: `commands/arqueologia.md`, `commands/brainstorm.md`, `commands/ponte.md`, `commands/regua.md`, `commands/semear.md`, `commands/setup.md`, `commands/vigiar.md`, `skills/arqueologia/SKILL.md`, `skills/brainstorm/SKILL.md`, `skills/ponte/SKILL.md`, `skills/regua/SKILL.md`, `skills/semear/SKILL.md`, `skills/setup/SKILL.md`, `skills/vigiar/SKILL.md`, `scripts/testa-semear.sh`, `scripts/contrato-plugin-codex.cjs` (emenda de 2026-12-11: a âncora binária do corpo da regua é re-medida porque a seção do atalho entra nela)
depende de: nenhuma
mutacao: n/a
  motivo: remover arquivo e mover texto não tem linha de comportamento a inverter; o que se falsifica é a ausência do comando e a presença do texto dele na skill, e a bateria da skill semear continua rodando
Como fazer:
- Os comandos não são só atalhos: o corpo vai de 8 a 81 linhas. Para não depender de julgamento sobre o que "já existe" na skill, o corpo inteiro de cada comando entra **literal** na skill, sem resumir e sem reescrever.
- Em cada `skills/<nome>/SKILL.md`:
  1. o `argument-hint` do comando entra no frontmatter da skill (entre os dois `---`), copiado literalmente, logo depois da linha `description:`;
  2. no fim do arquivo entra a seção `## Ao ser chamada por /rainforest-mind:<nome>`, com o corpo do comando (tudo depois do segundo `---` do frontmatter dele), linha a linha, com duas trocas só: a linha "Carregue `Skill(<nome>)` e aplique sobre `$ARGUMENTS`." (ou a variante com o mesmo começo "Carregue `Skill(") sai, porque a skill já está carregada; e todo `$ARGUMENTS` vira `o argumento recebido`.
- Final de linha: os `commands/*.md` e os `skills/*/SKILL.md` estão em CRLF no disco. Mantenha CRLF no arquivo inteiro da skill, inclusive nas linhas novas. Confira com `node scripts/conferir-encoding.cjs` (se ele aceitar caminho) ou com `file skills/<nome>/SKILL.md`, que tem de dizer `with CRLF line terminators`.
- Só depois o arquivo do comando é apagado (`git rm commands/<nome>.md`).
- Em `scripts/testa-semear.sh:169`, o comentário `# O commands/semear.md documenta '[vazio olha o projeto atual; ou o slug de` passa a `# O skills/semear/SKILL.md documenta no argument-hint '[vazio olha o projeto atual; ou o slug de`. A linha seguinte do comentário fica igual.
- Não mexa em `skills/vigiar/SKILL.md:10` nem em `scripts/testa-vigiar-checar.sh` (linhas 23 e 152): ali `commands/vigiar.md` é o arquivo de **outro** plugin (`whatsapp-mcp`), não este. A seção nova da skill `vigiar` traz o corpo do comando local, inclusive a instrução que chama `vigiar-checar.cjs`.
pronto quando: com o plugin como o Claude Code o lê (pastas `commands/` e `skills/` do repositório), os 7 nomes existem só como skill, cada skill tem o `argument-hint` que o comando tinha e nenhuma linha de instrução do comando se perdeu. Provado por:
- `bash -c 'for c in arqueologia brainstorm ponte regua semear setup vigiar; do test ! -e commands/$c.md || { echo "SOBROU $c"; exit 1; }; h=$(git show origin/main:commands/$c.md | tr -d "\r" | grep -m1 "^argument-hint" | sed "s/^argument-hint: \(.*\)$/argument-hint: \x27\1\x27/"); tr -d "\r" < skills/$c/SKILL.md | sed -n "2,/^---$/p" | grep -qxF "$h" || { echo "SEM HINT NO FRONTMATTER $c"; exit 1; }; grep -q "^## Ao ser chamada por /rainforest-mind:$c" skills/$c/SKILL.md || { echo "SEM SECAO $c"; exit 1; }; done; echo OK7'`, que devolve `OK7`;
- uma tabela, no relato, com cada linha não vazia do corpo de cada comando (de `git show origin/main:commands/<nome>.md`) e onde ela está agora na skill (`arquivo:linha`), ou o motivo de não entrar (só a frase de carregar a skill);
- Emenda de 2026-12-11 (fechar): o `argument-hint` copiado dos comandos começa com colchete e o YAML do frontmatter o lia como lista (a CI do PR #18 reprovou "skills Codex invalidas"). O valor vai entre aspas simples, com o texto igual; o laço acima compara com as aspas.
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
Como fazer: antes de editar, rode `claude plugin validate .` e cole a saída no relato (em 2026-12-10 ela trazia, na seção "Validating hooks", o único `✘`: `modules../mod.tsx: rainforest-mind.painelCompleto is not declared`). Depois acrescente `painelCompleto: boolean` logo abaixo de `painelOculto: boolean` em `types/index.d.ts`, com a mesma indentação e o mesmo final de linha. Nada mais.
pronto quando: com o manifesto real do plugin (`.claude-plugin/plugin.json`, `types/index.d.ts` e `hooks/mod.tsx`), o validador do Claude Code aceita o plugin. Provado por `claude plugin validate .`, que sai 0 sem a linha `✘`. Avisos (`⚠`) da descrição do marketplace e do nome `/pr` podem ficar: são anteriores e não reprovam.

### 4. Versão 2.27.2-e3 [tipo: configurar]
atende: D6
arquivos: `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `README.md`, `CHANGELOG.md`, `FORK.md`
depende de: 1, 2, 3
mutacao: n/a
  motivo: subir número de versão não tem comportamento a inverter; quem confere é o `conferir-versao`, um sensor que já existe
Como fazer:
- `version` passa a `2.27.2-e3` nos dois `plugin.json`, e o badge do README a `2.27.2--e3`.
- No CHANGELOG, uma seção `## 2.27.2-e3 — 2026-12-10 (fork rainforest-e)` acima da `2.27.2-e2`, do ponto de vista de quem usa: os 8 gates param de disparar em Read, Grep, Glob, Agent, Skill e MCP (0 processos em vez de 8 por chamada); os 7 atalhos saem e a skill de mesmo nome atende pelo mesmo `/rainforest-mind:<nome>`; o `claude plugin validate` volta a passar.
- No FORK.md, uma linha na tabela, depois da `2.27.2-e2`: `| 2.27.2-e3 | Gates com matcher (0 processos em Read, Grep, Glob, Agent, Skill e MCP); os 7 atalhos homônimos de skill saem; \`painelCompleto\` no contrato de tipos. | #? |`. O `#?` fica assim: quem troca pelo número é o estágio `fechar`, depois de abrir o PR.
- Não mexa em `scripts/conferir-versao.cjs` nem em `scripts/testa-conferir-versao.sh`: as versões `2.27.2-e1`/`-e2` ali são fixtures.
pronto quando: com o repositório e a `origin/main` reais, a versão declarada supera a publicada. Provado por `node scripts/conferir-versao.cjs`, que devolve `ok    versao 2.27.2-e3:` e `(origin/main: 2.27.2-e2)`, com exit 0.

### 5. Custo fixo dos gates antes e depois [tipo: pesquisar]
atende: D7, D1
arquivos: nenhum (o resultado vai para o relato e para fora do repositório; não se grava conteúdo de domínio no fork, D1)
depende de: 1
mutacao: n/a
  motivo: medição, sem código entregue
Como fazer:
- Pastas: a branch do fluxo é `feat/faxina-plugins-skills`, no worktree `C:/tools/rainforest-e-wt-faxina` (a tarefa 1 já integrada nela). A base é a `origin/main`: crie um worktree descartável com `git -C C:/tools/rainforest-e-wt-faxina worktree add --detach C:/Users/Erick/AppData/Local/Temp/claude/1a66eda537dcc48c/05aba3db-bca0-5890-a5d3-3c688d3a855e/scratchpad/base-medicao origin/main` e remova-o no fim com `git worktree remove`. O script e a saída bruta ficam no mesmo scratchpad (`.../scratchpad/medir-ganchos.cjs` e `.../scratchpad/medicao-ganchos.txt`).
- O script é Node. Para cada raiz (base e branch): lê `hooks/hooks.json`; seleciona os blocos de `PreToolUse` cujo `matcher` casa com a ferramenta pela regex `^(?:<matcher>)$`, ou que não têm `matcher`; para cada hook do bloco, troca `${CLAUDE_PLUGIN_ROOT}` pela raiz e roda o `command` com `child_process.spawnSync(cmd, {shell: true, input: <evento JSON>, env: {...process.env, RFM_ROOT: <tmp>, RFM_ESTADO_ROOT: <tmp>}, timeout: 10000})`; mede com `performance.now()` o tempo da cadeia inteira, hook após hook. Uma rodada de aquecimento é descartada; depois 20 rodadas. Saída e exit de cada hook não importam para a medição, mas o script conta quantos saíram com timeout e imprime.
- Para a base (`origin/main`) e para a branch do fluxo com a tarefa 1 integrada, leia o `hooks/hooks.json` e conte quantos comandos do `PreToolUse` e do `PostToolUse` casam com `Bash`, `PowerShell`, `Read`, `Grep`, `Edit`, `Write` e `Agent`. Use a mesma regra de casamento da tarefa 1, e conte bloco sem matcher como casa-tudo.
- Meça a latência da cadeia `PreToolUse` do rainforest para um `Bash` simples: para o evento real `{"hook_event_name":"PreToolUse","tool_name":"Bash","tool_input":{"command":"echo ok"},"cwd":"<raiz do worktree>","session_id":"medicao"}`, rode em série cada comando de hook que casa, trocando `${CLAUDE_PLUGIN_ROOT}` pela raiz do worktree. Repita 20 vezes, na base e na branch, e reporte média e mediana em ms. Faça o mesmo para `Read` (`{"tool_name":"Read","tool_input":{"file_path":"<raiz>/README.md"}}`).
- Nenhum hook pode escrever fora de uma pasta temporária: rode com `RFM_ROOT` e `RFM_ESTADO_ROOT` apontando para uma pasta temporária nova.
pronto quando: com o `hooks.json` real da base e da branch e o evento real do harness, a tabela de processos por ferramenta e as latências (média e mediana de 20 execuções, base e branch, Bash e Read) estão no relato, junto com o script usado e a saída bruta. Provado pela saída do script, colada no relato: `Read` na branch tem 0 processos dos 8 gates, e a latência de `Read` na branch é menor que a da base.

### 6. Baterias do diff, com as falhas aceitas da Issue #17 [tipo: teste]
atende: D2, D4, D8
arquivos: nenhum
depende de: 1, 2, 3, 4
prova-na-base: verde — roda baterias que já existem; a tarefa não entrega código, confere que nada do que era verde ficou vermelho
mutacao: n/a
  motivo: conferência de regressão, sem código entregue
Como fazer: no worktree `C:/tools/rainforest-e-wt-faxina`, com as tarefas 1 a 4 integradas, rode `node scripts/baterias-do-diff.cjs --base origin/main` e, para cada bateria listada, `bash scripts/varrer-baterias.sh --so <bateria> < /dev/null`, uma de cada vez (o disco é um só). Grave o exit e o resumo de cada uma.
pronto quando: com as baterias reais do repositório que o diff toca, toda bateria sai 0, menos as da Issue #17 que falham igual na base: `hooks/testa-gate-commit.cjs` (11 ok, 9 falhas) e `hooks/testa-gate-publicacao-destino.sh` (356 ok, 23 falhas), cada uma com os mesmos casos `FALHA` que na `origin/main`. Provado pela lista `exit bateria` colada no relato e, para cada vermelha, pelo `diff` entre as linhas `FALHA` da branch e as da base, que tem de sair vazio.
