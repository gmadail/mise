# Mise

App de receitas para iPhone (PWA adicionada ao ecrã principal). No ar em https://gmadail.github.io/mise/ (GitHub Pages, a partir do ramo main deste repositório).

## Como falar com o Gui
- Português de Portugal, simples e curto, sem termos técnicos.
- Nunca usar o travessão "—", só o hífen "-".
- Mudar só o que foi pedido. Não juntar melhorias que ninguém pediu.

## Ficheiros
- `index.html` - a app toda (CSS e JS dentro do ficheiro).
- `sw.js` - service worker. **Em cada alteração, subir a versão de `CACHE`** (ex.: `mise-v21` para `mise-v22`), senão o iPhone continua com a versão antiga.
- `manifest.json`, `icon-*.png`, `icon.svg` - ícone e dados da app.

## Regras
- Ícones sempre do Lucide (mapa `LUCIDE` no JS e a função `icon()`).
- Cores sempre pelas variáveis CSS (há modo claro e escuro). Testar os dois.
- Paleta "Tangerina e menta", letra arredondada.
- Nunca pôr chaves ou tokens no código: o token do GitHub e a chave do Unsplash ficam só no telemóvel (localStorage).
- As receitas guardadas online estão no repositório privado gmadail/mise-data (`recipes.json`, fotos em `photos/`).
- No modo cozinhar, o primeiro passo é sempre "Preparar os ingredientes".

## Pôr no ar
Fazer commit e push para main. O GitHub Pages publica sozinho em 1 ou 2 minutos. Depois, no iPhone, fechar e voltar a abrir a app.
