Para editar células, configurar uma matriz por loja e testar uma amostra, siga o [tutorial do editor visual do Tablix](Editor-visual-do-Tablix).

Esta página acompanha o [PR #316](https://github.com/afernandes/Omni.Report/pull/316), na [revisão dos exemplos](https://github.com/afernandes/Omni.Report/tree/253ffa0e3e90acd6169b09247761b783194185d5). A versão publicada [v0.1.1](https://github.com/afernandes/Omni.Report/releases/tag/v0.1.1) é anterior a essas mudanças.

## Escolha quais registros alimentam a matriz

| Resultado desejado | Fonte do detalhe | Fonte do Tablix | Relação do Tablix |
| --- | --- | --- | --- |
| Uma matriz para todas as vendas | Em branco | `Sales` | Em branco |
| Uma matriz com as vendas da loja atual | `Stores` | `Sales` | `StoreSales` |
| Total geral após a última loja | Matriz no rodapé do relatório | `Sales` | Em branco |

A fonte do detalhe determina quantas vezes a banda aparece. A fonte do Tablix fornece os registros a agrupar. Se a banda percorre `Stores` e você deixa a matriz sem relação, todas as lojas exibem o mesmo consolidado. Com a relação, uma loja sem vendas ainda aparece e pode exibir a mensagem configurada em `NoRowsMessage`.

**Ao migrar uma listagem antiga**, identifique a fonte que fornecia os registros do detalhe. Selecione-a em **Detail dataset** ou use `.DetailDataSet("Sales")` para manter uma ocorrência por venda. O detalhe sem fonte passa a gerar uma única ocorrência, mesmo se houver fontes cadastradas.

## Configurar no Designer

1. Cadastre `Stores` com o campo `Id` e `Sales` com `StoreId`, `Category`, `Month` e `Amount`. Para um relatório por loja, crie a relação `StoreSales` na fonte filha e associe `Stores.Id` a `Sales.StoreId`.
2. Abra as propriedades da banda **Detail** e escolha a fonte de acordo com a tabela acima. Insira **Table**, ative **Matrix** e selecione `Sales` em **Dataset**.
3. Para o relatório por loja, escolha `StoreSales` em **Master relation**. Use `Fields.Category` nas linhas, `Fields.Month` nas colunas e a soma de `Fields.Amount` como medida. Insira um texto com `{Fields.Name}` no detalhe para identificar cada loja.
4. Confira em **Preview (F5)**. O exemplo **23 · Sales by store** mostra Central com 20,00, North com 31,50, West sem vendas e 51,50 no rodapé. Se uma relação estiver inválida, o diagnóstico `ORL027` identifica o vínculo a corrigir.

## Configurar em Code First

No exemplo 23, `.Relation("StoreSales", "Stores", "Id", "Sales", "StoreId")` declara as chaves. O relatório percorre as lojas com `.DetailDataSet("Stores")`. No Tablix, `.DataSet("Sales").MasterRelation("StoreSales")` seleciona as vendas da loja atual **antes** de calcular as medidas. A segunda matriz usa a mesma fonte no rodapé, com a relação em branco. [Exemplo completo em C#](https://github.com/afernandes/Omni.Report/blob/253ffa0e3e90acd6169b09247761b783194185d5/samples/Reporting.Samples.CodeFirst/Reports/Sample23_StoreSalesMatrix.cs)

## Reproduzir a paginação no Viewer

Em um clone do projeto, carregue a revisão testada e execute a aplicação de exemplo com o SDK .NET 10.

```bash
git fetch origin pull/316/head
git switch --detach 253ffa0e3e90acd6169b09247761b783194185d5
dotnet run --project samples/Reporting.Samples.BlazorServer
```

Abra as rotas abaixo no endereço exibido pela aplicação. O exemplo 24 tem 12 produtos nas linhas, quatro períodos nas colunas e duas medidas lado a lado, soma e contagem. Ao avançar no Viewer, primeiro aparecem os períodos restantes da mesma faixa de produtos. Depois começa a faixa seguinte.

| Rota | Viewer e PDF | XLSX | Conferência |
| --- | ---: | ---: | --- |
| `/report/matrix-consolidated` | 6 páginas | 5 quebras manuais | 96 vendas. Total de 15.026,40 |
| `/report/matrix-by-store` | 19 páginas | 18 quebras manuais | North soma 5.113,20, South soma 9.913,20 e West exibe `No sales`. O rodapé soma 15.026,40 |

O PDF preserva as páginas do Viewer. O XLSX reúne as células em uma planilha e mantém as medidas numéricas. As quebras manuais separam páginas com conteúdo. O papel, a escala e a impressora escolhidos no Excel podem introduzir quebras adicionais. [Código do exemplo 24](https://github.com/afernandes/Omni.Report/blob/253ffa0e3e90acd6169b09247761b783194185d5/samples/Reporting.Samples.CodeFirst/Reports/Sample24_PaginatedSalesMatrix.cs)

### Arquivos do exemplo 24

| Cenário | Arquivos para conferir |
| --- | --- |
| Consolidado | [PDF](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/tablix/matrix-consolidated.pdf) · [XLSX](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/tablix/matrix-consolidated.xlsx) · [Definição RDL](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/tablix/matrix-consolidated.rdl) |
| Por loja | [PDF](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/tablix/matrix-by-store.pdf) · [XLSX](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/tablix/matrix-by-store.xlsx) |

O RDL consolidado foi validado contra o XSD 2016/01 e reaberto no Omni.Report com as mesmas células, posições e páginas. A execução em um servidor SSRS externo permanece sem validação. Para preservar o vínculo por loja, salve em `.repx` ou `.repjson`. [Formatos e RDL](Formatos-e-RDL)
