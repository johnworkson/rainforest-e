# Gate de commit aceita as formas inertes que barrava, e a listagem perde o que não tem uso

## Objetivo
Cortar o maior atrito medido dos gates e encolher a listagem do rainforest, sem afrouxar nenhuma proteção. Vale para A e para C, porque as duas usam o mesmo fork. (Issue #19.)

## Decisões fechadas
- **D1 — A lista branca da linha do commit por heredoc (`LINHA0_HEREDOC`, `hooks/gate-mensagem-commit.cjs`) passa a aceitar três formas inertes que hoje barra** — porquê: medição de 2026-12-11 sobre os transcritos de 09/11 a 11/12. Dos 273 commits barrados com "heredoc não é resolvível", 105 já passariam hoje (lista branca nova, do merge de 09/12) e, com as três formas abaixo, 235 passam (86%). As três:
  - (a) mais caracteres no token literal: `_`, `@`, `+`, `,`, `~` e `%` (nomes de arquivo com `_`, `--format=%P`);
  - (b) token entre aspas duplas sem `$`, crase, `\` nem quebra de linha (`cd "C:/Projetos/x/.claude/worktrees/agent-a1"`, `git add "src/app/(app)/x.ts"`);
  - (c) antes do commit, segmentos só de leitura: `git rev-parse`, `git log`, `git status`, `git diff` e `git show`, e `git branch --show-current`. Emenda da revisão (12/12): nesses segmentos, opção só entra se estiver numa lista branca exata, tirada das leituras reais medidas (`-<n>`, `--format=…`, `--pretty=…`, `--oneline`, `--short`, `--porcelain`, `--show-toplevel`, `--abbrev-ref`, `--stat`, `--cached`, `--staged`, `--name-only`, `--name-status`, `--ignore-cr-at-eol`, `--`); argumento sem `-` na frente entra como palavra literal. Lista branca e não lista de proibidas, porque o git aceita abreviação de opção longa (`--outp=` vale `--output=`), e `--output` grava arquivo, `--ext-diff` e `--textconv` rodam programa.
  - Valor de flag do `git commit` continua palavra simples, sem aspas (`--author="Nome <e>"` e `--trailer="…"` seguem barrando, como na base).
  O resto da D4 de `2026-11-17-gates-sem-ruido` continua igual: commit na primeira linha, delimitador citado, nada depois do delimitador além de `&& git push`.
- **D2 — Modelo de ameaça (herdado da D4 de gates-sem-ruido) não muda** — porquê: o gate protege contra commit com mensagem fora do formato que ele não consegue ler. As três formas novas não expandem nada (sem `$`, crase, `\`, `;`, `|`, `<`, `>` fora de aspas), não leem o stdin, não gravam arquivo, não rodam programa e não alteram a mensagem (a revisão de 12/12 achou `--output`, `--ext-diff`, `--textconv`, `--author="…"` e `--trailer="…"` passando, e a emenda da D1 os barra); `git branch` só entra com `--show-current` (com nome, cria branch). Continuam barrando, como hoje: pipe, `$(...)`, `;`, redirecionamento, `sed`, `for`, `echo`, `test` e variável antes do `git` (os 38 restantes da medição).
- **D3 — Tirar da listagem do modelo, sem apagar, as skills e os comandos com zero uso em 31 dias** — porquê: decisão Q88. `disable-model-invocation: true` no frontmatter: o modelo deixa de ver e de chamar sozinho; quem quiser, chama por `/rainforest-mind:<nome>`. Skills: analisar, divergir, enxugar, modo-dev, montar-corpus, ponte, regua, semear. Comandos: conta, foco, saude, transferir. Ficam: setup (instalação), ideia e issue (as regras 6 e 13 mandam o modelo usá-los), feedback, as skills do fluxo e, por emenda da revisão de 12/12, `limpar` (o `fechar` manda invocá-la, `skills/fechar/SKILL.md:95`) e `glossario` (a regra 13 manda propor verbete por ela). Resíduo aceito: a regra 10 cita o bloco 4 do briefing "na skill `modo-dev`"; é referência ao texto, que o modelo lê pelo arquivo, e o uso medido da skill foi zero.
- **D4 — Os agentes documentador e resolvedor-de-build ficam** — porquê: agente definido em `agents/*.md` aparece para o modelo enquanto o arquivo existir; tirar só do manifesto não encolhe nada, e apagar gera conflito a cada merge do original. São 2 entradas curtas.
- **D5 — A prova da poda é a listagem real** — porquê: a promessa é menos itens e menos tokens por sessão. Uma sessão vazia (`claude -p`, isolada do settings do usuário, com o plugin carregado do worktree) mede skills listadas e tokens de entrada antes e depois.
- **D7 — O gate mede o repositório do `cd` da cadeia** — porquê: achado preexistente da revisão de 12/12. O gate media o `diff --cached` e resolvia o `-F <arquivo>` relativo no `cwd` do evento, e com `cd "<worktree>" && git commit …` (forma que a D1 passa a aceitar) a regra de corpo obrigatório olhava o repositório errado. O gate passa a usar o `cwd` efetivo do segmento do commit (`cwdPorSegmento`, de `hooks/lib/cwd-efetivo.cjs`, o mesmo do `gate-fechar-issue`). Quando o destino é incerto, mantém o `cwd` do evento (o comportamento de antes).
- **D6 — Versão `2.27.2-e4`** — porquê: mudança só do fork sobre a mesma base; o `conferir-versao` compara o `-eN`.

## Avaliado e descartado
- **Ler heredoc de forma genérica** (qualquer comando antes do commit). Descartado na D4 de gates-sem-ruido depois de três reprovações de segurança; a lista branca literal continua sendo o caminho.
- **Afrouxar o `gate-subagente-sem-gh` e o `gate-fechar-issue`** (47 e 66 bloqueios de forma). Comando encapsulado com variável não é legível antes de rodar; o gate barra por não conseguir provar que não há `gh` dentro. A saída é caminho literal, que é a regra dos briefings. Fica como está.
- **Apagar do fork as skills sem uso.** Gera conflito em todo merge do original (Q88).

## Fora de escopo
- Descrições de skill mais objetivas, medidas por teste de roteamento com o DeepSeek: fluxo seguinte (Q87).
- O `conferir-segredos` do tbc-governanca (82 bloqueios): é plugin de outro time; a sessão do comercial já abriu PR com exceção por caminho.

## Varredura
docs/rainforest/varredura/atrito-poda.txt — achou a Issue #19 (este conserto) e nenhuma branch ou PR sobre `TOKEN_LITERAL` ou `disable-model-invocation`. `conferir-fluxo.cjs deriva` em `hooks/gate-mensagem-commit.cjs`: D4 de `2026-11-17-gates-sem-ruido` e D3 de `zerar-issues-5`, intactas. A D4 virou a restrição deste design: a lista branca continua literal e só ganha formas inertes (D1, D2).

## Em aberto
