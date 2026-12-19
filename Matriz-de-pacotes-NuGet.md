## Qual pacote devo instalar?

Escolha primeiro o que a aplicação recebe. **Se já tem as coordenadas**, use o Canvas. **Se recebe páginas prontas**, escolha o adaptador de saída. **Se precisa calcular bandas, grupos e quebras**, inclua o motor de paginação.

> Esta matriz descreve a linha de desenvolvimento após a R10. A [versão pública 0.1.1](https://github.com/afernandes/Omni.Report/releases/tag/v0.1.1) antecede a separação de Drawing, Canvas e Document. Os exemplos abaixo usam uma compilação local identificada como `0.2.0-r10f.1`. Essa identificação é exclusiva do teste. Consulte [Instalação e pacotes](Instalacao-e-pacotes) para escolher a distribuição.

### Aplicações que desenham ou recebem páginas

Os nomes na segunda coluna são os sufixos de `AndersonN.Omni.Report.`. Por exemplo, `Output.Pdf` corresponde a `AndersonN.Omni.Report.Output.Pdf`. Cada linha mostra o conjunto mínimo de referências diretas para aquele cenário. O NuGet resolve as demais.

| Cenário | Pacotes a instalar | API ou resultado |
|---|---|---|
| Usar apenas medidas, cores, fontes e papel | `Drawing` | `Unit`, `Color`, `Font`, `PhysicalPageSetup` |
| Criar uma biblioteca de desenhos reutilizáveis | `Canvas` | Rotinas que recebem `IRenderingContext`, com chamadas diretas ou fluentes |
| Gerar PDF vetorial diretamente pelo Canvas | `Rendering.Skia` | `SkiaPdfRenderingContext` com texto selecionável |
| Desenhar em uma superfície GDI fornecida pela aplicação | `Rendering.Gdi` | `GdiRenderingContext` no Windows |
| Fazer PDF direto e imprimir via `PrintDocument` | `Rendering.Skia` + `Rendering.Gdi` | Os dois caminhos do [Minimal](https://github.com/afernandes/Omni.Report/tree/c04a2e31a8a3e307aa772b7086220166e35b5b15/samples/Reporting.Samples.Minimal) |
| [Gravar ou consultar um REPDOC v3](Documento-repdoc) | `Document` | `RenderedReportFile.OpenPackage` e `RepDocPageSource`. Inclui Canvas e Drawing, sem Core |
| Gerar PDF a partir de um `RenderedReport` ou `.repdoc` | `Output.Pdf` | `SkiaPdfExporter` |
| Enviar páginas prontas à fila do Windows | `Printing.WindowsSpooler` | `WindowsSpoolerPrinter` em `net10.0-windows` |
| Gravar o comprovante, gerar PDF e imprimir pelo spooler | `Output.Pdf` + `Printing.WindowsSpooler` | Ambos trazem Document. O primeiro usa Skia e o segundo usa GDI |
| Enviar dados para uma térmica ESC/POS | `Printing.EscPos` | `EscPosPrinter`, transporte e largura em pontos configurados pela aplicação |
| Abrir a impressão nativa no Android | `Printing.Android` | `AndroidPrintFrameworkPrinter` com `Android.Content.Context`. Use o pacote Android real do CI junto com os pacotes da mesma compilação |
| Criar um exportador ou driver próprio | `Output` ou `Printing` | Implemente `IReportExporter` ou `IReportPrinter` |

**Exemplo para um PDV.** Se a venda só precisa produzir um PDF imediato, instale `Rendering.Skia`. Para guardar uma segunda via que também possa ser reimpressa, instale `Output.Pdf` e o driver escolhido. Grave um `.repdoc` por documento, respeitando os controles de acesso da aplicação. [Veja o código completo](Canvas-e-documentos).

### Relatórios com bandas, interface e integração

| Cenário | Referências diretas | Como combinar |
|---|---|---|
| Montar em C# e paginar | `CodeFirst` | Já traz Layout, Core, fontes de dados e expressões. Para PDF, acrescente `Output.Pdf` |
| Paginar uma definição já construída | `Layout` | `ReportPaginator` pode gerar páginas, um documento em memória ou um cache temporário |
| Ler e gravar definições editáveis | `Serialization` | Acrescente `Layout` para paginar. Consulte [Formato nativo e CLI](Formato-nativo-e-CLI) |
| Exibir relatório em Blazor | `Viewer.Blazor` | Inclui Layout, PDF e SVG. Para XLSX ou um driver específico, adicione o adaptador necessário |
| Editar e visualizar no navegador | `Designer.Blazor` | Inclui Viewer. Acrescente `Designer.Blazor.DataConnect` para as conexões do Designer |
| Compor serviços no ASP.NET Core | `Hosting.AspNetCore` | Adicione somente os exportadores desejados. Consulte [Hospedagem e DI](Hospedagem-e-DI) |
| Importar arquivos delimitados no código da P1.5 | `DataSources.Csv` | [Tutorial de CSV](Importar-CSV). Disponível no código da P1.5, posterior à versão 0.1.1. |
| Carregar dados externos | `DataSources.Sqlite`, `DataSources.PostgreSql`, `DataSources.SqlServer`, `DataSources.MySql`, `DataSources.AdoNet`, `DataSources.Json`, `DataSources.Xml`, `DataSources.WebService` ou `DataSources.FileSystem` | Escolha o provedor conforme a origem. [Fontes de dados](Fontes-de-dados) |
| Criar componentes próprios | `Templates` para o `dotnet new` | O projeto gerado referencia CodeFirst na versão do pacote de templates. [Tutorial](Template-de-biblioteca-de-componentes) |

### Exportação por formato

| Preciso de | Pacote | Observação |
|---|---|---|
| PDF vetorial | `Output.Pdf` | Inclui Skia e HarfBuzz |
| [Excel](Exportacao-Excel) | `Output.Excel` | ClosedXML para layout e Open XML para análise na P2.2 |
| Word | `Output.Docx` | Inclui Open XML e o suporte a imagens |
| Imagens PNG e TIFF | `Output.Image` | Rasterização com Skia |
| Página HTML ou SVG | `Output.Html` ou `Output.Svg` | HTML usa o exportador SVG |
| CSV, JSON, Markdown ou XML | `Output.Csv`, `Output.Json`, `Output.Markdown` ou `Output.Xml` | Um pacote por formato. Cada um depende diretamente apenas de Output |
| Registrar os nove formatos comuns em DI | `Output.All` | `AddOmniReportExporters()` registra PDF, XLSX, DOCX, HTML, SVG, CSV, JSON, XML e Markdown. Registre PNG e TIFF separadamente |

## Como testar antes da publicação

Na raiz do repositório, com o SDK .NET 10 e o workload `maui-windows` no Windows, gere o conjunto convencional em uma pasta nova. Para repetir a experiência de validação, use a versão de teste abaixo.

```powershell
$version = "0.2.0-r10f.1"
$feed = Join-Path $PWD "artifacts/wiki-feed"
dotnet build OmniReport.slnx -c Release -p:Version=$version
dotnet pack OmniReport.slnx -c Release --no-build -p:Version=$version -o $feed
python -B tools/quality/distribution.py --packages $feed --version $version
```

O script usa Python 3.10 ou posterior, gera consumidores fora da solução e verifica o conjunto convencional. Para incluir o Android ou testar a fila virtual, siga o [guia de distribuição](https://github.com/afernandes/Omni.Report/blob/c04a2e31a8a3e307aa772b7086220166e35b5b15/docs/refatoracao-r10f.md).

Para experimentar apenas o PDF direto, continue na mesma sessão do PowerShell. O exemplo cria um aplicativo separado e usa uma pasta de pacotes própria.

```powershell
$app = Join-Path ([System.IO.Path]::GetTempPath()) ("CanvasDemo-" + [guid]::NewGuid())
dotnet new console -n CanvasDemo -o $app -f net10.0 --no-restore
Set-Location $app
dotnet add package AndersonN.Omni.Report.Rendering.Skia --version $version --no-restore
@"
<configuration>
  <packageSources>
    <clear />
    <add key="local" value="$feed" />
    <add key="nuget" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
  <packageSourceMapping>
    <packageSource key="local"><package pattern="AndersonN.Omni.Report.*" /></packageSource>
    <packageSource key="nuget"><package pattern="*" /></packageSource>
  </packageSourceMapping>
</configuration>
"@ | Set-Content NuGet.Config
dotnet restore --configfile NuGet.Config --packages .packages
```

Copie o primeiro exemplo de [Canvas e documentos](Canvas-e-documentos) para `Program.cs` e execute `dotnet run --no-restore`. Para outro destino, substitua o pacote no comando de instalação e use o alvo Windows quando necessário.

## Conferir a instalação

- Execute `dotnet list package --include-transitive` e confira se todos os pacotes Omni.Report têm a mesma versão.
- Se aparecer `CS0433` em `IRenderingContext`, remova a referência antiga a `Reporting.Rendering`, confira as fontes NuGet e restaure em uma pasta vazia. O namespace `Reporting.Rendering` continua válido em C#.
- Se o aplicativo mínimo trouxer Core ou Layout, procure referências a CodeFirst, Viewer, Designer e Hosting. A [arquitetura modular](Arquitetura) mostra onde cada uma entra.
- Uma exportação em JSON contém dados da saída. Use `.repdoc` para reproduzir o documento pronto e `.omnireport` para editar a definição.

[Canvas e documentos](Canvas-e-documentos) · [Exportação](Exportacao) · [Impressão](Impressao) · [Início](Home)
