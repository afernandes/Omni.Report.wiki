## REPDOC v3 — salvar e reabrir um relatório paginado

Para reproduzir etiquetas com grupos rotacionados na versão da `main` a partir do PR #374, consulte [Reabrir o documento preparado](Agrupamento-e-rotacao-de-conteineres#reabrir-o-documento-preparado).

> Guia do [PR #360](https://github.com/afernandes/Omni.Report/pull/360) atualizado pelo [PR #361](https://github.com/afernandes/Omni.Report/pull/361) para .NET 10, na [revisão documentada](https://github.com/afernandes/Omni.Report/tree/16874455c14b7cbb6d77757c47244a8393bc8ada). Use essa revisão do código ou pacotes gerados localmente a partir dela. A versão 0.2.0 foi validada localmente e não foi publicada nesta entrega.

Imagine um PDV que precisa reimprimir amanhã a nota emitida hoje. Grave um `.repdoc` na emissão. Outro processo poderá pesquisar a nota, imprimir uma segunda via ou exportar páginas para PDF sem consultar os dados nem executar novamente o desenho.

| O que você quer guardar | Formato |
|---|---|
| Bandas, expressões e vínculos para editar o modelo ou calcular novos valores | [Definição .omnireport](Formato-nativo-e-CLI) |
| Páginas prontas, trechos formatados, imagens e destinos de navegação | **.repdoc** |
| Arquivo para entregar a quem usa um leitor de PDF | PDF |

**Compatibilidade.** O leitor e o gravador usam exclusivamente a versão 3. Os JSON experimentais v1 e v2 são rejeitados. Se precisar de uma nova cópia, gere-a a partir da definição e dos dados originais ou da rotina do Canvas. Trocar a extensão do arquivo não converte o conteúdo.

## 1. Experimentar no CanvasViewer

Na raiz do repositório, execute o aplicativo de exemplo.

```console
dotnet run --project samples/Reporting.Samples.CanvasViewer
```

1. Abra o endereço exibido no terminal. Para usar português, acrescente `?culture=pt-BR&ui-culture=pt-BR` à URL.
2. Clique em **Gerar exemplo** e depois em **Salvar .repdoc**. Guarde `report.repdoc`.
3. Reinicie a aplicação. Escolha **Abrir .repdoc** diretamente e selecione o arquivo salvo. A primeira nota é PS-1042.
4. Use a lupa para procurar `West` ou escolha a segunda miniatura. Confira PS-1043.
5. Selecione **Página atual** e exporte o PDF. Confira uma página. Troque para **Todas as páginas** e confira as duas na prévia de impressão.
6. Para experimentar papel contínuo, baixe o [comprovante v3](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/tests/Fixtures/Document/receipt-v3.repdoc) pelo botão de download do GitHub e abra-o no aplicativo. A altura é calculada a partir do conteúdo.

O atributo `data-generation-count` do elemento `.canvas-host` continua em zero após a reabertura em uma instância nova. **Salvar .repdoc** grava o documento inteiro, independentemente do intervalo escolhido para PDF ou impressão.

## 2. Escolher os projetos ou pacotes

Para seguir os exemplos de console, crie dois projetos .NET 10 com importações implícitas. Estes comandos PowerShell usam referências aos fontes. Execute-os na raiz do repositório com uma pasta de destino nova.

```powershell
$demo = Join-Path ([IO.Path]::GetTempPath()) ("repdoc-" + [Guid]::NewGuid())
dotnet new console -f net10.0 -o "$demo/Issue"
dotnet new console -f net10.0 -o "$demo/Copy"
dotnet add "$demo/Issue" reference ./src/Reporting.Document/Reporting.Document.csproj
dotnet add "$demo/Copy" reference ./src/Output/Reporting.Output.Pdf/Reporting.Output.Pdf.csproj
```

Para usar o [feed NuGet local](Matriz-de-pacotes-NuGet), escolha a referência direta conforme o processo. Os nomes da tabela recebem o prefixo `AndersonN.Omni.Report.`.

| Tarefa | Referência direta | Dependência do motor de bandas |
|---|---|---|
| Desenhar, salvar, ler, pesquisar e validar | `Document` | Não. Resolve apenas Document, Canvas e Drawing do Omni.Report |
| Exportar PDF ou JSON | `Output.Pdf` ou `Output.Json` | Não |
| Imprimir em Windows ou ESC/POS | `Printing.WindowsSpooler` ou `Printing.EscPos` | Não |
| Consultar no Blazor | `Viewer.Blazor` | Sim |

## 3. Emitir com Canvas

Substitua `Issue/Program.cs` pelo código abaixo. Cada chamada de `BeginPage` inicia uma folha física. `EndPage` encerra o desenho daquela folha.

```csharp
using Reporting.Geometry;
using Reporting.Layout;
using Reporting.Paper;
using Reporting.Rendering;

using var recorder = new RecordingRenderingContext(new AverageWidthTextMeasurer());
foreach (var title in new[] { "Dispatch note DN-1042", "Stock count sheet" })
{
    recorder.BeginPage(PhysicalPageSetup.A4Portrait);
    try
    {
        var bounds = new Rectangle(20.Mm(), 20.Mm(), 160.Mm(), 12.Mm());
        recorder.DrawText(title, bounds, TextStyle.Default);
    }
    finally
    {
        recorder.EndPage();
    }
}

RenderedReportFile.Save(recorder.ToRenderedReport("Inventory"), "inventory.repdoc");
```

O gravador também aceita [Canvas fluente](Canvas-e-documentos) e [texto formatado](Rich-Text-em-CSharp). Se você já possui um `IPreparedPageSource` criado pelo motor de bandas, use `RenderedReportFile.SavePackage(prepared, path, cancellationToken: token)` para gravar as páginas em sequência. Mantenha a fonte aberta até o fim da gravação.

## 4. Pesquisar e gerar a segunda via

Substitua `Copy/Program.cs` pelo código abaixo. O programa lê a segunda folha e exporta somente ela. A pesquisa percorre o documento em lotes, incluindo correspondências em trechos formatados.

```csharp
using Reporting.Layout;
using Reporting.Output;
using Reporting.Output.Pdf;

using var document = RenderedReportFile.OpenPackage("inventory.repdoc");
Console.WriteLine($"{document.Name}: {document.PageCount} pages");

foreach (var batch in new ReportTextSearch("Stock count").Find(document))
{
    foreach (var match in batch.Matches)
    {
        Console.WriteLine($"Page {match.PageIndex + 1}: {match.Found}");
    }
}

var page = document.GetPage(1);
Console.WriteLine($"Printed page number: {page.PageNumber}");

using var pdf = File.Create("stock.pdf");
await new SkiaPdfExporter().ExportAsync(document, pdf, PageRange.Single(2));
```

Execute ambos a partir da mesma pasta para compartilhar o arquivo.

```powershell
Push-Location $demo
try {
    dotnet run --project Issue
    dotnet run --project Copy
} finally {
    Pop-Location
}
```

Confira `Inventory: 2 pages` e `Page 2: Stock count` no terminal. Abra `stock.pdf` na pasta `$demo`. A única página deve conter **Stock count sheet**. Para usar outra máquina, transfira o arquivo `inventory.repdoc` para o diretório de trabalho do segundo processo e disponibilize as mesmas fontes.

| Operação | Exemplo | Convenção |
|---|---|---|
| Acesso direto | `document.GetPage(1)` | Índice inicial 0 |
| Seleção com ordem e repetições | `using var pages = document.OpenPages([1, 0, 1]);` | Segunda, primeira e segunda páginas |
| Mapa | `document.Sections` | Destinos indexados, se existirem |
| PDF | `new PageRange(2, 4)` | Páginas 2 a 4, inclusive |
| Documento pequeno em memória | `RenderedReportFile.Load("inventory.repdoc")` | Carrega todas as páginas |

O número impresso pode reiniciar em uma seção. Use a posição física para selecionar uma folha. Descarte tanto a seleção como o pacote com `using`. Cada nova leitura de uma página volta a decodificá-la.

## 5. Exibir no Blazor

Configure os serviços, os recursos estáticos e o modo interativo seguindo o [guia do ReportViewer](ReportViewer). Este exemplo assume um arquivo confiável `inventory.repdoc` na raiz de conteúdo do servidor, fora de `wwwroot`. Crie os arquivos na mesma pasta, em um namespace compatível com o seu projeto.

**SecondCopy.razor**

```razor
@namespace Demo.Components
@using Reporting.Viewer.Blazor

<div class="reader">
    <ReportViewer PreparedReport="_package" Options="_options" />
</div>
```

**SecondCopy.razor.cs**

```csharp
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Hosting;
using Reporting.Layout;
using Reporting.Viewer.Blazor;

namespace Demo.Components;

public partial class SecondCopy : IDisposable
{
    [Inject] private IWebHostEnvironment Host { get; set; } = default!;

    private RepDocPageSource? _package;
    private readonly ReportViewerOptions _options = new()
    {
        InitialZoomMode = ReportViewerZoomMode.FitPage,
        ShowOutputPageSelector = true
    };

    protected override void OnInitialized()
    {
        var path = Path.Combine(Host.ContentRootPath, "inventory.repdoc");
        _package = RenderedReportFile.OpenPackage(path);
    }

    public void Dispose() => _package?.Dispose();
}
```

**SecondCopy.razor.css**

```css
.reader {
    height: 80vh;
    min-width: 0;
}
```

O host mantém o pacote aberto durante a vida do componente. Para trocar de arquivo, abra e valide o candidato antes de liberar o anterior. `Report` aceita um documento já materializado. `PreparedReport` recebe a fonte indexada e tem precedência quando ambos são fornecidos.

Para abrir um arquivo escolhido no navegador, use `RenderedReportFile.OpenUploadAsync` com o fluxo de `IBrowserFile.OpenReadStream` e um limite explícito. O [CanvasViewer completo](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/samples/Reporting.Samples.CanvasViewer/Components/PackingSlipViewer.razor.cs) mostra cancelamento, troca de arquivo, verificação da primeira página e descarte. O envio transfere o arquivo inteiro uma vez para armazenamento temporário privado no servidor. A navegação posterior descompacta páginas sob demanda.


## 6. Imprimir um intervalo com segurança

Na barra do Viewer, escolha **Página atual**, **Todas as páginas** ou **Intervalo de páginas**. Digite `5` ou `3-7`. O mesmo intervalo vale para exportar e imprimir. O seletor fica oculto em documentos de uma página, quando o host fixa `PrintOptions.PageRange` ou quando delega a impressão ao callback sem driver.

Para um serviço de impressão, use uma cópia imutável do arquivo e verifique a seleção antes de iniciar o trabalho. O método a seguir recebe o driver e as opções do host. Inclua-o em uma classe do seu serviço com referências ao pacote `Printing` ou ao adaptador escolhido.

```csharp
using Reporting.Layout;
using Reporting.Printing;

public static class ReceiptPrinter
{
    public static async Task<PrintResult> PrintSecondPageAsync(
        IReportPrinter printer,
        PrintOptions options,
        string path,
        CancellationToken token)
    {
        using var package = RenderedReportFile.OpenPackage(path, cancellationToken: token);
        if (package.PageCount < 2)
        {
            throw new InvalidDataException("The second page is missing.");
        }

        int[] indexes = [1];
        if (printer is not IPageReportPrinter && !package.CanMaterialize(1, 1))
        {
            throw new InvalidDataException("Page exceeds the output budget.");
        }

        package.Validate(indexes, token);
        return await printer.PrintPreparedAsync(
            package, options with { PageRange = null }, indexes, token);
    }
}
```

Confira `PrintResult.Succeeded` e registre falhas antes de decidir sobre uma nova tentativa. A faixa nas opções é removida porque o método já selecionou as páginas. Para imprimir tudo, use `package.Validate(cancellationToken: token)` e omita `indexes` no envio. Se o driver materializar o lote, verifique o tamanho do conjunto antes de despachar. A validação do arquivo não garante que o dispositivo concluirá o trabalho.

Veja os exemplos de [Windows Spooler](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/tools/quality/consumers/Printing.WindowsSpooler.cs), [ESC/POS em memória](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/tools/quality/consumers/Printing.EscPos.cs) e [configuração de impressoras](Impressao).

## 7. Testar um documento com 100 mil registros

Na raiz do repositório, escolha um nome de arquivo ainda disponível. O medidor recusa sobrescrita.

```console
dotnet run -c Release --project benchmarks/Reporting.Benchmarks -- --repdoc rich 100000 orders.repdoc
```

Abra `orders.repdoc` no CanvasViewer. Na [homologação local](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/docs/benchmarks.md#repdoc-v3), o arquivo tinha 2.273 páginas e ocupava 4,41 MiB. O conteúdo expandido ocupava cerca de 210 MiB. Fontes e ambiente podem influenciar a paginação.

- Vá à página 1.137 e confira o pedido 49.985. Em seguida, vá à última página.
- Abra as miniaturas. O painel carrega apenas a região próxima às páginas visíveis.
- Pesquise `Order 100000`. Uma busca global pode percorrer todas as páginas em lotes. É possível interrompê-la.
- Selecione `2272-2273` e confira duas páginas no PDF e na prévia de impressão. Para pacotes acima do orçamento de materialização, o CanvasViewer começa em **Página atual**.
- Para testar o mapa, gere o [contrato do exemplo 33](Rich-Text-saidas), navegue à segunda página e escolha `parties` para voltar à primeira. O relatório do medidor não contém seções.

A leitura da última página levou 18,26 ms na mediana de 20 aberturas locais com cache aquecido. O p95 das alocações foi 3,70 MiB. A medição exclui upload, desenho na tela e impressão. Não representa o pico de memória de todo o processo.

## 8. Configurar os limites

| Propriedade de `RepDocLimits` | Padrão | O que limita |
|---|---:|---|
| `MaxBytes` | 32 MiB | Arquivo ZIP completo |
| `MaxExpandedBytes` | 256 MiB | Soma das entradas descompactadas |
| `MaxPageBytes` | 8 MiB | Uma página descompactada |
| `MaxMetadataBytes` | 4 MiB | Manifesto, índice e mapa |
| `MaxPages` | 10.000 | Quantidade de páginas ou posições na seleção, incluindo repetições |
| `MaxMaterializedBytes` | 32 MiB | Carga integral em um `RenderedReport` |

`RenderedReportFile.Load(path, maxBytes)` ajusta somente a entrada física. Para personalizar limites independentes, passe `new RepDocLimits { MaxBytes = 8 * 1024 * 1024 }` como segundo argumento de `OpenPackage` ou `OpenUploadAsync`. No CanvasViewer, defina a variável de ambiente `CanvasViewer__MaxBytes=8388608` antes de iniciar o processo para restringir o upload a 8 MiB.

O [PDF incremental](PDF-incremental) pode exportar a seleção inteira mesmo quando ela excede `MaxMaterializedBytes`. Os demais limites continuam ativos. Exportadores e drivers convencionais materializam a seleção. O Viewer verifica seu orçamento. Em código próprio, use `CanMaterialize(inicio, quantidade)` antes de acionar esses caminhos. O método estima o tamanho do JSON das páginas, sem incluir bitmaps decodificados nem o arquivo final. `Materialize()` também contabiliza os metadados. Prefira intervalos menores se a seleção exceder a cota.

## 9. Integridade, armazenamento e diagnóstico

O pacote ZIP contém `manifest.json`, `index.json`, `sections.json` e uma entrada por folha, a partir de `pages/000000.json`. O manifesto e o índice permitem verificar os resumos SHA-256 do índice, do mapa e das páginas. Os resumos detectam inconsistências internas. O formato não autentica o emissor, não criptografa dados e não incorpora as fontes tipográficas.

- Restrinja o acesso ao arquivo, aos temporários e às ações de detalhamento. O conteúdo pode incluir valores originais e parâmetros além do texto exibido.
- Na gravação por caminho, a substituição ocorre após a conclusão. Se gravar em um fluxo e houver falha, descarte a saída parcial.
- Em `OpenPackage(stream)`, mantenha o fluxo do chamador aberto e sem reposicionamento enquanto houver leitores. Fluxos sem busca ou fora da posição inicial são copiados para um temporário. O último leitor libera o armazenamento que pertence ao pacote.
- A abertura confere os metadados. Cada página é verificada quando lida. `Validate()` percorre o documento inteiro e compara o mapa. `Validate(indexes)` verifica somente as páginas indicadas.

| Sintoma | Como investigar |
|---|---|
| O arquivo não abre | Confira a versão, as cotas e se o arquivo foi transferido por inteiro. O CanvasViewer preserva o documento anterior se a abertura falhar. |
| Uma página específica falha | Confira a cópia com `Validate()` antes de qualquer impressão. Recupere uma cópia íntegra da origem. |
| A leitura funciona, mas o PDF completo falha por tamanho | Use o seletor de páginas e exporte um intervalo menor. |
| O desenho difere em outra máquina | Confira se as mesmas famílias, pesos e estilos de fonte estão disponíveis. |

[Contrato técnico](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/docs/plano-documento-canvas.md) · [Aplicativo completo](https://github.com/afernandes/Omni.Report/tree/16874455c14b7cbb6d77757c47244a8393bc8ada/samples/Reporting.Samples.CanvasViewer) · [Testes de fidelidade](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/tests/Reporting.CodeFirst.Tests/RepDocFidelityTests.cs) · [ReportViewer](ReportViewer) · [Canvas](Canvas-e-documentos)
