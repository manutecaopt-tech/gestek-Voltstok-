# CLAUDE.md — Guia para Assistentes de IA

Este ficheiro orienta qualquer assistente de IA (Claude, ou outro) que
trabalhe neste repositório. Lê isto antes de alterar código.

## O que é este projeto

Uma aplicação de gestão para uma empresa de engenharia elétrica, com um
módulo de armazém (VoltStock) integrado. Hoje vive como **uma única
página HTML** (`GESTek-VoltStock.html`) com todo o CSS e JavaScript
embutidos (Tailwind via CDN, Chart.js, jsPDF, html5-qrcode, xlsx, jsQR,
Lucide icons). Não há build step, nem framework, nem backend: o estado
vive todo em `localStorage` no browser (ou na app Electron em
`electron-app/`, que apenas embrulha o mesmo HTML numa janela nativa).

Ver `README.md` para a visão geral de funcionalidades.

## Estado atual e porquê é um único ficheiro

O ficheiro cresceu organicamente, funcionalidade a funcionalidade,
porque é a forma mais rápida de entregar uma aplicação que o
utilizador pode simplesmente abrir num browser sem instalar nada. Isto
tem um custo real: o ficheiro já vai em várias centenas de KB, um único
`<script>` com dezenas de funções globais, e qualquer alteração exige
muito cuidado para não colidir com algo já existente.

**Esta é precisamente a dívida técnica que queremos começar a pagar.**
As próximas alterações devem equilibrar duas coisas:
1. Continuar a funcionar como ficheiro único quando aberto diretamente
   num browser (é um requisito de produto, não um acidente).
2. Ir introduzindo separação real de responsabilidades por trás disso,
   seguindo o plano em `docs/CODE_SPLITTING.md`.

Não é preciso (nem desejável) fazer uma reescrita total de uma vez.
Prefere-se refatorização incremental, validada a cada passo.

## Regras ao editar este repositório

1. **Nunca declares a mesma função duas vezes.** JavaScript não avisa
   quando isso acontece — a segunda declaração sobrepõe-se
   silenciosamente à primeira. Já aconteceu aqui (`openModal` /
   `closeModal` duplicados durante a fusão GESTek+VoltStock) e causou
   um bug difícil de detetar. Antes de adicionares uma função, procura
   se já existe algo com esse nome.

2. **Nunca repitas um `id` de HTML.** `document.getElementById` devolve
   sempre o primeiro elemento com esse id — um `id` duplicado produz
   bugs silenciosos em formulários e modais.

3. **Todo o botão de eliminar passa por `confirmDeleteCode(label)`.**
   É o sistema de password de uso único para apagar dados da empresa.
   Não contornes isto ao adicionar uma nova entidade com "eliminar".

4. **Segue o padrão CRUD já estabelecido** para cada entidade:
   `openNovoX()` / `editX(id)` / `handleSaveX(event)` / `deleteX(id)`,
   com um campo em `editingRecord` a indicar o registo em edição, e
   `renderX()` a redesenhar a tabela/lista a partir de `state`.

5. **`renderAllViews()` tem de chamar o `render*()` de qualquer
   separador novo.** Já aconteceu esquecer isto (Relatórios/Frota
   ficaram vazios ao mudar de separador) — confirma sempre que o novo
   separador aparece nessa função.

6. **Valida antes de dares como terminado.** Corre o script de
   validação (ver abaixo) depois de qualquer alteração ao HTML/JS.

## Validação obrigatória antes de qualquer commit

Não há testes automatizados neste projeto — a rede de segurança é um
conjunto de verificações estáticas. Corre sempre isto antes de
consolidares uma alteração (adapta o caminho do ficheiro):

```bash
python3 << 'EOF'
import re
from collections import Counter

with open('GESTek-VoltStock.html', encoding='utf-8') as f:
    html = f.read()

ids = re.findall(r'\bid="([^"]+)"', html)
dup_ids = {k: v for k, v in Counter(ids).items() if v > 1}
print("IDs duplicados:", dup_ids or "nenhum")

func_counts = Counter(re.findall(r'function\s+([A-Za-z0-9_]+)\s*\(', html))
dup_funcs = {k: v for k, v in func_counts.items() if v > 1}
print("Funções duplicadas:", dup_funcs or "nenhuma")

opens = len(re.findall(r'<div\b', html))
closes = len(re.findall(r'</div>', html))
print("Balanço de <div>:", opens, closes, "OK" if opens == closes else "DESEQUILIBRADO")
EOF

# Sintaxe do JavaScript embutido:
python3 -c "
import re
with open('GESTek-VoltStock.html', encoding='utf-8') as f:
    html = f.read()
scripts = re.findall(r'<script(?:(?!src=)[^>])*>(.*?)</script>', html, re.S)
with open('/tmp/extracted.js', 'w', encoding='utf-8') as out:
    for s in scripts:
        out.write(s); out.write('\n;\n')
"
node --check /tmp/extracted.js && echo "Sintaxe OK"
```

Se alguma coisa falhar, corrige antes de publicar ou abrir PR.

## Boas práticas de performance a manter em mente

Ver `docs/PERFORMANCE.md` para detalhe. Resumo rápido:
- Evita `render*()` que reconstroem tabelas inteiras em cada tecla
  digitada — usa `oninput` com debounce, ou só filtra em `onchange`.
- `Chart.js`: destrói sempre a instância anterior (`chartInstanceN?.destroy()`)
  antes de criar outra no mesmo `<canvas>`, para não acumular listeners.
- `localStorage.setItem` a cada pequena alteração é aceitável aqui
  (o volume de dados é pequeno), mas evita serializar o `state`
  inteiro dentro de loops.
- Mantém as listas (`state.clientes`, `state.orcamentos`, etc.) como
  fonte única da verdade; nunca dupliques dados num segundo array "de
  apresentação" que possa dessincronizar.

## Code splitting — próximos passos

Ver `docs/CODE_SPLITTING.md` para o plano completo. Regra geral: ao
adicionar uma funcionalidade nova e substancial (um módulo novo tipo
"Relatórios" ou "Frota"), considera já extraí-la para o seu próprio
ficheiro JS segundo esse plano, em vez de só somá-la ao `<script>`
único — mesmo que o build final continue a juntar tudo num único
HTML para distribuição.

## Idioma

O produto e os comentários de domínio (nomes de campos, mensagens ao
utilizador) estão em português europeu — mantém essa consistência.
Comentários técnicos de código podem ser em português ou inglês, mas
sê consistente dentro do mesmo ficheiro.
