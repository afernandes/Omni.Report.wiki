**OmniReport** é um motor de relatórios para .NET 10. Com ele, você pode criar relatórios em C#, desenhá-los no navegador ou controlar o desenho de cada página. O mesmo relatório pode alimentar o visualizador, os exportadores e os drivers de impressão compatíveis.

![Designer visual do OmniReport](https://raw.githubusercontent.com/afernandes/Omni.Report/main/assets/designer-light.png)

## Por onde começar

| Você quer… | Abra |
| --- | --- |
| Gerar um PDF ou rodar as amostras | [Primeiros passos](Primeiros-passos) |
| Gerar XLSX por página, agrupar vendas ou exportar 100 mil registros | [Tutorial de Excel](Exportacao-Excel) |
| Ler grupos ordenados e APIs paginadas sob demanda | [Paginação incremental](Paginacao-incremental) · [Paginação REST](Servicos-HTTP#paginação-rest-com-json) |
| Exportar documentos grandes e controlar o download | [PDF incremental e entrega por fluxo](PDF-incremental) |
| Investigar recortes e reduzir fotos no PDF | [Diagnósticos e qualidade de imagens](Diagnosticos-de-conteineres-e-imagens-no-PDF) |
| Escolher as bibliotecas para o seu aplicativo | [Instalação](Instalacao-e-pacotes) · [Matriz NuGet por cenário](Matriz-de-pacotes-NuGet) |
| Desenhar um comprovante, guardar a segunda via e imprimir | [Canvas e documentos](Canvas-e-documentos) |
| Reabrir, pesquisar, imprimir ou exportar uma segunda via | [REPDOC v4, da emissão à segunda via](Documento-repdoc) e [ReportViewer](ReportViewer) |
| Entender o que cada módulo traz para a aplicação | [Arquitetura modular](Arquitetura) |
| Montar listas, matrizes, etiquetas, comprovantes e faturas | [Assistentes de criação de relatórios](Assistentes-de-relatorios) |
| Adicionar modelos da aplicação e geradores C# à galeria | [Modelos e assistentes personalizados](Modelos-personalizados) |
| Organizar o Designer ou editar pelo celular | [Espaço de trabalho](Designer-espaco-de-trabalho) e [Designer móvel](Designer-movel) |
| Formatar valores, paginar contratos e abrir recibos pelo Tablix | [Rich Text](Rich-Text) · [Designer](Rich-Text-no-Designer) · [Code First e Canvas](Rich-Text-em-CSharp) |
| Escolher fontes, registrar TTF ou OTF e conferir o PDF | [Fontes e tipografia](Fontes-e-tipografia) |
| Destacar valores, criar regras e reutilizar estilos por empresa | [Estilos e formatação condicional](Estilos-e-formatacao-condicional) · PR #366 |
| Configurar cores, gradientes e temas por empresa | [Cores e preenchimentos](Cores-e-preenchimentos) |
| Aplicar timbre, rascunho e aviso final conforme a página | [Marca-d’água por página](Marca-dagua) |
| Girar rótulos e códigos por registro em etiquetas | [Rotação de texto · Exemplo 36](Rotacao-de-texto) |
| Girar componentes com o mouse e o teclado ou habilitar o giro em uma extensão | [Giro no Designer](Giro-no-Designer) |
| Girar imagens e validar a leitura de barras e QR Codes | [Imagens e códigos · Exemplo 36C](Rotacao-de-imagens-e-codigos) |
| Gerar Data Matrix, GS1-128, GS1 DataMatrix e Digital Link | [Códigos de barras](Codigos-de-barras) · [Etiquetas 37–39](Etiquetas-GS1) |
| Agrupar controles, editar os filhos e girar uma etiqueta inteira | [Contêineres aninhados · Exemplo 36D](Agrupamento-e-rotacao-de-conteineres) |
| Desenhar um relatório e exibi-lo no Blazor | [Designer visual](Designer-visual) e [ReportViewer](ReportViewer) |
| Configurar parâmetros, listas em cascata e valores fixos do aplicativo | [Parâmetros de relatório](Parametros-de-relatorio) |
| Testar uma expressão por registro ou expor funções C# ao Designer | [Expressões e formatação](Expressoes-e-formatacao) |
| Traduzir o Viewer e o Designer ou acrescentar um idioma | [Localização e idiomas](Localizacao) |
| Editar células, mesclar linhas e montar uma matriz por loja | [Tutorial do editor visual do Tablix](Editor-visual-do-Tablix) |
| Integrar fontes no Designer e no Code First | [Catálogo e JSON](Catalogo-e-JSON), [CSV](Importar-CSV), [XML e NF-e](Importar-XML-e-NFe), [HTTP](Servicos-HTTP) e [provedor próprio](Provedor-de-dados-personalizado) |
| Conectar dados, agrupar registros ou criar uma matriz | [Fontes de dados](Fontes-de-dados) e [Tablix e paginação](Tablix-e-paginacao) |
| Configurar uma matriz consolidada ou por loja e conferir as saídas em PDF e XLSX | [Guia prático do PR #316](Matrizes-consolidadas-e-por-mestre) |
| Salvar no Designer, reabrir no Code First ou trabalhar com Git | [Formato nativo e CLI](Formato-nativo-e-CLI) |
| Exportar, imprimir ou migrar de SSRS | [Exportação](Exportacao), [Impressão](Impressao) e [Formatos e RDL](Formatos-e-RDL) |
| Entender a organização do código e contribuir | [Arquitetura](Arquitetura) e [Desenvolvimento e contribuição](Desenvolvimento-e-contribuicao) |

Para navegar pelos casos prontos, abra a [Galeria e exemplos](Galeria-e-exemplos). Se algo falhar no build, na visualização ou na saída, consulte [Diagnóstico e operação](Diagnostico-e-operacao).

[Repositório](https://github.com/afernandes/Omni.Report) · [Releases](https://github.com/afernandes/Omni.Report/releases) · [Licença MIT](https://github.com/afernandes/Omni.Report/blob/main/LICENSE)

## Propriedades e componentes personalizados

- [Edição direta de texto e editores de componentes](Editores-de-componentes)
- [Grade de propriedades e editores personalizados](PropertyGrid-e-editores)
- [Selo de vencimento no Designer e no Code First](Selo-de-vencimento)
- [Criar uma biblioteca com o template do Visual Studio ou dotnet new](Template-de-biblioteca-de-componentes)
- [Personalizar ícones SVG nos dois templates](Icones-SVG-de-componentes)
- [Tutorial de criação de componentes de relatório](Criar-componentes-de-relatorio)
