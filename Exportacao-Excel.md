Escolha **Layout do relatório** para entregar páginas já preparadas. Use **Dados para análise** para filtrar vendas, somar valores ou alimentar uma tabela dinâmica. Os dois modos geram um arquivo XLSX.

> Este tutorial acompanha a [P2.2 do OmniReport](https://github.com/afernandes/Omni.Report/pull/364) na branch `main`. A versão 0.1.1 é anterior a essas APIs. Para reproduzir os exemplos, use o código-fonte da [revisão documentada](https://github.com/afernandes/Omni.Report/tree/2517e7b2031d8dfd4fd22ceb289e311c4994e3ab). A publicação dos pacotes é separada.

| O que muda | Layout do relatório | Dados para análise |
| --- | --- | --- |
| Origem | Páginas do documento | Nova execução da consulta autorizada |
| Conteúdo | Títulos, detalhes, grupos, totais e formatação representável | Colunas escolhidas pelo autor, sem repetição visual |
| Divisão em abas | Uma aba ou uma por página | Uma aba ou uma por valor da chave |
| Intervalo | Todas, página atual ou intervalo inclusivo | Todos os registros correspondentes |
| Escrita | ClosedXML, com a seleção materializada | Open XML sequencial, com preparação dos dados quando necessária |
| Canvas e REPDOC | Disponível com as informações gravadas | Requer consulta separada fornecida pelo host |

## Primeira exportação no navegador

Na raiz do repositório, com o SDK .NET 10, execute:

```powershell
dotnet run --project samples/Reporting.Samples.BlazorServer
```

Abra o endereço que o terminal informar e acrescente `/report/vendas`. No [ReportViewer](ReportViewer), clique em **XLSX**. Para repetir pelo [Designer](Designer-visual), abra `/designer`, escolha **01 · Vendas**, clique em **Prévia**, confirme os parâmetros e abra a seta ao lado de PDF. Selecione **Excel**.

### Exportar as páginas

![Opções para selecionar páginas e congelar o cabeçalho](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/images/excel/layout.png)

1. Escolha **Layout do relatório**. Para praticar com várias páginas, use `/report/matrix-by-store`.
2. Selecione **Intervalo de páginas** e digite `2-4`. A contagem começa em 1. Um intervalo invertido ou fora do documento bloqueia o botão.
3. Marque **Uma aba por página** e clique em **Exportar**. Confira as abas `Page 2`, `Page 3` e `Page 4`. Sem essa opção as páginas ficam juntas.

Para reproduzir com precisão o desenho de um documento, prefira [PDF](PDF-incremental). A grade do Excel aproxima bordas e mesclagens e pode omitir objetos gráficos e gradientes.

### Criar uma aba para cada cliente

![Dados de vendas com uma aba por cliente, filtros e cabeçalho congelado](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/images/excel/analysis.png)

1. Volte ao exemplo **01 · Vendas** e selecione **Dados para análise**. O nome da região identifica a projeção autorizada. Se a opção estiver ausente, confira o registro e a autorização descritos abaixo.
2. Em **Divisão em abas**, escolha **Uma aba por Cliente**. Deixe os filtros e o congelamento ativados.
3. Clique em **Exportar**. A consulta usa os parâmetros da execução, mas os dados podem ter mudado desde a prévia.
4. Confira os resultados. A amostra contém quatro clientes, dez vendas e total de **R$ 337,70**. Para conferir na aba de Ana Beatriz, some os três valores da coluna Total. O resultado é R$ 88,10.

As escolhas desse diálogo valem para o download atual. **Cancelar** ou Escape antes da confirmação fecha o diálogo sem consultar a fonte. Durante a geração, o cancelamento solicita a interrupção da operação.

## Configurar o relatório no Designer

Uma projeção é a lista de colunas que o autor deseja disponibilizar para análise. A aplicação ainda precisa autorizar a execução.

1. Vincule a banda **Detalhe** a uma [fonte de dados](Fontes-de-dados). Abra **Dados → Dados para análise**.
2. Dê um nome à projeção e adicione os campos. Para um valor calculado use **+ Expressão** e o editor **fx**.
3. Defina o título, o tipo e o formato. Para manter um preço somável, use `Fields.PrecoUnitario` como expressão, tipo numérico e `C2` no campo de formato. Converter a expressão em texto monetário impede somas numéricas.
4. Ordene as colunas pelas setas. Escolha uma chave padrão para as abas ou **Aba única**.
5. Clique em **Aplicar** e salve. A configuração é preservada em `.omnireport`, `.omnireport.json`, REPX e REPJSON. A consulta autorizada e os resultados pertencem à aplicação.

O relatório aceita uma projeção por vez. O detalhe comum exige uma fonte vinculada, sem subdetalhes, relações ou regiões aninhadas. Para matrizes, selecione a região explicitamente. Expressões dependentes da posição física na página não são válidas na análise.

## Code First de ponta a ponta

Crie uma aplicação de console .NET 10 com referências aos projetos `src/Reporting.CodeFirst` e `src/Output/Reporting.Output.Excel`. O [adaptador Excel](https://github.com/afernandes/Omni.Report/tree/2517e7b2031d8dfd4fd22ceb289e311c4994e3ab/src/Output/Reporting.Output.Excel) corresponde ao pacote `AndersonN.Omni.Report.Output.Excel` na [matriz de pacotes](Matriz-de-pacotes-NuGet). O exemplo usa uma definição criada pelo próprio programa e três registros locais.

```csharp
using Reporting;
using Reporting.CodeFirst;
using Reporting.Data;
using Reporting.Output;
using Reporting.Output.Excel;

var sales = new[]
{
    new { Store = "North", Product = "Pencil", Amount = 12.50m },
    new { Store = "South", Product = "Folder", Amount = 20.00m },
    new { Store = "North", Product = "Paper", Amount = 7.25m }
};

var report = ReportBuilder.Create("Sales")
    .DataSource("Sales", sales)
    .DetailDataSet("Sales")
    .Detail(row => row.Height(7)
        .Text("{Fields.Store}").At(0, 0).Size(50, 7)
        .Text("{Fields.Product}").At(50, 0).Size(70, 7)
        .Text("{Fields.Amount:N2}").At(120, 0).Size(40, 7))
    .Analysis("Sales", "Sales",
        new AnalysisColumn("Store", "Fields.Store", AnalysisValueType.Text),
        new AnalysisColumn("Product", "Fields.Product", AnalysisValueType.Text),
        new AnalysisColumn("Amount", "Fields.Amount", AnalysisValueType.Number, "N2"))
    .AnalysisGroupBy(0)
    .Build();

var trusted = report.Definition;
bool Allow(ReportDefinition definition, AnalysisColumn column) =>
    ReferenceEquals(definition, trusted) &&
    column.Expression is "Fields.Store" or "Fields.Product" or "Fields.Amount";

var exporter = new ExcelExporter(new ExcelExportOptions
{
    FreezeHeader = true,
    AutoFilter = true,
    MaxWorksheets = 64,
    OnAnalysisProgress = rows => Console.WriteLine($"Rows written: {rows}"),
    OnWarning = warning => Console.WriteLine(warning.Code)
});

using var cancellation = new CancellationTokenSource();
var token = cancellation.Token;
await using (var output = File.Create("Sales-data.xlsx"))
{
    await exporter.ExportAnalysisAsync(report.StreamAnalysis(Allow), output, token);
}

var pages = await report.PaginateAsync(cancellationToken: token);
await using (var output = File.Create("Sales-layout.xlsx"))
{
    await exporter.ExportAsync(pages, output, token);
}
```

O programa cria `Sales-layout.xlsx` e `Sales-data.xlsx` na pasta de execução. Na segunda planilha, a aba `North` contém duas linhas que somam 19,75 e `South` contém uma de 20,00. `AnalysisGroupBy(0)` usa a primeira coluna da projeção. Retire essa chamada para gerar uma única aba e permitir leitura sequencial em listagens compatíveis.

Para exportar apenas um intervalo de um relatório maior, use `await exporter.ExportAsync(pages, output, new PageRange(2, 4), token)`. Para criar uma aba por página, configure `SheetPerPage = true`. Se precisar inspecionar os registros antes de gravá-los, use `await report.ProjectAsync(Allow)` e passe a tabela a `ExportAnalysisAsync`. Esse caminho materializa os registros.

## Tablix, múltiplas medidas e relações mestre-detalhe

No [editor visual de Tablix](Editor-visual-do-Tablix), configure os eixos, as medidas e a relação mestre. Em **Dados → Dados para análise**, selecione **Região da matriz** e **Formato dos dados**. No Code First, defina o identificador do Tablix com `.Id("salesMatrix")` e escolha uma das chamadas abaixo antes de `Build()`.

| Objetivo | Chamada no construtor |
| --- | --- |
| Uma linha por combinação com dados | `builder.MatrixAnalysis("Sales", "salesMatrix")` |
| Colunas lado a lado por período e medida | `builder.MatrixAnalysis("Sales", "salesMatrix", rectangular: true)` |
| Separar pela primeira dimensão ou chave mestre | `builder.MatrixAnalysis("Sales", "salesMatrix").AnalysisGroupBy(0)` |

No formato normalizado, uma linha pode representar loja, produto, mês, quantidade e receita. No retangular, uma linha de produto pode conter colunas de quantidade e receita para cada mês. Interseções ausentes ficam vazias no formato retangular e não geram registros normalizados. No retangular, a divisão em abas aceita apenas chaves estáveis de linha ou de mestre.

A projeção opera sobre as interseções anteriores à paginação. Subtotais, totais gerais e repetições provocadas pelo corte horizontal ficam fora dos dados. Um detalhe repetido exige relação explícita com o mestre. Selecione uma matriz diretamente no cabeçalho do relatório, no detalhe ou no rodapé do relatório.

| Exemplo | O que conferir |
| --- | --- |
| [19 · Matriz larga](https://github.com/afernandes/Omni.Report/blob/2517e7b2031d8dfd4fd22ceb289e311c4994e3ab/samples/Reporting.Samples.CodeFirst/Reports/Sample19_CrosstabLargo.cs) | 12 linhas e 18 produtos em colunas, sem duplicação pelo corte de páginas |
| [20 · Várias medidas](https://github.com/afernandes/Omni.Report/blob/2517e7b2031d8dfd4fd22ceb289e311c4994e3ab/samples/Reporting.Samples.CodeFirst/Reports/Sample20_SalesMatrix.cs) | Quantidade e receita na mesma combinação |
| [24 · Consolidado e por loja](https://github.com/afernandes/Omni.Report/blob/2517e7b2031d8dfd4fd22ceb289e311c4994e3ab/samples/Reporting.Samples.CodeFirst/Reports/Sample24_PaginatedSalesMatrix.cs) | Compare `/report/matrix-consolidated` e `/report/matrix-by-store`. A soma das abas North e South corresponde ao consolidado de 15.026,40 |

## Habilitar no host Blazor

### Registro

Com os projetos `Reporting.Hosting.AspNetCore` e `Reporting.Output.Excel`, importe `Reporting.Hosting` e `Reporting.Output.Excel` no programa do servidor.

```csharp
builder.Services.AddReporting(options => options.UseExcelOutput(
    new ExcelExportOptions { MaxWorksheets = 64, FreezeHeader = true }));
```

Se o host já registra `AddOmniReportExporters()`, o adaptador já está incluído. O Viewer e o Designer descobrem o formato por `IReportExporter`. O contrato `IExcelExporter` habilita o diálogo. Um adaptador externo que implemente apenas `IReportExporter` com formato `xlsx` mantém o download direto.

### Viewer

```razor
<ReportViewer Report="_rendered" ExcelAnalysis="_analysis" />
```

Importe `Reporting.Viewer.Blazor`. Na preparação, associe a mesma definição e os mesmos parâmetros à prévia e à consulta adiada. O trecho pressupõe o relatório e a política `Allow` do exemplo anterior e os parâmetros recebidos pelo componente.

```csharp
var values = new Dictionary<string, object?>(parameters);
_rendered = await report.PaginateAsync(values);
_analysis = report.Definition.Analysis is null
    ? null
    : new ExcelAnalysis(report.Definition, report.StreamAnalysis(Allow, values));
```

Atualize `_analysis` ao trocar o relatório ou os parâmetros. Use `null` para disponibilizar apenas o layout. Veja [ReportPage](https://github.com/afernandes/Omni.Report/blob/2517e7b2031d8dfd4fd22ceb289e311c4994e3ab/samples/Reporting.Samples.BlazorServer/Components/Pages/ReportPage.razor.cs) e a [política da demonstração](https://github.com/afernandes/Omni.Report/blob/2517e7b2031d8dfd4fd22ceb289e311c4994e3ab/samples/Reporting.Samples.BlazorServer/Components/Pages/SampleExcelAnalysis.cs).

### Designer

```razor
<ReportDesigner ResolveExcelAnalysis="ResolveExcelAnalysis" />
```

O callback recebe a definição da prévia e os parâmetros efetivos. O [exemplo completo](https://github.com/afernandes/Omni.Report/blob/2517e7b2031d8dfd4fd22ceb289e311c4994e3ab/samples/Reporting.Samples.BlazorServer/Components/Pages/DesignerPage.razor.cs) compara a definição atual à versão aprovada pelo servidor e devolve uma consulta adiada. Para experimentar, abra uma amostra original. Se a definição for alterada, a aplicação de exemplo deixa de oferecer a análise até aprovar uma nova versão.

**Política de acesso.** Em produção, valide a empresa, o usuário, os parâmetros, a versão aprovada, a fonte, os filtros e cada expressão inteira. Use uma versão confiável mantida no servidor. O nome do arquivo ou da coluna não garante autorização. Uma máscara visual no relatório exige uma expressão de saída igualmente protegida. A permissão é verificada novamente ao exportar. Se ela for revogada, a operação falha sem recorrer à fonte bruta.

## Grandes volumes e cancelamento

Abra `/report/excel` ou escolha **Excel · 100k** no Designer. Selecione **Dados para análise** e **Aba única**. Cancele após o início do progresso e repita a exportação até o fim. O arquivo completo contém 100 mil registros, mais o cabeçalho, e soma de 50.000.500,00.

A fonte sequencial entrega registros sob demanda. Ordenação, filtros, grupos, relações, matrizes e divisão por chave podem exigir materialização. O contador informa linhas gravadas no escritor. Aguarde a tarefa concluir antes de sinalizar sucesso. A aplicação precisa de espaço na pasta temporária. O destino recebe o arquivo depois que o pacote é fechado. Uma desconexão durante a entrega pode deixar bytes parciais no destino. Ao substituir um arquivo importante, grave em outro caminho e só o substitua após sucesso.

No Viewer, prefira `OnExportStream` para entregar o fluxo pelo servidor. `OnExported` retém uma cópia dos bytes. O download padrão cria um Blob no navegador. Os [benchmarks da P2.2](https://github.com/afernandes/Omni.Report/blob/2517e7b2031d8dfd4fd22ceb289e311c4994e3ab/docs/plano-p2-2-excel.md) medem a exportação local separadamente do transporte. No cenário sintético com um milhão de registros, a leitura sequencial levou 8,34 s e teve pico de 69,8 MiB. Os valores variam com a fonte, o relatório e o ambiente.

## Diagnóstico e limites

| Sintoma | O que verificar |
| --- | --- |
| Excel não aparece | Confira o registro do adaptador no host e os recursos estáticos do Viewer. |
| Só aparece o layout | Verifique a projeção, a aprovação da definição e o callback do host. Prévias limitadas não autorizam uma consulta completa. |
| O número virou texto | Verifique o tipo e o formato. Para preservar números com mais de 15 dígitos significativos, o escritor pode emitir `number-preserved-as-text` em `OnWarning`. |
| Faltam filtros ou o cabeçalho não congela | Confira `AutoFilter` no modo de dados e `FreezeHeader`. No layout, `FrozenRowCount` permite fixar uma quantidade explícita quando faltam metadados, inclusive em Canvas ou REPDOC. |
| Abas receberam sufixos | O exportador ajusta caracteres inválidos, limita o nome a 31 caracteres e diferencia chaves cujos nomes coincidem. |
| Exportação excedeu limites | São 1.048.575 registros mais o cabeçalho, 16.384 colunas e 32.767 caracteres por célula. O padrão de `MaxWorksheets` é 256. Prefira menos chaves, menos colunas ou uma consulta menor. |
| O arquivo contém texto começando por `=` | Na análise, texto permanece literal. Fórmulas no layout exigem metadados explícitos e `EmitFormulas` ativado. |

[Exportação](Exportacao) · [ReportViewer](ReportViewer) · [Fontes de dados](Fontes-de-dados) · [Matriz de pacotes](Matriz-de-pacotes-NuGet)
