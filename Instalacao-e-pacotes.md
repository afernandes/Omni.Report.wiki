## Escolha a distribuição

[Criar uma biblioteca com o template do Visual Studio ou dotnet new](Template-de-biblioteca-de-componentes)

- **NuGet publicado** para integrar uma versão lançada. Mantenha os pacotes OmniReport da aplicação na mesma versão.
- **Código em `main`** para executar os exemplos e experimentar recursos em desenvolvimento. Esta wiki acompanha essa linha. Consulte as [Releases](https://github.com/afernandes/Omni.Report/releases) para descobrir o que já foi publicado.

O ID NuGet usa `AndersonN.Omni.Report.`. As APIs C# ficam em `Reporting.*` e as bibliotecas Razor usam `_content/Reporting.Designer.Blazor` e `_content/Reporting.Viewer.Blazor`.

## Escolha os pacotes

Consulte a **[matriz NuGet por cenário](Matriz-de-pacotes-NuGet)** para distinguir referências diretas e transitivas, montar um feed local e conferir o resultado. Os módulos da R10 ainda não fazem parte da versão 0.1.1.

- [Canvas e documentos](Canvas-e-documentos) para PDF direto, gravação e segunda via.
- [Arquitetura modular](Arquitetura) para entender quando entram Core e Layout.
- [Exportação](Exportacao) e [impressão](Impressao) para escolher adaptadores.

## Plataforma

A base do motor usa `net10.0`. GDI e Windows Spooler são específicos de Windows. Para compilar a integração Android real, instale a workload `android` e habilite `OMNIREPORT_BUILD_ANDROID=true`. Para compilar a solução completa em Windows, instale `maui-windows` para a amostra MAUI. O [guia de desenvolvimento](Desenvolvimento-e-contribuicao) descreve os comandos e os testes por plataforma.

[Pacote Core no NuGet](https://www.nuget.org/packages/AndersonN.Omni.Report.Core) · [Primeiros passos](Primeiros-passos)
