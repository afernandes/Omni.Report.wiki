## Guardar uma segunda via e reabri-la no CanvasViewer

> Este tutorial acompanha a [P1.2, PR #358](https://github.com/afernandes/Omni.Report/pull/358) na [revisão documentada](https://github.com/afernandes/Omni.Report/tree/7e3a513ad9ca914cf35ab396504f4c9058deae64). Use o SDK .NET 10 e execute os comandos na raiz do repositório. A versão publicada 0.1.1 é anterior a estes recursos.

> **Atualização da P1.3** — O [texto formatado](Rich-Text-saidas) usa REPDOC v2 quando há linhas compostas. O leitor da P1.3 também abre os documentos v1 deste tutorial.

Use `.repdoc` quando precisar reproduzir uma venda ou uma nota exatamente com os dados da emissão. As páginas físicas já contêm os textos, as posições e as instruções gráficas. O leitor reproduz essas instruções sem chamar a rotina de desenho original, consultar o banco ou executar scripts.

| Objetivo | Formato |
|---|---|
| Alterar o layout ou consultar dados atualizados | [Definição .omnireport](Formato-nativo-e-CLI) ou código original do Canvas |
| Reabrir no [ReportViewer](ReportViewer), pesquisar, imprimir ou gerar outro PDF | `.repdoc` |
| Distribuir para leitura em um aplicativo de PDF | `.pdf` |

## Executar o exemplo

Na raiz do repositório, execute o comando abaixo e acesse o endereço exibido no terminal.

```console
dotnet run --project samples/Reporting.Samples.CanvasViewer
```

A interface acompanha a cultura do navegador em inglês e pt-BR. Para usar português explicitamente, acrescente `?culture=pt-BR&ui-culture=pt-BR` ao endereço inicial.

## Testar a reabertura em outro processo

1. Escolha **Gerar exemplo**. O Canvas desenha as notas PS-1042 e PS-1043 em duas páginas A5.
2. Clique em **Salvar .repdoc** e guarde o arquivo `report.repdoc`. Use também **PDF** para obter uma referência.
3. Encerre a aplicação, inicie-a novamente e escolha **Abrir .repdoc**. Selecione o arquivo salvo.
4. Procure `West` pela lupa ou use [Páginas](https://github.com/afernandes/Omni.Report/blob/7e3a513ad9ca914cf35ab396504f4c9058deae64/docs/miniaturas-reportviewer.md) para conferir a segunda nota.
5. Clique em **PDF** para baixar as duas páginas. **Imprimir** envia o documento ao fluxo de impressão do navegador. O destino pode ser uma impressora ou a opção de salvar em PDF oferecida pelo sistema.
6. Para testar outro formato de papel, abra o [comprovante de referência da versão 1](https://github.com/afernandes/Omni.Report/blob/7e3a513ad9ca914cf35ab396504f4c9058deae64/tests/Fixtures/Document/receipt-v1.repdoc). Ele contém uma operação gráfica em papel contínuo. A altura é calculada a partir do conteúdo.

O atributo `data-generation-count` do elemento `.canvas-host` mostra quantas vezes a fábrica do exemplo foi chamada nessa instância. Na etapa 3 começa em zero e continua assim após abrir, pesquisar, imprimir e exportar.

![Segunda página do arquivo reaberto no CanvasViewer](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/viewer-358/reabertura.png)

## Como integrar a abertura no Blazor

- [PackingSlipReport.cs](https://github.com/afernandes/Omni.Report/blob/7e3a513ad9ca914cf35ab396504f4c9058deae64/samples\Reporting.Samples.CanvasViewer/PackingSlipReport.cs) é chamado exclusivamente pelo botão de geração. Ele usa `DrawPage`, `page.Context` e `ToRenderedReport`.
- [PackingSlipViewer.razor.cs](https://github.com/afernandes/Omni.Report/blob/7e3a513ad9ca914cf35ab396504f4c9058deae64/samples\Reporting.Samples.CanvasViewer/Components/PackingSlipViewer.razor.cs) recebe o arquivo selecionado via `InputFile` e abre o conteúdo com `RenderedReportFile.Load`. O documento só substitui o anterior depois da validação. A aplicação não grava o arquivo recebido no disco do servidor.
- [PackingSlipViewer.razor](https://github.com/afernandes/Omni.Report/blob/7e3a513ad9ca914cf35ab396504f4c9058deae64/samples\Reporting.Samples.CanvasViewer/Components/PackingSlipViewer.razor) passa o mesmo `RenderedReport` ao Viewer para visualização, impressão e PDF. A renderização das páginas usa as instruções gravadas. Não exige o código da nota, consultas de dados ou scripts.
- **Salvar .repdoc** serializa o documento atual com `RenderedReportFile.Save`. Para editar o modelo ou consultar dados atualizados é preciso usar a definição original do relatório.

## Tamanho, cancelamento e memória

O limite padrão é de 32 MiB (33.554.432 bytes). Para definir um limite de 8 MiB no host, adicione esta configuração a `appsettings.json` ou use a variável de ambiente `CanvasViewer__MaxBytes`.

```json
{
  "CanvasViewer": {
    "MaxBytes": 8388608
  }
}
```

O formato v1 é carregado integralmente em memória. O limite de bytes restringe o arquivo de entrada. A memória de processamento inclui os buffers, as páginas e os recursos gráficos. A exibição sob demanda não torna a leitura incremental. **Cancelar** interrompe o envio ou descarta o resultado de uma leitura síncrona já iniciada. Arquivos inválidos, vazios, acima do limite ou de versão incompatível mantêm o relatório anterior.

## Gravar e reabrir em dois programas C#

Para experimentar sem a interface, use dois projetos de console .NET 10 com importações implícitas. Referencie [Reporting.Document](https://github.com/afernandes/Omni.Report/blob/7e3a513ad9ca914cf35ab396504f4c9058deae64/src/Reporting.Document/Reporting.Document.csproj) no primeiro e [Reporting.Output.Pdf](https://github.com/afernandes/Omni.Report/blob/7e3a513ad9ca914cf35ab396504f4c9058deae64/src/Output/Reporting.Output.Pdf/Reporting.Output.Pdf.csproj) no segundo. Ambos devem usar a mesma revisão do código. Veja a [matriz de pacotes](Matriz-de-pacotes-NuGet) para outras combinações.

### Programa de emissão

Use este `Program.cs` para gravar duas páginas A4. Se já tem um gravador preenchido, basta salvar o resultado de `ToRenderedReport`.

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

### Programa de segunda via

Copie apenas `inventory.repdoc` para o diretório de execução do segundo programa. Execute o seguinte `Program.cs` e confira se o console mostra `2` e se o PDF tem um título por página.

```csharp
using Reporting.Layout;
using Reporting.Output;
using Reporting.Output.Pdf;

var report = RenderedReportFile.Load("inventory.repdoc");
new SkiaPdfExporter().ExportToFile(report, "inventory.pdf");
Console.WriteLine(report.PageCount);
```

Para exibir o mesmo objeto em um componente Blazor, passe `report` para `<ReportViewer Report="@report" />`. O [guia do ReportViewer](ReportViewer) mostra o registro dos serviços e os recursos de interface. Para enviar a uma impressora do Windows, siga o [exemplo com driver](Canvas-e-documentos) e confira a [ordem de seleção da impressão](Impressao).

## Cuidados com a segunda via

O formato v1 usa JSON UTF-8. Guarde o arquivo como um documento que contém os dados impressos. Controle o acesso e verifique a origem. O formato não inclui assinatura, criptografia ou fontes incorporadas. Mantenha as mesmas fontes no destino para reduzir diferenças de reprodução.

[Contrato do formato](https://github.com/afernandes/Omni.Report/blob/7e3a513ad9ca914cf35ab396504f4c9058deae64/docs/plano-documento-canvas.md) · [Aplicativo completo](https://github.com/afernandes/Omni.Report/tree/7e3a513ad9ca914cf35ab396504f4c9058deae64/samples\Reporting.Samples.CanvasViewer) · [Testes de impressão e PDF](https://github.com/afernandes/Omni.Report/blob/7e3a513ad9ca914cf35ab396504f4c9058deae64/tests/Blazor/Reporting.Viewer.Blazor.Tests/CanvasViewerTests.cs)
