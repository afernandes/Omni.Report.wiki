## Campos, parâmetros e textos

Use `Fields.Nome` para o registro atual e `Parameters.Nome` para um parâmetro do relatório. Um texto com trechos dinâmicos usa a forma `{expressão}`. Por exemplo:

```text
Produto: {Fields.Produto}
Total: {Fields.Total:C2}
Página {PageNumber} de {TotalPages}
```

Use `decimal` para valores monetários e mantenha o valor numérico no modelo. A máscara e a cultura determinam a apresentação. Quando a saída de Excel ou CSV fizer parte do contrato, revise também o tipo da célula e a preservação de identificadores como `000123`.

## Agregação e escopo

Agregações como `Sum` e `CountRows` dependem do contexto em que são avaliadas. Nos grupos aninhados, informe um nome explícito quando o total pertencer a um grupo externo, como `Sum(Fields.Total, 'PorCliente')`. Um cabeçalho inicial de grupo pode observar só os registros processados até aquele ponto. Use o rodapé para o total consolidado da instância. O layout pode precisar de outro passe para expressões como `TotalPages`.

Formatação condicional altera a apresentação com base em uma expressão. Teste valores nulos, negativos e limites de faixa nos formatos em que o relatório será entregue.

## Código personalizado

`Expressions.Roslyn` é uma opção separada para hosts que habilitam código C# em relatórios confiáveis. Uma expressão importada de SSRS pode exigir adaptação. Consulte o catálogo de funções e compare os resultados da cópia original com os da versão migrada.

[Funções e sintaxe](https://github.com/afernandes/Omni.Report/blob/main/docs/expressions.md) · [Estilos e geometria](https://github.com/afernandes/Omni.Report/blob/main/docs/spec/05-styling-and-geometry.md) · [Segurança](Seguranca)
