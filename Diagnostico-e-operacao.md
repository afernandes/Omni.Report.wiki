## Do sintoma à primeira verificação

| Sintoma | Inspecione primeiro |
| --- | --- |
| `NETSDK1147` na solução Windows | Confirme o SDK selecionado por `global.json` e a workload `maui-windows`. O CI a instala antes de restaurar |
| `NETSDK1150` na amostra MAUI Android | A compilação opcional da amostra pode encontrar a referência ao executável CodeFirst com outro modo de implantação. Reproduza na versão usada e diferencie este build do job do driver Android |
| `FONT001`, `FONT002` ou texto com largura diferente | [Verifique as famílias e variantes disponíveis](Fontes-e-tipografia) no Designer e no processo de saída. |
| `COLOR001` | [Confira o contraste do texto e do fundo](Cores-e-preenchimentos) e valide a prévia com dados reais. |
| Designer sem estilos ou ações | Verifique `MapStaticAssets()`, interatividade, ordem do CSS e respostas dos assets `_content/Reporting.Designer.Blazor/...` |
| Viewer vazio ou sessão encerrada | Confirme as páginas disponíveis, o ciclo de vida do `PreparedReport` e o stream temporário |
| Campo vazio ou coluna ausente | Confira nome da fonte registrada, alias do campo, tipo e valores devolvidos pelo provedor |
| Tablix sem a paginação esperada | Revise `ORL025`, `ORL026`, mesclagens, repetição de cabeçalho e escopo de agrupamento |
| Valores diferentes entre PDF e XLSX | Compare tipo do valor, cultura, máscara, precisão e metadados de fórmula |
| Impressão com tamanho errado | Compare página do relatório, área imprimível, DPI e escala do driver |
| Integração SQL ignorada em testes | Confira Docker Linux e as variáveis do workflow de bancos |

## Operação e volume

Escolha `RenderedReport` ou `PreparedReport` conforme volume e forma de acesso. Configure os limites públicos de paginação e rasterização. Controle também concorrência, espaço temporário, fontes instaladas e cancelamento no host. Meça tempo até a primeira página, tempo total, trabalho de GC e volume de saída com um conjunto representativo. Bytes alocados por operação e pico de memória retida são medidas diferentes.

Para investigar, registre a versão dos pacotes e do SDK, o sistema, o backend, o formato, a cultura e o conjunto mínimo de dados que reproduz o problema. Retire credenciais e dados pessoais de arquivos, logs e anexos.

[Benchmarks](https://github.com/afernandes/Omni.Report/blob/main/docs/benchmarks.md) · [Workflow de CI](https://github.com/afernandes/Omni.Report/blob/main/.github/workflows/ci.yml) · [Abrir uma issue](https://github.com/afernandes/Omni.Report/issues/new)
