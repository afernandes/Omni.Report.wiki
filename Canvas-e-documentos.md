## PDF direto ou documento para segunda via?

Consulte [texto simples e formatado](Rotacao-de-texto#canvas-low-level) e [imagens e códigos](Rotacao-de-imagens-e-codigos#canvas-low-level).

O [exemplo 36D](Agrupamento-e-rotacao-de-conteineres#canvas-low-level) combina `Container` e `DrawContainer` com coordenadas locais e recortes aninhados.

Se você precisa apenas do arquivo PDF, o caminho mais curto é desenhar em `SkiaPdfRenderingContext`. Se precisa enviar o mesmo resultado a vários destinos ou reimprimir em outra execução, grave as páginas com `RecordingRenderingContext`.

> Guia do [PR #376](https://github.com/afernandes/Omni.Report/pull/376) para .NET 10, na [revisão documentada](https://github.com/afernandes/Omni.Report/tree/41899a45fd41809e3d164f2dac2537285134d6c2). Use essa revisão do código ou pacotes gerados localmente a partir dela. A versão 0.2.0 foi validada localmente e não foi publicada nesta entrega.

## 1. Gerar um PDF direto

Instale somente `AndersonN.Omni.Report.Rendering.Skia`. O exemplo usa o Canvas fluente para o título e `page.Context` para a linha. `DrawPage` encerra a página e o descarte do contexto termina a gravação do PDF.

```csharp
using Reporting.Geometry;
using Reporting.Paper;
using Reporting.Rendering;
using Reporting.Rendering.Fluent;
using Reporting.Rendering.Skia;

using var file = File.Create("dispatch.pdf");
using var pdf = new SkiaPdfRenderingContext(file);
pdf.DrawPage(PhysicalPageSetup.A4Portrait, page =>
{
    page.Text("Dispatch note DN-1042", text => text.At(20, 20).Size(160, 12).Font("Arial", 18));
    page.Context.DrawLine(new Point(20.Mm(), 35.Mm()), new Point(180.Mm(), 35.Mm()), PenStyle.Default);
});
```

No [Minimal](https://github.com/afernandes/Omni.Report/tree/c04a2e31a8a3e307aa772b7086220166e35b5b15/samples/Reporting.Samples.Minimal), os dois estilos usam o mesmo contrato de desenho. Para comparar, execute estes comandos na raiz do repositório.

```console
dotnet run --project samples/Reporting.Samples.Minimal -- pdf dispatch.pdf
dotnet run --project samples/Reporting.Samples.Minimal -- direct pdf stock.pdf
dotnet publish samples/Reporting.Samples.Minimal -c Release -p:MinimalPdfOnly=true -o artifacts/minimal-pdf
```

A publicação só para PDF contém Drawing, Canvas e Rendering.Skia. A publicação padrão do Windows inclui ainda Rendering.Gdi para `PrintDocument`. Essa contagem considera apenas bibliotecas do Omni.Report, além da aplicação. O destino gráfico também usa dependências de terceiros e binários nativos.

## 2. Salvar as páginas prontas

Em outro console, instale `AndersonN.Omni.Report.Document`. O gravador recebe os comandos de desenho e conserva texto, posições, estilos, caminhos, recortes e imagens incorporadas. O exemplo usa duas páginas físicas no mesmo arquivo.

```csharp
using Reporting.Geometry;
using Reporting.Layout;
using Reporting.Paper;
using Reporting.Rendering;

using var recorder = new RecordingRenderingContext(new AverageWidthTextMeasurer());
foreach (var title in new[] { "Dispatch note DN-1042", "Stock count sheet" })
{
    recorder.BeginPage(PhysicalPageSetup.A4Portrait);
    try
    {
        var bounds = new Rectangle(20.Mm(), 20.Mm(), 160.Mm(), 12.Mm());
        recorder.DrawText(title, bounds, TextStyle.Default);
    }
    finally
    {
        recorder.EndPage();
    }
}

RenderedReportFile.Save(recorder.ToRenderedReport("Inventory"), "inventory.repdoc");
```

O medidor de largura média é suficiente para as caixas fixas do exemplo. Quando a composição depender das medidas do texto, use um medidor do destino e mantenha as mesmas fontes instaladas nas máquinas de origem e de reprodução.

## 3. Reabrir em outro processo e exportar

Para fazer isso na interface, siga o [tutorial do CanvasViewer](Documento-repdoc). Selecione **Abrir .repdoc** e escolha o arquivo criado na etapa anterior.

Instale `AndersonN.Omni.Report.Output.Pdf`. Coloque `inventory.repdoc` no diretório de execução ou ajuste o caminho. O resultado esperado é um PDF com os dois títulos, um por página.

```csharp
using Reporting.Layout;
using Reporting.Output;
using Reporting.Output.Pdf;

var report = RenderedReportFile.Load("inventory.repdoc");
new SkiaPdfExporter().ExportToFile(report, "inventory.pdf");
Console.WriteLine(report.PageCount);
```

Para enviar o documento em memória ao exportador na mesma execução, use diretamente o valor retornado por `ToRenderedReport`. O arquivo intermediário é opcional.

## 4. Imprimir a segunda via no Windows

Use um console `net10.0-windows` com `AndersonN.Omni.Report.Printing.WindowsSpooler`. A fila virtual precisa estar instalada. Use um nome de arquivo livre no diretório de execução.

```csharp
using Reporting.Layout;
using Reporting.Printing;
using Reporting.Printing.WindowsSpooler;

var report = RenderedReportFile.Load("inventory.repdoc");
var options = new PrintOptions("Microsoft Print to PDF")
{
    OutputFile = Path.GetFullPath("inventory-print.pdf")
};
var result = await new WindowsSpoolerPrinter().PrintAsync(report, options);
if (!result.Succeeded)
{
    throw new IOException(result.ErrorMessage, result.Exception);
}
Console.WriteLine(result.PagesPrinted);
```

Para uma impressora física, escolha a fila correta e omita `OutputFile`. Para ESC/POS, confira a largura em pontos e teste o transporte em memória antes de enviar à térmica. Veja o [exemplo de ESC/POS](https://github.com/afernandes/Omni.Report/blob/c04a2e31a8a3e307aa772b7086220166e35b5b15/docs/refatoracao-r10d.md) e o [guia de impressão](Impressao).

## Escolha do armazenamento

| Necessidade | Recurso |
|---|---|
| Editar layout, bandas, expressões e parâmetros | [Definição .omnireport](Formato-nativo-e-CLI) |
| Processar um relatório grande e ler páginas sob demanda durante a execução | `PreparedReport`, com descarte pelo proprietário |
| Guardar o resultado para reprodução futura | `RenderedReportFile.Save` e `OpenPackage` com `.repdoc` |
| Enviar um documento final ao destinatário | PDF |

O [REPDOC v4](Documento-repdoc) reúne páginas JSON independentes em um pacote ZIP. `Load` materializa o documento inteiro. Use `OpenPackage` para ler por posição. Os limites padrão são 32 MiB de arquivo, 256 MiB expandidos e 32 MiB para materialização integral. O arquivo contém os dados impressos. Restrinja o acesso e mantenha as fontes instaladas no destino.

[Contrato REPDOC v4](https://github.com/afernandes/Omni.Report/blob/41899a45fd41809e3d164f2dac2537285134d6c2/docs/plano-documento-canvas.md) · [Arquitetura modular](Arquitetura) · [Matriz NuGet](Matriz-de-pacotes-NuGet)


## Texto formatado na P1.3

[Medir e desenhar texto formatado no Canvas](Rich-Text-em-CSharp) e gerar um PDF a partir do documento reaberto.
