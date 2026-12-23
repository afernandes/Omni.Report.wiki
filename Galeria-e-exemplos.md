## Casos para explorar

Em `/designer`, use **23 · Sales by store** para acompanhar os [assistentes de criação](Assistentes-de-relatorios) e os [pedidos personalizados](Modelos-personalizados). Use **100k · Amostragem** para comparar uma fonte com 100 mil registros e outra vazia.

| Caso | O que observar |
| --- | --- |
| 01 · Vendas por cliente | Bandas de grupo, valores formatados e totalização |
| 04 · Cupom NFC-e | Papel térmico de 80 mm, conteúdo visual e saída ESC/POS. É uma amostra de layout |
| 06–09 · Fontes externas | JSON, XML, serviço web e sistema de arquivos |
| 11 · ADO.NET SQLite | Relatório alimentado por consulta a um banco |
| 12 · Dashboard | Gráficos e medidores KPI |
| 13 · Tabela de produtos | Tablix com colunas e campos |
| 14 · Mapa de filiais | Camadas vetoriais e marcadores |
| 20 · Sales matrix | Medidas lado a lado, agrupamento de colunas e subtotais |
| 21 · Order schedule | Linhas de modelo, mesclagem e continuação entre páginas |
| 22 · Dispatch register | Viewer com 100 páginas preparadas e dez seções |
| 23 · Sales by store (PR #316) | Relação entre lojas e vendas, loja sem registros e total geral no rodapé |
| 24 · Consolidated sales matrix / Sales matrix by store (PR #316) | Matrizes de 6 e 19 páginas. [Rotas e arquivos de saída](Matrizes-consolidadas-e-por-mestre) |
| [32 · Rich receipt](Rich-Text) | Recibo com formatação condicional em Code First e Canvas |
| [33 · Rich contract](Rich-Text) | Contrato com parágrafos e navegação interna |
| [34 · Rich Tablix](Rich-Text) | Recibos com navegação por linha |
| [35 · Contas a receber](Estilos-e-formatacao-condicional) | Temas, herança e regras por registro · PR #366 |
| [36 · Etiquetas rotacionadas](Rotacao-de-texto) | Ângulo por registro, código vertical e hiperlink · PR #368 |
| [36B · Texto formatado girado](Rotacao-de-texto#texto-formatado) | Seleção, busca e links por trecho |
| [36C · Imagens e códigos girados](Rotacao-de-imagens-e-codigos) | Logo, Code 128 e QR Code nas quatro orientações |
| [36D · Etiquetas agrupadas](Agrupamento-e-rotacao-de-conteineres) | Dois níveis de rotação, Code 128, QR Code e reimpressão pelo CanvasViewer |
| [37 · Logística](Etiquetas-GS1) | SSCC em GS1-128, uma etiqueta por volume |
| [38 · Rastreabilidade](Etiquetas-GS1) | GTIN, lote, série e datas em GS1 DataMatrix |
| [39 · Varejo](Etiquetas-GS1) | EAN-13 e [QR Code Digital Link](GS1-Digital-Link) com o mesmo GTIN |

[Rode as amostras](Primeiros-passos) para gerar os arquivos localmente. Na aplicação Blazor, abra `/designer` para editar e `/samples-repx` para ver definições prontas. O caso 22 está na rota `/report/dispatch-register`.

## Imagens de saídas reais

| Dashboard | Tablix |
| --- | --- |
| ![Gráficos e indicadores de dashboard](https://raw.githubusercontent.com/afernandes/Omni.Report/main/assets/sample-dashboard.png) | ![Tabela bandada com cabeçalhos e dados](https://raw.githubusercontent.com/afernandes/Omni.Report/main/assets/sample-tablix.png) |
| ![Mapa vetorial de filiais](https://raw.githubusercontent.com/afernandes/Omni.Report/main/assets/sample-map.png) | ![Cupom NFC-e em formato térmico de exemplo](https://raw.githubusercontent.com/afernandes/Omni.Report/main/assets/sample-nfce.png) |

## Outros projetos de amostra

- `Reporting.Samples.DatabaseReport` para integração SQL e paginação.
- `Reporting.Samples.RdlImport` para testar uma definição de SSRS.
- `Reporting.Samples.WindowsPrinting` para uso do spooler em Windows.
- `Reporting.Samples.MauiHybrid` para integração em uma aplicação híbrida.

[Código das amostras](https://github.com/afernandes/Omni.Report/tree/main/samples) · [Arquivos de demonstração versionados](https://github.com/afernandes/Omni.Report/tree/main/out-novos)

## Propriedades e componentes personalizados

- [Grade de propriedades e editores personalizados](PropertyGrid-e-editores)
- [Selo de vencimento no Designer e no Code First](Selo-de-vencimento)
- [Tutorial de criação de componentes de relatório](Criar-componentes-de-relatorio)
