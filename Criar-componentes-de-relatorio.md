# Tutorial · criar um componente de relatório

Para incluir o manipulador e a propriedade `Angle`, siga o [exemplo do selo de vencimento](Giro-no-Designer#componente-externo).

[Criar uma biblioteca com o template do Visual Studio ou dotnet new](Template-de-biblioteca-de-componentes) · [Personalizar ícones SVG nos dois templates](Icones-SVG-de-componentes)

Os exemplos usam .NET 10 e a [revisão do PR #327](https://github.com/afernandes/Omni.Report/tree/46d6a67258321d57585a3c29e1bdab88a704900f). A release 0.1.1 é anterior a estas APIs.

Este tutorial constrói o selo do exemplo 29 em uma biblioteca separada. Ao final, o mesmo modelo pode ser inserido pela toolbox, criado em C# e reaberto a partir de um arquivo.

## 1. Prepare a biblioteca

Use a pasta samples/Reporting.Samples.ExpiryBadge como modelo. Crie uma biblioteca .NET 10 e referencie Reporting.CodeFirst. No aplicativo que hospeda o Designer ou lê os arquivos, adicione uma referência à sua biblioteca. O caminho relativo abaixo parte da pasta do projeto de exemplo.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <IsPackable>false</IsPackable>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../../src/Reporting.CodeFirst/Reporting.CodeFirst.csproj" />
  </ItemGroup>
</Project>
```

## 2. Defina as propriedades e a aparência

Crie BadgeDateFormat.cs. As descrições do enum fornecem os rótulos da lista de formatos.

```csharp
using System.ComponentModel;

namespace Reporting.Samples.ExpiryBadge;

public enum BadgeDateFormat
{
    [Description("ISO date")]
    Iso,
    [Description("Local short date")]
    Short,
    [Description("Local long date")]
    Long
}
```

Crie ExpiryBadgeElement.cs. Ao adaptar o selo, escolha um identificador exclusivo da aplicação e mantenha-o estável para que os leitores reconheçam arquivos já salvos. O construtor define o tamanho e o estilo iniciais. Os atributos das propriedades organizam a grade. CreateVisual recebe a cultura do relatório e projeta os valores avaliados em um elemento conhecido pelo paginador. Mantenha o desenho determinístico, pois a medição e a emissão podem invocá-lo separadamente.

```csharp
using System.Globalization;
using Reporting.Components;
using Reporting.Elements;
using Reporting.Geometry;
using Reporting.Metadata;
using Reporting.Styling;

namespace Reporting.Samples.ExpiryBadge;

[ReportComponent("sample.expiry-badge", "Expiry badge", "calendar")]
[TextStyled]
public sealed record ExpiryBadgeElement : ReportComponentElement
{
    public ExpiryBadgeElement()
    {
        Bounds = new Rectangle(Unit.Zero, Unit.Zero, Unit.FromMm(64), Unit.FromMm(12));
        Style = Style.Default with
        {
            Border = Border.Uniform(BorderLineStyle.Solid, Unit.FromPoint(1), Color.FromHex("#334155")),
            HorizontalAlignment = HorizontalAlignment.Center,
            VerticalAlignment = VerticalAlignment.Middle
        };
    }

    [PropertyGrid(Category = "Expiry badge", Label = "Expires on", Order = 1)]
    public DateOnly? ExpiresOn { get; init; }

    [PropertyGrid(Category = "Expiry badge", Label = "Date format", Order = 2)]
    public BadgeDateFormat DateFormat { get; init; }

    [PropertyGrid(Category = "Expiry badge", Label = "Show caption", Order = 3)]
    public bool ShowCaption { get; init; } = true;

    public override ReportElement CreateVisual(CultureInfo culture)
    {
        var format = DateFormat switch
        {
            BadgeDateFormat.Short => "d",
            BadgeDateFormat.Long => "D",
            _ => "yyyy-MM-dd"
        };
        var date = ExpiresOn?.ToString(format, culture) ?? "—";
        return new LabelElement { Text = ShowCaption ? $"Expires: {date}" : date };
    }
}
```

## 3. Ofereça um método fluente

Acrescente ExpiryBadgeExtensions.cs. Devolver BandContent permite encadear posição e vínculos por expressão.

```csharp
using Reporting.CodeFirst;

namespace Reporting.Samples.ExpiryBadge;

public static class ExpiryBadgeExtensions
{
    public static BandContent ExpiryBadge(this BandContent band, DateOnly? expiresOn,
        BadgeDateFormat format = BadgeDateFormat.Iso, bool showCaption = true) =>
        band.Element(new ExpiryBadgeElement { ExpiresOn = expiresOn, DateFormat = format, ShowCaption = showCaption });
}
```

## 4. Registre o componente no host

O modelo deriva de `ReportComponentElement`. O atributo `[ReportComponent("sample.expiry-badge", "Expiry badge", "calendar")]` declara o identificador persistente, a chave de tradução da legenda e o ícone. O construtor público sem parâmetros define o tamanho e a borda iniciais. Os atributos das propriedades configuram a categoria, o rótulo e a ordem na grade.

Use o mesmo catálogo para a toolbox e para abrir arquivos. Cada host escolhe as extensões que aceita. O identificador deve ser estável mesmo se a classe ou o assembly mudar de nome. [Modelo do selo](https://github.com/afernandes/Omni.Report/blob/46d6a67258321d57585a3c29e1bdab88a704900f/samples/Reporting.Samples.ExpiryBadge/ExpiryBadgeElement.cs)

```csharp
using Reporting.Components;
using Reporting.Designer.Blazor.ViewModels;
using Reporting.Samples.ExpiryBadge;
using Reporting.Serialization;

var catalog = ReportComponentCatalog.Empty.With<ExpiryBadgeElement>();
var state = new DesignerState { Components = catalog };
var xml = new RepxSerializer(migrations: null, components: catalog);
var json = new RepJsonSerializer(catalog);
```

No Blazor, passe o estado ao componente com `<ReportDesigner InitialState="state" />`. Um leitor sem o registro recebe um diagnóstico com `sample.expiry-badge`. No Designer, uma tentativa de abertura que falha preserva o documento em edição.

Para traduzir novos rótulos e categorias, consulte [Localização](Localizacao). Para atribuir um calendário a uma propriedade do seu componente, consulte [Grade de propriedades](PropertyGrid-e-editores).

## 5. Crie o relatório e valide a extensão

```csharp
using Reporting.CodeFirst;

namespace Reporting.Samples.ExpiryBadge;

public static class ExpiryBadgeReport
{
    public static Report Build() => ReportBuilder.Create("Expiry badge")
        .Detail(detail => detail.Height(28)
            .ExpiryBadge(new DateOnly(2030, 6, 30)).At(12, 6)
            .Bind("Style.Border.Top.Color", "'#B45309'"))
        .Build();
}
```

1. Insira duas instâncias pela toolbox e altere a data de apenas uma. Confira que a outra conserva seu valor.
2. Vincule a cor da borda superior por **fx**. Salve e reabra em REPX e REPJSON. Confira a data, a posição, a expressão e a borda.
3. Gere a prévia e o PDF e compare o texto e a borda. Abra em outro host sem o registro e confira o identificador no diagnóstico.

Execute `dotnet test tests/Blazor/Reporting.Designer.Blazor.Tests --filter FullyQualifiedName~ExpiryBadgeTests` na raiz do repositório. [Testes do componente](https://github.com/afernandes/Omni.Report/blob/46d6a67258321d57585a3c29e1bdab88a704900f/tests/Blazor/Reporting.Designer.Blazor.Tests/ExpiryBadgeTests.cs) · [Uso no Designer e no Code First](Selo-de-vencimento).

## Editar o componente inteiro

A partir do PR #332, o host pode registrar um diálogo para o duplo clique e a tecla F2. Veja o exemplo do selo com prévia e confirmação em uma operação de histórico em [Edição direta de texto e editores de componentes](Editores-de-componentes).
