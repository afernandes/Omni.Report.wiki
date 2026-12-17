> Guia do [PR #360](https://github.com/afernandes/Omni.Report/pull/360) para .NET 10, na [revisão documentada](https://github.com/afernandes/Omni.Report/tree/3a93ec850e88674fce0429a53798530314c123ec). Use essa revisão do código ou pacotes gerados localmente a partir dela. A versão 0.2.0 foi validada localmente e não foi publicada nesta entrega.

## Preparar um console com .NET 10

Na raiz do repositório, crie um projeto de demonstração. Execute os comandos no PowerShell. Para cada tutorial, substitua todo o conteúdo de `artifacts/RichDemo/Program.cs` pelo respectivo bloco C# e execute `dotnet run --project artifacts/RichDemo`. Os arquivos serão gravados no diretório de execução.

```powershell
dotnet new console -f net10.0 -o artifacts/RichDemo
dotnet add artifacts/RichDemo reference src/Reporting.CodeFirst/Reporting.CodeFirst.csproj
dotnet add artifacts/RichDemo reference src/Output/Reporting.Output.Pdf/Reporting.Output.Pdf.csproj
```

## Code First · Gerar uma frase com valor dinâmico

O primeiro programa cria `orders.pdf`. O nome vem do registro, a palavra intermediária é literal e o valor recebe formato monetário e cor condicional. O texto **Terms** abre um endereço externo em leitores que permitem hiperlinks.

```csharp
using Reporting.CodeFirst;
using Reporting.Elements;
using Reporting.Layout;
using Reporting.Output;
using Reporting.Output.Pdf;
using Reporting.Rendering.Skia;

var orders = new[] { new { Customer = "Maya Chen", Total = 139.90m } };
var report = ReportBuilder.Create("Order summary")
    .Page(p => p.A4().Margins(15))
    .DataSource("Orders", orders)
    .DetailDataSet("Orders")
    .Detail(d => d.Height(16)
        .Text(t => t.Expression("Fields.Customer", r => r.Bold().Bookmark("customer"))
            .Literal(" paid ")
            .Expression("Fields.Total", r => r.Format("C2").Bold()
                .Bind("Style.ForeColor", "IIf(Fields.Total > 100, '#047857', '#475569')"))
            .Paragraph(p => p.SpaceBefore(2).Literal("Terms",
                r => r.Underline().Action(ElementAction.ToUrl("https://example.org/terms")))))
        .At(0, 0).Size(120, 16).ElementCanGrow().ElementCanBreak())
    .Build();

using var metrics = new SkiaRenderingContext();
var document = await new ReportPaginator().PaginateAsync(new PaginationRequest
{
    Definition = report.Definition,
    DataSources = report.DataSources,
    Measurer = metrics
});
new SkiaPdfExporter().ExportToFile(document, "orders.pdf");
```

Confira **Maya Chen paid R$ 139,90**. Experimente alterar o total para `80m`. A expressão de cor será reavaliada. Para repetir a banda com vários clientes, dê a cada marcador um identificador exclusivo ou remova o marcador do exemplo.

A largura e a altura estão em milímetros. `ElementCanGrow()` permite crescer além da altura inicial e `ElementCanBreak()` permite continuar uma caixa longa na página seguinte. O [contrato completo](https://github.com/afernandes/Omni.Report/blob/3a93ec850e88674fce0429a53798530314c123ec/samples/Reporting.Samples.CodeFirst/Reports/Sample33_RichContract.cs) inclui recuo, espaçamento, numeração e retorno ao início.

## Canvas Low Level · Medir, desenhar e reabrir

Use este segundo programa quando a aplicação já calculou os valores e controla as coordenadas. Para uma aplicação dedicada ao Canvas, a referência a Code First pode ser removida. Veja a [matriz de pacotes](Matriz-de-pacotes-NuGet).

```csharp
using Reporting.Geometry;
using Reporting.Layout;
using Reporting.Output;
using Reporting.Output.Pdf;
using Reporting.Paper;
using Reporting.Rendering;
using Reporting.Rendering.Fluent;
using Reporting.Rendering.Skia;
using Reporting.Styling;

using var metrics = new SkiaRenderingContext();
using var recorder = new RecordingRenderingContext(metrics);
recorder.DrawPage(PhysicalPageSetup.A4Portrait, page =>
{
    var block = page.MeasureFormattedText(t => t.At(20, 20).Width(120)
        .Literal("Order ").Literal("#1041", r => r.Bold().Color(Color.Blue))
        .Paragraph(p => p.SpaceBefore(2).Literal("Paid", r => r.Italic())));
    block.Draw(page.Context);
});
var receipt = recorder.ToRenderedReport("Receipt");
RenderedReportFile.Save(receipt, "receipt.repdoc");
var reopened = RenderedReportFile.Load("receipt.repdoc");
new SkiaPdfExporter().ExportToFile(reopened, "receipt.pdf");
```

Confira **Order #1041** e **Paid** em `receipt.pdf`. O PDF é produzido a partir do arquivo reaberto. Para posicionar o próximo elemento, consulte `block.Bounds` depois de medir. O desenho direto permanece disponível em `page.Context`.

## Tablix · Abrir o pedido da linha

O [exemplo 34](https://github.com/afernandes/Omni.Report/blob/3a93ec850e88674fce0429a53798530314c123ec/samples/Reporting.Samples.CodeFirst/Reports/Sample34_RichTablix.cs) usa o trecho abaixo como conteúdo da célula de detalhe. O parâmetro `Id` recebe o valor de `Fields.Id` da linha em que o usuário clicou.

```csharp
new FormattedTextBuilder()
    .Template("Open receipt #{Fields.Id}", r => r.Underline()
        .Action(ElementAction.ToDrillthrough("Receipt",
            new DrillthroughParameter("Id", "Fields.Id"))))
    .Build()
```

Na [página Blazor](https://github.com/afernandes/Omni.Report/blob/3a93ec850e88674fce0429a53798530314c123ec/samples/Reporting.Samples.BlazorServer/Components/Pages/RichTextPage.razor), o Viewer recebe `OpenDetailAsync="RichTextPreview.OpenAsync"`. O Designer pode receber o mesmo callback. O [host de demonstração](https://github.com/afernandes/Omni.Report/blob/3a93ec850e88674fce0429a53798530314c123ec/samples/Reporting.Samples.BlazorServer/Components/Pages/RichTextPreview.cs) reconhece o destino, verifica o identificador e prepara o recibo. Em produção, valide a permissão para o registro e respeite o cancelamento. O Viewer assume o descarte do documento de detalhe retornado.

## Medição no Designer

Para usar Skia na prévia, registre o serviço no aplicativo Blazor antes de construir o host. A prévia resolve o serviço em um escopo próprio. Sem um medidor registrado, o cálculo usa uma estimativa que pode mudar as quebras de linha.

```csharp
builder.Services.AddTransient<Reporting.Rendering.ITextMeasurer>(
    _ => new Reporting.Rendering.Skia.SkiaRenderingContext());
```

[Exemplos 32 a 34](Rich-Text) · [Designer](Rich-Text-no-Designer) · [Saídas e desempenho](Rich-Text-saidas)
