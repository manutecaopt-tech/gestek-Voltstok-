# AGENTS.md

Guia curto para qualquer agente de IA (Claude, Cursor, Aider, Copilot
Workspace, etc.) que edite este repositório. Para o contexto completo
do projeto, convenções de código e o plano de refatorização, lê
**`CLAUDE.md`** — este ficheiro resume apenas o essencial para quem só
lê `AGENTS.md`.

## Resumo do projeto

- `GESTek-VoltStock.html` — aplicação completa de página única (sem
  build step), HTML+CSS+JS embutidos. É a fonte de verdade.
- `electron-app/` — projeto Electron que embrulha o mesmo HTML numa
  app instalável do Windows. O `electron-app/index.html` deve ser
  mantido igual ao `GESTek-VoltStock.html` da raiz.
- `docs/` — guias de refatorização (`CODE_SPLITTING.md`) e performance
  (`PERFORMANCE.md`).

## Antes de editar

- Lê `CLAUDE.md` por inteiro — tem as regras específicas deste código
  (padrão CRUD, sistema de password de eliminação, onde ligar um
  separador novo a `renderAllViews()`, etc.).
- Não dupliques `id`s de HTML nem declarações de `function` — ver
  `CLAUDE.md` para o motivo (já causou um bug real neste projeto).

## Antes de terminares uma alteração

Corre a validação estática descrita em `CLAUDE.md` (deteta ids/funções
duplicadas, desequilíbrio de `<div>`, e erros de sintaxe JS). Não dês a
tarefa como concluída se essa validação falhar.

## Ao propor mudanças maiores

Prefere mudanças pequenas e incrementais com commits claros. Para
qualquer funcionalidade nova e substancial, considera o plano de
`docs/CODE_SPLITTING.md` em vez de apenas aumentar o `<script>` único.
Abre Pull Request em vez de empurrar diretamente para `main` sempre
que a alteração for maior do que uma correção pontual.
