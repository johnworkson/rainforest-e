# Fork rainforest-e

Versão própria do [rainforest-mind](https://github.com/luisfmontes/rainforest-mind), mantida à parte. Nada daqui é enviado ao original. O remoto `upstream` serve só para **trazer** novidades de lá.

Instala como `rainforest-mind@rainforest-e`. Só o marketplace mudou de nome. O plugin continua `rainforest-mind`, para os agentes `rainforest-mind:*` e os gates seguirem iguais e o merge do original não virar conflito.

## O que este fork muda

| Versão | O que | PR |
|---|---|---|
| 2.3.0-e | Marketplace `rainforest-e`. Statusline, `/plugins-em-dia` e testes apontam para ele. | #1 |
| 2.3.1-e | `/painel` abre só com o **Deixado para depois**. Os outros quadros voltam com `/painel completo`. | #2 |
| 2.3.2-e | Barra acima do prompt escondida por padrão (`/painel mostrar` traz). `foco.cjs avanco` aceita data em negrito. `/feedback` abre Issue no fork. | #4 |
| 2.3.3-e | Memória do assunto no `Agent`: nada em auto mode, só do projeto da sessão; reenvio com o bloco não conta duas vezes no teto (Issue #11). | — |
| 2.27.2-e1 | Merge do original 2.27.2. A memória do assunto junta os dois lados: P1 e P2 do fork por cima da busca limpa e do teto de 2 do original. | — |
| 2.27.2-e2 | Catraca de mutação reconhece o placar do `pytest` (`1 failed, 4 passed in 2.31s`) como prova de que a bateria mediu: mutação legítima rápida não sai mais `pulada (suspeita de corte de shell)` (Issue #14). | #15 |
| 2.27.2-e3 | Gates com matcher (0 processos em Read, Grep, Glob, Agent, Skill e MCP); os 7 atalhos homônimos de skill saem; `painelCompleto` no contrato de tipos. | #18 |
| 2.27.2-e4 | Gate de commit por heredoc aceita `_`, caminho entre aspas e leituras do git antes do commit; push e flags do commit em lista branca; mede o repo do `cd`; 8 skills e 3 comandos sem uso saem da lista do modelo (6 evals delas em `evals/_desligadas/`). | #22 |

## Trazer novidades do original

```
git fetch upstream
git merge upstream/main        # num worktree, nunca na main direto
claude plugin test .           # a suíte do mod; as baterias node não pegam tudo
```

Versão do fork = versão do original + `-eN` (ex.: `2.27.2-e1`). Conflito em `plugin.json` ou no badge do README: fica a versão do original com `-e1`; mudança só do fork sobre a mesma base sobe o N (`-e2`, `-e3`…). No CHANGELOG, a seção do fork leva o sufixo no título (`## 2.27.2-e1`), nunca um número que o original já usou. O `conferir-versao` compara `major.minor.patch` e depois o N do `-eN` (como número): `2.27.2-e2` supera `2.27.2-e1`, e sem sufixo vale `-e0`. Conflito em `hooks/mod.tsx`: o painel enxuto é uma linha (`if (!(await read($, painelCompleto)))`) antes do `return` do pane, e a barra escondida é o `true` no `atom` do `painelOculto`. Conflito em `commands/feedback.md`: o repositório das Issues fica `johnworkson/rainforest-e`.

Depois do PR mergeado: `claude plugin marketplace update rainforest-e` e `claude plugin update rainforest-mind@rainforest-e`.

## Triagem das skills e comandos (2026-10-30)

| Decisão | Itens |
|---|---|
| **Manter (24)** | /arqueologia, /brainstorm, plano, executar, verificar, fechar, limpar, /foco, /ideia, /issue, /feedback, /saude, /setup, /semear, /regua, /transferir, /ponte, /vigiar, /painel, depurar, modo-dev, analisar, enxugar, montar-corpus |
| **Rever (2)** | divergir, revisar. Conversar antes de mudar, não remover. |
| **Tirar (0)** | nenhum |

## Pendente

- [ ] **Comando de pendências por projeto.** Uma tela só com tudo o que está pendente, separado por projeto, sem abrir um por um. As fontes de hoje estão espalhadas: `FOCO.md`, `ideias.jsonl`, estados de fluxo e o Deixado para depois do `/painel`. Referência de formato: o AnyType, onde o dono já guarda as coisas dele, e que tem MCP. A decidir no brainstorm: ler do AnyType, escrever nele ou só imitar o formato.
- [ ] **Rever `divergir` e `revisar`** (ver triagem).
- [ ] **Injeção de contexto a 86 B do teto** (8014 B no `/saude` de 2026-10-30). É o primeiro alvo de performance.
- [ ] **Filtro de sensibilidade na memória do assunto** (P3 da Issue #11). Não servir memória marcada como contendo nome de cliente ou pessoa. Falta desenho: marcação na gravação (`scripts/memoria.cjs`) ou lista de termos por projeto.
- [ ] **Memória do assunto para subagente em auto mode** (sobra da P1 da Issue #11). Hoje não sai nada. Caminho possível: `SubagentStart`, se o harness passar a mandar o prompt ou um id que case o agente com o despacho.
