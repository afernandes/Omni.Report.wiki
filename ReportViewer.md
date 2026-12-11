## Exiba um documento

O `ReportViewer` é uma biblioteca Razor para páginas, zoom, navegação por seções, exportação e impressão. Registre `AddOmniReportViewer()` e siga o `App.razor` da amostra para carregar CSS do aplicativo, recursos Blazor e `reporting-viewer.js`.

```razor
@using Reporting.Viewer.Blazor

<ReportViewer Report="@relatorioRenderizado" />
```

Para um documento preparado, use `<ReportViewer PreparedReport="@documento" />`. Se ambas as propriedades forem preenchidas, a versão preparada tem prioridade. O componente que preparou o documento deve mantê-lo vivo até o Viewer encerrar seu uso e descartá-lo em seguida. Quando trocar de relatório, cancele a preparação que ficou obsoleta.

## Valores do leitor e do aplicativo

Para solicitar valores antes da preparação, use `ReportViewerSource`. Confira [como definir valores iniciais, fixar a empresa e resolver listas em cascata](Parametros-de-relatorio).

## Páginas, seções e cache

O Viewer cria a imagem da primeira página, renderiza as demais durante a navegação e mantém um cache de até três PNGs por instância. Alterar a resolução invalida esse cache. Marcadores e rótulos de mapa formam as seções quando o documento tem esse índice. No caso **Dispatch register**, a página demonstra 100 páginas em dez seções.

## Configuração

| Opção | Efeito |
| --- | --- |
| `RenderDpi` | Densidade das imagens. Padrão de 96 dpi |
| `InitialZoomPercent` e `ZoomPresets` | Zoom inicial e passos do seletor |
| `ShowToolbar` e `ShowPageSelector` | Controles exibidos na interface |
| `ShowExport` e `ShowPrint` | Botões disponíveis conforme a configuração |
| `OnExported` | Integração do aplicativo com a exportação concluída |
| `Printer`, `PrintOptions` e `OnPrintRequestedWithoutDriver` | Seleção de driver, opções e fluxo alternativo de impressão |

PDF e XLSX usam a seleção materializada. O botão de exportação XLSX depende do exportador registrado pelo host. Para impressão, veja a precedência entre driver, callback e diálogo em [Impressão](Impressao).

![Viewer de exemplo com navegação por seções](https://raw.githubusercontent.com/afernandes/Omni.Report/main/docs/evidencias/revisao-reportviewer/review-viewer-desktop.png)

[Componente de amostra e ciclo de vida](https://github.com/afernandes/Omni.Report/blob/main/samples/Reporting.Samples.BlazorServer/Components/Pages/DispatchRegisterPage.razor.cs) · [Opções no código](https://github.com/afernandes/Omni.Report/blob/main/src/Blazor/Reporting.Viewer.Blazor/ReportViewerOptions.cs)

Para exibir os controles em outro idioma ou personalizar uma tradução do aplicativo, consulte [Localização e idiomas](Localizacao).
