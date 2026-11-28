# CSS Grid Columns — Explicação Completa

Material de estudo para a aula de **Grid Columns** da Origamid.
Leia este arquivo e depois abra os exemplos da pasta `exemplos/` no navegador.

---

## 1. Dois papéis diferentes: container e itens

O GRID tem um "dono" e "inquilinos":

| Quem | Onde fica | Exemplo no código |
|---|---|---|
| **Container** (o dono) | Pai, envolve os itens | `<div class="grid">` |
| **Itens** (os inquilinos) | Filhos diretos do container | `<h1>`, `<span>`, `<img>`, `<p>`, `<a>` |

Regra de ouro:
- As **colunas** são definidas no **container** (`grid-template-columns`).
- O **posicionamento** de cada item é feito no **item** (`grid-column`).

```html
<div class="grid">
  <h1>Titulo</h1>
  <span>Preco</span>
  <img src="bicicleta.jpg">
</div>
```

```css
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}

h1 { grid-column: 1; }
```

O `display: grid`, o `grid-template-columns` e o `gap` ficam no **container**
(o `.grid`). O `grid-column` fica no **item** (o `h1`).

---

## 2. `display: grid` — ativa o grid

Sem ele, nada acontece. Ele transforma o container e faz os filhos virarem itens de grade,
que passam a ser organizados-em colunas e linhas.

```css
.container {
  display: grid;
}
```

- Vai SEMPRE no elemento **pai** (o container), nunca nos filhos.
- Só ele não define quantas colunas existem — para isso vem o próximo.

---

## 3. `grid-template-columns` — quantas colunas e com que largura

Define a quantidade de colunas e o tamanho de cada uma. Cada valor = UMA coluna.

```css
grid-template-columns: 1fr;
grid-template-columns: 1fr 1fr;
grid-template-columns: 1fr 1fr 1fr;
```

Cada valor é uma coluna: 1, 2 e 3 colunas.

### O que o `fr` significa

`fr` = **fração** do espaço disponível. É como dividir o bolo toda hora.

| Valor | Resultado |
|---|---|
| `1fr` | 1 coluna que ocupa 100% da largura |
| `1fr 1fr` | 2 colunas IGUAIS (50% / 50%) |
| `2fr 1fr` | coluna 1 tem o DOBRO da coluna 2 |
| `1fr 2fr 1fr` | 4 fatias, coluna do meio com 2 |

```
1fr 1fr         2fr 1fr         1fr 2fr 1fr
+-----+-----+  +-------+-----+  +-----+---------+-----+
| 50% | 50% |  | 2/3   | 1/3 |  | 1/4 |  1/2    | 1/4 |
+-----+-----+  +-------+-----+  +-----+---------+-----+
```

### Medidas que também funcionam

| Valor | Exemplo | Quando usar |
|---|---|---|
| `px` | `200px 1fr` | coluna com largura FIXA, resto distribui o restante |
| `auto` | `auto auto` | coluna do TAMANHO do conteúdo (comprimida ou esticada) |
| `%`  | `50% 50%` | porcentagem da largura do container |

```css
grid-template-columns: 200px 1fr;
grid-template-columns: auto auto;
```

No primeiro caso, a primeira coluna é fixa e a segunda "sobra".
No segundo, as duas colunas crescem conforme o conteúdo.

---

## 4. `gap` — respiro entre os itens

Sem `gap`, os itens ficam colados uns nos outros. O `gap` cria um espaço
entre as colunas E entre as linhas.

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}
```

Os 20px de espaço valem entre tudo (colunas e linhas).

Se quiser separar:
- `column-gap: 20px;` — só entre colunas (espaço horizontal)
- `row-gap: 20px;` — só entre linhas (espaço vertical)

---

## 5. `grid-column` — onde cada item se posiciona

Vai no **item**. Diz qual coluna o item "mora".

```css
.item-1 { grid-column: 1; }
.item-2 { grid-column: 2; }
```

O primeiro fica na primeira coluna, o segundo na segunda coluna.

```
grid-template-columns: 1fr 1fr;
+----------+----------+
| item 1   | item 2   |
| col 1    | col 2    |
+----------+----------+
```

### O truque das LINHAS: `1 / 3`

O grid tem **linhas** de grade entre as colunas:

```
        linha 1       linha 2    linha 3
        |            |          |
        +-------+----+----------+
        | col 1 |    col 2      |
        +-------+----+----------+
                linha 2
```

O `grid-column: A / B` usa **linhas** (não colunas!):

| Valor | Significado |
|---|---|
| `grid-column: 1` | item na coluna 1 (da linha 1 à linha 2) |
| `grid-column: 2` | item na coluna 2 |
| `grid-column: 1 / 3` | item ocupa da linha 1 ATE a linha 3 = atravessa 2 colunas |
| `grid-column: 2 / 3` | igual a `grid-column: 2` |
| `grid-column: 1 / -1` | da primeira a ultima linha = ocupa TUDO |

```css
.titulo {
  grid-column: 1 / 3;
}

.rodape {
  grid-column: 1 / -1;
}
```

O `.titulo` ocupa duas colunas. O `.rodape` ocupa todas as colunas.

---

## 6. Por que o `grid-column: 1` parece "não fazer nada" no seu código

No seu projeto da **Nimbus Stark** o CSS é:

```css
.grid {
  display: grid;
  grid-template-columns: 1fr;
}

img {
  grid-column: 1;
}
```

O `.grid` tem **1 coluna só** e a `img` é mandada para a coluna 1. Como
tudo já está na coluna 1 automaticamente, o `grid-column: 1` não muda nada
visualmente — mas o professor ensina assim para você já mecher com a propriedade.

**Teste agora:** mude para `grid-template-columns: 1fr 1fr;` e veja os itens
virarem 2 colunas. Ai sim o `grid-column` começa a ter efeito visível.

---

## 7. Resumo em uma tabela

| Propriedade | Onde se escreve | O que faz |
|---|---|---|
| `display: grid` | container | ativa o grid |
| `grid-template-columns` | container | define quantas colunas e as larguras |
| `gap` | container | espaco entre itens |
| `grid-column` | item | posiciona o item numa coluna |
| `grid-column: 1 / 3` | item | faz o item atravessar colunas |

---

## 8. Prévia da próxima aula (Grid Columns 2)

No seu exercício **Mini exercício - Grid Columns 2** aparecem 4 novidades:

```css
.container {
  display: grid;
  grid-template-columns: auto auto;
  gap: 20px;
  justify-content: space-evenly;
  align-content: space-evenly;
  place-content: center;
}
```

Tradução de cada linha:
- `auto auto` cria 2 colunas do tamanho do conteúdo.
- `justify-content` distribui as colunas na horizontal.
- `align-content` distribui as linhas na vertical.
- `place-content` é o atalho que junta os dois acima.

| Propriedade | Eixo | O que faz |
|---|---|---|
| `justify-content` | horizontal | distribui as colunas no container |
| `align-content` | vertical | distribui as linhas no container |
| `place-content` | os dois | atalho para os dois acima |
| `auto` | - | coluna do tamanho do conteudo |

Valores fracos de `justify-content` / `align-content`:

| Valor | Resultado |
|---|---|
| `start` | tudo grudado no início |
| `end` | tudo grudado no fim |
| `center` | tudo no meio |
| `space-between` | espaco entre os grupos (borda colada) |
| `space-around` | espaco nos dois lados de cada grupo |
| `space-evenly` | espaco igual em toda a volta |

---

## 9. Guia dos exemplos (pasta `exemplos/`)

Os arquivos da pasta `exemplos/` têm o código **limpo, sem comentários**.
Toda a explicação está aqui, organizada por exemplo.

### Exemplo 1 - Uma coluna (`01-uma-coluna.html`)

**O que mostra:** um grid de 1 coluna (`1fr`). Itens empilhados.

**O código:**
```css
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 10px;
}
```

**O que acontece:** o `grid-template-columns: 1fr` cria 1 coluna ocupando
toda a largura. Por isso os itens ficam um em cima do outro, assim como na
sua página da Nimbus Stark.

**Ligacao com a aula:** é este o motivo do `grid-column: 1` na Nimbus
"parecer não fazer nada" — tudo já está na única coluna.

---

### Exemplo 2 - Duas colunas (`02-duas-colunas.html`)

**O que mostra:** um grid de 2 colunas iguais. Itens lado a lado.

**O código:**
```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}
```

**O que acontece:** "1fr 1fr" são 2 colunas, cada uma com metade da largura.
Item 1 na coluna 1, item 2 na coluna 2, item 3 volta para a coluna 1 na
linha de baixo, e assim por diante.

---

### Exemplo 3 - Colunas assimétricas (`03-colunas-assimetricas.html`)

Esse arquivo tem 3 blocos para comparar larguras diferentes.

**Bloco A - `2fr 1fr`**
```css
.grid-assimetrico {
  display: grid;
  grid-template-columns: 2fr 1fr;
}
```
Sao 3 frações no total (2 + 1). A coluna 1 fica com 2/3 da largura e a
coluna 2 com 1/3. **Coluna 1 tem o dobro.**

**Bloco B - `200px 1fr`**
```css
.grid-fixo {
  display: grid;
  grid-template-columns: 200px 1fr;
}
```
A coluna 1 tem largura **fixa de 200px**. A coluna 2 (1fr) ocupa todo o
espaco que sobrar.

**Bloco C - `auto auto`**
```css
.grid-auto {
  display: grid;
  grid-template-columns: auto auto;
  justify-content: start;
}
```
Cada coluna cresce conforme o **tamanho do seu conteúdo**. A coluna que
tem o texto mais longo fica mais larga.

---

### Exemplo 4 - `grid-column` (`04-grid-column.html`)

**O que mostra:** com 3 colunas, posicionar cada item em uma coluna específica.

**O código (parte principal):**
```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
}

.item-1 { grid-column: 1; }
.item-2 { grid-column: 2; }
.item-3 { grid-column: 3; }
.titulo { grid-column: 1 / 3; }
.rodape { grid-column: 1 / -1; }
```

O que cada um faz:
- `grid-column: 1`, `2`, `3` → coloca cada item em uma das 3 colunas.
- `grid-column: 1 / 3` → atravessa as colunas 1 e 2.
- `grid-column: 1 / -1` → atravessa TODAS as colunas.

**O que acontece:** repare que no HTML o "grid-column: 2" vem PRIMEIRO, mas
na tela ele aparece no MEIO. Quem decide a posição é o `grid-column`, não a
ordem no HTML.

**Sobre os números com barra (`1 / 3`):** são **linhas** da grade, não
colunas. A grade de 3 colunas tem 4 linhas: 1 | 2 | 3 | 4. Então:
- `1 / 3` = da linha 1 até a linha 3 (ocupa colunas 1 e 2)
- `1 / -1` = da primeira até a última linha (ocupa tudo)

---

### Exemplo 5 - Espacamento (`05-espacamento.html`)

Esse arquivo mostra `gap` de 3 formas para você comparar.

**Bloco A - sem gap:** os itens ficam colados.
```css
.grid-sem-gap {
  display: grid;
  grid-template-columns: 1fr 1fr;
}
```

**Bloco B - com `gap: 20px`:** respiro igual entre tudo.
```css
.grid-com-gap {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}
```

**Bloco C - separado por eixo:**
```css
.grid-gap-separado {
  display: grid;
  grid-template-columns: 1fr 1fr;
  column-gap: 5px;
  row-gap: 40px;
}
```

- `column-gap` é o espaço entre colunas (horizontal).
- `row-gap` é o espaço entre linhas (vertical).

---

## Como usar este material

1. Leia o arquivo do início ao fim.
2. Abra cada arquivo de `exemplos/` no navegador (duplo clique).
3. No navegador (F12), na aba Elements, mude os valores do CSS ao vivo
   (ex.: troque `1fr` por `2fr 1fr`) e veja o resultado na hora.