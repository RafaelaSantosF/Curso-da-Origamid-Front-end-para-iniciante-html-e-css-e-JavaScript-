# Mini Projeto — Doce & Lar

## Objetivo
Praticar posicionamento CSS (`fixed`), flexbox, semântica e montar um cardápio com categorias, fotos e resumo do pedido.

## O que eu pratiquei

### 1. Estrutura HTML
- `lang="pt-br"`, `meta charset`, `viewport` e `link` para o CSS.
- `header.topo`, `nav`, `main`, `h1`, `h2`, `p` e `strong`.
- Corrigi uma `<div>` que fechava antes de `</nav>` e `</header>`.
- Troquei o segundo `h1` por `h2` para manter a hierarquia de títulos.
- Adicionei `section#cardapio` com `fieldset/legend`, `label`, `input type="checkbox"`, `button` e `p#resumo` com `aria-live="polite"`.

### 2. Cabeçalho fixo
- `position: fixed`, `top: 0`, `left: 0`, `width: 100%`, `height: 90px`.
- `body { padding-top: 90px }` para o conteúdo não ficar escondido sob o header.
- `box-sizing: border-box` para `width: 100%` com `padding` não gerar rolagem horizontal.
- `display: flex`, `align-items: center` e `justify-content: space-between` para logo e menu.
- Antes havia `top: -20px`, `bottom: 20px`, `height: 25px` e `margin: 20px`. Com `height` e `top` definidos, o `bottom` era ignorado; ele ficou comentado em `style.css` para consulta futura.
- Dica: comentar `height: 90px` faz o `bottom` valer e mostra na tela por que ele estava sem efeito.

### 3. Cores, fontes e links
- `.topo h1` com `'Franklin Gothic Medium'` e cor `rgb(112, 6, 6)`.
- Links do menu em preto (`#000`), `font-weight: 700`, sem sublinhado, com `:visited` e `:hover`.
- `main p` com `Courier New`, `text-align: justify` e `line-height: 1.5`.

### 4. Cardápio no HTML
- Bolos: chocolate, cenoura e limão.
- Doces: brigadeiro, cupcake e brownie.
- Salgados: pão de queijo, empada e presunto e queijo.
- Cada item é um `checkbox` com `name="item"` e `value` igual ao texto exibido.
- Botão `#resumir` e área `#resumo` para mostrar o pedido escolhido.

### 5. Prévia visual
- `cardapio-preview.svg` mostra 6 fotos reais (Wikimedia Commons) com nome e descrição curta.
- `clipPath` arredonda as fotos e `preserveAspectRatio="xMidYMid slice"` ajusta o recorte.
- Créditos das licenças (CC0 / CC BY / CC BY-SA) aparecem no rodapé do SVG.
- Bolo de chocolate e cupcake aparecem como selecionados.

## O que ainda não foi aplicado no site
- CSS do cardápio: `.categorias` com grid, `.categoria`, botão e resumo.
- JavaScript que lê os checkboxes marcados e preenche `#resumo`.
- `html { scroll-padding-top: 110px }` para o link `#cardapio` não esconder o título sob o header fixo.
- Link opcional para abrir o SVG.

## Próximos passos
1. Adicionar em `style.css`:
   - `.categorias { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 24px; }`
   - `.categoria` com borda, `border-radius` e `padding`.
   - `.cardapio button` e `.cardapio #resumo`.
2. Criar `script.js`:
   - `document.querySelectorAll('input[name="item"]:checked')`
   - mapear `.value` dos itens.
   - escrever em `#resumo`: `Seu pedido: ...` ou `Escolha pelo menos um item do cardápio.`
3. Adicionar `<script src="./script.js" defer></script>` no `head`.
4. Testar no navegador:
   - marcar itens e clicar em "Ver meu pedido";
   - testar com nenhum item marcado;
   - redimensionar a janela para verificar o grid;
   - clicar em "Cardápio" e conferir se o título não fica sob o header.
5. Opcional:
   - baixar as fotos para `img/` para não depender de internet;
   - adicionar preços;
   - trocar os `href="#"` por links reais;
   - estilizar `:focus-visible`;
   - praticar `position: sticky` e `z-index`.

## Exercícios sugeridos para continuar
- Revisar `Position - 1` e `Exercicio.top.right-bottom-left` (relative e offsets).
- Praticar `Flexbox-1` e os desafios de `Exercicio-Layout-Flex-Grid`.
- Refazer `Aula- Grid Columns 1` e os mini exercícios de grid columns.

## Verificação
- Abrir `index.html` no navegador.
- Abrir `cardapio-preview.svg` no navegador para ver a prévia com fotos.
- Este projeto não tem build nem testes automatizados.
