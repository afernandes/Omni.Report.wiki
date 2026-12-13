# Grade de propriedades e editores personalizados

Os exemplos usam .NET 10 e a [revisão do PR #327](https://github.com/afernandes/Omni.Report/tree/46d6a67258321d57585a3c29e1bdab88a704900f). A release 0.1.1 é anterior a estas APIs.

## Encontrar uma propriedade


Selecione um elemento e clique em **Buscar propriedades** no painel **Propriedades**. A busca inclui as subpropriedades recolhidas e mostra o caminho completo de cada resultado. Também é possível usar **Ctrl+K** para procurar comandos e propriedades na mesma janela.

No exemplo 29, selecione o selo de vencimento e digite **Espessura**. Escolha **Borda › Direita › Espessura** com um clique ou com as setas e **Enter**. O Designer abre a categoria e o lado da borda e coloca o foco no valor em milímetros. Digite o valor e pressione **Tab** para confirmá-lo. Para calcular a espessura por expressão, clique em **fx** ou navegue com **Tab** até **fx**, pressione **Enter** e aplique a fórmula. Também é possível buscar pelo caminho do Code First, como `Style.Border.Right.Thickness`.

Dentro do editor de expressões, se **Tab** inserir uma tabulação, use **Ctrl+M** para alternar a navegação por foco. Em seguida, use **Tab** até **Aplicar** e pressione **Enter**.

### Filtrar e ordenar

Recursos da [main após o PR #333](https://github.com/afernandes/Omni.Report/tree/8d0c4e9e697101120674e82a1f61e8be8cc70716). A versão 0.1.1 é anterior a esta entrega.

No painel único **Propriedades**, clique na estrela ao lado de **Fonte** para marcá-la como favorita. Abaixo da busca, escolha **Favoritas**. Troque para **Modificadas** para revisar as alterações ou **Todas as propriedades** para voltar. Use **A–Z** para alternar entre ordem alfabética e categorias. Passe o mouse sobre o nome para consultar a origem do valor. Veja [como guardar preferências por usuário](Designer-espaco-de-trabalho).

### Revisar as propriedades com expressão

O **fx** contornado abre o editor para vincular uma propriedade. Quando ela usa uma fórmula, o **fx** aparece preenchido e o campo exibe o rótulo **Expressão**. Selecione **Com expressão** na lista de filtros para revisar os vínculos do elemento selecionado. A expressão principal de uma caixa de texto ou de um código de barras também aparece quando está preenchida.

No exemplo 29, o filtro revela **Borda › Topo › Cor**, mesmo com a borda recolhida. A busca de propriedades passa a considerar os resultados filtrados. Use **fx** para editar a fórmula ou **×** para remover o vínculo e voltar ao valor fixo. Escolha **Todas as propriedades** para voltar à lista completa com as seções e os lados da borda como estavam.

### Navegar pelas categorias

Cada cabeçalho mostra quantos itens estão disponíveis naquela categoria. **Layout**, por exemplo, mostra quatro itens para um elemento com X, Y, largura e altura. Abrir os lados de **Borda** preserva a contagem da categoria. Com o filtro **Com expressão** ativo, o número passa a indicar quantas propriedades usam expressão, inclusive as subpropriedades. Categorias sem itens ficam ocultas.

Clique no cabeçalho para abrir ou recolher só aquela categoria. Pelo teclado, use **Tab** ou **Shift+Tab** até o cabeçalho e pressione **Enter** ou **Espaço**. A contagem continua visível quando a categoria está recolhida. Ao escolher um resultado na busca, o Designer abre a categoria correspondente e leva o foco até a propriedade.


Em **Aparência → Fonte**, expanda a linha para aplicar uma expressão só à família, ao tamanho ou ao estilo. Veja o [exemplo com prévia da seleção](Fontes-e-tipografia).

Em **Aparência**, escolha uma [cor do tema ou um gradiente por ângulo](Cores-e-preenchimentos). Use **fx** na linha da propriedade para configurar uma expressão.

## Personalizar o editor de uma única propriedade

O Designer permite substituir o editor de uma propriedade por um componente Blazor da aplicação. A linha mantém o botão **fx**, a remoção do vínculo e a restauração do valor padrão. O literal e a expressão têm armazenamento independente. Remover a expressão revela o literal anterior. O Designer registra as alterações no histórico para desfazer e refazer.

### Exemplo executável com um calendário externo

Execute `dotnet run --project samples/Reporting.Samples.BlazorServer`, abra a entrada **Property editors · Delivery window** no menu lateral ou acesse `/designer/property-editors`. As duas datas do período de entrega são `DateOnly?`. **Starts on** usa o campo de data do navegador. **Expires on** usa o `OmniDatePicker` do pacote `AndersonN.Omni.Blazor`, configurado para desabilitar sábados e domingos na seleção pelo calendário. A dependência desse pacote pertence à biblioteca do exemplo. [Biblioteca externa](https://github.com/afernandes/Omni.Report/tree/46d6a67258321d57585a3c29e1bdab88a704900f/samples/Reporting.Samples.PropertyEditors) · [Página do exemplo](https://github.com/afernandes/Omni.Report/blob/46d6a67258321d57585a3c29e1bdab88a704900f/samples/Reporting.Samples.BlazorServer/Components/Pages/PropertyEditorsPage.razor)

1. Escolha datas diferentes nos dois campos. Abra o calendário de **Expires on**, escolha um dia útil e confira a data inicial.
2. Use **Undo** e **Redo** para desfazer e refazer a mudança de vencimento. Use **Clear** no calendário para voltar ao valor nulo.
3. Defina um vencimento literal. Com o foco no **fx** dessa propriedade, pressione **Enter**, digite `Parameters.CutoffDate` e aplique. A linha mostra a expressão. Remova o vínculo pelo botão **×** e confira o vencimento anterior.

### Como registrar no host

Crie uma Razor Class Library com referência ao Designer e à biblioteca de interface escolhida. Um editor deriva de `PropertyEditorComponent`. O contexto expõe o descritor, o rótulo localizado, o valor CLR e `SetValueAsync`, que valida o tipo e encaminha a alteração ao proprietário. O editor de literal pode ser um calendário, uma caixa de texto ou outro componente Blazor. [Contrato do editor](https://github.com/afernandes/Omni.Report/blob/46d6a67258321d57585a3c29e1bdab88a704900f/src/Blazor/Reporting.Designer.Blazor/PropertyEditing/PropertyEditorContext.cs) · [Adaptador do calendário](https://github.com/afernandes/Omni.Report/blob/46d6a67258321d57585a3c29e1bdab88a704900f/samples/Reporting.Samples.PropertyEditors/BusinessCalendarEditor.razor)

```csharp
using Omni.Blazor;
using Reporting.Designer.Blazor.PropertyEditing;
using Reporting.Samples.PropertyEditors;

builder.Services.AddOmniComponents();
builder.Services.AddOmniReportPropertyEditors(editors => editors
    .Register<BusinessCalendarEditor>("business-calendar")
    .ForProperty<DeliveryWindow, DateOnly?>(window => window.ExpiresOn, "business-calendar"));
```

Carregue a folha de estilos da biblioteca na página que usa o calendário. O exemplo usa `_content/Omni.Blazor/css/omni.css`. Para registrar o calendário para todas as datas do host, use `.ForType<DateOnly>("business-calendar")`. Esse registro atende também a `DateOnly?`. Para escolher o editor no próprio modelo, use `[PropertyGrid(Editor = "business-calendar")]`. Mantenha o identificador estável entre os registros do host e os atributos.

A resolução segue a prioridade abaixo.

1. Registro de caminho e tipo proprietário por `ForProperty`. Entre tipos herdados prevalece o mais específico.
2. Identificador explícito no atributo `PropertyGrid`.
3. Registro por tipo CLR feito com `ForType`.
4. Editor nativo inferido do tipo da propriedade.

Um identificador desconhecido gera um diagnóstico na própria linha. O botão **fx** continua acessível. Para propriedades de modelos externos, a seção de metadados reconhece propriedades públicas graváveis, inclusive as decoradas com `Category`, `DisplayName` e `Description`. Use `[Browsable(false)]` para ocultar uma propriedade. As datas nativas incluem `DateOnly`, `TimeOnly`, `DateTime` e `DateTimeOffset`. Ao editar o horário de um valor com deslocamento, o campo preserva o deslocamento existente.

O caminho usado pelo Designer também é o caminho do vínculo no Code First. Por exemplo, `Bounds.Width` identifica a largura tanto em `.ForProperty<LabelElement, Unit>(label => label.Bounds.Width, ...)` quanto em `.Bind("Bounds.Width", "Parameters.LabelWidth")`. A configuração do calendário fica no host. O relatório guarda literais e expressões.

### Alcance da linha de propriedades

A linha comum atende às propriedades da seleção, incluindo as coleções apresentadas por editores especializados. Uma coleção, como `Cells` no Tablix, possui um caminho próprio. A edição de seus itens continua nas ferramentas de grupos, células e medidas. Comandos do Designer, como travar o arraste, atuam durante a autoria. O exemplo de calendário usa a mesma seção de propriedades do Designer, hospedada diretamente sobre um modelo do exemplo.

### Implementar o adaptador do calendário

Em BusinessCalendarEditor.razor, leia o valor e o rótulo pelo contexto da linha.

```razor
@using Omni.Blazor.Components
@using Reporting.Designer.Blazor.PropertyEditing
@using System.Globalization
@inherits PropertyEditorComponent

<label class="calendar-label" for="@_inputId">@Context.Label</label>
<OmniDatePicker TValue="DateOnly?" InputId="@_inputId" Clearable="true" DisableWeekends="true"
                DateFormat="@CultureInfo.CurrentCulture.DateTimeFormat.ShortDatePattern"
                Value="@((DateOnly?)Context.Value)" ValueChanged="SelectDate" />
```

Em BusinessCalendarEditor.razor.cs, entregue a data escolhida à grade. O mesmo método aceita uma data nula ao limpar o campo.

```csharp
namespace Reporting.Samples.PropertyEditors;

public partial class BusinessCalendarEditor
{
    private readonly string _inputId = $"expiry-{Guid.NewGuid():N}";

    private Task SelectDate(DateOnly? value) => Context.SetValueAsync(value);
}
```

A página avulsa do exemplo trata ModelChanged e OnEditExpression para integrar o histórico e o diálogo. [Implementação da página](https://github.com/afernandes/Omni.Report/blob/46d6a67258321d57585a3c29e1bdab88a704900f/samples/Reporting.Samples.BlazorServer/Components/Pages/PropertyEditorsPage.razor.cs).

## Propriedades compostas, listas e seções

### Editar um lado da borda

1. Selecione uma caixa de texto no Designer. Na grade, clique em **Borda** e depois em **Topo** para editar o estilo, a espessura e a cor. Pelo teclado, use **Tab** para focar o nome da propriedade e **Enter** ou **Espaço** para expandir ou recolher. A espessura do membro usa milímetros. A cor conserva a opacidade ao trocar o RGB. Uma borda inicialmente ausente começa transparente. Para torná-la visível, escolha um estilo, uma espessura positiva e uma opacidade maior que zero (255 é opaco).
2. Para alterar a borda inteira, abra **Todos os lados** no editor de borda. Para ajustar apenas o recuo esquerdo ou o tamanho da fonte, expanda o preenchimento interno ou a fonte e edite o membro correspondente.
3. Use **fx** na propriedade desejada. Por exemplo, `Style.Border.Top.Color` e `Style.Border.Bottom.Color` podem ter expressões independentes. Para substituir esses vínculos por um vínculo em `Style.Border`, remova primeiro os vínculos dos membros. O Designer identifica o caminho em conflito. A validação de um arquivo importado também informa a sobreposição.

Os caminhos são os mesmos no Code First. O trecho abaixo define a aparência da borda superior do rótulo conforme o parâmetro `Highlight` do relatório.

```csharp
detail.Label("Total")
    .Bind("Style.Border.Top.Style", "'Solid'")
    .Bind("Style.Border.Top.Thickness", "1")
    .Bind("Style.Border.Top.Color", "IIF(Parameters.Highlight, '#B45309', '#334155')");
```

O Designer e o motor materializam um composto ausente a partir do padrão declarado pelo tipo. A autoria pode usar `[ReportCompound(nameof(MyValue.Default), nameof(MyValue.Member))]` em um record. O primeiro nome identifica um campo, uma propriedade estática ou uma fábrica estática sem parâmetros que devolve o valor inicial. Os demais nomes identificam os membros graváveis, em ordem de exibição. Os valores e os caminhos de expressão ficam no REPX e no REPJSON. [Metadados de compostos](https://github.com/afernandes/Omni.Report/blob/46d6a67258321d57585a3c29e1bdab88a704900f/src/Reporting.Core/Metadata/ReportCompoundAttribute.cs)

### Oferecer opções no host

Use `OptionsFor` para registrar valores tipados e legendas para uma propriedade. Uma lista fechada aceita os valores fornecidos. Se um relatório contiver um valor ausente da lista atual, a grade o sinaliza e o preserva até a próxima escolha. Para uma propriedade de texto, `allowCustomText: true` mantém a digitação livre. O provedor recebe o elemento e o esquema do relatório a cada atualização. O host fornece as legendas na cultura da interface.

```csharp
services.AddOmniReportPropertyEditors(editors => editors
    .OptionsFor<LineElement, LineDirection>(line => line.Direction, _ =>
    [
        new(LineDirection.Horizontal, "Horizontal"),
        new(LineDirection.Vertical, "Vertical")
    ])
    .OptionsFor<TextBoxElement, string>(box => box.Expression,
        context => context.Fields.Select(field =>
            new PropertyOption<string>($"Fields.{field}", field)),
        allowCustomText: true));
```

Sem personalização, o editor de enum usa a legenda de `Display`, seguida de `Description` e do nome do membro. Enums anuláveis permitem limpar a seleção. Em enums com `[Flags]`, cada escolha altera somente o bit correspondente. A legenda pode ser traduzida sem mudar o valor salvo.

### Seções de propriedades e dados da matriz

A grade resolve as seções de imagem, código de barras/QR e Tablix pelo tipo do elemento. Uma aplicação pode acrescentar uma seção com `editors.Section<TElement, TSection>()`. O componente Razor deriva de `PropertySectionComponent`. Seu `Context` expõe o elemento selecionado, o modelo, as fontes, as relações e as ações de edição. Use `ElementPropertyRow` com o caminho do membro para manter o botão **fx** e as alterações no histórico. [Registro de editores e seções](https://github.com/afernandes/Omni.Report/blob/46d6a67258321d57585a3c29e1bdab88a704900f/src/Blazor/Reporting.Designer.Blazor/PropertyEditing/PropertyEditorRegistry.cs) · [Seção do Tablix](https://github.com/afernandes/Omni.Report/blob/46d6a67258321d57585a3c29e1bdab88a704900f/src/Blazor/Reporting.Designer.Blazor/PropertyEditing/Sections/TablixPropertySection.razor)

Para verificar no exemplo **23 · Sales by store**, selecione a matriz e troque o conjunto de dados de `Sales` para `Stores`. Os seletores de grupos e as sugestões de campos passam a oferecer `Id` e `Name`. As expressões já digitadas permanecem como estavam. Selecione um campo da nova fonte para acrescentá-lo ao grupo ou edite a fórmula manualmente. Confira as fórmulas antes de gerar a prévia quando os esquemas das fontes forem diferentes.

Para agrupar linhas de uma extensão com as mesmas contagens, foco por teclado e filtro da grade, use o componente `PropertyCategory`. As linhas com `ElementPropertyRow` mantêm o caminho de expressão associado à propriedade.

```razor
@using Reporting.Designer.Blazor.PropertyEditing
@using Reporting.Designer.Blazor.PropertyEditing.Sections
@inherits PropertySectionComponent

<PropertyCategory Title="Renewal">
    <ElementPropertyRow Element="Context.Element" Model="Context.Model"
                        Path="ExpiresOn" Label="Expires on"
                        OnEditExpression="Context.OnEditExpression" />
</PropertyCategory>
```

Ao registrar uma seção, escolha propriedades que precisem de um fluxo de edição próprio. Para trocar apenas o calendário de um campo, basta o registro com `ForProperty` mostrado acima.

## Editar o componente inteiro

A partir do PR #332, o host pode registrar um diálogo para o duplo clique e a tecla F2. Veja o exemplo do selo com prévia e confirmação em uma operação de histórico em [Edição direta de texto e editores de componentes](Editores-de-componentes).
