## Como uma definição vira páginas

```mermaid
flowchart LR
    A["Autoria em C# ou Designer"] --> B["ReportDefinition"]
    I["REPX, REPJSON ou RDL"] --> B
    D["Fontes e parâmetros do host"] --> P["ReportPaginator"]
    B --> P
    P --> R["RenderedReport em memória"]
    P --> T["PreparedReport em armazenamento temporário"]
    P --> S["StreamPagesAsync"]
    R --> O["Renderização, exportação ou impressão"]
    T --> O
    S --> C["Consumidor incremental"]
```

O `ReportDefinition` descreve página, bandas, itens, dados e expressões. O `ReportPaginator` combina essa definição com fontes, parâmetros e limites da execução. O resultado contém primitivas posicionadas, consumidas pelos backends de desenho e pelos exportadores. Quem cria um `PreparedReport` fica responsável por descartá-lo.

O canvas direto é outro fluxo. Envie comandos de desenho a um `IRenderingContext` quando o layout for posicionado pelo aplicativo. O contexto produz a página sem montar uma definição bandada.

## Onde fica cada responsabilidade

| Diretório | Responsabilidade |
| --- | --- |
| `src/Reporting.Core` | Modelo, geometria, página, estilos, bandas e elementos |
| `src/Reporting.CodeFirst` | API de autoria fluente |
| `src/Reporting.Layout` | Paginação, primitivos, seções e armazenamento preparado |
| `src/Reporting.Serialization` | REPX, REPJSON e interoperabilidade RDL |
| `src/DataSources` e `src/Expressions` | Provedores de dados e avaliação de expressões |
| `src/Rendering` | Contratos e backends como Skia e GDI |
| `src/Output` e `src/Printing` | Contratos, exportadores e drivers |
| `src/Blazor` e `src/Hosting` | UI, conexão no Designer e composição de serviços |
| `tests`, `samples` e `benchmarks` | Verificação, exemplos e medição |

`Reporting.Barcode` e `Reporting.Maps` complementam o modelo com codificação de barras e conjuntos de formas para mapas. A solução espelha as famílias em suas pastas virtuais.

[Guia do desenvolvedor](https://github.com/afernandes/Omni.Report/blob/main/docs/developer-guide.md) · [Especificação](https://github.com/afernandes/Omni.Report/tree/main/docs/spec) · [Solução](https://github.com/afernandes/Omni.Report/blob/main/OmniReport.slnx)
