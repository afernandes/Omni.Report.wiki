## Arquitetura modular

O Omni.Report permite desenhar em coordenadas, reproduzir páginas prontas ou paginar uma definição. Um PDV que desenha diretamente no Skia usa apenas três bibliotecas do Omni.Report. O motor de bandas entra quando a aplicação precisa decidir como os registros ocupam as páginas.

[Escolher pacotes por cenário](Matriz-de-pacotes-NuGet) · [Executar os exemplos de Canvas e segunda via](Canvas-e-documentos)

### Dependências principais

Cada seta aponta para uma dependência. O diagrama omite provedores auxiliares e bibliotecas externas.

```mermaid
flowchart TD
    CodeFirst --> Layout
    Layout --> Core
    Layout --> Document
    Core --> Drawing
    Document --> Canvas
    Canvas --> Drawing
    Skia["Rendering.Skia"] --> Canvas
    Gdi["Rendering.Gdi"] --> Canvas
    Output --> Document
    Printing --> Document
    Pdf["Output.Pdf"] --> Output
    Pdf --> Skia
    Windows["Printing.WindowsSpooler"] --> Printing
    Windows --> Gdi
    Thermal["Printing.EscPos"] --> Printing
    Thermal --> Skia
    Android["Printing.Android"] --> Printing
    Android --> Pdf
```

| Módulo | Responsabilidade | Quando entra |
|---|---|---|
| `Drawing` | Geometria, medidas, fontes, cores, estilos e papel físico | Base compartilhada |
| `Canvas` | Contrato `IRenderingContext`, comandos de desenho e API fluente | Desenho direto e reprodução |
| `Document` | Gravação, primitivas posicionadas, leitura e reprodução de páginas | Quando o resultado precisa existir independentemente do desenho |
| `Core` | Modelo de definição, controles, bandas e regras de autoria | Relatório editável |
| `Layout` | Paginação, seções e armazenamento temporário | Execução da definição |
| `Output` e `Printing` | Contratos para consumir as páginas prontas | Exportação ou impressão por adaptadores |

### Três caminhos para a mesma saída

1. **PDF imediato.** A aplicação abre um `SkiaPdfRenderingContext`, desenha com `PhysicalPageSetup` e finaliza o fluxo. O pacote Rendering.Skia traz Canvas e Drawing.
2. **Segunda via.** A aplicação desenha em `RecordingRenderingContext`. Pode entregar o `RenderedReport` a um exportador ou salvar um [arquivo .repdoc](Canvas-e-documentos) para outro processo. O segundo processo precisa do adaptador de destino e das fontes usadas no original.
3. **Layout orientado a dados.** O Designer ou o Code First cria uma definição. O motor decide quando repetir bandas e quebrar páginas. Os adaptadores podem consumir o resultado assim como consomem páginas gravadas pelo Canvas.

## Como uma definição vira páginas

```mermaid
flowchart LR
    A["Autoria em C# ou Designer"] --> B["ReportDefinition"]
    I[".omnireport, REPX, REPJSON ou RDL"] --> B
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

## Como migrar e verificar

Os nomes de namespace foram preservados em vários contratos. Por exemplo, `IRenderingContext` continua em `Reporting.Rendering`, agora no assembly `Reporting.Canvas`. `RenderedReport` usa `Reporting.Layout` e vem de `Reporting.Document`. Para escolher referências, consulte a [matriz NuGet](Matriz-de-pacotes-NuGet). Mantenha todos os pacotes na mesma versão e retire a referência ao antigo assembly `Reporting.Rendering`.

A [validação de distribuição](https://github.com/afernandes/Omni.Report/blob/c04a2e31a8a3e307aa772b7086220166e35b5b15/docs/refatoracao-r10f.md) testa os pacotes gerados com consumidores independentes. Confira as dependências resolvidas no `obj/project.assets.json` e o conteúdo da pasta publicada. Para o caminho direto do PDV, a presença de Core ou Layout indica que outra referência trouxe o motor.

[Guia do desenvolvedor](https://github.com/afernandes/Omni.Report/blob/main/docs/developer-guide.md) · [Especificação](https://github.com/afernandes/Omni.Report/tree/main/docs/spec) · [Solução](https://github.com/afernandes/Omni.Report/blob/main/OmniReport.slnx)
