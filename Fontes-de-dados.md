## Do dado ao campo

O paginador procura fontes nomeadas em `DataSourceRegistry`. Os registros expõem valores por nome e o relatório os usa em expressões como `Fields.Total`. Use os mesmos nomes no esquema da definição, no registro de fontes e nas propriedades de vinculação de tabelas, bandas e sub-relatórios.

| Origem | Integração |
| --- | --- |
| Objetos em memória | `EnumerableDataSource<T>` ou `ReportBuilder.DataSource` |
| `DataTable` | `DataTableDataSource` |
| SQL | Provedores SQLite, SQL Server, PostgreSQL e MySQL. A base ADO.NET é reutilizável |
| Estruturados | Provedores JSON e XML |
| HTTP e arquivos | `WebServiceDataSource` e `FileSystemDataSource` |
| Aplicação ou biblioteca própria | Adaptador `IReportDataSource` que entrega `IReportRecord` |

Para trocar uma fonte mantendo a definição, registre o mesmo nome e preserve o contrato de campos e tipos. Para uma consulta SQL, modele a projeção e os aliases explicitamente, parametrize filtros e ordene por uma chave estável quando a ordem do relatório for importante.

## Dados de execução e parâmetros

O host fornece parâmetros em `PaginationRequest.Parameters`. Quando não há valor informado, o modelo pode fornecer um valor padrão. Valide parâmetros externos antes de executar consultas. Use `PrimaryDataSource` quando a fonte principal precisar ser selecionada explicitamente.

Para mestre-detalhe e sub-relatórios, documente a chave de relação e teste um mestre sem filhos, várias linhas para o mesmo mestre e as quebras de página. Use um resolvedor de sub-relatórios quando a definição referenciar um relatório pelo ID.

Para atualizar as opções de um campo conforme o valor de outro, consulte [parâmetros em cascata no Designer e no Viewer](Parametros-de-relatorio).

## Conexões no Designer

O pacote `Designer.Blazor.DataConnect` é uma integração opcional. O host autoriza o acesso, configura o `ISecretResolver` e decide quais conexões podem executar operações de schema, teste e preview. Guarde credenciais fora das definições exportadas. A capacidade de ler dados incrementalmente depende da forma do relatório, mesmo quando o provedor retorna um enumerador assíncrono.

[Exemplo com SQLite](https://github.com/afernandes/Omni.Report/tree/main/samples/Reporting.Samples.DatabaseReport) · [Contrato das fontes](https://github.com/afernandes/Omni.Report/blob/main/docs/data-sources.md) · [Mestre-detalhe](https://github.com/afernandes/Omni.Report/blob/main/docs/master-detail.md) · [Segurança](Seguranca)
