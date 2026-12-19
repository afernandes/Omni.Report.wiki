O **Tablix** é o componente usado tanto para tabelas de colunas fixas quanto para matrizes com colunas geradas pelos dados. Aqui você vai montar uma agenda com duas linhas por pedido, resumir vendas por loja e mês e conferir se uma matriz está filtrando os registros da loja certa.

> Este guia acompanha a [P1.1, PR #357](https://github.com/afernandes/Omni.Report/pull/357) na [revisão documentada](https://github.com/afernandes/Omni.Report/tree/3fabc4e267b0632f0d619d408beb06f22a6e4042). A versão publicada 0.1.1 é anterior ao editor descrito aqui. Para reproduzir os passos, use o código dessa revisão com o SDK do .NET 10.

## Comece pelo exemplo mais próximo do seu relatório

| Objetivo | Abra no Designer | Resultado esperado |
|---|---|---|
| Editar uma lista simples | **13 · Tablix** | Cabeçalhos fixos e campos que mudam a cada registro |
| Distribuir cada pedido em duas linhas | [21 · Order schedule](https://github.com/afernandes/Omni.Report/blob/3fabc4e267b0632f0d619d408beb06f22a6e4042/samples/Reporting.Samples.CodeFirst/Reports/Sample21_OrderSchedule.cs) | Cinco pedidos, dez linhas de detalhe |
| Cruzar lojas e meses | [20 · Sales matrix](https://github.com/afernandes/Omni.Report/blob/3fabc4e267b0632f0d619d408beb06f22a6e4042/samples/Reporting.Samples.CodeFirst/Reports/Sample20_SalesMatrix.cs) | Dez unidades e receita de R$ 88,00 |
| Filtrar uma matriz pela loja atual | [23 · Sales by store](https://github.com/afernandes/Omni.Report/blob/3fabc4e267b0632f0d619d408beb06f22a6e4042/samples/Reporting.Samples.CodeFirst/Reports/Sample23_StoreSalesMatrix.cs) | Duas lojas com vendas e uma sem vendas |

Na raiz do repositório, execute o aplicativo de exemplos.

```sh
dotnet run --project samples/Reporting.Samples.BlazorServer --no-launch-profile --urls http://127.0.0.1:5299
```

Abra `http://127.0.0.1:5299/designer`. Use os botões numerados da faixa superior. Se quiser começar em branco, cadastre a fonte na guia **Dados**, adicione **Tabela** pela caixa de ferramentas e selecione o controle na banda. Para uma tabela consolidada, deixe o detalhe da banda sem fonte e atribua a fonte ao próprio Tablix.

- [Editar a tabela de pedidos](#tabela-de-pedidos)
- [Arrastar campos e copiar intervalos](#campos-e-intervalos)
- [Montar e conferir a matriz](#matriz-de-vendas)
- [Reproduzir em C#](#code-first)
- [Resolver problemas](#diagnóstico)

## Tabela de pedidos

Abra **21 · Order schedule**. Antes de cada exercício, desfaça as alterações anteriores ou reabra o exemplo para recuperar os endereços originais. A grade mostra o **modelo** usado para cada pedido. A guia **Prévia** mostra o resultado com os registros reais do exemplo.

![Grade ampliada e comandos disponíveis na célula C4](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/tablix/editor-357/acoes.png)

Selecione a tabela na banda. Se houver espaço, a grade aparece no próprio controle. Use **Editar células** na barra de formatação para ampliar a edição sem mudar o tamanho do relatório. Em bandas baixas, o próprio controle selecionado oferece esse botão. Para voltar ao Tablix, use o canto superior esquerdo da grade ou **Tabela**.

| Ação | Como fazer |
|---|---|
| Selecionar | Clique na célula, na letra da coluna ou no número da linha. Use Tab para entrar na grade e as setas para navegar. |
| Selecionar um intervalo | Arraste entre duas células ou use Shift com as setas. A seleção inclui a área inteira de cada mesclagem que interceptar. |
| Selecionar células separadas | Use Ctrl e clique nas células que deseja incluir ou retirar. |
| Usar o toque | Abra **Editar células**, toque na primeira célula, em **Intervalo** e na última célula. Toque em **Propriedades** para editar os valores comuns. |
| Editar texto ou expressão | Dê dois cliques ou pressione F2. Enter confirma, Esc descarta o rascunho. Use **fx** no painel para editar uma expressão. |
| Formatar em conjunto | Selecione as células e altere uma propriedade comum no painel ou na barra de formatação. Ctrl+Z desfaz a operação inteira e Ctrl+Y a refaz. |

### Fonte de dados e repetição por registro

Em **Editar células**, confira o conjunto de dados da tabela. Escolha uma fonte explícita ou use a padrão. Quando o detalhe do relatório tem uma fonte, ela é a padrão. O Designer também mostra o nome quando existe uma única fonte cadastrada. O host pode definir a fonte principal na execução. Se a fonte estiver vinculada por expressão, altere-a pelo painel de propriedades.

Use **Adicionar linha de cabeçalho** ou **Adicionar linha de detalhe** para acrescentar uma linha ao final do bloco indicado. O cabeçalho pode se repetir nas páginas de continuação. Todas as linhas de detalhe usam o mesmo registro antes de avançar para o próximo.

No exemplo **21 · Order schedule**, as linhas 1 e 2 formam o cabeçalho. As linhas 3 e 4 mostram a separação e o envio de um pedido. Com cinco pedidos, a prévia contém dez linhas de detalhe. A célula A3:A4 exibe o número do pedido no espaço das duas linhas. Em uma quebra de página, o valor pode reaparecer na continuação do mesmo pedido.

Para listar todos os registros uma vez, coloque a tabela no cabeçalho do relatório ou em um detalhe sem fonte própria. Se a banda de detalhe e a tabela usarem a mesma fonte, dez registros podem produzir dez tabelas de dez registros. O aviso `TABLE004` sinaliza esse risco sem impedir a prévia. A análise considera fontes estáticas e dispensa o aviso quando há relação mestre configurada.

### Inserir ou excluir linhas e colunas

Selecione uma tabela simples ou multilinha e abra **Editar células**. No exemplo **13 · Tablix**, clique na letra B e abra **Coluna B**. Use **Inserir coluna antes** ou **Inserir coluna depois**. A nova coluna fica selecionada. Para removê-la, abra o mesmo menu e escolha **Excluir coluna**. O painel **Propriedades** e a barra de formatação continuam disponíveis.

Clique no número da linha para abrir as ações de linha. **Inserir linha acima** e **Inserir linha abaixo** mantêm o bloco da linha de referência. Uma linha acrescentada ao detalhe se repete por registro. A última linha de detalhe e a última coluna ficam protegidas. Se excluir o último cabeçalho, use **Adicionar linha de cabeçalho** no menu de linha para recriá-lo.

No exemplo **21 · Order schedule**, insira uma coluna entre B e C. O cabeçalho *Schedule* passa a ocupar três colunas. A exclusão de uma delas reduz a mesclagem e preserva o conteúdo da âncora. Para atuar em uma única posição de uma mesclagem, selecione a letra ou o número desejado. Excluir uma linha ou coluna remove o conteúdo que pertence exclusivamente a ela. Ctrl+Z desfaz a operação inteira.

### Mesclar e desmesclar células

1. Selecione a primeira célula e use Shift e clique na última. No toque, use **Intervalo**. Selecione um retângulo completo dentro do cabeçalho ou dentro do detalhe.
2. Clique em **Mesclar células**. Se só uma célula tiver conteúdo ou formatação própria, ela será preservada. Quando houver várias, escolha pelo endereço e conteúdo e confirme. Esc ou **Cancelar** preserva a seleção original.
3. A célula escolhida ocupa o canto superior esquerdo e mantém sua expressão e seu estilo. **Desmesclar célula** conserva esse conteúdo e cria vizinhas vazias. Para recuperar todo o conteúdo anterior à mesclagem, use Ctrl+Z.

A mesclagem de detalhe vale separadamente para cada registro. Não une valores iguais de pedidos consecutivos. A grade protege seleções com lacunas, mesclagens entre blocos e operações acima de 16.384 posições. Matrizes com dois eixos dinâmicos continuam com edição de modelos, sem esses comandos estruturais.

### Altura das linhas

Em **Editar células**, arraste a divisória inferior do número da linha. A prévia do arraste é local. Soltar grava uma única alteração e Esc cancela. Com a divisória em foco, as setas para cima e para baixo ajustam 0,5 mm por vez e Home restaura 6,5 mm. Para informar a medida exata, selecione o número da linha e edite **Altura (mm)**. Ctrl+Z desfaz a alteração.

Cada linha guarda uma altura mínima em milímetros. As demais mantêm suas próprias medidas. O editor ampliado reserva ao menos 24 pixels para facilitar a seleção, mesmo para linhas muito baixas. Confira o tamanho impresso na prévia. Uma linha nova começa com 6,5 mm.

No exemplo **21 · Order schedule**, o cabeçalho usa 7 e 6 mm, e o detalhe também usa 7 e 6 mm. A célula do pedido ocupa os 13 mm do detalhe. Altere a linha 3 para 11,5 mm e abra **Prévia**. Cada pedido passa a ocupar 17,5 mm e os cinco pedidos aparecem em cinco páginas.

### Redimensionar e distribuir

Arraste a divisória entre duas letras. A coluna à direita compensa o movimento da esquerda. A largura da tabela na banda permanece igual. Esc cancela antes de soltar. No editor ampliado, também é possível focar a divisória com Tab e usar as setas esquerda e direita. Cada passo corresponde a 2% da largura conjunta.

O arraste reserva pelo menos 5 mm para cada vizinha. Quando o par mede 10 mm ou menos, a divisória fica indisponível. A regra vale para essa interação. O relatório continua armazenando pesos relativos. **Distribuir todas as colunas** iguala os pesos. Para atuar em parte da tabela, selecione um intervalo contínuo com duas ou mais colunas e use **Distribuir colunas selecionadas**.

Os comandos estruturais atuam em tabelas de colunas físicas. Na matriz dinâmica, use grupos e medidas. Quando uma expressão controla `ColumnWidths`, retire a expressão para voltar a ajustar as larguras manualmente.

### Formatar células do Tablix

No exemplo **21 · Order schedule**, selecione a tabela e abra **Editar células**. A grade de autoria mostra as propriedades literais e as expressões de conteúdo. Abra **Prévia** para avaliar cores e outros valores dependentes dos registros.

1. Selecione B3 e, com Shift pressionado, clique em C3. Ative **Negrito** na barra de formatação. A alteração vale para as duas células em cada pedido. Ctrl+Z desfaz a operação inteira.
2. Selecione B3. Em **Propriedades → Borda**, abra **Todos os lados**. Escolha **Grade padrão** para voltar às linhas automáticas ou **Nenhuma** para retirar a borda da célula. Expanda a propriedade para ajustar o estilo, a espessura e a cor de um lado específico.
3. Selecione A3:A4. A célula mesclada exibe o pedido. Em **Cor de fundo**, use **fx** com a expressão abaixo. Na prévia, o segundo pedido fica amarelo e os demais ficam em azul-claro.

```text
IIf(Fields.Order = 'Order2', '#FEF3C7', '#CFFAFE')
```

**Como uma divisória é escolhida**

| Configuração | Resultado |
|---|---|
| Nenhum dos dois lados definiu borda | Grade automática |
| Um lado definiu ausência de linha ou espessura zero e o vizinho usa a grade automática | Sem linha |
| Um lado definiu uma borda visível e o outro definiu ausência de linha | A borda explícita visível permanece |
| Duas linhas visíveis | Prevalece a mais espessa. Em empate, vale a célula superior ou esquerda |
| Interior de uma mesclagem | Sem divisória |

Para remover uma linha que continua visível, confira também o lado correspondente da célula vizinha. Uma borda externa do próprio Tablix é independente das bordas das células.

O estilo literal fica disponível quando a expressão é removida. Para voltar à grade automática, use `Border = null`. Para desligar todos os lados, use `Border.None`. O espaçamento interno reduz a área de texto e participa da medição de `CanGrow`.

Em uma matriz, a expressão de aparência de uma medida pode consultar o agregado da interseção com `Value`. Por exemplo, `.BindCell(1, 1, "Style.ForeColor", "IIf(Value < 0, '#B91C1C', '#164E63')")` altera a primeira medida. Totais gerados pelo motor conservam seu estilo de total.

## Campos e intervalos

Selecione o Tablix, clique em **Editar células** e abra a guia **Dados**. A grade ampliada permite arrastar um campo da fonte da tabela até uma célula. O contorno indica o destino. Ao soltar, a caixa de texto recebe `Fields.NomeDoCampo`. Um rótulo de cabeçalho recebe o nome do campo. Um rótulo de detalhe recebe o campo entre chaves. Para substituir o campo sem arrastar, selecione a célula e use **Inserir campo**.

Em matrizes, solte o campo em **Linhas**, **Colunas** ou **Valores** para adicionar um nível ou medida. As listas ao lado desses títulos oferecem a mesma operação por teclado ou toque. Soltar sobre uma medida existente substitui sua expressão e título. Campos numéricos e monetários usam soma, os demais usam contagem. Em **Dados da matriz**, também é possível arrastar a partir da lista interna de campos e ajustar a agregação antes de aplicar.

O arraste exige uma fonte identificável e compatível com a tabela. Para uma tabela sem fonte explícita, a grade usa a fonte do detalhe ou a única fonte disponível. Se houver ambiguidade, escolha a fonte antes. Uma fonte definida dinamicamente por expressão não expõe uma lista estática de campos.

### Exemplo de cópia com o relatório 21

1. Selecione B3 e estenda a seleção até C3 com **Shift + →**. No celular, toque em B3, depois em **Intervalo** e em C3.
2. Pressione **Ctrl+C** ou use **Ações da célula → Copiar intervalo**.
3. Selecione B4 e pressione **Ctrl+V** ou escolha **Colar intervalo**. B4 e C4 passam a exibir os mesmos campos e a mesma formatação de B3 e C3.
4. Use **Ctrl+Z** para restaurar o conteúdo anterior em uma única operação.

A cópia é interna à instância do Designer. O início do destino é o canto superior esquerdo da seleção. A colagem substitui as células cobertas sem alterar a largura das colunas ou a altura das linhas. Cada elemento recebe um novo identificador e perde o nome opcional original para evitar duplicação. Expressões são copiadas literalmente. Só é possível copiar retângulos completos de tabelas simples, sem lacunas nem elementos aninhados. Uma mesclagem deve caber inteira, sem atravessar a divisão entre cabeçalho e detalhe. A operação é recusada se cortar outra mesclagem ou exceder os limites. Na matriz, edite o modelo da medida para alterar suas repetições.

| Comando | Ação |
|---|---|
| Botão direito, **Shift+F10** ou **Ações da célula** | Abrir ações da seleção. As setas percorrem os comandos habilitados e Esc fecha o menu. |
| Setas, Home e End | Navegar pelas âncoras ou ir ao início e ao fim da linha. Com Shift, estender o intervalo. |
| Ctrl+A | Selecionar as células da grade em foco. |
| F2 ou Enter | Editar o texto de uma célula. |
| Delete | Limpar conteúdo de texto editável. Para remover linhas ou colunas, use o comando estrutural correspondente. |

<img src="https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/tablix/editor-357/toque.png" alt="Intervalo B4:C4 após colagem em tela estreita" width="320">

## Matriz de vendas

Abra **20 · Sales matrix** e selecione o Tablix. Em **Editar células**, altere o estilo de uma medida para alterar todas as suas ocorrências. Em **Dados da matriz**, configure os agrupamentos, as medidas e os totais. Títulos gerados pelos dados, como Jan e Feb, dependem dos registros.

### Experimente a contagem sem alterar a receita

1. Abra **Dados da matriz** e confira a fonte `Sales`, o grupo de linhas `Fields.Store` e o grupo de colunas `Fields.Month`.
2. Clique em **Prévia de até 50 registros**. A soma de `Fields.Quantity` resulta em 10 e a soma de `Fields.Revenue` em R$ 88,00.
3. Acrescente `Quantity` às linhas. Em **Ordenar por** do primeiro nível, digite `Fields.Store` e selecione **Decrescente**. North deve aparecer antes de Central.
4. Na medida Units, altere **Soma** para **Contagem**. Renomeie o título para *Registros*. Neste conjunto, as quatro quantidades são preenchidas. Para contar todas as linhas mesmo se o campo tiver nulos, use `1` como expressão de contagem.
5. Mantenha a soma de Revenue com formato `C2`. Ative os totais dos dois eixos. Confira a amostra e clique em **Aplicar**. Na **Prévia** do relatório, compare os resultados abaixo.

![Editor de matriz com dois níveis, contagem e soma](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/tablix/editor-357/matriz.png)

| Loja | Registros | Receita |
|---|---:|---:|
| North | 1 | R$ 9,99 |
| Central | 3 | R$ 78,01 |
| Total | 4 | R$ 88,00 |

**Cancelar** descarta o rascunho. **Ctrl+Z** desfaz a aplicação inteira. Para transformar uma tabela simples em matriz, defina pelo menos um grupo em cada eixo e uma medida. O Designer pede confirmação para substituir as células e dimensões anteriores.

### Mais opções de autoria

Adicione níveis com os botões **+ Linhas**, **+ Colunas** e **+ Valores** ou arraste os campos para as seções correspondentes. Use as setas para mover cada nível com sua ordenação. Deixe **Ordenar por** em branco para conservar a ordem dos dados. Para ordenar meses pelo número, use um campo numérico de mês se a fonte o oferecer. O marcador `{0}` no rótulo de subtotal recebe o nome do grupo.

A prévia local usa os primeiros 50 registros da fonte antes do filtro por mestre. O resultado pode estar incompleto ou vazio mesmo quando há correspondências mais adiante. A grade mostra até 30 linhas e 30 colunas. A amostra aceita até oito níveis por eixo e 16 medidas, respeitando os limites de execução do host. Ela usa dimensões próprias e as configurações literais da matriz. Confira paginação, propriedades dinâmicas e totais definitivos na **Prévia** do relatório.

### Transforme uma tabela simples em matriz

Abra uma cópia do exemplo 21. Selecione o Tablix e clique em **Dados da matriz**. Escolha `Orders`. Adicione `Order` a **Linhas**, `Pick` a **Colunas** e `Ship` a **Valores**. Escolha **Contagem** e peça a prévia. Cada pedido tem um único código de separação. A diagonal deve conter cinco valores iguais a 1. Se a leitura estiver demorando, clique em **Cancelar prévia** para manter o rascunho.

Para conservar o modelo antigo, clique em **Cancelar**. Para testar a substituição, marque a opção de substituir as células e dimensões, clique em **Aplicar** e confira o resultado. Depois use **Ctrl+Z** para recuperar a tabela.

### Uma matriz por mestre

Abra **23 · Sales by store** e selecione a matriz na banda de detalhe. Abra **Dados da matriz**. O detalhe percorre `Stores` e a matriz usa `Sales`. Selecione a relação existente `StoreSales` entre `Stores.Id` e `Sales.StoreId`. **Registro mestre** escolhe apenas o registro usado na amostra, de 1 a 50. Confira os registros 1, 2 e 3 e peça a prévia após cada mudança. Central tem 20,00, North tem 31,50 e West exibe a mensagem de ausência de vendas. **Todos os registros** mostra o consolidado de 51,50, repetido para cada loja se o detalhe continuar vinculado a `Stores`. Para exibir o consolidado uma vez, use um detalhe sem fonte.

## Code First

Crie um console .NET 10 com usings implícitos e referencie o projeto `src/Reporting.CodeFirst/Reporting.CodeFirst.csproj` da revisão deste guia. Execute cada programa separadamente em `Program.cs`. Ambos imprimem a quantidade de páginas. Para exibir ou exportar o resultado, utilize o relatório `report` ou as páginas preparadas com o fluxo do [ReportViewer](ReportViewer).

### Copiar uma célula com estilo e expressão

A primeira linha e a primeira coluna têm índice zero. A chamada `CopyRange(1, 1, 1, 1, 1, 2)` copia B2 para C2. O destino recebe uma identidade própria. Como o exemplo substitui End por Start, o pedido A exibe 08:00 duas vezes e o pedido B exibe 10:00 duas vezes. Remova essa chamada para voltar a mostrar o horário de término.

```csharp
using Reporting.CodeFirst;
using Reporting.Elements;
using Reporting.Styling;

var orders = new[]
{
    new { Code = "A", Start = "08:00", End = "09:00" },
    new { Code = "B", Start = "10:00", End = "11:00" }
};

var report = ReportBuilder.Create("Orders")
    .DataSource("Orders", orders)
    .Detail(d => d.Height(13).Tablix(t => t.DataSet("Orders")
        .TemplateRows(1, 1,
            new(0, 0, new LabelElement { Text = "Order" }),
            new(0, 1, new LabelElement { Text = "Schedule" }, ColumnSpan: 2),
            new(1, 0, new TextBoxElement { Expression = "Fields.Code" }),
            new(1, 1, new TextBoxElement { Expression = "Fields.Start" }),
            new(1, 2, new TextBoxElement { Expression = "Fields.End" }))
        .RowHeights(7, 6).ColumnWidths(2, 1, 1)
        .StyleCell(1, 1, new Style(BackgroundColor: Color.FromHex("#CFFAFE")))
        .BindCell(1, 1, "Style.BackgroundColor",
            "IIf(Fields.Code = 'B', '#FEF3C7', '#CFFAFE')")
        .CopyRange(1, 1, 1, 1, 1, 2))
        .At(0, 0).Size(140, 13))
    .Build();

var pages = await report.PaginateAsync();
Console.WriteLine(pages.Pages.Count);
```

As cópias ocorrem na ordem declarada depois da aplicação dos estilos. Para copiar entre tabelas já construídas, capture a origem com `FlatTablixRange.Copy`, consulte `CanPaste` e utilize a nova tabela devolvida por `Paste`.

### Somar e contar por loja

A fonte da banda percorre duas lojas. A matriz só recebe as vendas relacionadas à loja atual. Verifique a soma 20,00 com contagem 2 e a soma 31,50 com contagem 1.

```csharp
using Reporting.CodeFirst;
using Reporting.Elements;

var stores = new[] { new { Id = 1 }, new { Id = 2 } };
var sales = new[]
{
    new { StoreId = 1, Category = "Books", Month = "Jan", Amount = 11.25m },
    new { StoreId = 1, Category = "Books", Month = "Jan", Amount = 8.75m },
    new { StoreId = 2, Category = "Books", Month = "Jan", Amount = 31.50m }
};

var report = ReportBuilder.Create("Sales by store")
    .DataSource("Stores", stores)
    .DataSource("Sales", sales)
    .Relation("StoreSales", "Stores", "Id", "Sales", "StoreId")
    .DetailDataSet("Stores")
    .Detail(d => d.Height(20)
        .Text("Store: {Fields.Id}").At(0, 0).Size(150, 6)
        .Tablix(t => t.DataSet("Sales").MasterRelation("StoreSales")
            .RowGroup("Fields.Category", "Fields.Category")
            .ColumnGroup("Fields.Month")
            .Measure("Revenue", "Fields.Amount", style: s => s with { Format = "N2" })
            .Measure("Orders", "1", TablixAggregation.Count)
            .NoRowsMessage("No sales"))
        .At(0, 7).Size(150, 12))
    .Build();

var pages = await report.PaginateAsync();
Console.WriteLine(pages.Pages.Count);
```

## Diagnóstico

| Sintoma | O que conferir |
|---|---|
| A tabela inteira aparece várias vezes | Verifique se a banda e a tabela percorrem a mesma fonte. Para um consolidado, use o cabeçalho do relatório ou um detalhe sem fonte. |
| Não consigo mesclar ou colar | Confira se há lacunas, mesclagens parciais ou uma seleção atravessando cabeçalho e detalhe. Para alterar a estrutura, use uma tabela simples. |
| Nenhum destino destaca o campo | Abra a grade ampliada e confira se o campo pertence à fonte selecionada. Na matriz, procure os destinos Linhas, Colunas e Valores. |
| Todas as lojas exibem o mesmo total | Verifique a fonte do detalhe e a relação do Tablix. No exemplo 23, selecione a matriz do detalhe, pois o rodapé mostra o consolidado. |
| O valor da amostra difere da prévia | A amostra lê até 50 registros antes de filtrar por mestre. Confira o relatório completo antes de concluir que faltam vendas. |
| O relatório aponta `ORL025` ou `ORL026` | Confira os limites das células no primeiro caso e a expressão de medida no segundo. Use soma ou contagem sem agregações aninhadas. |

## Salvar e conferir as saídas

1. Aplique o rascunho da matriz, salve o relatório em `.omnireport` ou `.omnireport.json` e reabra o arquivo. Confira as expressões, as mesclagens e a ordem dos grupos. A seleção temporária fica fora do arquivo.
2. No Viewer, percorra as páginas e confira cabeçalhos, linhas repetidas e totais. Para testar uma quebra no exemplo 21, altere a altura da linha 3 e observe a posição do próximo pedido.
3. Exporte em PDF e Excel. Compare os dados com o Viewer e confira as bordas nos limites das páginas.

Para uma tabela dinâmica, escolha [Dados para análise no Excel](Exportacao-Excel). A projeção usa as interseções lógicas anteriores à divisão em páginas e permite escolher entre matriz retangular e registros normalizados.

Viewer e PDF usam a mesma geometria paginada. O XLSX preserva o texto e os valores, a fonte, as cores sólidas, o alinhamento e as bordas por lado. A exportação usa a posição da célula antes do espaçamento interno para localizar a coluna. As mesclagens são limitadas ao fragmento da página e a áreas sem outros valores. O Excel usa espessuras discretas e recuo horizontal aproximado. Se uma borda mesclada contiver segmentos diferentes, a planilha usa o segmento mais forte para o lado inteiro. Gradientes e espaçamentos verticais não têm reprodução exata na planilha.

Continue em [Tablix e paginação](Tablix-e-paginacao), [matrizes consolidadas e por mestre](Matrizes-consolidadas-e-por-mestre), [expressões](Expressoes-e-formatacao) ou [Designer visual](Designer-visual).


## Texto formatado na P1.3

[Exemplo 34 de Rich Text](Rich-Text) com cor condicional e navegação por registro.
