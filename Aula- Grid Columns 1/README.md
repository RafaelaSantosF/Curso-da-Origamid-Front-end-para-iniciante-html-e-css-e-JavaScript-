# Resumo — Grid Columns

> **Para VISUALIZAR cada conceito funcionando:** abra o arquivo `exemplos-visuais.html` no navegador. Cada bloco tem cor diferente e o número do conceito, igual ao deste resumo.
>
> **Imagem de referência (resumo visual em uma figura só):** `grid-visual.svg` — abre no navegador, mostra os 8 conceitos com colunas e células numeradas.

## 1. O container grid

```css
.grid {
  display: grid;            /* ativa o grid */
}
```

Com `display: grid`, os filhos viram "itens do grid" e podem ser posicionados em colunas/linhas. Sem isso, nada de grid funciona.

## 2. `grid-template-columns` — quantas colunas

```css
grid-template-columns: 1fr;        /* 1 coluna que estica */
grid-template-columns: 1fr 1fr;    /* 2 colunas iguais */
grid-template-columns: 2fr 1fr;    /* 2 colunas: a 1ª é o dobro da 2ª */
grid-template-columns: 100px 1fr;  /* 1ª fixa de 100px, 2ª estica */
```

Cada valor = **uma coluna**. Os valores definem as **larguras**.

Visualizando:

```
1fr           1fr 1fr         2fr 1fr         100px 1fr
┌─────────┐   ┌───┬───┐      ┌─────┬───┐      ┌─────┬──────┐
│  Item   │   │ 1 │ 2 │      │  1  │ 2 │      │ 100 │ 1fr  │
├─────────┤   ├───┼───┤      ├─────┼───┤      ├─────┼──────┤
│  Item   │   │ 3 │ 4 │      │  3  │ 4 │      │     │      │
└─────────┘   └───┴───┘      └─────┴───┘      └─────┴──────┘
              2 iguais        1 = dobro da 2   fixa + estica
```

## 3. A unidade `1fr` (fração)

`1fr` = 1 fração do espaço disponível. `1fr 1fr` divide a largura em 2 partes iguais. `2fr 1fr` → 2/3 e 1/3.

## 4. `gap` — espaçamento entre as células

```css
gap: 20px;   /* espaço entre colunas E linhas */
```

## 5. `grid-column` — onde colocar o item

```css
.foto { grid-column: 2; }          /* item vai para a coluna 2 */
.titulo { grid-column: 1 / -1; }   /* ocupa da 1ª até a última coluna */
```

Funciona **no item**, não no container.

Visualizando:

```
grid-column: 2            grid-column: 1 / -1
┌───┬──────┐              ┌─────────┬─────────┐
│ 1 │  2   │ ← col 2      │  Título da linha toda  │ ← 1 / -1
├───┼──┬───┤              ├─────────┬─────────┤
│ 3 │4 │ 5 │              │    2    │    3    │
└───┴──┴───┘              └─────────┴─────────┘
   └─ col 2              vai da coluna 1 ATÉ a última
```

## 6. Auto-placement (ordem automática)

Sem `grid-column`, os itens vão preenchendo as células **na ordem do HTML**: 1º → col 1, 2º → col 2, 3º → linha 2 col 1, e assim por diante.

## 7. `justify-self` — alinhar o item na célula

```css
.comprar { justify-self: start; }   /* encosta à esquerda */
```

O item fica só no tamanho dele, alinhado dentro da célula.

```
justify-self: start      end        center
┌────────┬────────┐  ┌────────┬────────┐  ┌────────┬────────┐
│[item]         │  │      [item]│  │    [item]    │
└────────┴────────┘  └────────┴────────┘  └────────┴────────┘
```

## 8. Especificidade (a regra do vencedor)

Regras CSS não brigam "por ordem" — brigam por **peso**:

- classe (`.foto`) **vence** tag (`img`) sempre.
- Se você escrever `.foto { grid-column: 2 }` e `img { grid-column: 1 }`, vale o `.foto` (coluna 2).
- Código duplicado/oposto = confusão. Mantenha só 1 regra.

---

# Lembretes de HTML

- **Toda tag de fechamento precisa do `<`**: `</span>`, não `span>` nem `<span>`.
- Toda tag que abre precisa fechar: abri `<span>`? Fechei `</span>`?
- Confira sempre as tags repetidas (span, div, p, strong...).

### Exemplo errado vs. certo

```html
<!-- ERRADO: falta o < no fechamento -->
<span class="preco">R$ 500,00 span>

<!-- CERTO -->
<span class="preco">R$ 500,00</span>
```

O que acontece se esquecer: o navegador lê `span>` como texto, a tag nunca fecha e o layout quebra.

# Lembretes de CSS

- `.nome` (com ponto) = procura um elemento com `class="nome"`.
- `nome` (sem ponto) = procura a TAG `<nome>`.
- Não confunda os dois!
- Toda regra CSS precisa existir no HTML, senão é código morto (não quebra, mas não faz nada).

### Exemplo do erro de seletor (tag vs. classe)

```css
/* ERRADO: nenhum elemento tem class="strong" no HTML */
.strong,
.destaque {
    color: purple;
}

/* CERTO: o HTML usa <strong class="destaque"> */
.destaque {
    color: purple;
}
```

### Exemplo do erro de `grid-column` duplicado

```css
/* ERRADO: duas regras opostas na mesma imagem */
.foto { grid-column: 2; }
img   { grid-column: 1; }   /* perde, classe vence tag */

/* CERTO: só uma regra */
.foto { grid-column: 2; }
```

# Checklist antes de entregar

1. Toda tag HTML está fechada com `</...>`?
2. Os seletores do CSS existem no HTML?
3. As classes batem com o que tem no arquivo .html?
4. Nunca existe mais de uma regra `grid-column` para o mesmo elemento?