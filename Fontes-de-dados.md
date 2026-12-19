# Integrar dados ao OmniReport

Exemplos para .NET 10 na [revisão da P1.5](https://github.com/afernandes/Omni.Report/tree/fcc1757b63dab26a0a46b7b674de63e752de3850) ([PR #363](https://github.com/afernandes/Omni.Report/pull/363)). As APIs do catálogo são posteriores à versão 0.1.1. Para reproduzir os exemplos, use os projetos dessa revisão.

## Escolha o caminho

| O que você quer fazer | Tutorial e exemplo |
| --- | --- |
| Registrar dados do sistema ou ler uma coleção JSON | [Catálogo por escopo e pedidos](Catalogo-e-JSON) |
| Ler um arquivo delimitado sem perder códigos com zeros e decimais | [Produtos em CSV](Importar-CSV) |
| Selecionar elementos repetidos, atributos e namespaces | [Itens de uma NF-e](Importar-XML-e-NFe) |
| Ler grupos ordenados ou uma API paginada na revisão do PR #365 | [Grupos e subtotais](Paginacao-incremental) · [Paginação REST](Servicos-HTTP#paginação-rest-com-json) |
| Chamar uma API com parâmetros de rota, consulta e cabeçalho | [GET com respostas JSON e XML](Servicos-HTTP) |
| Oferecer uma fonte de domínio no assistente | [Provedor de estoque](Provedor-de-dados-personalizado) |

## Primeiro teste no navegador

Na raiz do repositório, execute `dotnet run --project samples/Reporting.Samples.BlazorServer --launch-profile http`. Abra `/designer` no endereço indicado, escolha **Arquivo → Novo → Tabular** e adicione uma fonte. Para experimentar no relatório atual, use **Dados → Adicionar fonte de dados**.

Escolha **Sales**, leia os campos e carregue a amostra. Selecione `Product` e `Amount`, aplique e confira a prévia. A execução deve mostrar Tea e Coffee. Veja também os [assistentes de criação](Assistentes-de-relatorios).

## O que acontece ao salvar

- **Recurso cadastrado**. O relatório guarda o vínculo e os campos. Quando o aplicativo reabre o relatório, o catálogo autoriza e fornece dados atuais.
- **Amostra local de um recurso**. O arquivo serve para conferir o esquema sem consultar o servidor. A execução continua usando o recurso cadastrado.
- **Arquivo ou texto avulso**. O relatório guarda o esquema. Na execução, o sistema precisa fornecer a fonte correspondente pelo nome.

## Diagnóstico rápido

| Sintoma | O que conferir |
| --- | --- |
| O recurso não aparece | Confira o registro por escopo e as permissões `List` e `Configure`. |
| Há campos, mas a grade está vazia | Clique em **Carregar amostra** quando houver inspeção separada. Confira `Sample` e o seletor da coleção. |
| A prévia funcionou, mas a execução falhou | Confirme o catálogo e a autorização `Execute` no processo que abriu o relatório. Verifique também o mapeamento de parâmetros. |
| O total da prévia é menor que o esperado | A amostra é parcial. Com os limites padrão, o assistente consome até 50 linhas por recurso vinculado. Confira os totais com uma execução integral autorizada. |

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
