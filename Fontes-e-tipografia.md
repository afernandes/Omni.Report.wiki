# Fontes no Designer e na geração do relatório

> Disponível na [main a partir do PR #334](https://github.com/afernandes/Omni.Report/tree/0c744b394d5248bae473f5b7a10a43a969fb5839). A versão 0.1.1 é anterior a essa entrega. Para reproduzir os exemplos, use projetos da mesma revisão.

| Quero… | Onde começar |
| --- | --- |
| Experimentar outra fonte sem alterar o documento | Selecione o texto, abra a lista da barra e percorra os nomes com as setas. Pressione Esc para sair. |
| Alterar só o tamanho ou usar uma expressão | Expanda **Fonte** em [Propriedades](PropertyGrid-e-editores) e edite **Tamanho** ou clique no **fx** dessa linha. |
| Usar uma fonte corporativa em produção | [Registre os arquivos no host](#configurar-a-aplicação) e verifique os direitos de distribuição. |
| Investigar uma quebra de página diferente | [Confira a família, a variante e o ambiente de saída](#diagnóstico-e-fidelidade). |

## Escolher e testar uma fonte

| Lista de fontes | Propriedades do componente |
| --- | --- |
| ![Pesquisa, fontes recentes e amostra](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/seletor-de-fontes.png) | ![Fonte expandida com família, tamanho, estilos e expressões](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/fonte-propriedades.png) |

Abra o exemplo **01 · Vendas** no [Designer](Designer-visual). Selecione o título do relatório, escolha Georgia, informe 16 pt e ative o negrito. Abra a lista novamente e percorra outras opções. Esc deve manter Georgia. Confirme uma troca com Enter e use Ctrl+Z para desfazer a última alteração. No [celular](Designer-movel), selecione o título e abra Propriedades para acessar os mesmos campos.

Na barra de formatação, escolha a família e o tamanho da seleção. Em **Propriedades → Aparência → Fonte**, expanda a linha para editar família, tamanho e estilo separadamente. O botão **fx** mantém a expressão na propriedade correspondente. Ao selecionar vários elementos, confira os valores mistos antes de aplicar uma alteração.

- Abra a lista para ver as fontes recentes, as usadas no relatório e o catálogo completo. A busca inclui trechos do nome. Para indicar uma família externa, digite o nome completo e escolha **Usar fonte**.
- Use as setas para examinar as opções, Enter para aplicar e Esc para cancelar. A amostra é exibida pelo navegador. Na barra e no painel, a seleção também mostra a fonte temporariamente.
- Informe o tamanho em pontos, de 1 a 999, com vírgula ou ponto decimal. Por exemplo, `10,25` e `10.25` representam o mesmo tamanho.
- Negrito, itálico, sublinhado e tachado podem ser combinados. As duas últimas opções são decorações e dispensam arquivos adicionais.
- A marca-d’água de texto compartilha o seletor. As fontes recentes são preferências do espaço de trabalho.

## Configurar a aplicação

Exemplo em `Program.cs` com arquivos confiáveis fornecidos pela aplicação. Publique os arquivos junto com o host. Use o nome interno da família.

```csharp
using Reporting.Designer.Blazor.Features.Formatting;
using Reporting.Hosting;

var directory = Path.Combine(builder.Environment.ContentRootPath, "Fonts");
builder.Services.AddReporting(reporting => reporting.AddFonts(fonts => fonts
    .AddFile(Path.Combine(directory, "Inter-Regular.ttf"), allowWebEmbedding: true)
    .AddFile(Path.Combine(directory, "Inter-Bold.ttf"), allowWebEmbedding: true)
    .AddFile(Path.Combine(directory, "Inter-Italic.ttf"), allowWebEmbedding: true)
    .AddFile(Path.Combine(directory, "Inter-BoldItalic.ttf"), allowWebEmbedding: true)
    .UseFallback("Inter")));

builder.Services.Configure<DesignerFontOptions>(options =>
{
    options.SetDefault("Inter", 10).SetSuggestedSizes(8, 9, 10, 10.5, 12, 14, 18, 24);
    options.Families = ["Inter", "Arial", "Georgia"];
    options.IncludeSystemFonts = false;
    options.RecentLimit = 5;
});
```

O padrão vale para novos elementos com estilo de texto criados pelo Designer. As famílias sugeridas e os nomes de `IReportResourceProvider.Fonts` alimentam a lista. Para disponibilizar os arquivos de fato, registre-os com `AddFonts`. A opção `IncludeSystemFonts` inclui nomes do ambiente que executa o Designer, que pode ser o servidor. A lista é virtualizada. O limite de recentes pode ser zero e são armazenados até 50 nomes.

`AddFonts` configura o padrão do processo. Use uma vez na inicialização. Em aplicações com vários clientes, mantenha arquivos privados fora de um catálogo global compartilhado.

## Code First e Canvas

Sem ASP.NET Core, crie o catálogo explicitamente. Mantenha o escopo durante a medição, paginação, gravação e saída. Ao reabrir um documento em outro processo, configure ali as mesmas famílias e variantes. REPX e REPJSON preservam a referência à fonte.

```csharp
using Reporting.CodeFirst;
using Reporting.Fonts;
using Reporting.Geometry;
using Reporting.Paper;
using Reporting.Rendering;
using Reporting.Rendering.Skia;
using Reporting.Styling;

var catalog = new ReportFontBuilder()
    .AddFile("Fonts/Inter-Regular.ttf")
    .UseStrictMode()
    .Build();

using var scope = ReportFonts.Use(catalog);
var report = ReportBuilder.Create("Sales")
    .Detail(d => d.Height(10).Label("Total").At(1, 1).Size(45, 8).Font("Inter", 12))
    .Build();

using var canvas = new SkiaRenderingContext();
canvas.BeginPage(PhysicalPageSetup.A4Portrait);
canvas.DrawText("Total",
    new Rectangle(Unit.FromMm(1), Unit.FromMm(1), Unit.FromMm(45), Unit.FromMm(8)),
    new TextStyle(new Font("Inter", 12), Color.Black));
canvas.EndPage();
File.WriteAllBytes("total.png", canvas.GetPagePng(0));
```

`ReportFonts.Use` afeta o fluxo assíncrono atual e restaura o catálogo anterior ao sair do escopo. O mesmo mecanismo atende a `page.Context`. Crie o catálogo uma vez e reutilize-o.

| Origem | Registro |
|---|---|
| Arquivo TTF ou OTF | `AddFile(path)` |
| Fluxo aberto | `AddStream(stream)` lê da posição atual e deixa o fluxo aberto. |
| Recurso incorporado | `AddResource(typeof(Program).Assembly, "MyApp.Fonts.Inter-Regular.ttf")` |
| Provedor da aplicação | `AddProvider(provider)` fecha cada fluxo retornado por `IReportFontProvider.OpenFonts()`. |

Registre uma face por combinação de família, negrito e itálico. Duplicatas são rejeitadas. Uma família privada tem precedência sobre uma instalada com o mesmo nome.

## Diagnóstico e fidelidade

- **FONT001** indica família ausente. Configure uma substituta disponível com `UseFallback` ou instale e registre a família correta.
- **FONT002** indica variante ausente. Registre o arquivo correspondente. Para famílias privadas, a substituição prefere a variante regular e depois a primeira cadastrada.
- **UseStrictMode()** promove esses diagnósticos a erros e bloqueia substituições durante a renderização. O Skia também verifica a cobertura dos caracteres durante o desenho. Valores vindos de expressões podem depender do registro e exigem teste com dados reais.
- O Designer e o SVG só recebem os bytes das faces com `allowWebEmbedding: true`. O Designer pode transmitir todas as faces autorizadas e o SVG inclui as usadas na página. Habilite apenas para arquivos confiáveis cuja licença permita essa distribuição. O PDF segue sua própria política de incorporação. A opção de distribuição web não restringe o PDF.
- Quando os bytes não são enviados, o navegador depende das fontes locais. Confira a prévia e o PDF no ambiente de destino. Skia, navegador e GDI podem rasterizar o mesmo texto de maneiras diferentes. GDI requer Windows e fontes compatíveis com GDI+.

Para validar uma implantação, teste texto acentuado, símbolos monetários, números, variantes e uma linha próxima da quebra de página. Compare as medidas e o número de páginas no ambiente que gera os documentos.

## Publicar os arquivos com a aplicação

No projeto web, crie a pasta `Fonts` ao lado de `Program.cs`. Para arquivos que já fazem parte dos itens `None` do SDK, inclua este grupo dentro de `Project` no arquivo de projeto.

```xml
<ItemGroup>
  <None Update="Fonts/**/*.ttf;Fonts/**/*.otf"
        CopyToOutputDirectory="PreserveNewest"
        CopyToPublishDirectory="PreserveNewest" />
</ItemGroup>
```

Após `dotnet publish`, confira se os quatro arquivos chegaram à pasta `Fonts` do destino. Em Linux, respeite as maiúsculas e minúsculas dos nomes. Mantenha arquivos privados fora de `wwwroot`. Colocá-los em um diretório público pode permitir download direto independentemente da opção de incorporação.

## Quando o resultado muda entre ambientes

| Sintoma | Verificação e ação |
| --- | --- |
| O nome aparece no seletor, mas o texto usa outra fonte | Verifique se houve registro físico do arquivo e confira o nome interno da família. Uma sugestão no catálogo basta para listar um nome. |
| O PDF está correto e o SVG parece diferente | Verifique se a face está instalada no cliente ou autorizada para incorporação. Teste em outro navegador sem a fonte local. |
| Apenas os títulos mudam de largura | Confira se o arquivo de negrito foi registrado e se o título pede negrito com itálico. Essa combinação requer uma variante própria. |
| Um worker gera mais páginas que o Designer | Compare os arquivos e versões usados por ambos, inclusive na medição. Prepare o relatório de novo após ajustar as fontes. |
| A saída falha ao ativar o modo estrito | Confira os diagnósticos e teste os caracteres do registro que falhou. Uma família disponível pode não conter todos os símbolos necessários. |
| A impressão desloca o texto | Confira as métricas, o driver, o papel e a escala na [validação de impressão](Impressao). |

## Exemplos verificáveis

- [Testes de Code First, REPX, REPJSON, PDF, SVG e paginação](https://github.com/afernandes/Omni.Report/blob/0c744b394d5248bae473f5b7a10a43a969fb5839/tests/Blazor/Reporting.Designer.Blazor.Tests/ReportFontTests.cs)
- [Edição de várias seleções, expressões e histórico](https://github.com/afernandes/Omni.Report/blob/0c744b394d5248bae473f5b7a10a43a969fb5839/tests/Blazor/Reporting.Designer.Blazor.Tests/FontEditorTests.cs)
- [Impressão em memória no Windows](https://github.com/afernandes/Omni.Report/blob/0c744b394d5248bae473f5b7a10a43a969fb5839/tests/Rendering/Reporting.Rendering.Gdi.Tests/PrivateFontTests.cs)

[Início](Home) · [Autoria](Autoria-de-relatorios) · [Hospedagem](Hospedagem-e-DI) · [Exportação](Exportacao) · [Diagnóstico](Diagnostico-e-operacao)
