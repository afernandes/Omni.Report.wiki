# Usar o selo de vencimento no Designer e no Code First

Os exemplos usam .NET 10 e a [revisão do PR #327](https://github.com/afernandes/Omni.Report/tree/46d6a67258321d57585a3c29e1bdab88a704900f). A release 0.1.1 é anterior a estas APIs.

Na raiz do repositório, execute `dotnet run --project samples/Reporting.Samples.BlazorServer` e abra `/designer` no endereço informado pelo aplicativo.

O exemplo **29 · Expiry badge**, em `/designer` no projeto Blazor Server, abre um relatório criado pelo Code First. A mesma biblioteca fornece o componente **Selo de vencimento** na seção **Extensões** da toolbox. É possível inseri-lo com um clique ou arrastá-lo para uma banda. O projeto do selo referencia o Code First e pode ser usado por uma aplicação de console. [Biblioteca do selo](https://github.com/afernandes/Omni.Report/tree/46d6a67258321d57585a3c29e1bdab88a704900f/samples/Reporting.Samples.ExpiryBadge) · [Relatório do exemplo](https://github.com/afernandes/Omni.Report/blob/46d6a67258321d57585a3c29e1bdab88a704900f/samples/Reporting.Samples.ExpiryBadge/ExpiryBadgeReport.cs)

### Registrar o componente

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

### Criar e editar

```csharp
using Reporting.CodeFirst;
using Reporting.Samples.ExpiryBadge;

var report = ReportBuilder.Create("Renewal")
    .Detail(detail => detail.Height(28)
        .ExpiryBadge(new DateOnly(2030, 6, 30))
        .At(12, 6)
        .Bind("Style.Border.Top.Color", "'#B45309'"))
    .Build();
```

O atalho `ExpiryBadge(...)` chama `BandContent.Element(...)`. Uma extensão pode usar esse mesmo ponto para inserir o próprio modelo e continuar com os métodos fluentes de posição, tamanho e expressões. No Designer, selecione o selo para editar a data, o formato, a legenda e cada lado da borda. O formato ISO produz `2030-06-30`. Os formatos curto e longo usam a cultura de execução do relatório. A propriedade **Exibir legenda** controla o prefixo `Expires:`.

### Reabrir, visualizar e exportar

1. No exemplo 29, confira a data e a expressão **fx** na cor da borda superior. Para criar outro selo, selecione a banda e use a toolbox.
2. Use **Arquivo → Salvar** para gravar o documento. Para obter a definição em JSON, use **Salvar uma cópia REPJSON**. **Abrir relatório** aceita tanto `.repx` quanto `.repjson`. **Salvar** conserva o formato do documento aberto.
3. Abra o arquivo salvo, confira as propriedades, execute **Prévia** e exporte para **PDF**. A data literal fica no arquivo em formato ISO e as expressões permanecem editáveis.

O paginador avalia as expressões e chama `CreateVisual(culture)` na instância resultante. O selo devolve um `LabelElement`. O motor aplica a posição, o estilo, a borda e as interações do selo à raiz desse visual. Prévia e PDF consomem as primitivas da mesma paginação. A projeção deve ser determinística, pois medição e desenho podem chamá-la separadamente. Exportadores orientados a dados, como planilhas, e a conversão para RDL têm contratos próprios.

[Como criar seu próprio componente](Criar-componentes-de-relatorio).

## Editar o componente inteiro

A partir do PR #332, o host pode registrar um diálogo para o duplo clique e a tecla F2. Veja o exemplo do selo com prévia e confirmação em uma operação de histórico em [Edição direta de texto e editores de componentes](Editores-de-componentes).
