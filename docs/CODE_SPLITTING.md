# Plano de Code Splitting

Este documento descreve como ir separando `GESTek-VoltStock.html` em
módulos geríveis, sem perder a capacidade de abrir a aplicação como um
único ficheiro (requisito de produto). Destina-se tanto a
desenvolvedores humanos como a assistentes de IA que continuem o
desenvolvimento.

## Porquê fazer isto

O ficheiro único já tem mais de 500 KB e centenas de funções globais
num só `<script>`. Isto já causou pelo menos um bug real (duas funções
`openModal`/`closeModal` declaradas em pontos diferentes do mesmo
ficheiro, a segunda a sobrepor-se silenciosamente à primeira). À medida
que mais módulos são adicionados (Relatórios, Frota, Armazém
multi-localização, etc.), o risco de colisões de nomes, de "código
morto" esquecido, e de dificuldade em localizar uma função sobe.

## O que NÃO muda

- A aplicação continua a poder ser aberta por duplo clique num
  ficheiro `.html`, sem servidor, sem `npm install`, sem internet
  (exceto os CDNs de bibliotecas já usados).
- Não se introduz um framework (React/Vue/etc.) nem TypeScript nesta
  fase — o ganho não compensaria a reescrita completa.
- O comportamento e o aspeto da aplicação não mudam só por causa da
  separação de ficheiros.

## Abordagem: separar por domínio, juntar no fim (build simples)

Em vez de módulos ES (`import`/`export`) — que exigiriam servir a
aplicação por HTTP em vez de `file://`, partindo o caso de uso de
"abrir o ficheiro diretamente" — a abordagem recomendada é:

1. **Separar o código fonte em ficheiros por domínio**, dentro de uma
   pasta `src/`:
   ```
   src/
     state/
       seed-data.js        (getSeedData)
       persistence.js       (loadState, saveState, migrações)
     modules/
       clientes.js
       artigos.js
       orcamentos.js
       encomendas.js
       mao-obra.js
       despesas.js
       garantias.js
       relatorios.js
       frota.js
       armazem/
         inventario.js
         mapa.js
         corredores.js
     ui/
       modais.js            (openModal/closeModal genéricos)
       navegacao.js          (switchTab, renderAllViews)
       notificacoes.js       (showNotification)
     dashboard/
       dashboard.js
       graficos.js
     vendor-glue.js          (integrações com libs externas: jsPDF,
                              html5-qrcode, xlsx, jsQR)
     main.js                 (ponto de entrada: chama loadState(),
                              renderAllViews(), regista listeners)
   index.template.html        (HTML/CSS, sem <script> inline — com um
                               marcador tipo <!-- SCRIPT_BUNDLE --> )
   ```

2. **Um script de build trivial (`build.js` ou `build.py`, sem
   dependências externas)** concatena os ficheiros de `src/` pela
   ordem correta e injeta o resultado dentro de
   `index.template.html`, gerando `GESTek-VoltStock.html` — o mesmo
   ficheiro único de sempre, só que agora **gerado**, não editado à
   mão.

3. O editor de uma função deixa de procurar "algures num ficheiro de
   550 KB" e passa a saber exatamente em que módulo mexer (ex.: lógica
   de frota → `src/modules/frota.js`).

4. A validação estática descrita em `CLAUDE.md` passa a correr sobre o
   **output do build** (o HTML final), que é o que importa para
   garantir ausência de colisões.

## Ordem de migração sugerida (incremental)

Não migrar tudo de uma vez. Ordem sugerida, do mais isolado para o
mais interligado:

1. `vendor-glue.js` (integrações com bibliotecas externas — baixo
   acoplamento com o resto)
2. `armazem/*` (VoltStock já estava razoavelmente isolado antes da
   fusão)
3. `relatorios.js` e `frota.js` (módulos mais recentes, já escritos de
   forma relativamente autocontida)
4. `garantias.js`, `despesas.js`, `mao-obra.js`
5. `orcamentos.js`, `encomendas.js`, `clientes.js`, `artigos.js`
   (módulos mais antigos e mais interligados — deixar para o fim)
6. `dashboard/*` (depende de quase todos os outros módulos para os
   dados dos gráficos)
7. `ui/navegacao.js` e `state/persistence.js` por último — são o
   "cimento" que liga tudo.

Cada passo desta lista deve ser um commit (ou PR) separado, com a
validação estática a passar no fim de cada um.

## Convenções a manter durante a migração

- Continuar a expor funções chamadas por `onclick=`/`onsubmit=`/
  `onchange=` no `window` global (ou manter tudo em `script` normais,
  sem `type="module"`, para não ter de reescrever todo o HTML com
  `addEventListener`). A migração para `addEventListener` e remoção de
  atributos inline é um passo futuro separado, não para agora.
- Um módulo não deve redeclarar uma função que já existe noutro — o
  build deve falhar (ou avisar) se detetar isso.
- Preferir nomes de função prefixados por domínio quando há risco de
  colisão (ex.: já existe o padrão `vsRenderDashboard` para distinguir
  do `renderDashboard` original — segue esse padrão para novos módulos
  com nomes genéricos).
