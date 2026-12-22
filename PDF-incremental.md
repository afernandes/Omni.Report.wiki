## Exportar um PDF grande e controlar o download no ReportViewer

> Disponível a partir do [PR #361](https://github.com/afernandes/Omni.Report/pull/361). Use o .NET 10 e a [revisão integrada](https://github.com/afernandes/Omni.Report/tree/16874455c14b7cbb6d77757c47244a8393bc8ada) ou pacotes locais gerados a partir dela. Esta entrega não publicou pacotes no NuGet.

Um PDV pode gravar um comprovante em `.repdoc` e um serviço de retaguarda pode gerar sua segunda via depois, sem consultar a venda nem repetir o desenho. O mesmo fluxo permite exportar milhares de páginas de um relatório preparado.

| Quero | Caminho |
| --- | --- |
| Gerar um arquivo em um serviço ou aplicativo de console | `Output.Pdf` com `RenderedReportFile.OpenPackage` e `ExportAsync` |
| Dar ao usuário a escolha das páginas | `Viewer.Blazor` com `ShowOutputPageSelector` |
| Salvar em um repositório próprio sem iniciar o download | `OnExportStream` e `HandledByHost` |
| Receber os bytes depois da tentativa de download | `OnExported` |

### 1. Exportar sem o Viewer

Use a referência a `src/Output/Reporting.Output.Pdf/Reporting.Output.Pdf.csproj` ou o pacote local `AndersonN.Omni.Report.Output.Pdf`. O consumidor do documento preparado dispensa o Core. Para conferir a política de cache por seleção, consulte [Limites do REPDOC](Documento-repdoc#8-configurar-os-limites). Para criar o arquivo de entrada, siga o [tutorial do REPDOC v4](Documento-repdoc).

```csharp
using Reporting.Layout;
using Reporting.Output;
using Reporting.Output.Pdf;

using var package = RenderedReportFile.OpenPackage("orders.repdoc");
var exporter = new SkiaPdfExporter();

using (var output = File.Create("all.pdf"))
{
    await exporter.ExportAsync(package, output);
}

using (var selection = File.Create("first-pages.pdf"))
{
    var range = new PageRange(1, Math.Min(3, package.PageCount));
    await exporter.ExportAsync(package, selection, range);
}
```

O exemplo pressupõe pelo menos uma página e substitui os arquivos de destino. Para gerar somente a segunda página, use `PageRange.Single(2)`. A numeração é inclusiva e começa em 1. O índice de `GetPage(0)` começa em zero.

O exportador lê a seleção duas vezes. Primeiro coleta caracteres das fontes e destinos de navegação. Depois desenha textos, imagens, vetores e links. Um link interno que apontaria para fora da seleção é omitido. Evite chamar `Load`, `Materialize` ou `ExportToBytesAsync` se o objetivo é reduzir o pico de memória. O pacote e o destino devem permanecer abertos até o fim do `await`.

Para interromper o processamento, passe `cancellationToken: token` a `ExportAsync`. Uma falha durante o desenho pode deixar dados parciais no destino. Quando o arquivo precisa aparecer somente após o sucesso, grave em um nome provisório e renomeie ao concluir.

### 2. Oferecer download e impressão no Blazor

Configure o [ReportViewer](ReportViewer) em modo interativo, carregue `reporting-viewer.js` uma vez e mantenha a fonte aberta enquanto o componente estiver em uso. O [CanvasViewer](https://github.com/afernandes/Omni.Report/tree/16874455c14b7cbb6d77757c47244a8393bc8ada/samples/Reporting.Samples.CanvasViewer) é um exemplo executável.

```razor
@using Reporting.Viewer.Blazor

<ReportViewer PreparedReport="Document"
              Options="@(new ReportViewerOptions { ShowOutputPageSelector = true })" />
```

1. Escolha **Página atual**, **Todas as páginas** ou **Intervalo de páginas**. Em um pacote grande, a seleção inicial pode ser a página atual.
2. Clique em **PDF** ou **Imprimir**. O percentual acompanha as duas leituras. O tempo restante depende do conteúdo de cada página.
3. Para interromper, clique em **Cancelar**. Depois que o navegador assumir o download ou abrir o diálogo, use os controles do navegador.

A [impressão](Impressao) respeita primeiro o driver e depois o callback configurado pelo aplicativo. A prévia de PDF é usada quando nenhum dos dois está configurado. O seletor é ocultado se o host fixa o intervalo de impressão ou assume a impressão sem driver.

### 3. Guardar o arquivo no aplicativo

O fluxo pertence ao Viewer. Aguarde a cópia antes de concluir o evento. O exemplo usa um diretório privado no servidor e nomes gerados pela aplicação. Ajuste o namespace dos dois arquivos em conjunto.

**OrderViewer.razor**

```razor
@namespace MyApp.Components
@using Reporting.Viewer.Blazor

<ReportViewer PreparedReport="Document" OnExportStream="SaveAsync" />
```

**OrderViewer.razor.cs**

```csharp
using Microsoft.AspNetCore.Components;
using Reporting.Layout;
using Reporting.Viewer.Blazor;

namespace MyApp.Components;

public partial class OrderViewer
{
    [Parameter, EditorRequired]
    public IPreparedPageSource Document { get; set; } = default!;

    [Parameter, EditorRequired]
    public string ExportDirectory { get; set; } = default!;

    private async Task SaveAsync(ReportExportStreamEventArgs args)
    {
        Directory.CreateDirectory(ExportDirectory);
        var id = Guid.NewGuid().ToString("N");
        var path = Path.Combine(ExportDirectory, id + "." + args.Extension);
        var temp = path + ".partial";
        try
        {
            await using (var file = new FileStream(temp, FileMode.CreateNew, FileAccess.Write))
            {
                await args.Content.CopyToAsync(file, args.CancellationToken);
            }
            args.CancellationToken.ThrowIfCancellationRequested();
            File.Move(temp, path);
            args.HandledByHost = true;
        }
        finally
        {
            File.Delete(temp);
        }
    }
}
```

O aplicativo define `ExportDirectory` fora da raiz pública e controla acesso e retenção. O fluxo pertence ao Viewer. Consuma-o dentro do callback, sem fechá-lo ou guardar a referência. Só marque `HandledByHost` depois de concluir a entrega. Isso evita o download padrão e a criação do vetor de bytes para `OnExported`.

Se o aplicativo apenas inspecionar o conteúdo, deixe `HandledByHost` falso. O Viewer reposiciona o fluxo, tenta o download e, caso exista um assinante de `OnExported`, fornece o arquivo completo em `Bytes`. Esse contrato exige memória proporcional ao tamanho do arquivo. Use `BrowserDownloadStarted` para detectar uma falha na tentativa e marque `HandledByHost` após concluir uma entrega alternativa. A confirmação do navegador indica o início do download, sem garantir a gravação no dispositivo.

### 4. Planejar a capacidade

No servidor, o Viewer termina de gerar o arquivo em armazenamento temporário exclusivo e o transfere por `DotNetStreamReference`. O arquivo é removido ao fechar. Garanta permissão de escrita e espaço para as exportações simultâneas. O navegador monta um `Blob` e o leitor de PDF usa memória adicional. Se o código .NET estiver executando no próprio navegador, o armazenamento temporário do Viewer usa memória.

No ensaio de 100 mil pedidos e 2.273 páginas, a mediana do pico gerenciado do exportador caiu de 216,81 para 17,75 MiB. O tempo passou de 10,40 para 15,87 segundos. O PDF de referência e o incremental foram idênticos com data de criação fixa. A memória do Chrome aumentou no teste do Viewer. Esses números medem etapas distintas.

- [Medições do exportador e comandos para reprodução](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/docs/benchmarks.md#pdf-incremental-por-página)
- [Medições do Viewer e limites da validação de impressão](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/docs/saida-reportviewer.md)
- [Escolha de formatos](Exportacao) e [matriz de pacotes](Matriz-de-pacotes-NuGet)

Veja também [Escolher qualidade JPEG e resolução máxima](Diagnosticos-de-conteineres-e-imagens-no-PDF).
