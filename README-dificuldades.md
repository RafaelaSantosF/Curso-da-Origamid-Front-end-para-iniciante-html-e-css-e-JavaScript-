# Pontos de dificuldade — revisar com calma

Resumo dos erros que mais apareceram até aqui. Leia com atenção e use o checklist sempre antes de salvar.

---

## 1. HTML bem formado (tags)

Toda tag de abertura tem o formato:

```html
<nome atributo="valor">
```

Erros comuns:

- Esquecer de fechar a aspa: `class="vantagens` -> falta a aspa final.
- Esquecer o `>`: `class="vantagens"` sem `>` no fim.
- Colocar `</div>` onde deveria ser só abertura: `<div class="vantagens</div>` (errado).
- `<div>` que abre e não fecha, ou fecha duas vezes.

Forma correta:

```html
<div class="vantagens">
  ...
</div>
```

**Regra:** cada `<div>` que abre precisa de um `</div>` correspondente.

---

## 2. CSS: o ponto e vírgula (`;`)

Toda propriedade termina com `;`.

```css
.card {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
```

- Sem o `;`, a linha é ignorada **e** a linha seguinte também.
- Ao revisar, compare as linhas: as que não terminam em `;` "saltam aos olhos".

---

## 3. Nomes de classe iguais (HTML x CSS)

A classe no HTML precisa ser **idêntica** à do CSS, letra por letra.

| HTML | CSS | Bate? |
|------|-----|-------|
| `class="vantagens"` | `.vantagens` | Sim |
| `class="Vantagens"` | `.vantagens` | Não (maiúscula importa) |
| `class="vantagem"` | `.vantagens` | Não (plural x singular) |

**Regra:** mesmo nome, mesmas letras, mesmo maiúsculo/minúsculo, mesmo singular/plural.

---

## 4. Não misturar flex com grid

- Se é **flex**: `display: flex;` (e propriedades `flex-*`, `gap`, `align-items`...).
- Se é **grid**: `display: grid;` (e propriedades `grid-template-*`, `grid-column`...).

Propriedades `grid-*` **não funcionam** se o `display` for `flex` (e vice-versa). Esse foi um erro frequente: deixar `display: flex;` junto com `grid-template-columns`.

---

## 5. Flex: "em cima" x "ao lado"

Tudo depende do `flex-direction`:

- **Empilhado (em cima)**: `flex-direction: column;`
- **Lado a lado**: `flex-direction: row;` (ou simplesmente omitir, pois `row` é o padrão)

Exemplo "ícone em cima, texto embaixo":

```css
.card {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
}
```

Segredo: **"em cima" = column**.

---

## 6. Grid: ícone + título na mesma linha, parágrafo embaixo

Quando precisa de **linha e coluna ao mesmo tempo**, use grid.

```css
.card {
  display: grid;
  grid-template-columns: auto 1fr; /* coluna 1: ícone | coluna 2: título */
  column-gap: 16px;
  row-gap: 8px;
  align-items: start;
}

.card p {
  grid-column: 1 / -1; /* parágrafo ocupa da 1a a ultima coluna */
}
```

Resultado:

```
[ícone] Título
parágrafo (largura toda)
```

- `auto 1fr` -> ícone no tamanho dele, texto ocupa o resto.
- `1 / -1` -> do inicio ao fim das colunas (largura toda).

---

## Checklist antes de salvar

- [ ] As aspas estão fechadas?
- [ ] A tag tem o `>`?
- [ ] Cada `<div>` tem seu `</div>`?
- [ ] Toda propriedade CSS termina com `;`?
- [ ] A classe está igual no HTML e no CSS?
- [ ] O `display` combina com as propriedades (flex com flex, grid com grid)?
- [ ] "Em cima" está com `column` e "ao lado" com `row`/grid?

---

## Como revisar sem pressa

1. Abra o arquivo no navegador e no editor lado a lado.
2. Faça **uma mudança por vez**, salve e recarregue.
3. Use **F12 -> Elements**: regra com erro aparece riscada/vermelha.
4. Se algo não funcionar, revise **nesta ordem**: HTML fechado? `;` no lugar? classe certa? `display` certo?

---

## Regra de ouro

- **Em cima** (empilhado) = `flex-direction: column`
- **Ao lado** = `flex-direction: row` OU `grid-template-columns`
- **Lado a lado + parágrafo embaixo** = grid de 2 colunas + `grid-column: 1 / -1` no parágrafo
