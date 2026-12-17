## Escolha o destino

| Destino | Integração |
| --- | --- |
| Impressora do usuário no navegador | O Viewer gera um PDF e abre o diálogo de impressão quando não há driver nem callback configurado |
| Impressora Windows | `WindowsSpoolerPrinter` usa `PrintDocument` e GDI na máquina do host |
| Impressora térmica | `EscPosPrinter` gera comandos a partir das páginas renderizadas e pode usar transporte TCP, serial ou stream |
| Android | `AndroidPrintFrameworkPrinter` usa a infraestrutura de impressão do dispositivo no TFM Android |

O navegador controla o diálogo e a escolha da impressora local do usuário. Para o spooler ou ESC/POS, confirme em qual máquina o código roda, onde a impressora está instalada e quais permissões o processo possui.

## Do Viewer para a impressora

O Viewer usa primeiro seu parâmetro `Printer`, depois um `IReportPrinter` registrado em DI. Na ausência dos dois, chama `OnPrintRequestedWithoutDriver` se configurado. Caso contrário, abre o diálogo no navegador com o [PDF transferido por fluxo](PDF-incremental). Para limitar o trabalho, configure `PrintOptions.PageRange`, com numeração a partir de 1. `DocumentName` identifica o documento.

`IPageReportPrinter` permite aos drivers compatíveis ler páginas sob demanda de um documento preparado. ESC/POS e Windows Spooler têm essa integração. No Designer, a impressão por navegador usa `AddOmniReportDesignerPrinting()`, com integração nativa opcional conforme o host.

Para imprimir com uma fonte privada no Windows, configure o catálogo no processo de impressão e confira as variantes aceitas pelo GDI+. Veja [fontes e tipografia](Fontes-e-tipografia).

## Valide antes de usar em produção

- Para ESC/POS, teste as larguras de 58 ou 80 mm, densidade, corte e o transporte do modelo. Um `StreamEscPosTransport` permite inspecionar os bytes sem enviar à impressora.
- Para Windows, teste o papel, margens, bandeja e cópias em um driver conhecido. Uma impressora virtual ajuda a comparar a saída e não substitui a validação do hardware.
- Para Android, compile o driver real com a workload `android` e `OMNIREPORT_BUILD_ANDROID=true`. A compilação portátil contém apenas a implementação de compatibilidade, que não imprime.

[Guia dos drivers](https://github.com/afernandes/Omni.Report/blob/main/docs/printing.md) · [Impressão pelo Designer](https://github.com/afernandes/Omni.Report/blob/main/docs/printing-from-designer.md) · [Amostra Windows](https://github.com/afernandes/Omni.Report/tree/main/samples/Reporting.Samples.WindowsPrinting)
