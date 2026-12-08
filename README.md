# GESTek + VoltStock

Aplicação de gestão para empresa de engenharia elétrica, com armazém
(VoltStock) integrado. Aplicação de página única (HTML/CSS/JS), sem
necessidade de servidor — os dados ficam guardados no browser (ou na
aplicação de ambiente de trabalho) através de `localStorage`.

## Conteúdo do repositório

- **`GESTek-VoltStock.html`** — a aplicação completa, pronta a abrir
  diretamente num browser (duplo clique no ficheiro ou arrastar para
  o Chrome/Edge). Inclui:
  - Gestão de Clientes, Artigos, Orçamentos, Encomendas, Contas Correntes
  - Mão de Obra, Despesas, Garantias
  - Relatórios de Serviço (reparações, materiais, mão de obra, manutenção
    pendente, ligação a orçamento/despesa)
  - Gestão de Frota (funcionários, viaturas, manutenção/km, obras em
    curso, equipas de trabalho com atribuição automática de carrinha de
    3 ou 5 lugares)
  - Armazém (VoltStock): stock, prateleiras, corredores, mapa do
    armazém, múltiplos armazéns
  - Dashboard com desempenho comercial de orçamentos

- **`electron-app/`** — projeto para empacotar a aplicação acima como
  programa instalável do Windows 11 (Electron + electron-builder).
  Ver `electron-app/LEIA-ME.txt` para o passo a passo de compilação
  (`npm install` seguido de `npm run dist`, num computador com
  internet e Node.js instalado).

## Atualizar a aplicação

1. Substitua `GESTek-VoltStock.html` pela versão mais recente.
2. Copie também o mesmo ficheiro para `electron-app/index.html`, se
   quiser gerar um novo instalador Windows.
3. Faça commit e push das alterações.

## Para quem (ou que IA) for continuar o desenvolvimento

- **`CLAUDE.md`** / **`AGENTS.md`** — regras do projeto, convenções de
  código e checklist de validação a correr antes de qualquer commit.
- **`docs/CODE_SPLITTING.md`** — plano para separar o ficheiro HTML
  único em módulos geríveis, sem perder a capacidade de o abrir
  diretamente num browser.
- **`docs/PERFORMANCE.md`** — boas práticas de performance específicas
  deste projeto (re-renderização, Chart.js, `localStorage`, imagens).

## Aviso

Os dados são guardados localmente (no browser, ou no computador onde a
aplicação instalada estiver a correr) — não há sincronização automática
entre computadores ou utilizadores diferentes.
