# Edição direta de texto e editores de componentes

Este guia acompanha a [revisão do PR #332](https://github.com/afernandes/Omni.Report/blob/1358968c5b5363189971ab24858ab9cba27c52f1/docs/designer.md) incorporada à main. A versão 0.1.1 é anterior a estes recursos.

Na raiz do repositório, execute `dotnet run --project samples/Reporting.Samples.BlazorServer` e abra `/designer` no endereço informado pelo aplicativo. Para começar, escolha **01 · Vendas** e dê dois cliques no título do relatório.

## Escolher o editor

Selecione um componente e pressione **F2**, dê dois cliques nele ou use **Editar componente** no menu de contexto. **F8** continua abrindo o editor de expressões. O comando de edição atua sobre uma única seleção desbloqueada.

| Componente | Ação principal |
|---|---|
| Rótulo e caixa de texto | Editar no local. Em um controle aninhado, abrir o editor de expressões |
| Imagem | Escolher arquivo de até 4 MB, caminho, URL ou expressão e ajustar o dimensionamento |
| Código de barras e QR Code | Editar o conteúdo e a simbologia ou o nível de correção de erros |
| Gráfico | Alterar tipo, título, legenda e séries. Informar categoria e valor por série |
| Tabela | Editar colunas, linhas e células do Tablix |
| Matriz | Ajustar fonte, vínculo mestre, grupos e medidas do mesmo Tablix |
| Sub-relatório | Abrir uma guia ou editar o vínculo quando o filho estiver indisponível |
| Outros | Abrir o editor registrado pela aplicação ou mostrar o painel de propriedades |

Nos diálogos, **Aplicar** confirma o conjunto de mudanças em uma única operação. **Cancelar** ou **Esc** descarta o rascunho. Ao usar **fx**, confirme primeiro a expressão e em seguida o componente. Se cancelar o componente, a alteração na expressão também será descartada. Depois de aplicar, use **Ctrl+Z** para desfazer e **Ctrl+Y** para refazer.

Para experimentar no Designer do exemplo Blazor Server, abra **20 · Sales matrix**, edite o título de uma medida e abra **fx**. Cancele somente a expressão e observe que o novo título continua no diálogo. Aplique, pressione **Ctrl+Z** e confira com **F2** que o título anterior voltou.

## Editar texto diretamente na página

Dê dois cliques em um **Rótulo** ou em uma **Caixa de texto** desbloqueada. A área de edição acompanha o elemento e pode crescer temporariamente para acomodar várias linhas, sem alterar as dimensões impressas.

| Ação | Resultado |
|---|---|
| Enter ou clique fora | Confirma a edição em uma operação do histórico |
| Shift+Enter | Insere uma quebra de linha |
| Esc | Descarta o rascunho |
| Botão **fx** ou F8 durante a edição | Abre o editor de expressões com o rascunho. Aplicar salva a expressão e Cancelar preserva o valor original |
| Ctrl+Z ou Ctrl+Y depois de confirmar | Desfaz ou refaz a edição no relatório |

## Registrar um editor externo

1. Registre o modelo no [catálogo do selo](Selo-de-vencimento) e passe o estado ao Designer. É esse catálogo que permite criar e reabrir o componente.
2. Mantenha o editor em uma biblioteca Razor referenciada pela aplicação Blazor. No exemplo, ela se chama [Reporting.Samples.PropertyEditors](https://github.com/afernandes/Omni.Report/blob/1358968c5b5363189971ab24858ab9cba27c52f1/samples/Reporting.Samples.PropertyEditors/Reporting.Samples.PropertyEditors.csproj). O aplicativo que apenas gera o relatório pelo Code First pode continuar usando somente a biblioteca do modelo.
3. Registre o editor antes de chamar `builder.Build()`, como no [Program.cs](https://github.com/afernandes/Omni.Report/blob/1358968c5b5363189971ab24858ab9cba27c52f1/samples/Reporting.Samples.BlazorServer/Program.cs).

O exemplo **29 · Expiry badge** usa o [editor do selo de vencimento](https://github.com/afernandes/Omni.Report/blob/1358968c5b5363189971ab24858ab9cba27c52f1/samples/Reporting.Samples.PropertyEditors/ExpiryBadgeEditor.razor). Após registrar o modelo no catálogo de componentes, associe o tipo ao editor no programa da aplicação Blazor.

```csharp
using Reporting.Designer.Blazor.ComponentEditing;
using Reporting.Samples.ExpiryBadge;
using Reporting.Samples.PropertyEditors;

builder.Services.AddOmniReportComponentEditors(editors =>
    editors.Register<ExpiryBadgeElement, ExpiryBadgeEditor>());
```

Crie um componente Razor derivado de `PropertySectionComponent`. A versão mínima abaixo reaproveita os campos e as expressões da categoria do selo.

```razor
@using Reporting.Designer.Blazor.Components
@using Reporting.Designer.Blazor.PropertyEditing.Sections
@inherits PropertySectionComponent

<PropertyGridMetaSection Element="Context.Element"
                         Category="Expiry badge"
                         OnEditExpression="Context.OnEditExpression" />
```

Edite apenas `Context.Element`, que é o rascunho. Use `Context.Model` para ler a definição atual, como faz a [prévia do selo](https://github.com/afernandes/Omni.Report/blob/1358968c5b5363189971ab24858ab9cba27c52f1/samples/Reporting.Samples.PropertyEditors/ExpiryBadgeEditor.razor.cs). O Designer cuida da confirmação e do histórico. Para trocar apenas um campo, como o calendário, use `AddOmniReportPropertyEditors`. O registro do editor inteiro é por tipo concreto e pode substituir um editor padrão. O REPX e o REPJSON guardam a definição do relatório. A aplicação escolhe os componentes de interface confiáveis.

### Testar a prévia e o histórico do selo

Abra **29 · Expiry badge**, dê dois cliques no selo, altere a data e saia do campo com Tab. Confira a data na prévia. Pressione Esc e reabra com F2 para verificar que a data original foi preservada. Repita a edição, aplique e use Ctrl+Z. Se quiser oferecer apenas um calendário para uma propriedade, consulte o [exemplo de editor de propriedade](PropertyGrid-e-editores).

## Abrir um sub-relatório

O exemplo **30 · Subreport** contém uma referência criada com `.Subreport("Expiry")`. No Designer, informe `ResolveSubreportAsync="ResolveChildAsync"`. Veja a [página do Designer](https://github.com/afernandes/Omni.Report/blob/1358968c5b5363189971ab24858ab9cba27c52f1/samples/Reporting.Samples.BlazorServer/Components/Pages/DesignerPage.razor) e o [código da página](https://github.com/afernandes/Omni.Report/blob/1358968c5b5363189971ab24858ab9cba27c52f1/samples/Reporting.Samples.BlazorServer/Components/Pages/DesignerPage.razor.cs). No exemplo, o estado contém o registro do selo e o resolvedor aceita somente o identificador cadastrado.

```razor
<ReportDesigner InitialState="_state" ResolveSubreportAsync="ResolveChildAsync" />
```

```csharp
private static Task<Reporting.ReportDefinition?> ResolveChildAsync(string id, CancellationToken token)
{
    token.ThrowIfCancellationRequested();
    return Task.FromResult(id == "Expiry" ? ExpiryBadgeReport.Build().Definition : null);
}
```

Em produção, autorize a consulta no catálogo do usuário e retorne `null` para referências indisponíveis. Evite usar o identificador como caminho ou URL. Se a consulta falhar ou faltar o identificador, o Designer oferece o editor de vínculo, dados e parâmetros. A definição incorporada pode ser aberta diretamente.

Abra o filho, volte ao pai e repita o duplo clique. A guia do filho é reutilizada e mantém seu próprio histórico. **A edição da guia não atualiza automaticamente o catálogo nem a definição incorporada no pai.** A aplicação controla a persistência. A prévia do pai consulta o catálogo para as referências diretas e não utiliza rascunhos de outras guias.

## Diagnóstico rápido

| Sintoma | O que conferir |
|---|---|
| F2 não abre o diálogo | Selecione apenas um objeto desbloqueado na página de layout e saia do campo em edição. |
| O componente abre apenas as propriedades | Confira o tipo concreto registrado no host Blazor e se o editor deriva de `PropertySectionComponent`. |
| O editor da expressão fechou e o relatório não mudou | Confirme também o diálogo do componente. O resultado de **fx** ainda pertence ao rascunho. |
| O sub-relatório abriu a edição do vínculo | Confira o identificador, o resolvedor, o catálogo autorizado e o registro dos componentes do filho. |

[Designer visual](Designer-visual) · [Criar um componente](Criar-componentes-de-relatorio) · [Expressões e formatação](Expressoes-e-formatacao) · [Testes dos editores](https://github.com/afernandes/Omni.Report/blob/1358968c5b5363189971ab24858ab9cba27c52f1/tests/Blazor/Reporting.Designer.Blazor.Tests/ComponentEditingTests.cs)
