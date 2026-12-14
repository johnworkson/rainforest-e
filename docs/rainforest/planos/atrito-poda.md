# Plano: gate de commit aceita as formas inertes, e a listagem perde o que não tem uso

Design: docs/rainforest/design/atrito-poda.md

## O que não pode quebrar
- Todos os casos que a `hooks/testa-gate-mensagem-commit.sh` hoje espera BARRAR continuam barrando (heredoc sem aspas, here-string, pipe, heredoc antes do commit, `;`, outro stdin, `$(...)`, dois heredocs, descritor, continuação). A D4 de `2026-11-17-gates-sem-ruido` não afrouxa.
- As skills e os comandos desligados continuam existindo e funcionando por `/rainforest-mind:<nome>`; nenhum arquivo é apagado.
- O contrato do plugin Codex (`scripts/contrato-plugin-codex.cjs`) segue passando: o frontmatter continua YAML válido e o corpo das skills ancoradas (fechar, modo-dev, montar-corpus, regua) não muda.

## Tarefas

### 1. Lista branca do commit por heredoc aceita as três formas inertes [tipo: implementar]
atende: D1, D2, D7
arquivos: `hooks/gate-mensagem-commit.cjs`, `hooks/testa-gate-mensagem-commit.sh`
depende de: nenhuma
busca:
- repo | grep -n LINHA0_HEREDOC hooks/*.cjs | só o gate-mensagem-commit.cjs (linhas 215-223) define a lista branca
- catalogo | pulado: troca de uma regex dentro de um gate existente
desfecho: estender
prova: `node -e "const r=require('child_process').spawnSync(process.execPath,['hooks/gate-mensagem-commit.cjs'],{input:JSON.stringify({tool_name:'Bash',tool_input:{command:'cd \"C:/x/agent-a1\" && git add a && git commit -q -F - <<\'EOF\'\nAssunto de teste sem ponto\n\nCorpo que explica o porque.\nEOF'},cwd:process.cwd()})});process.exit(r.status)"`
mutacao:
  arquivo: `hooks/gate-mensagem-commit.cjs`
  de: `const PALAVRA_LITERAL = "(?:" + PALAVRA_SIMPLES + "|" + PALAVRA_ASPAS + ")";`
  para: `const PALAVRA_LITERAL = "(?:" + PALAVRA_SIMPLES + ")";`
  bateria: `bash hooks/testa-gate-mensagem-commit.sh`
  fixture: `hooks/testa-gate-mensagem-commit.sh, seção "atrito-poda D1: formas inertes antes do commit por heredoc", caso "cd entre aspas"`
Como fazer:
- Em `hooks/gate-mensagem-commit.cjs` (linhas 215-223), troque a constante e a regex assim, mantendo o comentário de origem e acrescentando a referência a `atrito-poda D1`:
  - `const PALAVRA_SIMPLES = "[A-Za-z0-9_.@+,~%/:=-]+";` (o `_` já era aceito; entram `@`, `+`, `,`, `~` e `%`). Medição atualizada na rodada 3: 270 commits barrados, 239 passam (antes, 109).
  - `const PALAVRA_ASPAS` = token entre aspas duplas cujo conteúdo não tem `"`, `$`, crase, `\` nem quebra de linha (em regex: `"[^"$` + crase + `\\\n]*"`).
  - `const PALAVRA_LITERAL = "(?:" + PALAVRA_SIMPLES + "|" + PALAVRA_ASPAS + ")";` exatamente assim, numa linha só (é a linha da mutação).
  - Segmentos aceitos antes do commit, cada um seguido de ` && `: `cd PALAVRA`, `git add PALAVRA( PALAVRA)*`, `git (rev-parse|log|status|diff|show)( PALAVRA)*` e exatamente `git branch --show-current`.
  - O resto de `LINHA0_HEREDOC` (o `git commit` com flags, `-F - <<'DELIM'`, e o `&& git push` opcional no fim) fica como está, usando a nova `PALAVRA_LITERAL`; o nome `TOKEN_LITERAL` some do arquivo (o gancho de segredos do tbc-governanca lê `TOKEN... = "..."` como credencial).
- Na `hooks/testa-gate-mensagem-commit.sh`, depois da seção "gates-sem-ruido D4", uma seção nova `echo "== atrito-poda D1: formas inertes antes do commit por heredoc =="`, no mesmo molde (`gate` e `gate_contendo` com `payload "$R1" Bash $'...'`), com assunto e corpo válidos no heredoc:
  - passam (exit 0): "git add com _ no nome do arquivo" (`git add app/servico_saldos.py tests/test_servico_saldos.py && git commit -q -F - <<'EOF'`); "cd entre aspas" (`cd "C:/Projetos/x/.claude/worktrees/agent-a1" && git add a && git commit -q -F - <<'EOF'`); "git add com caminho entre aspas e parênteses" (`git add "src/app/(app)/x.ts" && git commit -F - <<'EOF'`); "leituras do git antes do commit" (`git rev-parse --show-toplevel && git log --format=%P -1 HEAD && git status --short && git add a && git commit -q -F - <<'EOF'`); "git branch --show-current antes do commit".
  - barram (exit 2, "use -F <arquivo>"): "git branch com nome antes do commit" (`git branch novo && git commit -F - <<'EOF'`); "cd com variável entre aspas" (`cd "$X" && git commit -F - <<'EOF'`); "aspas com crase" (`` cd "`pwd`" && git commit -F - <<'EOF' ``); "git status com pipe" (`git status --short | head && git commit -F - <<'EOF'`); "git log com redirecionamento" (`git log -1 > f && git commit -F - <<'EOF'`); "variável antes do git" (`X=1 git commit -F - <<'EOF'`).
Emenda da revisão (12/12, rodada 2), no mesmo arquivo:
- Segmento de leitura (`git rev-parse|log|status|diff|show`): cada palavra que começa com `-` só passa se casar exatamente com a lista branca da D1(c) (`-[0-9]+`, `--format=PALAVRA_LITERAL`, `--pretty=PALAVRA_LITERAL`, `--oneline`, `--short`, `--porcelain`, `--porcelain=v[12]`, `--show-toplevel`, `--abbrev-ref`, `--stat`, `--cached`, `--staged`, `--name-only`, `--name-status`, `--ignore-cr-at-eol`, `--`); palavra sem `-` na frente é `PALAVRA_LITERAL`. Uma constante própria para essa lista, com comentário apontando a D1(c).
- Valor de flag do `git commit` (`-x=VALOR`) volta a `PALAVRA_SIMPLES` (sem aspas).
- D7: o `cwd` do `diff --cached --numstat` e do `-F <arquivo>` relativo passa a ser o efetivo do segmento do commit, por `cwdPorSegmento` de `hooks/lib/cwd-efetivo.cjs` (veja como o `gate-fechar-issue.cjs` a usa); incerto mantém `ev.cwd`.
- Casos novos na mesma seção da bateria: barram (exit 2) `git log --output=x`, `git diff --outp=x` (abreviação), `git diff --ext-diff`, `git show --textconv`, `git commit --author="Nome <a@b.c>" -F - <<'EOF'`, `git commit --trailer="Co: x" -F - <<'EOF'` e `cd "a\" && git commit -F - <<'EOF'` (contrabarra dentro das aspas); passam (exit 0) `git log --oneline -1`, `git status --porcelain` e `git diff --cached --stat` antes do commit. D7: um caso com `cwd` num repositório vazio e `cd "<repo temporário com 5 arquivos e 300 linhas staged>" && git commit -q -F - <<'EOF'` com assunto válido e SEM corpo, que deve sair 2 ("corpo e obrigatorio").
Emenda da 4ª rodada (14/12, liberada pelo Erick na Q96), no mesmo arquivo:
- Argumentos do `&& git push` no fim: palavra sem `-` na frente, ou exatamente `-u`, `--set-upstream`, `--force-with-lease` ou `-q` (constante própria, com comentário citando atrito-poda D2). `--receive-pack=…`, `--exec=…`, `-o x`, `--force` e qualquer outra opção barram, com ou sem aspas. Refspec com `+` (`origin +main`, push forçado) também barra.
- Flags do `git commit` antes do `-F -`: `--trailer`, `--squash`, `--fixup`, `--template`, `--cleanup` e `--amend` barram (mudam ou deixam de checar a mensagem); `--no-verify` também barra (pular ganchos é proibido pelo usuário); `-q`, `--quiet`, `-s`/`--signoff`, `-a`/`--all`, `--allow-empty` e `--author=PALAVRA_SIMPLES` passam.
- D7, `cdCondicionalAntes`: o `cd` só é condicional quando entre ele e o commit há `;` ou quebra de linha (se o commit vem por `&&` depois do `cd`, só roda se o `cd` deu certo, então o `cd` é efetivo). `git status && cd "x" && git commit …` volta a medir o repositório de `x`.
- Casos na bateria: barram `&& git push --receive-pack=touch origin`, `&& git push origin --exec=calc`, `&& git push -o x origin`, `&& git push origin +main`, `git commit --trailer=Co:x -F -`, `git commit --squash=HEAD -F -`, `git commit --fixup=HEAD -F -`; passam `&& git push -u origin fix/x`, `&& git push --force-with-lease origin fix/x`, `git status && cd "<repo vazio>" && git commit -m x` com cwd no repo cheio (exit 0, mede o repo vazio) e o mesmo com `git rev-parse --show-toplevel && cd … && git commit -F - <<'EOF'`.

Emenda da revisão (12/12, rodada 3), no mesmo arquivo:
- Palavra entre aspas não pode começar com `-` em lugar nenhum da lista branca (`cd`, `git add`, leitura, `git push`): a constante `PALAVRA_ASPAS` passa a ter o `(?!-)` logo depois da aspa (e `PALAVRA_ASPAS_SEM_OPCAO` deixa de ser necessária). Motivo: `git push origin "--receive-pack=touch x"` passava e o git executa o programa.
- D7: `cd` que só roda sob condição não é efetivo. Se o segmento `cd`/`pushd`/`Set-Location`/`Push-Location` vem depois de `&&` ou `||` que o liga a um comando que não é `cd`, o destino é incerto e o gate usa o `cwd` do evento (como na base).
- Casos novos na bateria: barram (exit 2) `git push origin "--receive-pack=touch x"` e `git add "--chmod=+x" a` antes/depois do commit por heredoc; com `cwd` num repositório com 300 linhas em stage e sem corpo, barram `test -d /nx && cd "<repo vazio>"; git commit -m x`, `true || cd "<repo vazio>"; git commit -m x` e `cd "/nao/existe"; git commit -m x` (destino incerto mantém o cwd do evento); `-F <arquivo>` relativo sob `cd "<repo>"` lê o arquivo do repositório do `cd` (com mensagem ruim lá e boa no cwd do evento, barra).
pronto quando: com o payload real que o harness manda para o PreToolUse do Bash, os 5 comandos legítimos da seção nova passam e os 6 contornos barram, os casos da emenda saem como listado, e todos os casos antigos da bateria seguem iguais. Provado por `bash hooks/testa-gate-mensagem-commit.sh` com exit 0 e zero linhas `FALHA`, e pela catraca de mutação acima ficando vermelha no caso "cd entre aspas".

### 2. Desligar da listagem as skills e os comandos sem uso [tipo: configurar]
atende: D3, D4
arquivos: `evals/**` (emenda da 4ª rodada), `skills/analisar/SKILL.md`, `skills/divergir/SKILL.md`, `skills/enxugar/SKILL.md`, `skills/glossario/SKILL.md`, `skills/limpar/SKILL.md`, `scripts/testa-plugin-codex.sh`, `skills/modo-dev/SKILL.md`, `skills/montar-corpus/SKILL.md`, `skills/ponte/SKILL.md`, `skills/regua/SKILL.md`, `skills/semear/SKILL.md`, `commands/conta.md`, `commands/foco.md`, `commands/saude.md`, `commands/transferir.md`, `scripts/contrato-plugin-codex.cjs` (emenda de 2026-12-12: o contrato Codex exigia `disable-model-invocation: false` em toda skill; passa a aceitar a marca só na lista declarada `SKILLS_FORA_DO_MODELO`)
depende de: nenhuma
mutacao:
  arquivo: `scripts/contrato-plugin-codex.cjs`
  de: `!SKILLS_FORA_DO_MODELO.has(campos.name)`
  para: `false`
  bateria: `bash scripts/testa-plugin-codex.sh`
  fixture: `scripts/testa-plugin-codex.sh, marcador do caso negativo "skill fora da lista com a marca reprova"`
Emenda da 4ª rodada (14/12): as 6 evals que exigem chamar `divergir`, `enxugar` ou `analisar` (`evals/gatilho-divergir-vs-brainstorm-pos1`, `-pos2`, `evals/gatilho-enxugar-vs-revisar-pos1`, `-pos2`, `evals/gatilho-revisar-vs-enxugar-verificar-neg1`, `evals/gatilho-arqueologia-vs-analisar-neg1`) saem do conjunto ativo: movidas para `evals/_desligadas/`, que o `eval-gatilho.sh` não varre (ele lê `evals/*/case.yaml`), com um `evals/_desligadas/README.md` dizendo por quê e como voltar; `evals/README.md` ganha uma linha apontando para lá. Arquivos: `evals/**`. Emenda da revisão (12/12, rodada 3): `commands/foco.md` perde a linha também (o `setup` manda o modelo rodar `/foco`); ficam 8 skills e 3 comandos. Emenda da revisão (12/12, rodada 2): `limpar` e `glossario` perdem a linha `disable-model-invocation: true` e saem de `SKILLS_FORA_DO_MODELO` (ficam 8 skills e 4 comandos, D3). A `testa-plugin-codex.sh` ganha um caso negativo: uma skill fora da lista com `disable-model-invocation: true` faz o contrato reprovar com `disable-model-invocation deve ser false` (por fixture temporária fora do repo, ou por um modo do próprio contrato que valide um frontmatter dado; sem tocar o corpo das skills ancoradas), e o marcador `ok frontmatter negativo: skill fora da lista com a marca reprova` entra na lista de marcadores do wrapper.
Como fazer: em cada um dos 14 arquivos, acrescente a linha `disable-model-invocation: true` no frontmatter, logo depois da linha `description:` (ou do fim da description, se ela for multilinha), com o mesmo final de linha do arquivo. Não mexa em mais nada (o corpo de `regua`, `modo-dev` e `montar-corpus` tem âncora binária no contrato do Codex). Os agentes `documentador` e `resolvedor-de-build` ficam como estão (D4).
pronto quando (rodada 2): os 12 arquivos (8 skills, 4 comandos) têm a linha e `limpar`/`glossario` não têm; `bash scripts/testa-plugin-codex.sh` sai 0 com o marcador do caso negativo, e a catraca acima fica vermelha. Rodada 1, para registro: com o plugin como o Claude Code o lê, os 14 arquivos têm a linha no frontmatter, o frontmatter continua YAML válido e o contrato do Codex passa. Provado por `grep -c "^disable-model-invocation: true" skills/{analisar,divergir,enxugar,glossario,limpar,modo-dev,montar-corpus,ponte,regua,semear}/SKILL.md commands/{conta,foco,saude,transferir}.md` (14 linhas com `:1`), por `node scripts/contrato-plugin-codex.cjs` com exit 0 e por `claude plugin validate .` sem `✘`.

### 3. A listagem real antes e depois [tipo: pesquisar]
atende: D5
arquivos: nenhum
depende de: 2
mutacao: n/a
  motivo: medição
Como fazer: sessão vazia `claude -p "Responda apenas: OK"` com `--setting-sources project,local`, `--settings` só com os plugins de terceiros e `--plugin-dir` no rainforest, saída `stream-json`, lida pelo `ler_sonda.py` de `C:/Projetos/plugins-abc`. "Antes" = o rainforest instalado 2.27.2-e3 (cache); "depois" = este worktree com a tarefa 2 integrada.
pronto quando (emenda da revisão, 12/12): com as duas sessões reais, os tokens de entrada da sessão "depois" ficam abaixo dos da "antes" (prova principal, determinística) e, numa segunda sessão de cada lado que pede ao modelo para copiar os nomes `rainforest-mind:` da lista de skills que recebeu, os 11 nomes desligados (emenda da rodada 3: o `foco` voltou) aparecem na "antes" e não aparecem na "depois" (apoio); como os tokens variam entre execuções, a comparação é de medidas em sequência, duas de cada lado. A lista `skills` do init não serve de prova: ela traz também o que só é invocável por `/`. Os arquivos das sessões ficam em `C:/Projetos/plugins-abc/sondas/atrito-poda-*` (fora do fork). Provado pela saída do `ler_sonda.py` sobre esses arquivos e por um `grep` dos 12 nomes nas listas copiadas.

### 4. Versão 2.27.2-e4 [tipo: configurar]
atende: D6
arquivos: `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `README.md`, `CHANGELOG.md`, `FORK.md`
depende de: 1, 2
mutacao: n/a
  motivo: número de versão; quem confere é o conferir-versao
Como fazer: `version` `2.27.2-e4` nos dois `plugin.json` e badge `2.27.2--e4` no README; seção `## 2.27.2-e4 — 2026-12-12 (fork rainforest-e)` no CHANGELOG, do ponto de vista de quem usa (o gate de commit aceita nome com `_`, caminho entre aspas e leituras do git antes do commit por heredoc — dos 273 commits barrados em um mês, 235 passariam; 8 skills e 4 comandos sem uso saem da lista do modelo e continuam por `/nome`; os números da listagem vêm da medição da tarefa 3, sem afirmação sobre o Codex além do que o contrato faz); linha na tabela do FORK.md com `#?`, depois da linha da `2.27.2-e3` (emenda da revisão, 12/12).
pronto quando: com a `origin/main` real, `node scripts/conferir-versao.cjs` devolve `ok    versao 2.27.2-e4` e `(origin/main: 2.27.2-e3)`, exit 0.
