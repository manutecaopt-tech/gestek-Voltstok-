# Boas Práticas de Performance

Guia de performance específico para este projeto (aplicação de página
única, sem framework, estado em `localStorage`, bibliotecas via CDN).
Objetivo: manter a aplicação rápida mesmo quando o número de clientes,
orçamentos, relatórios e movimentos de armazém crescer com o uso real.

## Re-renderização

- **Não reconstruir tabelas inteiras a cada tecla digitada.** Um
  `render*()` que percorre `state.X` inteiro e reescreve `innerHTML`
  deve ser chamado em `onchange`/`submit`, não em `oninput`, salvo
  quando o filtro é mesmo "em tempo real" — nesse caso, usa debounce
  (150–250ms) em vez de filtrar a cada carácter.
- **Evita `innerHTML +=` dentro de ciclos grandes.** Constrói a string
  completa (ou um array e `join('')`) e atribui `innerHTML` uma única
  vez no fim — reatribuir repetidamente força reflow a cada iteração.
- **`lucide.createIcons()`** só precisa de ser chamado depois de
  inserir HTML novo com atributos `data-lucide`; não o chames em
  excesso em funções que correm em loop.

## Chart.js

- **Destrói sempre a instância anterior** antes de criar uma nova no
  mesmo `<canvas>`:
  ```js
  if (chartInstanceN) chartInstanceN.destroy();
  chartInstanceN = new Chart(ctx, { ... });
  ```
  Não fazer isto acumula listeners e contextos WebGL/Canvas2D a cada
  vez que o dashboard é redesenhado, degradando a app com o tempo de
  uso (memory leak clássico de SPA com Chart.js).
- Evita recriar gráficos que não mudaram só porque `renderAllViews()`
  foi chamado — idealmente, separar `renderDashboardKPIs()` (rápido,
  sempre) de `renderDashboardCharts()` (mais caro, só quando o
  separador do dashboard está visível).

## Estado e localStorage

- `state` é a única fonte de verdade — nunca manter uma cópia
  "de apresentação" de uma lista que possa dessincronizar do `state`
  real (causa de bugs subtis onde o ecrã mostra algo que já não existe
  nos dados).
- `saveState()` serializa o `state` inteiro para JSON a cada escrita.
  Para o volume de dados típico de uma PME isto é aceitável, mas
  **evita chamar `saveState()` dentro de um loop** — acumula as
  alterações em memória e chama `saveState()` uma vez no fim da
  operação (ex.: uma importação de Excel com centenas de linhas deve
  dar um único `saveState()` final, não um por linha).
- Ao crescer o volume de dados (centenas de orçamentos, milhares de
  movimentos de stock), considerar paginar as tabelas em vez de
  renderizar sempre a lista completa — não é necessário já, mas é o
  próximo limite óbvio de performance deste modelo.

## Imagens e ficheiros

- Fotos de fatura/assinatura capturadas por webcam ou scanner devem
  ser guardadas como JPEG comprimido (qualidade ~0.7, já usado no
  código existente para a câmara), nunca PNG sem compressão — o
  `localStorage` tem um limite baixo (tipicamente 5–10 MB por
  origem) e imagens grandes esgotam-no rapidamente.
- Não guardar o `dataURL` de imagens em campos que são incluídos em
  exports Excel/CSV genéricos — mantém esses campos fora das funções
  de exportação tabular para não gerar ficheiros enormes.

## Impressão e PDF

- As folhas de impressão (orçamento, folha de obra, folha de cálculo)
  usam CSS `@media print` com a técnica `body:has(#modal-x:not(.hidden))`.
  Ao adicionar uma nova folha imprimível, segue o mesmo padrão em vez
  de gerar o PDF inteiramente via `jsPDF` desenhado manualmente —
  é mais barato de manter e mais rápido de renderizar.

## Ao fazer code splitting (ver `docs/CODE_SPLITTING.md`)

A separação em módulos não deve, por si só, adicionar overhead de
carregamento: o build final continua a gerar um único ficheiro HTML
com um único `<script>` concatenado — não introduzir `<script src=...>`
múltiplos nem `import()` dinâmico nesta fase, isso obrigaria a servir
por HTTP e quebraria o caso de uso de abrir o ficheiro diretamente.
