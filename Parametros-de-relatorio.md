## Criar parâmetros no Designer

Recurso disponível na `main` a partir do [PR #331](https://github.com/afernandes/Omni.Report/pull/331). Ao usar pacotes, confira se a versão instalada inclui essa entrega.

1. Abra **Dados → Parâmetros** ou **Relatório → Parâmetros**. Use **+** no cabeçalho. Para editar um item, clique no nome ou no lápis.
2. Em **Geral**, crie `State` como texto e permita vários valores. Em **Valores disponíveis**, cadastre os códigos `SP` e `RJ` com os rótulos São Paulo e Rio de Janeiro. Em **Valor padrão**, escolha um valor fixo e digite `SP`. Para iniciar com dois estados, digite um código por linha.
3. Cadastre uma fonte `Cities` com os campos `StateCode` e `CityName`, como no exemplo abaixo. Crie `City` como texto. Em **Valores disponíveis**, habilite a consulta e configure os campos conforme a tabela.
4. Crie `Day` como data e use **fx** no valor padrão para informar `Today()`. Para oferecer uma lista de datas, use **Configurar datas disponíveis**.
5. Insira uma caixa de texto com `{Parameters.Day:yyyy-MM-dd} · {Parameters.City}`. Aplique e pressione **F5**. Selecione Santos e troque SP por RJ. A seleção de Santos deve ser limpa. Escolha Niterói e execute a prévia.

| Configuração de City | Valor |
|---|---|
| Fonte de dados | `Cities` |
| Campo de valor | `CityName` |
| Campo de apresentação | Em branco para usar o próprio valor |
| Parâmetro pai | `State` |
| Campo de filtro | `StateCode` |

Com ambos os estados selecionados, a lista oferece Campinas, Santos e Niterói. A cascata filtra **as opções de City**. Se o relatório também precisa filtrar registros, configure o filtro da banda ou da consulta.

## Code First e Viewer

O exemplo usa dados em memória. Monte a fonte no componente que hospeda o Viewer e guarde o resultado em um campo para reutilizá-lo nas renderizações. As classes vêm dos projetos Code First, DataSources, Layout e Viewer Blazor.

```csharp
using Reporting.CodeFirst;
using Reporting.DataSources;
using Reporting.Layout;
using Reporting.Parameters;
using Reporting.Viewer.Blazor;

var cities = new[]
{
    new { StateCode = "SP", CityName = "Campinas" },
    new { StateCode = "SP", CityName = "Santos" },
    new { StateCode = "RJ", CityName = "Niterói" }
};

var states = ParameterAvailableValues.FromList(
    new Reporting.Parameters.ParameterValue("SP", "São Paulo"),
    new Reporting.Parameters.ParameterValue("RJ", "Rio de Janeiro"));
var choices = ParameterAvailableValues.FromCascadingQuery(
    "Cities", "CityName", "StateCode", "State");

var report = ReportBuilder.Create("City selection")
    .DataSource("Cities", cities)
    .Parameters(p => p
        .AddMultiple<string>("State", ["SP"], availableValues: states)
        .Add<string>("City", availableValues: choices)
        .AddExpression<DateTime>("Day", "Today()")
        .Add<int>("Company", hidden: true))
    .Detail(b => b.Height(12)
        .Text("{Parameters.Day:yyyy-MM-dd} · {Parameters.City}")
        .Bounds(0, 0, 110, 8))
    .Build();

var source = new ReportViewerSource
{
    Parameters = report.Definition.Parameters,
    InitialValues = new Dictionary<string, object?> { ["City"] = "Santos" },
    FixedValues = new Dictionary<string, FixedReportParameter> { ["Company"] = new(7) },
    ResolveValuesAsync = (domain, values, token) =>
        ParameterValueResolver.ResolveAsync(domain, report.DataSources, values, token),
    PrepareAsync = (values, token) => new ReportPaginator().PrepareAsync(
        new PaginationRequest
        {
            Definition = report.Definition,
            DataSources = report.DataSources,
            Parameters = values
        }, cancellationToken: token)
};
```

Passe a instância ao componente com `<ReportViewer Source="@source" />`. Para edição no Viewer, forneça uma fonte de execução. Um documento já preparado contém o resultado da execução anterior.

| Necessidade | Configuração |
|---|---|
| Sugerir um valor editável | `InitialValues`, como Santos no exemplo |
| Fixar um valor do aplicativo | `FixedValues`, como o código da empresa |
| Exibir um valor fixo para consulta | Use `new FixedReportParameter(7, ShowInDialog: true)` em um parâmetro visível |
| Omitir o campo da janela | `hidden: true` na definição |
| Agrupar campos de uma janela longa | `ReportViewerSource.ParameterGroups`, por nome de parâmetro |
| Atualizar uma lista dependente | `ResolveValuesAsync` recebe os valores atuais do rascunho |

A aplicação deve validar a autorização e limitar os dados consultados no servidor. Ocultar um campo é uma decisão de apresentação.

## Alterar um relatório existente

No exemplo **01 · Vendas**, edite `DataInicio` e digite `StartDate`. Confira a lista de referências antes de aplicar. O cabeçalho passa a usar `{Parameters.StartDate:dd/MM/yyyy}`. **Ctrl+Z** restaura o nome e as referências juntos. **Ctrl+Y** refaz a mudança. **Esc** descarta o rascunho antes de aplicar.

- A renomeação atualiza referências estruturadas reconhecidas, inclusive filtros, padrões, cascatas e vínculos de parâmetros SQL. Marcadores da consulta e textos literais permanecem intactos. Revise SQL livre, scripts, referências dinâmicas e também os nomes passados pela aplicação.
- A lixeira exibe os usos antes de confirmar. A exclusão mantém as fórmulas que podem precisar de correção. Desfaça para restaurar a posição original.
- Desmarque **Lembrar valores** para repetir a coleta na próxima prévia. Editar, desfazer ou refazer invalida valores lembrados do parâmetro e dos dependentes no documento afetado. A prévia não altera os padrões salvos.
- REPX e REPJSON preservam os padrões múltiplos tipados. Ao reabrir, disponibilize novamente as fontes de execução.

## Diagnóstico

| Sintoma | O que conferir |
|---|---|
| Nome recusado | Comece com letra ou sublinhado. Use letras, números e sublinhados. Não diferencie nomes apenas por maiúsculas. |
| Ciclo ou referência ausente | Confira o caminho indicado. Um padrão por expressão só pode usar parâmetros anteriores. |
| Campo de consulta inexistente | Confira a fonte e os campos. Sem metadados, confirme os nomes com o provedor. |
| Opção incompatível | Use valores do tipo declarado. Para datas fixas use `yyyy-MM-dd` e para códigos decimais use ponto. |
| Lista vazia | Confira o valor do pai, o campo de filtro, o registro da fonte e o resolvedor do Viewer. |

Veja também [Designer visual](Designer-visual), [Fontes de dados](Fontes-de-dados), [Expressões](Expressoes-e-formatacao) e [ReportViewer](ReportViewer).
