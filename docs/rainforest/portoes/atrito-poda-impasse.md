# Impasse: atrito-poda, teto de 3 reprovações (12/12/2026)

## Onde está
A entrega principal funciona e foi medida:
- O gate de commit por heredoc passa 239 dos 270 commits que barrava (antes, 109).
- 8 skills e 3 comandos sem uso saem da lista do modelo, que cai de 29 para 18 nomes, com cerca de 1.000 tokens a menos por sessão.
- A suíte completa deu 316 verdes e 6 vermelhas, todas da Issue #17 e iguais na `main`.

## O que a terceira revisão pediu (branch em 349716d)
1. Seis evals de gatilho (`evals/gatilho-divergir-vs-brainstorm-pos1/2`, `gatilho-enxugar-vs-revisar-pos1/2`, `gatilho-revisar-vs-enxugar-verificar-neg1`, `gatilho-arqueologia-vs-analisar-neg1`) exigem chamar `divergir`, `enxugar` ou `analisar`, que a poda tirou do modelo. É defeito do diff.
2. `git push` com opção sem aspas (`--receive-pack=…`, `--exec=…`) e `git commit --trailer=x` ou `--squash=x` passam no gate. Isso já era assim na `main`, mas a D2 e o CHANGELOG prometem que opção que roda programa ou que muda a mensagem barra.
3. O `cd` depois de uma leitura (`git status && cd x && git commit`) é tratado como incerto, e o gate mede o `cwd` do evento. É o mesmo comportamento da `main`, só menos preciso que a D7 pretendia.
4. Itens de texto: plano defasado (273/235, 4 comandos, 12 arquivos) e uma linha em branco no fim da varredura.

## Opções
- **Liberar a 4ª rodada com este escopo (recomendado):**
  - tirar as 6 evals do conjunto ativo, com nota de que dependem de skill desligada;
  - argumentos do `git push` sem `-` na frente, exceto `-u`, `--set-upstream`, `--force-with-lease` e `-q`;
  - valor de flag do commit sem `--trailer` e `--squash`/`--fixup`;
  - `cd` condicional só quando há `;` ou quebra de linha entre ele e o commit;
  - textos corrigidos.
  São 2 arquivos de código e os textos.
- Liberar só os itens 1 e 4 e registrar o 2 e o 3 como resíduo preexistente aceito no design, corrigindo a promessa do CHANGELOG. É menor, mas deixa o push e o trailer como estão na `main`.
- Encerrar sem PR: o atrito do heredoc continua na `main`.
