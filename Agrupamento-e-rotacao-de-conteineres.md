# Agrupamento e rotação de contêineres

Use um **grupo** para girar a etiqueta inteira, mantendo as posições relativas do logotipo, do texto e dos códigos. O Designer cria um retângulo transparente com filhos. No Code First, o equivalente é `Rectangle` com conteúdo. No Canvas, é `Container` ou `DrawContainer`.

Este tutorial acompanha a `main` a partir do [PR #374](https://github.com/afernandes/Omni.Report/pull/374). Use o código dessa revisão ou pacotes locais correspondentes. Para instalar os pré-requisitos, veja [Primeiros passos](Primeiros-passos).

| Quero… | Caminho |
|---|---|
| Girar cada controle no lugar | [Giro de uma seleção](Giro-no-Designer) |
| Girar os controles ao redor de uma origem comum | [Agrupar no Designer](#agrupar-no-designer) |
| Variar o ângulo por registro | [Code First](#code-first) |
| Desenhar sem bandas | [Canvas Low Level](#canvas-low-level) |
| Emitir uma segunda via sem desenhar novamente | [Reabrir o documento preparado](#reabrir-o-documento-preparado) |

## Exemplo 36D

Na raiz do repositório, execute `dotnet run --project samples/Reporting.Samples.BlazorServer`. Abra o endereço exibido pelo aplicativo, acesse `/designer` e escolha **36D · Etiquetas agrupadas**. Em **Prévia**, a folha A4 deve mostrar quatro etiquetas, cada uma com uma faixa verde, um logotipo, um Code 128 e um QR Code.

![Prévia da folha A4 com quatro etiquetas de depósito giradas em quartos de volta](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/rotacao-36d.png)

O quadro de 88,9 × 88,9 mm contém outro de 83,82 × 83,82 mm, recuado 2,54 mm em cada lado. O quadro interno gira 90°. A soma dos ângulos determina a orientação final de cada componente.

| Posição na folha | Externo | Interno | Resultado | Code 128 | QR Code |
|---|---:|---:|---:|---|---|
| Superior esquerda | 270° | 90° | 0° | OMNI0 | Shelf-0 |
| Superior direita | 0° | 90° | 90° | OMNI1 | Shelf-1 |
| Inferior esquerda | 90° | 90° | 180° | OMNI2 | Shelf-2 |
| Inferior direita | 180° | 90° | 270° | OMNI3 | Shelf-3 |

**Experimente** voltar ao Layout, selecionar a primeira etiqueta e mudar o ângulo externo de 270° para 0°. O conjunto deve girar para 90°. Use **Ctrl+Z** para recuperar o resultado da tabela. Confira a leitura dos códigos na prévia ou no PDF. No Layout, o Designer usa representações ilustrativas.

## Agrupar no Designer

1. Em um relatório em branco, reserve altura suficiente na banda Detalhe. Insira um rótulo e um código de barras pela Caixa de Ferramentas. Na expressão do código, digite `'BOX'`, incluindo as aspas simples.
2. Selecione os dois controles com **Ctrl+clique** ou **Shift+clique**. Use **Organizar → Agrupar componentes**, o menu de contexto ou **Ctrl+G**.
3. O novo retângulo envolve a seleção. A origem dos filhos passa a ser o canto superior esquerdo do retângulo antes da rotação. A ordem relativa dos filhos é preservada. Se a seleção tiver itens intercalados com outros, o grupo passa a ocupar a posição do primeiro item selecionado na ordem de desenho.
4. Em **Aparência → Ângulo**, escolha 0°, 90°, 180° ou 270°. Também é possível usar o manipulador de giro. A moldura externa mantém posição, tamanho, fundo e borda.
5. Abra **Prévia** e confira os limites. Salve como `.omnireport` se precisar editar a hierarquia depois.

### Entrar, editar e sair

Dê dois cliques no grupo ou pressione **Enter**. O restante do relatório fica esmaecido. No exemplo 36D, entre também no quadro interno. O caminho acima da régua indica **Detalhe › Grupo 1 › Grupo 2**. Clique em um nível para voltar a ele.

| Ação | Como fazer |
|---|---|
| Adicionar um filho | Com o grupo aberto, clique em uma ferramenta ou arraste-a para a área destacada |
| Editar propriedades e expressões | Selecione o filho no quadro ou na guia **Estrutura** e use **Propriedades** e **fx** |
| Mover ou redimensionar | Arraste o filho ou suas alças. A grade e as guias seguem os eixos locais |
| Selecionar todos os filhos do nível | **Ctrl+A** |
| Copiar, colar ou duplicar | **Ctrl+C**, **Ctrl+V** ou **Ctrl+D** |
| Mover para um retângulo irmão | Arraste um componente e mantenha **Alt** pressionado ao soltá-lo sobre o retângulo |
| Transferir entre níveis | Na **Estrutura**, arraste a linha até o retângulo ou o cabeçalho da banda |
| Reordenar irmãos | Na **Estrutura**, use **Alt+↑** ou **Alt+↓** |
| Voltar ao pai | **Esc** ou **Sair do grupo** |
| Desfazer o agrupamento como operação de edição | **Ctrl+Z** |
| Desagrupar um contêiner existente | Selecione o pai e use **Ctrl+Shift+G** ou **Desagrupar** |

A transferência ajusta a posição aos limites do destino. O Designer recusa ciclos, como mover um pai para dentro do próprio filho, e mudanças de nível incompatíveis com o tamanho ou a orientação.

### Coordenadas e recorte

Uma caixa externa de **30 × 60 mm** oferece **60 × 30 mm** para os filhos a 90° ou 270°. A 90°, arrastar para a direita diminui o Y local. Para reservar espaço nas duas orientações, dimensione o grupo e os filhos para ambas ou vincule as dimensões por expressão.

O giro ocorre no sentido horário. O filho herda a transformação do pai e ainda pode ter seu próprio ângulo. Em um quadro girado, conteúdo que ultrapassa a área local é recortado e não aumenta a banda. Em 0°, permanece o comportamento de crescimento normal do contêiner.

### Desagrupar preservando o resultado

Ao desagrupar, as posições são convertidas para o sistema de coordenadas do pai. Um texto a 270° dentro de um quadro a 90° volta à banda a 0°. O comando só é habilitado quando a conversão é segura. Por exemplo, desfazer a hierarquia de um quadro com fundo próprio descartaria esse fundo. Nessa situação, entre no grupo para editar os filhos sem remover o quadro.

## Code First

O exemplo abaixo cria duas etiquetas a partir de registros. O retângulo externo recebe o ângulo por expressão. O interno mantém seu próprio giro. Em **fx** no Designer, use a mesma expressão `Fields.Turn`. O Layout usa o valor literal para edição e a prévia avalia o registro.

```csharp
using Reporting.CodeFirst;
using Reporting.Layout;

var boxes = new[]
{
    new { Sku = "BOX01", Turn = 270 },
    new { Sku = "BOX02", Turn = 0 }
};

var report = ReportBuilder.Create("Boxes")
    .Page(p => p.A4().Margins(15))
    .DataSource("Boxes", boxes)
    .DetailDataSet("Boxes")
    .Detail(d => d.Height(75)
        .Rectangle(outer => outer
            .Rectangle(inner => inner
                .Label("Dispatch").Bounds(3, 3, 52, 7)
                .Barcode("Fields.Sku").Bounds(3, 12, 52, 18))
            .Bounds(5, 5, 60, 60).Angle(90))
        .Bounds(0, 0, 70, 70).Bind("Angle", "Fields.Turn"))
    .Build();

var document = await report.PaginateAsync();
RenderedReportFile.Save(document, "boxes.repdoc");
```

O resultado esperado é `BOX01` na horizontal e `BOX02` a 90°. Para um ângulo fixo, substitua `.Bind("Angle", "Fields.Turn")` por `.Angle(270)`. Uma chamada posterior a `.Angle(...)` remove o vínculo. Todos os registros devem fornecer quartos de volta válidos.

## Canvas Low Level

Aqui a página é desenhada diretamente. A posição do quadro externo usa a origem física da folha. O quadro interno e o texto usam a origem de cada pai. O código combina a API fluente com o acesso direto por `group.Context`.

```csharp
using Reporting.Geometry;
using Reporting.Layout;
using Reporting.Paper;
using Reporting.Rendering;
using Reporting.Rendering.Fluent;
using Reporting.Rendering.Skia;

using var metrics = new SkiaRenderingContext();
using var recorder = new RecordingRenderingContext(metrics);
recorder.DrawPage(PhysicalPageSetup.A4Portrait, page =>
{
    var outer = new Rectangle(15.Mm(), 15.Mm(), 70.Mm(), 70.Mm());
    var inner = new Rectangle(5.Mm(), 5.Mm(), 60.Mm(), 60.Mm());
    page.Container(outer, 270, group =>
        group.Context.DrawContainer(inner, 90, local =>
        {
            var title = new Rectangle(3.Mm(), 3.Mm(), 52.Mm(), 7.Mm());
            local.DrawText("Dispatch", title, TextStyle.Default);
        }));
});

RenderedReportFile.Save(recorder.ToRenderedReport(), "canvas.repdoc");
```

O texto termina na horizontal. O contexto local vale apenas durante a chamada e o recorte é restaurado ao sair. Para um contexto próprio, implemente `IClippingRenderingContext`. Para consultar as dimensões locais, use `new ContainerTransform(outer, 270).LocalBounds` dentro do bloco que define `outer`.

Veja a versão completa com `Barcode1DEncoder`, `QrEncoder` e imagens em [Sample36D_GroupedLabels.cs](https://github.com/afernandes/Omni.Report/blob/main/samples/Reporting.Samples.CodeFirst/Reports/Sample36D_GroupedLabels.cs). O método `Build()` cria a definição. `Draw(context)` desenha diretamente. `Record(measurer)` grava as operações.

## Reabrir o documento preparado

Para reproduzir a folha oficial pelas duas APIs, execute na raiz do repositório.

```powershell
dotnet run -c Release --project samples/Reporting.Samples.CodeFirst -- --sample 36d out/36d
dotnet run --project samples/Reporting.Samples.CanvasViewer
```

| Arquivos em `out/36d` | Como usar |
|---|---|
| `labels.omnireport` e `labels.omnireport.json` | Reabrir no Designer, editar grupos e expressões |
| `code-first.repdoc` e `canvas.repdoc` | Abrir no CanvasViewer para consultar, imprimir ou exportar sem executar o desenho |
| `code-first.pdf` e `canvas.pdf` | Comparar as duas saídas e testar a leitura dos códigos |
| `code-first.svg` e `canvas.svg` | Conferir a representação vetorial no navegador |

Para exportar a primeira página do arquivo criado pelo exemplo Code First, use o projeto de saída PDF. O índice do pacote começa em zero e o número da página para exportação começa em um.

```csharp
using Reporting.Layout;
using Reporting.Output;
using Reporting.Output.Pdf;

using var source = RenderedReportFile.OpenPackage("boxes.repdoc");
IReportExporter exporter = new SkiaPdfExporter();
using var output = File.Create("boxes.pdf");
await exporter.ExportAsync(source, output, PageRange.Single(1));
```

No [REPDOC v3](Documento-repdoc), o conteúdo já está projetado na página. Guarde também a definição para continuar editando. Para impressões em lote, veja [Canvas e documentos](Canvas-e-documentos).

## Diagnóstico e compatibilidade

| Sintoma | O que conferir |
|---|---|
| **Agrupar** está desabilitado | Selecione pelo menos dois componentes da mesma banda e do mesmo pai, fora de células. Verifique bloqueios, expressões de geometria e se a seleção tem largura e altura positivas. |
| **Desagrupar** está desabilitado | Confira bloqueios, vínculos, visibilidade, fundo, borda, cantos, regras condicionais, ações, marcadores, recortes e suporte dos filhos ao ângulo final. |
| O conteúdo foi cortado | Confira as dimensões locais depois do giro e o crescimento do texto em cada registro. |
| O manipulador está indisponível | Confira se o ângulo está vinculado a uma expressão. Edite pelo **fx**. |
| A paginação rejeita o conteúdo | Texto simples ou formatado, imagens, códigos, linhas, retângulos e elipses são aceitos. Tablix, sub-relatórios, gráficos, mapas e indicadores visíveis em quadro girado geram diagnóstico. Para componentes externos, confira o elemento nativo produzido. |
| O giro não aparece no RDL | O formato não representa a rotação do contêiner. A exportação informa `RDL_GRAPHIC_ANGLE`. Em modo estrito a gravação é interrompida. |
| Um texto a 180° ficou horizontal no Excel | O XLSX usa uma alternativa com aviso `TextRotationNotRepresentable`. Para impressão, prefira o PDF. No DOCX, o teste do exemplo verifica as rotações das quatro imagens. |

## Conferência antes de imprimir

1. No CanvasViewer, abra cada arquivo preparado e exporte o PDF. Confira a faixa e o logotipo em cada orientação.
2. Leia os oito códigos e compare o texto e a orientação com a tabela. Preserve o espaço branco ao redor dos módulos.
3. Imprima em tamanho real, sem ajuste automático de escala, e repita a leitura no equipamento da operação.

Os testes automatizados usam Skia, GDI, SVG, PDF e, quando disponível, Microsoft Print to PDF pelo Windows Spooler. A impressora virtual não mede contraste e resolução do equipamento físico. Consulte os [comandos de validação e os benchmarks](https://github.com/afernandes/Omni.Report/blob/main/docs/rotacao-de-conteineres.md). A carga de mil páginas do exemplo excede o limite padrão de 256 MiB expandidos. A opção `--large-fixture` é exclusiva do benchmark para cargas locais conhecidas.

Veja também [Localizar e corrigir recortes com AREA001 e AREA002](Diagnosticos-de-conteineres-e-imagens-no-PDF).
