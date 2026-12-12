# Plano: gate de commit aceita as formas inertes, e a listagem perde o que não tem uso

Design: docs/rainforest/design/atrito-poda.md

## O que não pode quebrar
- Todos os casos que a `hooks/testa-gate-mensagem-commit.sh` hoje espera BARRAR continuam barrando (heredoc sem aspas, here-string, pipe, heredoc antes do commit, `;`, outro stdin, `$(...)`, dois heredocs, descritor, continuação). A D4 de `2026-11-17-gates-sem-ruido` não afrouxa.
- As skills e os comandos desligados continuam existindo e funcionando por `/rainforest-mind:<nome>`; nenhum arquivo é apagado.
- O contrato do plugin Codex (`scripts/contrato-plugin-codex.cjs`) segue passando: o frontmatter continua YAML válido e o corpo das skills ancoradas (fechar, modo-dev, montar-corpus, regua) não muda.

## Tarefas

### 1. Lista branca do commit por heredoc aceita as três formas inertes [tipo: implementar]
atende: D1, D2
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
  - `const PALAVRA_SIMPLES = "[A-Za-z0-9_.@+,~%/:=-]+";` (o `_` já era aceito; entram `@`, `+`, `,`, `~` e `%`).
  - `const PALAVRA_ASPAS` = token entre aspas duplas cujo conteúdo não tem `"`, `$`, crase, `\` nem quebra de linha (em regex: `"[^"$` + crase + `\\\n]*"`).
  - `const PALAVRA_LITERAL = "(?:" + PALAVRA_SIMPLES + "|" + PALAVRA_ASPAS + ")";` exatamente assim, numa linha só (é a linha da mutação).
  - Segmentos aceitos antes do commit, cada um seguido de ` && `: `cd PALAVRA`, `git add PALAVRA( PALAVRA)*`, `git (rev-parse|log|status|diff|show)( PALAVRA)*` e exatamente `git branch --show-current`.
  - O resto de `LINHA0_HEREDOC` (o `git commit` com flags, `-F - <<'DELIM'`, e o `&& git push` opcional no fim) fica como está, usando a nova `PALAVRA_LITERAL`; o nome `TOKEN_LITERAL` some do arquivo (o gancho de segredos do tbc-governanca lê `TOKEN... = "..."` como credencial).
- Na `hooks/testa-gate-mensagem-commit.sh`, depois da seção "gates-sem-ruido D4", uma seção nova `echo "== atrito-poda D1: formas inertes antes do commit por heredoc =="`, no mesmo molde (`gate` e `gate_contendo` com `payload "$R1" Bash $'...'`), com assunto e corpo válidos no heredoc:
  - passam (exit 0): "git add com _ no nome do arquivo" (`git add app/servico_saldos.py tests/test_servico_saldos.py && git commit -q -F - <<'EOF'`); "cd entre aspas" (`cd "C:/Projetos/x/.claude/worktrees/agent-a1" && git add a && git commit -q -F - <<'EOF'`); "git add com caminho entre aspas e parênteses" (`git add "src/app/(app)/x.ts" && git commit -F - <<'EOF'`); "leituras do git antes do commit" (`git rev-parse --show-toplevel && git log --format=%P -1 HEAD && git status --short && git add a && git commit -q -F - <<'EOF'`); "git branch --show-current antes do commit".
  - barram (exit 2, "use -F <arquivo>"): "git branch com nome antes do commit" (`git branch novo && git commit -F - <<'EOF'`); "cd com variável entre aspas" (`cd "$X" && git commit -F - <<'EOF'`); "aspas com crase" (`` cd "`pwd`" && git commit -F - <<'EOF' ``); "git status com pipe" (`git status --short | head && git commit -F - <<'EOF'`); "git log com redirecionamento" (`git log -1 > f && git commit -F - <<'EOF'`); "variável antes do git" (`X=1 git commit -F - <<'EOF'`).
pronto quando: com o payload real que o harness manda para o PreToolUse do Bash, os 5 comandos legítimos da seção nova passam e os 6 contornos barram, e todos os casos antigos da bateria seguem iguais. Provado por `bash hooks/testa-gate-mensagem-commit.sh` com exit 0 e zero linhas `FALHA`, e pela catraca de mutação acima ficando vermelha no caso "cd entre aspas".

### 2. Desligar da listagem as skills e os comandos sem uso [tipo: configurar]
atende: D3, D4
arquivos: `skills/analisar/SKILL.md`, `skills/divergir/SKILL.md`, `skills/enxugar/SKILL.md`, `skills/glossario/SKILL.md`, `skills/limpar/SKILL.md`, `skills/modo-dev/SKILL.md`, `skills/montar-corpus/SKILL.md`, `skills/ponte/SKILL.md`, `skills/regua/SKILL.md`, `skills/semear/SKILL.md`, `commands/conta.md`, `commands/foco.md`, `commands/saude.md`, `commands/transferir.md`, `scripts/contrato-plugin-codex.cjs` (emenda de 2026-12-12: o contrato Codex exigia `disable-model-invocation: false` em toda skill; passa a aceitar a marca só na lista declarada `SKILLS_FORA_DO_MODELO`)
depende de: nenhuma
mutacao: n/a
  motivo: uma linha de frontmatter por arquivo; a prova é a listagem real medida na tarefa 3 e o contrato do Codex
Como fazer: em cada um dos 14 arquivos, acrescente a linha `disable-model-invocation: true` no frontmatter, logo depois da linha `description:` (ou do fim da description, se ela for multilinha), com o mesmo final de linha do arquivo. Não mexa em mais nada (o corpo de `regua`, `modo-dev` e `montar-corpus` tem âncora binária no contrato do Codex). Os agentes `documentador` e `resolvedor-de-build` ficam como estão (D4).
pronto quando: com o plugin como o Claude Code o lê, os 14 arquivos têm a linha no frontmatter, o frontmatter continua YAML válido e o contrato do Codex passa. Provado por `grep -c "^disable-model-invocation: true" skills/{analisar,divergir,enxugar,glossario,limpar,modo-dev,montar-corpus,ponte,regua,semear}/SKILL.md commands/{conta,foco,saude,transferir}.md` (14 linhas com `:1`), por `node scripts/contrato-plugin-codex.cjs` com exit 0 e por `claude plugin validate .` sem `✘`.

### 3. A listagem real antes e depois [tipo: pesquisar]
atende: D5
arquivos: nenhum
depende de: 2
mutacao: n/a
  motivo: medição
Como fazer: sessão vazia `claude -p "Responda apenas: OK"` com `--setting-sources project,local`, `--settings` só com os plugins de terceiros e `--plugin-dir` no rainforest, saída `stream-json`, lida pelo `ler_sonda.py` de `C:/Projetos/plugins-abc`. "Antes" = o rainforest instalado 2.27.2-e3 (cache); "depois" = este worktree com a tarefa 2 integrada.
pronto quando: com as duas sessões reais, o relatório mostra skills listadas, comandos `/` e tokens de entrada antes e depois, e as 10 skills desligadas não aparecem na lista `skills` do init da sessão "depois". Provado pela saída do `ler_sonda.py` e por um `grep` dos 10 nomes no init.

### 4. Versão 2.27.2-e4 [tipo: configurar]
atende: D6
arquivos: `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `README.md`, `CHANGELOG.md`, `FORK.md`
depende de: 1, 2
mutacao: n/a
  motivo: número de versão; quem confere é o conferir-versao
Como fazer: `version` `2.27.2-e4` nos dois `plugin.json` e badge `2.27.2--e4` no README; seção `## 2.27.2-e4 — 2026-12-12 (fork rainforest-e)` no CHANGELOG, do ponto de vista de quem usa (o gate de commit aceita nome com `_`, caminho entre aspas e leituras do git antes do commit por heredoc — dos 273 commits barrados em um mês, 235 passariam; 10 skills e 4 comandos sem uso saem da lista do modelo e continuam por `/nome`); linha na tabela do FORK.md com `#?`.
pronto quando: com a `origin/main` real, `node scripts/conferir-versao.cjs` devolve `ok    versao 2.27.2-e4` e `(origin/main: 2.27.2-e3)`, exit 0.
