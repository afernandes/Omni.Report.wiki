## Escolha a distribuição

[Criar uma biblioteca com o template do Visual Studio ou dotnet new](Template-de-biblioteca-de-componentes)

- **NuGet publicado** para integrar uma versão lançada. Mantenha os pacotes OmniReport da aplicação na mesma versão.
- **Código em `main`** para executar os exemplos e experimentar recursos em desenvolvimento. Esta wiki acompanha essa linha. Consulte as [Releases](https://github.com/afernandes/Omni.Report/releases) para descobrir o que já foi publicado.

O ID NuGet usa `AndersonN.Omni.Report.`. As APIs C# ficam em `Reporting.*` e as bibliotecas Razor usam `_content/Reporting.Designer.Blazor` e `_content/Reporting.Viewer.Blazor`.

| Necessidade | Sufixos dos pacotes |
| --- | --- |
| Autoria fluente e paginação | `CodeFirst`, `Layout` |
| Renderização | `Rendering.Skia` ou `Rendering.Gdi` para Windows |
| Designer e Viewer | `Designer.Blazor`, `Viewer.Blazor`. Para conexões SQL no Designer, `Designer.Blazor.DataConnect` |
| Formatos de saída | `Output` para o contrato, `Output.Pdf`, `Output.Excel`, `Output.Docx` e demais formatos individuais |
| Registro de exportadores de uso comum | `Output.All`. Veja os formatos exatos em [Exportação](Exportacao) |
| Dados externos | `DataSources.AdoNet`, `DataSources.Sqlite`, `DataSources.PostgreSql`, `DataSources.SqlServer`, `DataSources.MySql`, `DataSources.Json`, `DataSources.Xml`, `DataSources.WebService`, `DataSources.FileSystem` |
| Impressão | `Printing`, `Printing.WindowsSpooler`, `Printing.EscPos` ou o driver Android conforme o TFM |
| Hospedagem e serialização | `Hosting.AspNetCore`, `Serialization` |
| Recursos opcionais | `Barcode`, `Maps`, `Expressions.Roslyn` para execução explícita de C# confiável |

## Plataforma

A base do motor usa `net10.0`. GDI e Windows Spooler são específicos de Windows. Para compilar a integração Android real, instale a workload `android` e habilite `OMNIREPORT_BUILD_ANDROID=true`. Para compilar a solução completa em Windows, instale `maui-windows` para a amostra MAUI. O [guia de desenvolvimento](Desenvolvimento-e-contribuicao) descreve os comandos e os testes por plataforma.

[Pacote Core no NuGet](https://www.nuget.org/packages/AndersonN.Omni.Report.Core) · [Primeiros passos](Primeiros-passos)
