## Ler um relatório no Blazor

> Guia do [PR #360](https://github.com/afernandes/Omni.Report/pull/360) atualizado pelo [PR #361](https://github.com/afernandes/Omni.Report/pull/361) para .NET 10, na [revisão documentada](https://github.com/afernandes/Omni.Report/tree/16874455c14b7cbb6d77757c47244a8393bc8ada). Use essa revisão do código ou pacotes gerados localmente a partir dela. A versão 0.2.0 foi validada localmente e não foi publicada nesta entrega.

Use o **ReportViewer** para consultar um documento paginado. Se você já tem um arquivo salvo, comece pelo [tutorial do CanvasViewer e do .repdoc](Documento-repdoc).

```console
dotnet run --project samples/Reporting.Samples.BlazorServer
```

Abra o endereço indicado no terminal e escolha o exemplo conforme a tarefa.

| Quero | Exemplo | O que conferir |
|---|---|---|
| Encontrar uma referência | 22 · Dispatch register | `DS-0097` na página 97 |
| Navegar por grupos com nomes repetidos | 31 · Store directory | A loja Central da região West |
| Folhear um relatório extenso | 22 · Dispatch register (1,000 pages) | Miniatura da página 900 |

## 1. Pesquisar e voltar ao ponto de leitura

Abra a lupa na barra do leitor. Com o foco na página, use **Ctrl+F** ou **Cmd+F**. Fora do leitor ou dentro de um campo editável, o atalho continua disponível para o navegador ou a aplicação.

1. Abra **Dispatch register** no aplicativo Blazor Server. Na página 1, pesquise `DS-0097` e pressione **Enter**. O leitor carrega a página 97.
2. Troque a consulta para `DS-` e clique em **Buscar**. Confira os 100 resultados. A lista mostra até 50 por vez. Use os intervalos no fim ou no início da lista para trocar de grupo.
3. Com o foco no campo, **Enter** avança e **Shift+Enter** volta. Também é possível clicar nas setas ou diretamente em um trecho. Em painéis de até 680 px, tocar no resultado recolhe a lista. Toque novamente na lupa para consultá-la.
4. **Voltar à página 1** fecha a busca e restaura a página e a rolagem de origem. **Esc** ou o botão de fechar mantém a página atual. O zoom escolhido permanece ativo.

Na prévia do Designer, abra o exemplo 20 e procure `R$ 88,00` com a cultura pt-BR. Alterne entre SVG e PNG. Em relatórios com várias páginas, use a guia [Páginas](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/docs/miniaturas-reportviewer.md) para navegar visualmente. Use **Ir para a origem** para localizar um elemento no layout.

Use **Palavras inteiras** para localizar um código exato e **Diferenciar maiúsculas** quando a caixa fizer diferença. **Parar** mantém os resultados já encontrados. Se o total terminar em `+`, use **Continuar com os próximos resultados** para acessar o lote seguinte. Cada lote reúne até 1.000 ocorrências.

A busca percorre o texto gravado nas páginas, inclusive em PNG. Não há OCR de imagens nem combinação de textos de blocos diferentes. No SVG padrão, você também pode selecionar e copiar o texto. A lista destaca a ocorrência e a página destaca o bloco correspondente.

## 2. Navegar pelo mapa e criar destinos

Execute o projeto `Reporting.Samples.BlazorServer` e escolha **31 · Store directory**. O exemplo também está na barra de amostras do Designer.

1. Abra **Seções** e expanda **East** e **West**. Ambas têm uma loja **Central**. Cada loja leva à ocorrência da região correspondente.
2. Escolha **West → Central → Books**. O leitor posiciona o foco na categoria. A página também pode conter o final da loja anterior.
3. Em **Buscar**, procure `Books`. Volte a **Seções** e confira o item ativo. A pesquisa pode encontrar cabeçalhos repetidos na página de continuação. O mapa mantém um destino por ocorrência do grupo, no primeiro cabeçalho.
4. Em um painel estreito, toque em um destino para recolher a lista. Abra o mapa novamente para consultar o caminho. **Voltar à página** recupera a posição inicial. **Esc** fecha o painel na página atual.

| Tecla | Ação com o foco no mapa |
|---|---|
| ↑ e ↓ | Percorrer os destinos visíveis |
| ← | Recolher o grupo ou ir ao pai |
| → | Expandir o grupo ou ir ao primeiro filho |
| Home e End | Ir ao primeiro e ao último destino visível |
| Enter ou Espaço | Acionar o botão em foco, seja a seta de expansão ou o destino |
| Tab e Shift+Tab | Percorrer os comandos do painel |

![Mapa hierárquico na prévia do Designer](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/viewer-358/mapa.png)

No Designer, selecione o texto do cabeçalho do grupo e preencha **Mapa do documento** (`DocumentMapLabel`) com um rótulo ou uma expressão de modelo, por exemplo `{Fields.Region}`. Repita nos cabeçalhos dos grupos internos. O mapa usa a ordem dos grupos do relatório. Um marcador (`Bookmark`) também serve como destino quando não existe rótulo.

No Code First, use os mesmos atributos nos elementos da banda. O trecho abaixo faz parte do [exemplo completo](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/samples/Reporting.Samples.CodeFirst/Reports/Sample31_StoreDirectory.cs).

```csharp
.Group("Region", "Fields.Region", g => g.RepeatHeader()
    .Header(h => h.Height(11)
        .Text("Region: {Fields.Region}").At(0, 0).Size(140, 10).Bold()
        .DocumentMapLabel("{Fields.Region}")))
.Group("Store", "Fields.Store", g => g.RepeatHeader()
    .Header(h => h.Height(9)
        .Text("Store: {Fields.Store}").At(4, 0).Size(136, 8).Bold()
        .DocumentMapLabel("{Fields.Store}")))
```

- O primeiro destino de um cabeçalho representa o grupo para os níveis internos. Outros destinos do mesmo cabeçalho aparecem no mesmo nível. Grupos sem destino deixam os filhos ligados ao ancestral nomeado mais próximo.
- A banda de detalhe só contribui quando há destinos explícitos. Marcadores iguais com o mesmo rótulo dentro do mesmo grupo compartilham a entrada.
- O relatório preparado, o documento em memória e a reabertura de um `.repdoc` preservam a ordem física e as coordenadas. Os identificadores opcionais `OccurrenceId` e `ParentOccurrenceId` de `ReportSection` valem dentro do documento. Ao receber um identificador repetido, o índice mantém o primeiro destino. Só aceita pais já encontrados para evitar ciclos.
- Sem metadados de parentesco, os destinos formam uma lista simples. Barras, espaços e nomes repetidos não criam níveis. Se não houver destinos, o comando e a guia **Seções** ficam ocultos.

## 3. Escolher uma página pela miniatura

Em relatórios com mais de uma página, abra **Miniaturas** na barra do Viewer ou escolha **Páginas** no painel de navegação. A guia compartilha o espaço com [Buscar](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/docs/pesquisa-reportviewer.md) e [Seções](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/docs/mapa-secoes-reportviewer.md). A página atual aparece destacada.

1. Execute `dotnet run --project samples/Reporting.Samples.BlazorServer` e abra **22 · Dispatch register (1,000 pages)** em `/report/dispatch-register/large`. A versão original de 100 páginas permanece disponível.
2. Abra **Páginas** e arraste a barra de rolagem até a página 900. O documento principal permanece na página atual enquanto você percorre a lista.
3. Selecione **Página 900** e confira a referência `DS-0900`. Em painéis de até 680 px, a lista se recolhe ao selecionar a página. Abra a guia novamente para localizar a página atual.
4. Com foco na lista, use ↑ e ↓ para mover o foco, Home e End para ir ao primeiro ou último item, e Enter ou Espaço para abrir a página. **Esc** fecha o painel na página atual. **Voltar à página** restaura o ponto de leitura anterior.
5. Se uma imagem falhar, **Tentar novamente** repete apenas a geração da miniatura afetada.

![Página 900 selecionada em um documento de mil páginas](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/viewer-358/paginas.png)

O Viewer gera as miniaturas visíveis sob demanda e as mantém em um cache separado das páginas de leitura. Consulte os [limites de cache e critérios de descarte](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/docs/miniaturas-reportviewer.md).

## 4. Integrar ao aplicativo

1. Referencie `Reporting.Viewer.Blazor`. Em [Program.cs](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/samples/Reporting.Samples.CanvasViewer/Program.cs), importe `Reporting.Viewer.Blazor` e registre `builder.Services.AddOmniReportViewer()` antes de construir o aplicativo. Habilite os componentes interativos e `MapStaticAssets()`.
2. Siga o [App.razor do CanvasViewer](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/samples/Reporting.Samples.CanvasViewer/Components/App.razor) para carregar a folha de estilos isolados do seu aplicativo e `_content/Reporting.Viewer.Blazor/reporting-viewer.js` uma única vez. Use o modo interativo e reserve altura para a área de leitura.
3. Escolha a entrada conforme a origem do documento.

| Entrada | Quando usar |
|---|---|
| `Report` | Já existe um `RenderedReport` criado pelo Canvas ou carregado de um arquivo |
| `PreparedReport` | Aceita `IPreparedPageSource`, incluindo um documento gerado pelo paginador ou um [REPDOC v4 aberto por índice](Documento-repdoc). O host mantém a fonte aberta. |
| `Source` | A aplicação precisa obter parâmetros antes de preparar o relatório. Veja [valores iniciais, parâmetros fixos e listas em cascata](Parametros-de-relatorio) |

Na [página do exemplo 22](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/samples/Reporting.Samples.BlazorServer/Components/Pages/DispatchRegisterPage.razor), `_document` está disponível depois da preparação. Para abrir com a largura ajustada ao painel, use o trecho abaixo dentro da condição que verifica se o documento foi carregado.

```razor
@using Reporting.Viewer.Blazor

<ReportViewer PreparedReport="@_document"
              Options="@(new ReportViewerOptions
              {
                  InitialZoomMode = ReportViewerZoomMode.FitWidth
              })" />
```

`FitPage` enquadra a página inteira. `Manual` usa o percentual escolhido. Se `Report` e `PreparedReport` forem informados juntos, o preparado tem prioridade. Mantenha-o vivo durante o uso e descarte-o ao terminar, como no [ciclo de vida do exemplo](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/samples/Reporting.Samples.BlazorServer/Components/Pages/DispatchRegisterPage.razor.cs).

## 5. Configurar a interface e as saídas

| Opção | Efeito |
| --- | --- |
| `PageFormat` | SVG por padrão. Use `ReportViewerPageFormat.Png` para rasterizar |
| `ShowSearch` e `ShowThumbnails` | Habilitam a busca e as miniaturas |
| `UseCompactSectionPicker` | Usa o seletor compacto da barra para navegar por seções |
| `RenderDpi` | Densidade das imagens. Padrão de 96 dpi |
| `InitialZoomPercent` e `ZoomPresets` | Zoom inicial e passos do seletor |
| `ShowToolbar` e `ShowPageSelector` | Controles exibidos na interface |
| `ShowExport` e `ShowPrint` | Botões disponíveis conforme a configuração |
| `ShowOutputPageSelector` | Ative para escolher todas as páginas, a atual ou um intervalo de impressão e exportação. Desativado por padrão. |
| `OnExportStream` | Recebe o fluxo antes da entrega. Com `HandledByHost = true`, dispensa o download e o evento de bytes. |
| `OnExported` | Recebe os bytes depois da tentativa de download. Consulte `BrowserDownloadStarted` para tratar falhas. |
| `Printer`, `PrintOptions` e `OnPrintRequestedWithoutDriver` | Seleção de driver, opções e fluxo alternativo de impressão |

Para um pacote aberto com `RenderedReportFile.OpenPackage`, use `PreparedReport`. A busca percorre lotes, o mapa lê o índice de seções e as miniaturas usam o cache visual próprio. O [tutorial completo](Documento-repdoc) inclui um componente com descarte e um teste de 100 mil registros.

O [PDF incremental](PDF-incremental) lê uma página por vez e mostra o progresso. O [diálogo do Excel](Exportacao-Excel) permite escolher o layout das páginas ou uma consulta analítica autorizada. O layout materializa a seleção. Listagens compatíveis podem usar leitura sequencial no modo de dados. O botão XLSX depende do registro do exportador pelo host. Para impressão, veja a precedência entre driver, callback e diálogo em [Impressão](Impressao).

[Opções do componente](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/src/Blazor/Reporting.Viewer.Blazor/ReportViewerOptions.cs) · [Pesquisa via C#](https://github.com/afernandes/Omni.Report/blob/16874455c14b7cbb6d77757c47244a8393bc8ada/docs/pesquisa-reportviewer.md) · [Localização e idiomas](Localizacao) · [Abrir um .repdoc](Documento-repdoc)


## Texto formatado na P1.3

[Pesquisar e navegar em texto formatado](Rich-Text-saidas) com os exemplos 32 a 34.
