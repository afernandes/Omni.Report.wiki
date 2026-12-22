## REPDOC v4 — salvar e reabrir um relatório paginado

Para reproduzir etiquetas com grupos rotacionados na versão da `main` com o formato v4, consulte [Reabrir o documento preparado](Agrupamento-e-rotacao-de-conteineres#reabrir-o-documento-preparado).

> Guia do [PR #376](https://github.com/afernandes/Omni.Report/pull/376) para .NET 10, na [revisão documentada](https://github.com/afernandes/Omni.Report/tree/41899a45fd41809e3d164f2dac2537285134d6c2). Use essa revisão do código ou pacotes gerados localmente a partir dela. A versão 0.2.0 foi validada localmente e não foi publicada nesta entrega.

Imagine um PDV que precisa reimprimir amanhã a nota emitida hoje. Grave um `.repdoc` na emissão. Outro processo poderá pesquisar a nota, imprimir uma segunda via ou exportar páginas para PDF sem consultar os dados nem executar novamente o desenho.

| O que você quer guardar | Formato |
|---|---|
| Bandas, expressões e vínculos para editar o modelo ou calcular novos valores | [Definição .omnireport](Formato-nativo-e-CLI) |
| Páginas prontas, trechos formatados, imagens e destinos de navegação | **.repdoc** |
| Arquivo para entregar a quem usa um leitor de PDF | PDF |

**Compatibilidade.** O leitor e o gravador usam exclusivamente a versão 4. Arquivos v1, v2 e v3 são rejeitados. Se precisar de uma nova cópia, gere-a a partir da definição e dos dados originais ou da rotina do Canvas. Trocar a extensão do arquivo não converte o conteúdo.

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
6. Para experimentar papel contínuo, baixe o [comprovante v4](https://github.com/afernandes/Omni.Report/blob/41899a45fd41809e3d164f2dac2537285134d6c2/tests/Fixtures/Document/receipt-v4.repdoc) pelo botão de download do GitHub e abra-o no aplicativo. A altura é calculada a partir do conteúdo.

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

Para abrir um arquivo escolhido no navegador, use `RenderedReportFile.OpenUploadAsync` com o fluxo de `IBrowserFile.OpenReadStream` e um limite explícito. O [CanvasViewer completo](https://github.com/afernandes/Omni.Report/blob/41899a45fd41809e3d164f2dac2537285134d6c2/samples/Reporting.Samples.CanvasViewer/Components/PackingSlipViewer.razor.cs) mostra cancelamento, troca de arquivo, verificação da primeira página e descarte. O envio transfere o arquivo inteiro uma vez para armazenamento temporário privado no servidor. A navegação posterior descompacta páginas sob demanda.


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

Veja os exemplos de [Windows Spooler](https://github.com/afernandes/Omni.Report/blob/41899a45fd41809e3d164f2dac2537285134d6c2/tools/quality/consumers/Printing.WindowsSpooler.cs), [ESC/POS em memória](https://github.com/afernandes/Omni.Report/blob/41899a45fd41809e3d164f2dac2537285134d6c2/tools/quality/consumers/Printing.EscPos.cs) e [configuração de impressoras](Impressao).

## 7. Validar etiquetas e pedidos em grande volume

Na raiz da revisão indicada no início deste guia, escolha nomes de arquivos novos e execute os comandos em Release. Cada comando gera o documento e mede a gravação, a abertura e a leitura aleatória.

```powershell
$project = "benchmarks/Reporting.Benchmarks"
dotnet build $project -c Release
$dll = "$project/bin/Release/net10.0/Reporting.Benchmarks.dll"
dotnet $dll --repdoc labels 1000 labels.repdoc
dotnet $dll --repdoc sales 10000 sales.repdoc
dotnet $dll --repdoc sales-rich 10000 sales-rich.repdoc
dotnet $dll --pdf-pages indexed labels.repdoc labels-end.pdf 999-1000
```

1. Abra `labels.repdoc` no CanvasViewer. Vá à página 1.000, abra as miniaturas e procure `Shelf-4000`.
2. Exporte o intervalo `999-1000`. O resultado tem oito etiquetas com identificadores de 3993 a 4000. Cada etiqueta contém um Code 128 e um QR Code. O intervalo seleciona folhas completas.
3. Salve o documento novamente e reabra a cópia. **Salvar .repdoc** conserva as 1.000 páginas.
4. Abra `sales.repdoc` e `sales-rich.repdoc` separadamente. Confira a primeira loja, o subtotal de 553,37 e a busca por `Order 10000`. A versão formatada destaca o número do pedido e o valor. Ambas têm 400 páginas.

| Carga local | Arquivo em bytes | Abertura mediana | Leitura aleatória mediana |
|---|---:|---:|---:|
| 4.000 etiquetas | 5.350.074 | 8,83 ms | 1,19 ms |
| 10.000 pedidos | 470.651 | 3,40 ms | 1,29 ms |
| 10.000 pedidos com Rich Text | 709.194 | 2,73 ms | 4,42 ms |

A abertura mede o acesso ao pacote local. Upload, desenho e impressão têm custos próprios. A validação dos PDFs conferiu os 8.000 símbolos, rotações, pedidos e subtotais. Consulte a [metodologia e os comandos de conferência](https://github.com/afernandes/Omni.Report/blob/41899a45fd41809e3d164f2dac2537285134d6c2/docs/plano-documento-canvas.md#cargas-realistas-da-p21d5).

### Testar um documento com 100 mil registros

Para exercitar a pesquisa em mais páginas, execute `dotnet $dll --repdoc rich 100000 orders.repdoc` no mesmo terminal. A medição local do v4 produziu 2.273 páginas em 4.638.484 bytes, com 220.291.429 bytes expandidos. O tamanho e a paginação podem mudar com as fontes e o ambiente.

- Abra `orders.repdoc`, procure `Order 100000` e confira a última página. A pesquisa global pode percorrer todas as páginas e admite cancelamento.
- Abra as miniaturas e escolha outra página. O Viewer carrega a região próxima às miniaturas visíveis.
- Selecione as duas últimas páginas e confira o PDF. A impressão convencional pode exigir uma seleção menor que o PDF incremental.
- Para testar o mapa de seções, use o [contrato do exemplo 33](Rich-Text-saidas). Na segunda página, escolha `parties` para voltar à primeira.

### Por que a etiqueta ocupa menos espaço

O gravador agrupa retângulos consecutivos compatíveis em lotes. O leitor reconstrói os módulos vetoriais na ordem original, preservando a geometria e os recortes. Essa otimização é automática no Designer, Code First e Canvas. Ela também funciona quando cada código tem um identificador diferente.

## 8. Configurar os limites

| Propriedade de `RepDocLimits` | Padrão | O que limita |
|---|---:|---|
| `MaxBytes` | 32 MiB | Arquivo ZIP completo |
| `MaxExpandedBytes` | 256 MiB | Soma das entradas descompactadas |
| `MaxPageBytes` | 8 MiB | Uma página descompactada |
| `MaxMetadataBytes` | 4 MiB | Manifesto, índice e mapa |
| `MaxPages` | 10.000 | Quantidade de páginas ou posições na seleção, incluindo repetições |
| `MaxMaterializedBytes` | 32 MiB | Dados expandidos e reserva lógica de reconstrução |
| `MaxRectanglesPerBatch` | 4.096 | Retângulos por lote, incluindo o primeiro |
| `MaxPrimitivesPerPage` | 65.536 | Operações por página após a expansão |
| `MaxPageCacheBytes` | 1 MiB | Orçamento lógico por leitor de seleção. Zero desativa a reutilização |

`RenderedReportFile.Load(path, maxBytes)` ajusta somente a entrada física. Para personalizar limites independentes, passe `new RepDocLimits { MaxBytes = 8 * 1024 * 1024 }` como segundo argumento de `OpenPackage` ou `OpenUploadAsync`. No CanvasViewer, defina a variável de ambiente `CanvasViewer__MaxBytes=8388608` antes de iniciar o processo para restringir o upload a 8 MiB.

O [PDF incremental](PDF-incremental) pode exportar a seleção inteira mesmo quando ela excede `MaxMaterializedBytes`. Os demais limites continuam ativos. Exportadores e drivers convencionais materializam a seleção. O Viewer verifica seu orçamento. Em código próprio, use `CanMaterialize(inicio, quantidade)` antes de acionar esses caminhos. O método considera as páginas expandidas, os recursos de marca-d’água compartilhados e uma reserva de 256 bytes por retângulo adicional. Esse orçamento não mede o heap nem inclui os bitmaps decodificados ou o PDF final. `Materialize()` também contabiliza os metadados. Prefira intervalos menores se a seleção exceder a cota.

### Exportar sem materializar todas as páginas

```csharp
using Reporting.Layout;
using Reporting.Output;
using Reporting.Output.Pdf;

var limits = new RepDocLimits { MaxPageCacheBytes = 1024 * 1024 };
using var package = RenderedReportFile.OpenPackage("labels.repdoc", limits);
using var output = new FileStream("dispatch.pdf", FileMode.CreateNew, FileAccess.Write);
IReportExporter exporter = new SkiaPdfExporter();
await exporter.ExportAsync(package, output, new PageRange(999, 1000));
```

A primeira passagem verifica a seleção e reúne fontes e destinos. A segunda desenha o PDF. O cache permite reutilizar conteúdo igual depois da verificação de cada entrada, mesmo que o número da página mude. Seleções de até oito páginas podem reter até oito conteúdos dentro do orçamento. Seleções maiores retêm o último conteúdo elegível. Uma carga com páginas únicas pode não obter nenhum acerto. Para ajustar o orçamento, consulte as [medições do PDF indexado](https://github.com/afernandes/Omni.Report/blob/41899a45fd41809e3d164f2dac2537285134d6c2/docs/plano-documento-canvas.md#pdf-indexado-na-p21d4).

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

[Contrato técnico](https://github.com/afernandes/Omni.Report/blob/41899a45fd41809e3d164f2dac2537285134d6c2/docs/plano-documento-canvas.md) · [Aplicativo completo](https://github.com/afernandes/Omni.Report/tree/41899a45fd41809e3d164f2dac2537285134d6c2/samples/Reporting.Samples.CanvasViewer) · [Testes de fidelidade](https://github.com/afernandes/Omni.Report/blob/41899a45fd41809e3d164f2dac2537285134d6c2/tests/Reporting.CodeFirst.Tests/RepDocFidelityTests.cs) · [ReportViewer](ReportViewer) · [Canvas](Canvas-e-documentos)
