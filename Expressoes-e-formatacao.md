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

## Testar uma expressão no Designer

O editor com teste por registro e o registro de funções C# estão disponíveis na `main` a partir do [PR #325](https://github.com/afernandes/Omni.Report/pull/325). Para reproduzir estes exemplos, use as referências de projeto da [revisão documentada](https://github.com/afernandes/Omni.Report/tree/b46e19b6532e11155701ed3748206fcaba79ba25). Os pacotes NuGet 0.1.1 são anteriores a essa entrega.

1. Selecione uma caixa de texto e abra o editor com **F8**, ou use **fx** em uma propriedade. Na medida de uma matriz, clique em **Editor de expressões**.
2. Use **Validar** para conferir a sintaxe, os campos, os parâmetros e a quantidade de argumentos de funções registradas. Em `Loja {Fields.Name} · Total {Fields.Amount + }`, o editor indica a posição do segundo trecho. A validação acontece sem consultar as fontes nem executar a função C#.
3. Clique em **Testar** para avaliar o texto em edição antes de aplicá-lo. O teste usa os filtros, os parâmetros, a cultura e a relação mestre-detalhe da prévia. Quando a banda se repete, use **Registro** para alternar entre as primeiras 100 ocorrências.
4. Clique em **Aplicar** para gravar a expressão no elemento. Abra a prévia para conferir o resultado no relatório completo.

A lista de funções e o autocompletar do editor usam o mesmo catálogo. Por exemplo, `Len('Omni')` retorna `4` e `Mid('Omni', 1, 2)` retorna `Om`. A posição inicial de `Mid` é 1. Em uma caixa de texto, use `{{` e `}}` quando quiser exibir chaves literais.

### Reproduzir com uma matriz por loja

Na aplicação Blazor de amostra, abra `/designer` e carregue **23 · Sales by store**. Selecione a matriz da banda de detalhe, abra a expressão da medida `Sum(Fields.Amount)` e clique em **Testar**. O registro seleciona a loja, e a medida totaliza as vendas ligadas a ela. [Relatório do exemplo 23](https://github.com/afernandes/Omni.Report/blob/b46e19b6532e11155701ed3748206fcaba79ba25/samples/Reporting.Samples.CodeFirst/Reports/Sample23_StoreSalesMatrix.cs)

| Registro | Resultado com a cultura pt-BR |
| --- | --- |
| `Stores.Id = 1` | 20,00 |
| `Stores.Id = 2` | 31,50 |
| `Stores.Id = 3` | Nenhum registro correspondente. |

**Dados do relatório** indica que o teste usou a fonte da prévia. **Dados simulados** indica que só havia um esquema e que o editor criou uma linha de exemplo para testar uma expressão escalar. Totais dependentes de grupos ou páginas exigem os dados do relatório. A mensagem de ausência de registros, um resultado nulo e uma falha de leitura têm indicações distintas.

## Registrar funções C# da aplicação

O registro expõe aos autores as funções síncronas escolhidas pela aplicação. Uma fórmula referencia a função pelo nome, como `Code.NetAmount`. O arquivo do relatório guarda a chamada. Cada aplicação que reabrir e executar esse relatório precisa registrar a função com o mesmo nome e uma assinatura compatível.

### ASP.NET Core e Designer

Acrescente o registro ao `Program.cs` de um host ASP.NET Core com referência a `Reporting.Hosting.AspNetCore`.

```csharp
using Microsoft.Extensions.DependencyInjection;
using Reporting.Hosting;

static decimal NetAmount(decimal gross, decimal discount) => gross - discount;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddReporting(reporting => reporting.UseFunctions(functions =>
    functions.Register("NetAmount", NetAmount, "Sales", "Returns the amount after discount.")));
```

No Designer do mesmo host, abra **Sales → Code.NetAmount** para consultar a assinatura e a descrição. Em uma caixa de texto, use `{Code.NetAmount(Fields.Gross, Fields.Discount):N2}`. Se o Designer for hospedado separadamente do serviço que gera o relatório, disponibilize o registro nos dois. O componente também aceita um `ExpressionFunctionRegistry` pelo parâmetro `Functions`. [Exemplo de registro no host Blazor](https://github.com/afernandes/Omni.Report/blob/b46e19b6532e11155701ed3748206fcaba79ba25/samples/Reporting.Samples.BlazorServer/Program.cs)

### Code First

Em uma aplicação de console .NET 10 com referência a `Reporting.CodeFirst` e usings implícitos habilitados, o exemplo completo imprime `110,00`.

```csharp
using Reporting.CodeFirst;
using Reporting.Layout.Primitives;

static decimal NetAmount(decimal gross, decimal discount) => gross - discount;

var report = ReportBuilder.Create("Sales")
    .Language("pt-BR")
    .UseFunctions(functions => functions.Register("NetAmount", NetAmount, "Sales"))
    .DataSource("Sales", new[] { new { Gross = 125.00m, Discount = 15.00m } })
    .DetailDataSet("Sales")
    .Detail(band => band.Height(8)
        .Text("{Code.NetAmount(Fields.Gross, Fields.Discount):N2}")
        .At(0, 0).Size(50, 7))
    .Build();

var document = await report.PaginateAsync();
var text = document.Pages[0].Primitives.OfType<DrawTextPrimitive>().Single();
Console.WriteLine(text.Text);
```

### Nomes, argumentos e execução

- Os nomes diferenciam maiúsculas de minúsculas. Um registro rejeita nomes duplicados e expõe a assinatura dos métodos ao editor.
- Na paginação direta, use `PaginationRequest.Functions` para fornecer um registro para aquela execução. O nome registrado tem prioridade. As demais chamadas `Code.*` são encaminhadas ao `CodeFunctionResolver` da requisição, quando configurado.
- Use funções sem efeitos colaterais. O teste, a medição de texto e a paginação podem chamar a mesma função várias vezes.
- O registro de métodos da aplicação funciona sem o pacote Roslyn. Para habilitar código C# gravado dentro de um relatório, consulte a [política de execução de código embutido](https://github.com/afernandes/Omni.Report/blob/b46e19b6532e11155701ed3748206fcaba79ba25/docs/adr/0001-confianca-na-execucao-de-csharp.md).


## Código personalizado

`Expressions.Roslyn` é uma opção separada para hosts que habilitam código C# em relatórios confiáveis. Uma expressão importada de SSRS pode exigir adaptação. Consulte o catálogo de funções e compare os resultados da cópia original com os da versão migrada.

[Funções e sintaxe](https://github.com/afernandes/Omni.Report/blob/main/docs/expressions.md) · [Estilos e geometria](https://github.com/afernandes/Omni.Report/blob/main/docs/spec/05-styling-and-geometry.md) · [Segurança](Seguranca)
