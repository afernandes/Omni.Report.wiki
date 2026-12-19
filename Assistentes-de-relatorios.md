# Criar relatórios pelo assistente

[Designer visual](Designer-visual) · [Modelos personalizados](Modelos-personalizados) · [Editor do Tablix](Editor-visual-do-Tablix)

Este tutorial usa o [código integrado pelo PR #362](https://github.com/afernandes/Omni.Report/tree/8ad24df70ac090ae5543ea736250847249358d34). Os recursos desta entrega são posteriores à versão 0.1.1. Para reproduzir os exemplos, use o código dessa revisão com o SDK .NET 10.

## Comece pelo exemplo de vendas

Na raiz do repositório, execute o projeto de demonstração.

```powershell
dotnet run --project samples/Reporting.Samples.BlazorServer
```

1. Abra a URL indicada pelo terminal e acrescente `/designer`. Na faixa de exemplos, clique em **23 · Sales by store**. Essa ação disponibiliza as fontes `Stores` e `Sales` e o vínculo `StoreSales`.
2. Clique em **Arquivo → Novo**. Na galeria, procure por **Tabular** e selecione o cartão.
3. Dê o nome `Vendas por categoria`. Selecione `Sales`, marque `Category`, `Month` e `Amount` e use as setas para ajustar a ordem. Clique em **Avançar**.
4. Abra **Layout das colunas**. Defina títulos e larguras. Para somar os valores, escolha `Amount` em **Total** e **Soma** em **Agregação**. Confira o formato `N2`. Use **Prévia**.
5. Confira as três vendas. A soma esperada é **51,50**. Clique em **Criar** para abrir uma guia editável. A guia de origem permanece disponível.

Para usar o catálogo da P1.5, veja [como integrar fontes de dados](Fontes-de-dados). Se a fonte não aparecer, confira a guia **Dados** e as permissões da aplicação. **Adicionar fonte de dados** altera o rascunho. Uma fonte em memória precisa de registros fornecidos pela aplicação para executar a prévia.

## Qual cartão escolher?

| Cartão | Uso e configuração |
| --- | --- |
| Vazio | Defina papel e orientação e desenhe nas bandas. Criação direta. |
| Tabular | Liste registros em colunas, com ordenação, filtro e total opcional. |
| Agrupado | Organize os registros por um ou mais níveis e inclua subtotais. |
| Mestre e detalhe | Repita uma banda por mestre com os itens relacionados abaixo. |
| Matriz | Cruze dimensões e medidas em um Tablix editável. |
| Etiquetas | Distribua registros por posições fixas de uma folha. |
| Comprovante térmico | Use papel contínuo de 58 ou 80 mm. |
| Fatura | Combine identificação, itens e totais. É um exemplo comercial sem finalidade fiscal. |

O host também pode acrescentar [cartões próprios](Modelos-personalizados). A busca considera título, descrição, categoria, origem e identificador.

## Agrupar, filtrar e contar

No exemplo 23, escolha **Agrupado**, fonte `Sales`, e agrupe por `StoreId`. Acrescente `Month` como segundo nível se precisar detalhar os períodos. Selecione `Amount` como total e habilite subtotais e total geral. Confira **20,00** para a primeira loja e **31,50** para a segunda.

Para experimentar um filtro, digite `Fields.Amount > 10` em **Expressão de filtro** ou use **fx**. Volte à prévia e confira **42,75** em dois registros. O filtro exclui a venda de 8,75. Ao mudar de fonte, revise as opções incompatíveis sinalizadas pelo assistente.

| Para os valores 3, nulo e 4 | Resultado |
| --- | ---: |
| Soma do campo | 7 |
| Contagem dos valores preenchidos | 2 |
| Contar todas as linhas | 3 |

Um zero é um valor preenchido. Para somar, use um campo numérico. A confirmação manual de tipo só se aplica a campos de tipo desconhecido.

## Relacionar lojas e vendas

Em **Mestre e detalhe**, selecione `Stores` como fonte principal e inclua `Name`. Em seguida, escolha `StoreSales`. Confirme o vínculo `Stores.Id → Sales.StoreId` e inclua `Category`, `Month` e `Amount` nos campos filhos. A loja Central deve ter duas vendas, North uma e West nenhuma.

Para montar uma **Fatura** com a mesma estrutura, informe o emitente, a referência e o cliente. Selecione a relação e `Amount` como valor dos itens. Confira o total de cada mestre, inclusive **0,00** para West. Sem relação, use uma lista simples e selecione o campo de total da própria fonte.

## Criar uma matriz com soma e contagem

1. Escolha **Matriz** e selecione `Sales`, a fonte dos valores. Avance para configurar os eixos.
2. Use `StoreId` nas linhas e `Month` nas colunas. Cada nível pertence a um único eixo.
3. Em **Valores**, some `Amount` com título `Receita` e formato `N2`. Adicione uma segunda medida para contar todas as linhas, com título `Vendas`.
4. Ative os totais dos eixos. Confira **51,50** e **3** no consolidado. Para colunas largas, mantenha uma largura mínima positiva para permitir continuação horizontal. Zero comprime as colunas na página.
5. Volte e experimente **Por mestre**. Selecione `StoreSales`, título `Name` e `Category` nas linhas. Cada loja terá seu próprio contexto de dados.
6. Depois de criar, abra o [editor visual do Tablix](Editor-visual-do-Tablix) para continuar a edição.

### Reproduzir em C#

Em um projeto com referência a `Reporting.CodeFirst`, use o mesmo plano. O exemplo é independente da aplicação Blazor.

```csharp
using Reporting.Authoring;
using Reporting.CodeFirst;
using Reporting.Elements;
using Reporting.Paper;

var rows = new[]
{
    new { StoreId = 1, Month = "Jan", Amount = 11.25m },
    new { StoreId = 1, Month = "Jan", Amount = 8.75m },
    new { StoreId = 2, Month = "Jan", Amount = 31.50m }
};
var source = ReportBuilder.Create("Source").DataSource("Sales", rows).Build();
var plan = new ReportBlueprint("Revenue", ReportTemplate.Matrix,
    PageSetup.A4Portrait, "Sales")
    .WithMatrix([new("StoreId")], [new("Month")],
        new("Amount", "Revenue", Format: "N2"),
        new(null, "Sales", TablixAggregation.Count))
    .WithMatrixTotals(rows: true, columns: true);

var report = ReportBuilder.FromBlueprint(plan, source.Definition, source.DataSources);
var pages = await report.PaginateAsync();
Console.WriteLine(pages.Pages.Count);
```

## Etiquetas e comprovantes

- **Etiquetas**. Comece com a folha A4 de 2 × 7 ou 3 × 8 posições. Confira as 14 ou 24 etiquetas na ilustração. Para uma folha diferente, meça as margens, a largura, a altura e os intervalos. Corrija o aviso se a última etiqueta ultrapassar a área útil. Antes de imprimir um lote, faça uma prova em tamanho real sem ajuste automático de escala.
- **Comprovante térmico**. Escolha a bobina e a margem. Com 58 mm e 3 mm de cada lado, a largura útil é 52 mm. A altura acompanha o conteúdo. Confira a área de impressão do equipamento.
- **Identidade visual**. Etiquetas, comprovantes e faturas aceitam fonte, cor e logotipo PNG ou JPEG de até 4 MB e 16 megapixels. A opção compacta reduz a altura das linhas. A econômica elimina fundos e usa texto preto, preservando a imagem original.

## Conferir a amostra antes de criar

Carregue **100k · Amostragem**, escolha **Tabular** e selecione `Orders`. Ao abrir a prévia, preencha **Loja**. Os primeiros 100 registros geram a amostra. Use **Revisar configurações** para conferir campos, filtros e vínculos e **Parâmetros** para alterar os valores digitados.

![Prévia de 100 registros em uma fonte de 100 mil](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/assistentes/100k.png)

**Os totais da amostra são parciais.** O limite é aplicado por fonte, na ordem de leitura, antes dos filtros do relatório. Cada fonte filha também pode ser truncada. A mensagem de limite atingido indica que o assistente parou no limite, sem buscar um registro extra. A quantidade exibida é a de registros lidos.

- **Executar com todos os registros** aparece quando autorizado. Os limites globais de paginação continuam valendo. Use **Parar prévia** para interromper uma execução.
- Teste **Voltar** e troque a fonte para `Empty`. O assistente diferencia fonte vazia, acesso negado, fonte ausente e limite de execução.
- Um campo inválido, como `Fields.Missing`, precisa ser corrigido antes da criação. Quando o host permite criar sem dados, uma indisponibilidade do provedor não impede salvar o layout válido.

### Configuração do host Blazor

```razor
@using Reporting.Designer.Blazor.Features.Creation

<ReportDesigner AllowWizardDataSourceCreation="false"
                WizardPreview="@(new WizardPreviewPolicy(
                    SampleRows: 100,
                    AllowFullRun: true,
                    AllowCreateWithoutData: false))" />
```

Aqui a aplicação oculta o cadastro de fontes, permite execução completa e exige uma prévia com registros na fonte principal dos modelos com dados. Os padrões são 100 registros por fonte, execução completa desativada e criação sem dados permitida. A amostragem limita a enumeração. Provedores que materializam tudo antes da primeira linha e consultas de opções de parâmetros exigem políticas próprias.

A criação conserva a definição validada. As linhas da amostra e os valores digitados na prévia não são gravados no arquivo. Consulte [o exemplo de amostragem em C#](https://github.com/afernandes/Omni.Report/blob/8ad24df70ac090ae5543ea736250847249358d34/docs/plano-p1-4-p3-5-assistente-modelos.md#p14d-na-prática) e o guia do [formato nativo](Formato-nativo-e-CLI).
