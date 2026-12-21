**Excel** · [Aprenda a exportar páginas, configurar colunas no Designer, agrupar dados e escrever XLSX no Code First](Exportacao-Excel).

## Escolha pelo uso da saída

| Objetivo | Formatos |
| --- | --- |
| Distribuir um documento paginado | PDF, normalmente vetorial |
| Analisar e editar dados | XLSX, CSV, JSON e XML |
| Editar o documento no Word | DOCX |
| Publicar visualmente na web | HTML e SVG |
| Criar representação em texto | Markdown |
| Gerar imagens | PNG e TIFF pelo pacote `Output.Image` |

`Output` define `IReportExporter`. Registre apenas os exportadores necessários no host. `Output.All` e `AddOmniReportExporters()` registram PDF, XLSX, DOCX, HTML, SVG, CSV, JSON, XML e Markdown. Para imagens, use o pacote específico.

O SVG pode incorporar as faces usadas na página mediante autorização explícita do host. O PDF segue regras próprias. Veja [como configurar a distribuição de fontes](Fontes-e-tipografia).

Para manter a identidade visual da empresa, [aplique a paleta antes da paginação](Cores-e-preenchimentos). O RDL aproxima os novos gradientes e a saída tabular XLSX não os reproduz.

## Exportação de documento preparado

O [PDF incremental](PDF-incremental) e o JSON usam `IPageReportExporter` para ler diretamente as páginas preparadas. A faixa é inclusiva e começa em 1. Um exportador sem essa capacidade pode materializar a seleção ao usar as extensões do contrato.

```csharp
using Reporting.Layout;
using Reporting.Output;
using Reporting.Output.Json;

using var preparado = await paginator.PrepareAsync(requisicao, cancellationToken: cancelamento);
await using var destino = File.Create("paginas-3-a-7.json");
await new JsonExporter().ExportAsync(preparado, destino, new PageRange(3, 7), cancelamento);
```

O fragmento usa um `ReportPaginator`, uma `PaginationRequest` válida e um token fornecido pelo chamador. A saída tem cinco páginas com sua numeração original. O host controla o fluxo de destino.

## Dados e imagens

- Para Excel, preserve tipos e formatação nos metadados do relatório. Fórmulas exigem `EmitFormulas` e metadados explícitos. Decimais acima da precisão numérica do Excel são gravados como texto.
- Valide códigos com zeros à esquerda e campos longos em planilhas e CSV, incluindo o modo de abertura no aplicativo consumidor.
- Para documentos extensos, prefira PNG separado por página ao PNG vertical único. Teste dimensões, cancelamento e limites no volume esperado. O PDF e o HTML têm objetivos diferentes de planilhas ou JSON, portanto compare cada formato com o uso esperado.

[Exportadores e contratos](https://github.com/afernandes/Omni.Report/tree/main/src/Output) · [Fluxo em disco e medições](https://github.com/afernandes/Omni.Report/blob/main/docs/plano-evolucao-tablix-viewer-exportacao-designer.md)

Veja também [Configurar imagens no PDF](Diagnosticos-de-conteineres-e-imagens-no-PDF).
