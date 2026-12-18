# Adicionar modelos e assistentes personalizados ao Omni.Report

[Assistente de criação](Assistentes-de-relatorios) · [Extensões do Designer](Designer-espaco-de-trabalho) · [Localização](Localizacao)

Exemplos da [revisão do PR #362](https://github.com/afernandes/Omni.Report/tree/8ad24df70ac090ae5543ea736250847249358d34), posteriores à versão 0.1.1. A [biblioteca de pedidos](https://github.com/afernandes/Omni.Report/tree/8ad24df70ac090ae5543ea736250847249358d34/samples/Reporting.Samples.OrderTemplates) usa .NET 10 e referencia apenas `Reporting.CodeFirst`. Os contratos ficam em [Reporting.Authoring](https://github.com/afernandes/Omni.Report/tree/8ad24df70ac090ae5543ea736250847249358d34/src/Reporting.Core/Authoring/Templates).

## Experimente os dois pedidos

Execute `dotnet run --project samples/Reporting.Samples.BlazorServer`, abra `/designer` e carregue **23 · Sales by store**. Em **Arquivo → Novo**, procure por `Pedido`.

![Dois modelos de pedido identificados pela origem](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/assistentes/gallery.png)

| Cartão | Quando usar | Identificador |
| --- | --- | --- |
| Pedido · Compras | Um formulário A5 já desenhado. Escolha o nome e clique em **Criar**. | `purchasing.order` |
| Pedido · Vendas | Um documento que depende dos campos e das escolhas do autor. | `sales.order` |

1. Abra **Pedido · Vendas**, escolha `Sales` e mantenha `Amount` marcado. Remover todos os campos numéricos impede o avanço. Se a fonte só tiver textos, escolha outra.
2. Clique em **Avançar**, preencha **Número do pedido** com `SO-843` e desmarque **Incluir linha de aprovação**. As outras opções são as do layout tabular.
3. Clique em **Prévia** e confira o número no cabeçalho. Volte, marque a aprovação e compare. Ao clicar em **Criar**, uma nova guia recebe o relatório editável.

![Opções de construção do pedido de vendas](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/assistentes/settings.png)

O número e a linha de aprovação são **opções de construção**. O gerador usa esses valores para montar os elementos. Se o valor tiver de mudar a cada execução, crie um [parâmetro do relatório](Parametros-de-relatorio).

![Prévia do pedido SO-843 com as três vendas do exemplo](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/assistentes/review.png)

## Registrar a biblioteca existente

No projeto do host, referencie `Reporting.Samples.OrderTemplates.csproj`. No [Program.cs](https://github.com/afernandes/Omni.Report/blob/8ad24df70ac090ae5543ea736250847249358d34/samples/Reporting.Samples.BlazorServer/Program.cs), antes de `builder.Build()`, registre cada extensão uma vez.

```csharp
using Microsoft.Extensions.DependencyInjection;
using Reporting.Authoring;
using Reporting.Samples.OrderTemplates;

builder.Services.AddSingleton<IReportTemplateProvider, PurchaseOrderTemplates>();
builder.Services.AddSingleton<IReportWizard, SalesOrderWizard>();
```

Com o Designer já configurado, a próxima abertura da galeria exibe os cartões. Os exemplos não guardam o estado de edição no serviço. Se a extensão depender de permissões ou dados por usuário, use um escopo coerente com a sessão e filtre o catálogo oferecido.

## Criar seu próprio cartão pronto

Crie uma biblioteca .NET 10 com referência ao projeto `src/Reporting.CodeFirst/Reporting.CodeFirst.csproj`. Em `PackingSlipTemplates.cs`, implemente o provedor.

```csharp
using Reporting;
using Reporting.Authoring;
using Reporting.CodeFirst;

public sealed class PackingSlipTemplates : IReportTemplateProvider
{
    public IEnumerable<ReportStarter> Templates =>
    [
        new(new("shipping.slip", "Packing slip", "Shipping",
            "A5 dispatch form", "Warehouse", ReportTemplate.Invoice), Build)
    ];

    private static ReportDefinition Build() =>
        ReportBuilder.Create("Packing slip")
            .Page(page => page.A5().Margins(10))
            .Detail(detail => detail.Height(30)
                .Label("Packing slip").At(0, 0).Size(125, 9).Bold()
                .Label("Receiver _____________________").At(0, 14).Size(125, 8))
            .Build().Definition;
}
```

Registre `builder.Services.AddSingleton<IReportTemplateProvider, PackingSlipTemplates>();`. Procure por `shipping.slip` na galeria e crie duas cópias. A fábrica `Build` só é chamada na seleção do cartão. Crie uma definição independente a cada chamada e evite consultas de dados durante a descoberta.

### Regras de identificação e apresentação

- Use um ID estável e exclusivo, independente do idioma. A galeria ignora diferenças entre maiúsculas e minúsculas ao verificar colisões. IDs duplicados de extensões ocultam os cartões conflitantes e geram um aviso. Preserve os IDs internos `builtin.*`.
- Título, categoria, descrição e origem são obrigatórios. Duas origens podem reutilizar o mesmo título. Use chaves de tradução distintas quando a palavra tiver sentidos diferentes.
- O último argumento do descritor escolhe uma miniatura local. Por exemplo, `ReportTemplate.Invoice` produz uma ilustração de fatura. A galeria não interpreta HTML de terceiros nem busca imagens externas.
- Traduza as chaves do cartão e dos editores no [catálogo da aplicação](Localizacao). As legendas impressas pertencem à definição. O exemplo [PurchaseOrderTemplates](https://github.com/afernandes/Omni.Report/blob/8ad24df70ac090ae5543ea736250847249358d34/samples/Reporting.Samples.OrderTemplates/PurchaseOrderTemplates.cs) usa recursos `.resx` para o conteúdo em inglês e pt-BR.

## Criar um gerador com opções próprias

Em `ShippingWizard.cs`, implemente `IReportWizard` na mesma biblioteca. Este exemplo usa os editores tabulares e acrescenta um campo obrigatório e uma caixa de seleção.

```csharp
using Reporting;
using Reporting.Authoring;
using Reporting.Bands;
using Reporting.Elements;
using Reporting.Geometry;

public sealed class ShippingWizard : IReportWizard
{
    public ReportTemplateDescriptor Descriptor { get; } = new(
        "shipping.items", "Dispatch list", "Shipping",
        "List shipment items", "Warehouse", ReportTemplate.Tabular);

    public ReportTemplate Layout => ReportTemplate.Tabular;
    public bool RequiresNumericField => true;

    public IReadOnlyList<WizardOption> Options { get; } =
    [
        new("route", "Route", Required: true),
        new("showName", "Include report title", ToggleDefault: true)
    ];

    public ReportDefinition Generate(ReportBlueprint plan, ReportDefinition schema,
        IReadOnlyDictionary<string, string> values)
    {
        var report = plan.BuildFrom(schema);
        var route = values["route"];
        var label = new LabelElement
        {
            Text = bool.Parse(values["showName"]) ? $"{report.Name} · {route}" : route,
            Bounds = new(Unit.Zero, Unit.Zero, report.PageSetup.GetColumnWidth(), Unit.FromMm(8))
        };
        return report with
        {
            ReportHeader = new ReportBand(BandKind.ReportHeader, Unit.FromMm(10), new([label]))
        };
    }
}
```

Registre `builder.Services.AddSingleton<IReportWizard, ShippingWizard>();`. Selecione uma fonte com quantidade ou preço numérico, informe uma rota e alterne a caixa de seleção. O texto da rota é gravado como rótulo literal.

`Layout` escolhe os editores nativos para modelos com dados. `Thumbnail` controla a ilustração. Use uma chave única por opção. A primeira versão aceita texto e valores booleanos. Para entender a composição de múltiplos elementos, consulte [SalesOrderWizard.cs](https://github.com/afernandes/Omni.Report/blob/8ad24df70ac090ae5543ea736250847249358d34/samples/Reporting.Samples.OrderTemplates/SalesOrderWizard.cs).

## Usar os pedidos em um console sem Blazor

Crie um console .NET 10 com importações implícitas habilitadas e adicione uma referência à biblioteca `Reporting.Samples.OrderTemplates`. O exemplo cria o formulário A5 e pagina o pedido de vendas em memória.

```csharp
using Reporting.Authoring;
using Reporting.CodeFirst;
using Reporting.DataSources;
using Reporting.Paper;
using Reporting.Samples.OrderTemplates;

var rows = new[] { new { Product = "Pencil", Amount = 3.50m } };
var source = ReportBuilder.Create("Catalog").DataSource("Sales", rows).Build();
var starter = new PurchaseOrderTemplates().Templates.Single();
var form = ReportBuilder.FromTemplate(starter, new DataSourceRegistry());

var plan = ReportBlueprint.Suggest("Order", ReportTemplate.Tabular,
    PageSetup.A4Portrait, source.Definition.DataSources.Single());
var values = new Dictionary<string, string>
{
    ["number"] = "SO-843",
    ["approval"] = bool.FalseString
};
var order = ReportBuilder.FromWizard(new SalesOrderWizard(), plan,
    source.Definition, values, source.DataSources);
var pages = await order.PaginateAsync();
Console.WriteLine($"{form.Definition.Name}: {form.Definition.PageSetup.Paper.Name}");
Console.WriteLine(pages.Pages.Count);
```

`FromTemplate` chama a fábrica de uma definição pronta. `FromWizard` valida o plano e as opções e chama o gerador. Para antecipar os diagnósticos, use `plan.Validate(source.Definition.DataSources)` e `wizard.CheckOptions(plan, source.Definition, values)`. Chaves desconhecidas, valores obrigatórios ausentes e booleanos inválidos impedem a geração.

## Salvar e reabrir sem o gerador

1. Em **Arquivo**, escolha **Baixar pacote do relatório** e **Baixar JSON do relatório**.
2. Abra as cópias `.omnireport` e `.omnireport.json` em guias diferentes. Edite o cabeçalho com duplo clique e confirme com Enter. Compare as duas guias.
3. Em outra instalação, abra a definição sem registrar as extensões de pedidos. Os elementos nativos continuam editáveis. Para paginar o pedido de vendas, forneça o registro de dados com o mesmo nome e esquema.
4. Se o seu layout usar um componente externo, a aplicação de destino também precisará do respectivo catálogo.

Os arquivos guardam o resultado do gerador. Abrir o documento não carrega nem executa o código C# da fábrica. Os [testes de integração](https://github.com/afernandes/Omni.Report/blob/8ad24df70ac090ae5543ea736250847249358d34/tests/Blazor/Reporting.Designer.Blazor.Tests/Features/Creation/ExternalTemplateTests.cs) cobrem a edição, nova gravação, paginação e exportação para PDF sem o provedor de origem.
