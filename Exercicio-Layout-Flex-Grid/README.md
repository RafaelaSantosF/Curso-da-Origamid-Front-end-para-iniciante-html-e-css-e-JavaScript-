# Resumo de estudo — Flex e Grid

Anotações para revisar depois. Foco nas dificuldades que apareceram no Projeto Bikcraft.

## O que devo melhorar

1. **HTML bem formado**
   - Fechar as aspas dos atributos: `class="vantagens"`.
   - Não esquecer o `>` no fim da tag de abertura.
   - Cuidar do fechamento das `<div>` (cada uma que abre precisa fechar).

2. **CSS com `;`**
   - Toda propriedade termina com `;`.
   - Sem `;`, a linha é ignorada e a próxima também.

3. **Nomes de classe iguais**
   - HTML e CSS precisam ter a MESMA grafia.
   - Minúsculas e singular/plural iguais: `.vantagens` casa com `class="vantagens"`.
   - `Vantagens` é diferente de `.vantagens` (maiúscula importa).

4. **Não misturar flex e grid**
   - Se é grid: `display: grid;`.
   - Se é flex: `display: flex;`.
   - Propriedades `grid-*` não funcionam com `display: flex` (e vice-versa).

## Regra de ouro

- **Em cima** (empilhado) = `display: flex; flex-direction: column;`
- **Ao lado** = `flex-direction: row;` OU `display: grid; grid-template-columns: ...`

### Ícone + título na mesma linha, parágrafo embaixo

```css
.card {
    display: grid;
    grid-template-columns: auto 1fr;
    column-gap: 16px;
    row-gap: 8px;
}

.card p {
    grid-column: 1 / -1;
}
```

- `grid-template-columns: auto 1fr` -> coluna 1 = ícone, coluna 2 = título (mesma linha).
- `grid-column: 1 / -1` no `p` -> parágrafo vai para a linha de baixo ocupando a largura toda.

## Checklist antes de salvar

- [ ] As aspas estão fechadas?
- [ ] A tag tem o `>`?
- [ ] Toda propriedade termina com `;`?
- [ ] A classe está escrita igual no HTML e no CSS?
- [ ] O `display` combina com as propriedades usadas (flex com flex, grid com grid)?

## Dica de depuração

- Abra o navegador e aperte **F12 -> Elements**.
- Regra com erro costuma aparecer riscada/vermelha.
- Mude **uma coisa por vez**, salve e recarregue.

## Exercício

- Abra `index.html` e preencha os `TODO` no `style.css`.
- O Desafio 3 (`caça-erros`) treina de propósito os erros acima.
- O gabarito está no fim do `style.css`.
