## Escolha a forma de autoria

| Abordagem | Quando usar |
| --- | --- |
| `ReportBuilder` em C# | Relatórios versionados com a aplicação, construídos com dados tipados |
| `ReportDefinition` e seus records | Definições geradas por outra camada, regras ou ferramentas próprias |
| Designer Blazor | Autoria e ajuste visual de definições, com preview |
| Canvas direto | Etiquetas, crachás, certificados e páginas com posições calculadas pela aplicação |

No modelo bandado, uma banda de relatório costuma aparecer uma vez, uma banda de página acompanha cada página aplicável e o detalhe é repetido para os registros. Use cabeçalho e rodapé de grupo para mudanças de chave e totais por grupo. O `Tablix` atende grades e matrizes com regras próprias de paginação.

Na revisão do PR #316, a repetição por registro exige uma fonte explícita na banda de detalhe. Listagens que dependiam da primeira fonte cadastrada precisam indicar essa fonte ao migrar. [Escolher a fonte do detalhe e da matriz](Matrizes-consolidadas-e-por-mestre)

Consulte o [exemplo de tipografia no Code First e no Canvas](Fontes-e-tipografia) para usar o mesmo catálogo da medição até a exportação.

Veja como [usar cores semânticas e gradientes no Code First e no Canvas](Cores-e-preenchimentos).

## Parâmetros no Code First

Use `AddMultiple<T>()` para vários padrões tipados e `AddExpression<T>()` para um padrão calculado. [Exemplo com estados, cidades e data](Parametros-de-relatorio).

## Elementos e coordenadas

Reposicione texto, imagens, linhas, retângulos e demais itens usando as coordenadas da banda. Trabalhe em milímetros ao construir o layout e respeite margens e área útil. Consulte o catálogo para códigos de barras, gráficos, mapas, KPIs, sub-relatórios, bookmarks e ações. Confirme o resultado no formato de saída escolhido, sobretudo para fontes, imagens e elementos interativos.

## Canvas direto

```csharp
using Reporting.Geometry;
using Reporting.Paper;
using Reporting.Rendering;
using Reporting.Rendering.Skia;
using Reporting.Styling;

using var canvas = new SkiaRenderingContext();
canvas.BeginPage(PhysicalPageSetup.A4Portrait);
canvas.DrawRectangle(
    new Rectangle(Unit.FromMm(20), Unit.FromMm(20), Unit.FromMm(120), Unit.FromMm(20)),
    pen: null,
    fill: new BrushStyle(Color.FromRgb(38, 77, 103)));
canvas.EndPage();
File.WriteAllBytes("canvas.png", canvas.GetPagePng(0));
```

[Guia de Canvas, PDF e segunda via](Canvas-e-documentos) · [Escolher pacotes](Matriz-de-pacotes-NuGet)

Ao usar papel contínuo, use `ContinuousPageOptions` para controlar altura, pixels e quantidade de operações de desenho. Valide a altura final e a resolução antes de integrar à impressão física.

[Catálogo de elementos](https://github.com/afernandes/Omni.Report/blob/main/docs/spec/03-report-items.md) · [Canvas em detalhe](https://github.com/afernandes/Omni.Report/blob/main/docs/low-level-canvas.md) · [Tablix e paginação](Tablix-e-paginacao)

## Propriedades e componentes personalizados

- [Grade de propriedades e editores personalizados](PropertyGrid-e-editores)
- [Selo de vencimento no Designer e no Code First](Selo-de-vencimento)
- [Tutorial de criação de componentes de relatório](Criar-componentes-de-relatorio)
