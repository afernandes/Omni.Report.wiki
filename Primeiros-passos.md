## Rode os exemplos do repositório

Instale o SDK .NET 10. Clone o projeto e execute os comandos da raiz. Em Linux, o Skia pode precisar do Fontconfig e de fontes instaladas. Em Ubuntu, a configuração do CI instala `libfontconfig1`.

```bash
git clone https://github.com/afernandes/Omni.Report.git
cd Omni.Report
dotnet run --project samples/Reporting.Samples.CodeFirst -- ./out
```

Abra `out/01-vendas-por-cliente.pdf`. A amostra também gera arquivos como XLSX, CSV, HTML, SVG e definições editáveis. Algumas amostras usam rede ou fontes opcionais. O caminho de saída pode ser trocado pelo primeiro argumento.

Para experimentar a interface visual:

```bash
dotnet run --project samples/Reporting.Samples.BlazorServer
```

Use o endereço exibido pelo ASP.NET Core. A rota `/designer` abre a autoria visual, `/samples-repx` lista definições prontas e `/report/dispatch-register` demonstra a navegação do Viewer entre páginas e seções.

## Gere um PDF em um console com a versão publicada 0.1.1

Use este exemplo para uma execução local. Antes de adotar uma versão em produção, confira a [página de segurança](Seguranca), que registra um aviso de restauração encontrado na versão publicada 0.1.1.

```bash
dotnet new console --framework net10.0 -n PrimeiroRelatorio
cd PrimeiroRelatorio
dotnet add package AndersonN.Omni.Report.CodeFirst --version 0.1.1
dotnet add package AndersonN.Omni.Report.Layout --version 0.1.1
dotnet add package AndersonN.Omni.Report.Rendering.Skia --version 0.1.1
dotnet add package AndersonN.Omni.Report.Output.Pdf --version 0.1.1
```

Substitua `Program.cs` pelo exemplo:

```csharp
using System.Globalization;
using Reporting.CodeFirst;
using Reporting.Output.Pdf;

CultureInfo.CurrentCulture = CultureInfo.GetCultureInfo("pt-BR");

var vendas = new[]
{
    new { Produto = "Caneta", Total = 25.00m },
    new { Produto = "Caderno", Total = 27.40m },
};

var relatorio = ReportBuilder.Create("Vendas")
    .Page(p => p.A4().Portrait().Margins(20))
    .DataSource("Vendas", vendas)
    .ReportHeader(h => h.Height(12)
        .Text("Relatório de vendas").At(0, 0).Size(170, 10).Bold())
    .Detail(d => d.Height(7)
        .Text("{Fields.Produto}").At(0, 0).Size(110, 6)
        .Text("{Fields.Total:C2}").At(120, 0).Size(50, 6).AlignRight())
    .Build();

var paginado = await relatorio.PaginateAsync();
new SkiaPdfExporter().ExportToFile(paginado, "vendas.pdf");
Console.WriteLine(Path.GetFullPath("vendas.pdf"));
```

Execute `dotnet run`. O PDF deve mostrar os dois produtos e os valores formatados em pt-BR. A área útil horizontal é de 170 mm em A4 com margens laterais de 20 mm.

Na [distribuição modular](Matriz-de-pacotes-NuGet), use `CodeFirst` e `Output.Pdf` da mesma compilação, importe `using Reporting.Output;` e acrescente `.DetailDataSet("Vendas")` após `.DataSource("Vendas", vendas)` para imprimir uma linha por produto. [Migração do detalhe e exemplos](Matrizes-consolidadas-e-por-mestre)

[Instalação e pacotes](Instalacao-e-pacotes) · [Autoria de relatórios](Autoria-de-relatorios) · [Galeria e exemplos](Galeria-e-exemplos)
