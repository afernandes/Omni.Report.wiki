## Criar e salvar um relatório

Veja como [girar uma seleção com o mouse ou o teclado](Giro-no-Designer).

Para mover ou girar vários controles como uma unidade, veja [como agrupar, entrar e editar os filhos](Agrupamento-e-rotacao-de-conteineres#agrupar-no-designer).

Recursos da [main após o PR #333](https://github.com/afernandes/Omni.Report/tree/8d0c4e9e697101120674e82a1f61e8be8cc70716). A versão 0.1.1 é anterior a esta entrega.

- [Criar relatórios com os oito assistentes e conferir a amostra](Assistentes-de-relatorios)
- [Configurar a projeção e exportar para Excel](Exportacao-Excel)
- [Adicionar fontes de dados ao relatório](Fontes-de-dados)
- [Registrar modelos e assistentes da aplicação](Modelos-personalizados)
- [Editar tabelas e matrizes, formatar células e copiar intervalos](Editor-visual-do-Tablix)
- [Criar uma matriz pelo assistente, organizar a tela e analisar problemas](Designer-espaco-de-trabalho)
- [Editar por toque, ajustar o zoom e usar a prévia](Designer-movel)
- [Testar uma fonte na seleção e editar família, tamanho e estilo](Fontes-e-tipografia)
- [Ajustar cores e gradientes, conferir contraste e substituir cores em grupo](Cores-e-preenchimentos)
- [Buscar, filtrar e marcar propriedades favoritas](PropertyGrid-e-editores)

Abra `/designer` na aplicação de amostra. Configure o papel, adicione itens pela caixa de ferramentas e ajuste propriedades no painel lateral. Configure as fontes e os campos antes de usar expressões. Use o preview para conferir o efeito de agrupamentos, mesclagens e quebras de página e salve a definição. A partir do PR #347, novos relatórios usam [pacotes .omnireport](Formato-nativo-e-CLI). Documentos anteriores conservam o formato ao salvar.

![Designer do OmniReport com canvas e painel de propriedades](https://raw.githubusercontent.com/afernandes/Omni.Report/main/assets/designer-light.png)

No PR #316, o exemplo **23 · Sales by store** permite experimentar **Detail dataset** na banda e **Master relation** no Tablix. [Configurar uma matriz consolidada ou por loja](Matrizes-consolidadas-e-por-mestre)

Para validar trechos entre chaves ou testar a medida da matriz com a loja selecionada, siga o passo a passo do editor. [Testar uma expressão no Designer](Expressoes-e-formatacao#testar-uma-expressão-no-designer)

## Editar na página

Use o duplo clique, F2 ou o menu de contexto para editar o componente selecionado. Para abrir expressões, use F8. Veja o guia de [Edição direta de texto e editores de componentes](Editores-de-componentes).

## Dados e estrutura

Na guia **Dados**, expanda Fontes de dados, Parâmetros ou Variáveis. Use a busca e os botões da própria linha. A engrenagem edita a fonte e o lápis abre o parâmetro. A criação e a edição usam um rascunho. Veja [como configurar parâmetros e cascatas](Parametros-de-relatorio).

Na guia **Estrutura**, expanda uma banda para localizar e selecionar os objetos. As ações ficam alinhadas na linha do objeto. Use **Ctrl+Z** para desfazer uma exclusão e **Ctrl+Y** para refazê-la.

## Integrar em um aplicativo Blazor

1. Referencie `AndersonN.Omni.Report.Designer.Blazor` e habilite a interatividade no aplicativo.
2. Inclua em `App.razor` as folhas `tokens.css`, `base.css`, `layout.css`, `components.css` e `overlays.css`, nessa ordem. Estão sob `_content/Reporting.Designer.Blazor/css/`. Ao fim do corpo, inclua os scripts `designer.js` e `monaco-host.js` conforme a amostra.
3. Use `MapStaticAssets()` no host Blazor Web App e reproduza os registros necessários da amostra. Registre apenas os exportadores que o aplicativo oferece.
4. Renderize o componente em uma página interativa e trate `OnSaved` no code-behind. O callback recebe `byte[]` com a definição. Aplique as permissões e a política de armazenamento do seu aplicativo.

```razor
@page "/designer"
@rendermode InteractiveServer
@using Reporting.Designer.Blazor

<ReportDesigner OnSaved="@SalvarRelatorioAsync" />
```

Para abrir dados SQL ao vivo, adicione o pacote `Designer.Blazor.DataConnect` e registre `AddOmniReportDesignerDataConnect()`. A conexão, suas credenciais e a autorização de uso pertencem ao host.

[Integração completa da amostra](https://github.com/afernandes/Omni.Report/tree/main/samples/Reporting.Samples.BlazorServer) · [Assets em App.razor](https://github.com/afernandes/Omni.Report/blob/main/samples/Reporting.Samples.BlazorServer/Components/App.razor) · [Guia do Designer](https://github.com/afernandes/Omni.Report/blob/main/docs/designer.md)

Para exibir os controles em outro idioma ou personalizar uma tradução do aplicativo, consulte [Localização e idiomas](Localizacao).

## Propriedades e componentes personalizados

- [Grade de propriedades e editores personalizados](PropertyGrid-e-editores)
- [Selo de vencimento no Designer e no Code First](Selo-de-vencimento)
- [Tutorial de criação de componentes de relatório](Criar-componentes-de-relatorio)


## Texto formatado na P1.3

[Editar texto formatado](Rich-Text-no-Designer) para combinar campos, estilos, expressões e ações na mesma caixa.

Veja também [Investigar recortes em grupos aninhados](Diagnosticos-de-conteineres-e-imagens-no-PDF).
