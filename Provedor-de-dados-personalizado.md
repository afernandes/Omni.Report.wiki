# Integrar um provedor próprio ao Designer e ao Code First

[Fontes de dados](Fontes-de-dados) · [Catálogo e JSON](Catalogo-e-JSON) · [CSV](Importar-CSV) · [XML e NF-e](Importar-XML-e-NFe) · [HTTP](Servicos-HTTP) · [Provedor próprio](Provedor-de-dados-personalizado)

Exemplos para .NET 10 na [revisão da P1.5](https://github.com/afernandes/Omni.Report/tree/fcc1757b63dab26a0a46b7b674de63e752de3850) ([PR #363](https://github.com/afernandes/Omni.Report/pull/363)). As APIs do catálogo são posteriores à versão 0.1.1. Para reproduzir os exemplos, use os projetos dessa revisão.

## Como o host se integra ao motor

| Ponto de extensão | Responsabilidade |
| --- | --- |
| `CatalogSource` | Descreve o recurso, os argumentos, as operações permitidas e as capacidades de autoria. O identificador do provedor é livre. |
| `SourceCatalog` | Resolve a referência no escopo do host, verifica permissões e prepara os valores tipados. `Inspect` pode retornar somente o esquema. |
| `SourceWizard` | Mantém o rascunho, a seleção, os valores temporários e a amostra. Usa `SampleFormat` e `UsesHttpGet` para escolher as ações disponíveis. |
| `DataSourceRegistry` e `BoundSource` | Resolvem a fonte declarada em cada execução e projetam os campos, tipos e nomes escolhidos. |
| `SourceBuffer` | Limita a leitura de documentos que precisam ser carregados por inteiro. Lê no máximo um byte adicional para identificar excesso. O CSV e o XML de execução local mantêm leitura sequencial. |

A prévia amostrada usa o menor limite entre o catálogo e o assistente para fontes vinculadas. Com o catálogo configurado para 50 registros e o assistente para 100, a fonte vinculada entrega até 50. Ao atingir esse valor, o indicador alerta sobre possíveis totais parciais. O leitor não consome um registro adicional para descobrir se há mais dados. A execução integral exige autorização própria.

## Registrar o provedor de estoque

O [InventoryProvider](https://github.com/afernandes/Omni.Report/blob/fcc1757b63dab26a0a46b7b674de63e752de3850/samples/Reporting.Samples.BlazorServer/Data/InventoryProvider.cs) pertence ao aplicativo de exemplo. A implementação não depende do projeto do Designer. A função `Inspect` informa as colunas sem buscar registros. A função `ReadAsync` simula a latência de um estoque remoto durante a amostragem e respeita o token de cancelamento.

1. Execute `dotnet run --project samples/Reporting.Samples.BlazorServer --launch-profile http` e abra `/designer`.
2. Em **Arquivo → Novo → Tabular**, adicione a fonte `Items` e escolha **Inventory** na categoria **WAREHOUSE**.
3. Clique em **Ler campos** para obter o esquema. Clique em **Carregar amostra**, use **Parar** durante a consulta e repita a leitura. A grade deve mostrar Notebook e Pencil.
4. Aplique os campos, avance até a prévia, execute e crie o relatório. Salve com Ctrl+S.
5. Reinicie o servidor e reabra o arquivo. Execute a prévia e exporte o PDF. Confira os códigos `001` e `002` e os custos 14,95 e 1,25.

![Amostra de estoque com os campos do provedor da aplicação](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/fontes/estoque.png)

Para adaptar o exemplo, copie o provedor para o host e inclua `InventoryProvider.Register()` na lista de recursos do [catálogo por escopo](https://github.com/afernandes/Omni.Report/blob/fcc1757b63dab26a0a46b7b674de63e752de3850/samples/Reporting.Samples.BlazorServer/SampleSources.cs). Em produção substitua a autorização irrestrita pela política do usuário e da empresa. Substitua os dados sintéticos e a espera simulada pela consulta do serviço. Aplique os limites na origem sempre que possível.

No mesmo projeto, estes são os passos equivalentes para o Code First.

```csharp
using Reporting.CodeFirst;
using Reporting.Data;
using Reporting.DataSources;
using Reporting.Samples.BlazorServer;

var inventory = InventoryProvider.Register();
var catalog = new SourceCatalog([inventory]);
var report = ReportBuilder.Create("Inventory")
    .UseSourceCatalog(catalog)
    .DataSource("Items", inventory.Bind(),
        new DataField("Sku", typeof(string)),
        new DataField("Product", typeof(string)),
        new DataField("Quantity", typeof(long)),
        new DataField("Cost", typeof(decimal)))
    .DetailDataSet("Items")
    .Detail(d =>
    {
        d.Height(10);
        d.Text(t => t.Expression("Fields.Sku")).At(0, 0).Size(25, 10);
        d.Text(t => t.Expression("Fields.Product")).At(30, 0).Size(70, 10);
        d.Text(t => t.Expression("Fields.Quantity")).At(105, 0).Size(25, 10);
        d.Text(t => t.Expression("Fields.Cost")).At(135, 0).Size(35, 10);
    })
    .Build();

var pages = await report.PaginateAsync();
```

Os [testes do editor](https://github.com/afernandes/Omni.Report/blob/fcc1757b63dab26a0a46b7b674de63e752de3850/tests/Blazor/Reporting.Designer.Blazor.Tests/Features/Data/Sources/SourceWizardTests.cs) comparam a definição do Designer e a do Code First e reabrem o pacote e o JSON nativo com valores novos, incluindo nomes alternativos, data, valor decimal e nulo.

## Conferir o resultado

O primeiro produto deve ser Notebook, com quantidade 8 e custo 14,95. No arquivo salvo, procure o identificador `demo.inventory`. Altere um custo no provedor de exemplo, reinicie o serviço e execute novamente o relatório salvo para verificar a nova leitura.

## Limites e privacidade

Mantenha o identificador estável entre versões e verifique o acesso a cada operação. Não incorpore credenciais ou amostras no identificador. Se o acesso for revogado, o recurso vinculado fica indisponível mesmo que o registro contenha uma fonte de mesmo nome. Para armazenar apenas o resultado paginado, consulte [REPDOC](Documento-repdoc).

O [roteiro de validação e medições com 100 mil registros](https://github.com/afernandes/Omni.Report/blob/fcc1757b63dab26a0a46b7b674de63e752de3850/docs/validacao-fontes.md) compara abertura, leitura parcial e cancelamento.

---

[Fontes de dados](Fontes-de-dados) · [Catálogo e JSON](Catalogo-e-JSON) · [CSV](Importar-CSV) · [XML e NF-e](Importar-XML-e-NFe) · [HTTP](Servicos-HTTP) · [Provedor próprio](Provedor-de-dados-personalizado)
