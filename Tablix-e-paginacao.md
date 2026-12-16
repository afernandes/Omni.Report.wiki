Para editar células, configurar uma matriz por loja e testar uma amostra, siga o [tutorial do editor visual do Tablix](Editor-visual-do-Tablix).

## Tabela plana ou matriz?

| Forma | Uso |
| --- | --- |
| Tabela plana | Colunas fixas e uma área de detalhe repetida por registro |
| Tabela plana com modelo de linhas | Cabeçalho e detalhe com múltiplas linhas e mesclagens dentro de cada bloco |
| Matriz | Grupos dinâmicos de linha e coluna, medidas por interseção e subtotais |

Use `TablixBuilder.Measure` para definir medidas lado a lado em uma matriz. A soma é o padrão. `TablixAggregation.Count` conta valores diferentes de nulo. Os formatos das medidas podem variar mesmo quando duas usam a mesma expressão. Para tabelas planas compostas, `TemplateRows(headerRows, detailRows, ...)` define o tamanho dos blocos. Mantenha cada `RowSpan` e `ColumnSpan` dentro do bloco ao qual a célula pertence.

- **20 · Sales matrix** demonstra valor e contagem por grupo.
- **21 · Order schedule** demonstra um pedido que se estende por várias páginas com repetição do cabeçalho.
- **22 · Dispatch register** demonstra um documento preparado com navegação por seções.

## Uma matriz por relatório ou por loja

Na revisão do PR #316, um detalhe sem fonte produz uma ocorrência. Para repetir o detalhe por loja, associe a banda a `Stores` e escolha a relação da matriz com `Sales`. O guia mostra as duas configurações no Designer e em C#, com arquivos para conferir a paginação nos dois eixos. [Matrizes consolidadas e por mestre](Matrizes-consolidadas-e-por-mestre)

## Escolha como consumir as páginas

| API | Entrega |
| --- | --- |
| `PaginateAsync` | `RenderedReport` com páginas materializadas |
| `PrepareAsync` | `PreparedReport` completo, com acesso por índice em armazenamento temporário |
| `StreamPagesAsync` | Sequência assíncrona de páginas. A emissão durante a leitura depende da elegibilidade do relatório |

Listagens sequenciais simples podem ler os registros durante a composição. Ordenação, agregação e sub-relatórios podem exigir um snapshot. A navegação sob demanda do Viewer refere-se à leitura e à criação das imagens da página após a preparação. Ela não equivale à paginação iniciada quando o usuário clica.

## Diagnósticos

`ORL025` aponta para problemas na forma declarada do Tablix, como linhas fora do modelo, sobreposição ou mesclagem entre blocos. `ORL026` identifica expressões ou agregações fora do suporte para medidas por interseção. Inspecione também relatórios sem linhas, cabeçalhos repetidos, totais e posições de quebra.

[Regressões e exemplos](https://github.com/afernandes/Omni.Report/blob/main/docs/plano-evolucao-tablix-viewer-exportacao-designer.md) · [Galeria](Galeria-e-exemplos) · [ReportViewer](ReportViewer) · [Exportação](Exportacao)
