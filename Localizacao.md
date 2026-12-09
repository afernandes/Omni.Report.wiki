O [ReportViewer](ReportViewer) e o [Designer visual](Designer-visual) compartilham o recurso de tradução `Reporting.Localization.ReportResource`. Eles já incluem inglês (`en`) e português do Brasil (`pt-BR`). A aplicação pode acrescentar um idioma aos dois componentes com um único catálogo.

**Disponibilidade.** Este guia acompanha a P1 incorporada à `main` no commit `9e1a66e`. A série NuGet `0.1.1` é anterior a essa API. Para reproduzir os exemplos com a revisão documentada, use os projetos dessa revisão ou os pacotes gerados pelo job **Pack NuGets** do PR. Use a mesma versão dos pacotes Omni.Report no aplicativo. [Código da P1](https://github.com/afernandes/Omni.Report/blob/9e1a66e9b0383fbbb4eef577eea3b269b84ae9d3/docs/localizacao.md) · [Pacotes da compilação](https://github.com/afernandes/Omni.Report/actions/runs/48400675800)

## Usar os idiomas incluídos

O registro `AddOmniReportViewer()` já carrega os catálogos. No Designer, `AddOmniReportDesignerPrinting()` e `AddOmniReportDesignerDataConnect()` também os registram. Se o aplicativo usa somente o Designer sem essas integrações, chame `builder.Services.AddOmniReportLocalization()` no namespace `Reporting.Localization`. Para oferecer apenas os dois idiomas incluídos, configure as culturas do host conforme a seção **Selecionar a cultura da requisição** e use `en`, `en-US` e `pt-BR` na lista. [Configuração no aplicativo de exemplo](https://github.com/afernandes/Omni.Report/blob/9e1a66e9b0383fbbb4eef577eea3b269b84ae9d3/samples/Reporting.Samples.BlazorServer/Program.cs)

## Acrescentar espanhol

### 1. Criar o catálogo no aplicativo

Crie `Resources/Reports/es.json` no projeto do host. As chaves são as do catálogo inglês. Traduza os valores e conserve os índices de formatação, inclusive quando a ordem das palavras mudar. O exemplo é um catálogo parcial que já permite testar os dois componentes. Para traduzir toda a interface, copie o catálogo inglês da versão que a aplicação usa e traduza seus valores. [Catálogo inglês desta revisão](https://github.com/afernandes/Omni.Report/blob/9e1a66e9b0383fbbb4eef577eea3b269b84ae9d3/src/Reporting.Localization/Catalogs/en.json) · [Catálogo pt-BR para consulta](https://github.com/afernandes/Omni.Report/blob/9e1a66e9b0383fbbb4eef577eea3b269b84ae9d3/src/Reporting.Localization/Catalogs/pt-BR.json)

```json
{
  "File": "Archivo",
  "No report loaded.": "No hay ningún informe cargado.",
  "Page {0} of {1}": "Página {0} de {1}",
  "Run report": "Ejecutar informe"
}
```

### 2. Registrar as traduções

Adicione estes namespaces ao `Program.cs` do host Blazor Server.

```csharp
using Microsoft.AspNetCore.Localization;
using System.Text.Json;
using Omni.Localization;
using Reporting.Designer.Blazor.Services;
using Reporting.Localization;
using Reporting.Viewer.Blazor;
```

Antes de `builder.Build()`, registre os componentes usados e o catálogo. O arquivo JSON do exemplo é um dicionário simples lido com `System.Text.Json`. No projeto Web, preserve `Resources/Reports/es.json` na saída de publicação. O idioma neutro `es` também atende a culturas filhas como `es-MX`.

```csharp
builder.Services.AddOmniReportViewer();
builder.Services.AddOmniReportDesignerPrinting();

var catalogPath = Path.Combine(
    builder.Environment.ContentRootPath, "Resources", "Reports", "es.json");
using var stream = File.OpenRead(catalogPath);
var spanish = JsonSerializer.Deserialize<Dictionary<string, string>>(stream)
    ?? throw new InvalidDataException("The Spanish report catalog is empty.");

builder.Services.AddOmniTranslations<ReportResource>("es", spanish);
```

### 3. Selecionar a cultura da requisição

Depois de `var app = builder.Build()` e antes de mapear os componentes Razor, configure o middleware. A lista inclui as culturas que o aplicativo aceita por URL, cookie ou preferência do navegador.

```csharp
var cultures = new[] { "en", "en-US", "pt-BR", "es", "es-MX" };
app.UseRequestLocalization(options => options
    .SetDefaultCulture("en")
    .AddSupportedCultures(cultures)
    .AddSupportedUICultures(cultures));
```

### 4. Manter o idioma no circuito interativo

No Blazor Server, a página inicial e a conexão interativa fazem requisições distintas. Uma cultura informada apenas na query string pode valer para a primeira renderização e mudar quando o circuito se conecta. Grave a escolha no cookie de cultura do ASP.NET Core e faça uma navegação completa. Assim, as duas requisições recebem a mesma preferência.

No mesmo `Program.cs`, mapeie esta rota antes de `app.Run()`. O primeiro segmento define a formatação e o segundo, o idioma da interface. A rota aceita apenas as culturas que o aplicativo oferece e retorna para a página inicial. Adapte o destino fixo à rota do Viewer ou Designer no seu aplicativo.

```csharp
app.MapGet("/language/{culture}/{uiCulture}",
    (HttpContext context, string culture, string uiCulture) =>
    {
        if (!cultures.Contains(culture) || !cultures.Contains(uiCulture))
        {
            return Results.BadRequest("Unsupported culture.");
        }

        var preference = new RequestCulture(culture, uiCulture);
        context.Response.Cookies.Append(
            CookieRequestCultureProvider.DefaultCookieName,
            CookieRequestCultureProvider.MakeCookieValue(preference),
            new CookieOptions
            {
                Path = "/",
                HttpOnly = true,
                SameSite = SameSiteMode.Lax,
                Secure = context.Request.IsHttps,
                Expires = DateTimeOffset.UtcNow.AddYears(1)
            });

        return Results.LocalRedirect("/");
    });
```

No seletor de idioma, use um link que recarregue a página. Este exemplo escolhe espanhol do México para os dois segmentos.

```html
<a href="/language/es-MX/es-MX" data-enhance-nav="false">Español</a>
```

| Como experimentar | Resultado esperado |
| --- | --- |
| Acesse `/language/es-MX/es-MX` e abra o Designer | O menu **File** aparece como **Archivo**. As chaves ausentes no catálogo espanhol usam o inglês. |
| Com o mesmo idioma, abra o Viewer sem um relatório | Aparece **No hay ningún informe cargado.** |
| Acesse `/language/pt-BR/pt-BR` e abra o Viewer vazio | O mesmo estado exibe **Nenhum relatório carregado.** |
| Acesse `/language/pt-BR/es-MX` | A interface usa espanhol. Um valor decimal `12.50m` formatado com `N2` aparece como **12,50**. |

`CurrentUICulture` seleciona os textos dos controles. `CurrentCulture` governa a formatação dependente de cultura. Um título escrito pelo autor, como **Relatório de Vendas**, conserva seu conteúdo quando o usuário troca o idioma da interface. A mesma regra se aplica aos nomes dos campos e às expressões salvas.

## Personalizar uma tradução existente

Se o aplicativo prefere exibir **Gerar relatório** no lugar do texto padrão, registre apenas essa chave antes de `builder.Build()`. As demais traduções continuam vindo do catálogo pt-BR distribuído. No Viewer, integrações existentes com `IStringLocalizer<ReportViewer>` têm precedência nas chaves que elas traduzem.

```csharp
builder.Services.AddOmniTranslations<ReportResource>("pt-BR",
    new Dictionary<string, string>
    {
        ["Run report"] = "Gerar relatório"
    });
```

## Validar antes de distribuir

O validador compara as chaves e os argumentos com o catálogo de referência do pacote instalado. Para experimentar com o arquivo parcial acima, execute o trecho após `builder.Build()`, usando o mesmo dicionário `spanish` carregado no passo 2. Neste exemplo, qualquer problema de catálogo interrompe a inicialização. O mesmo trecho pode ser usado em um teste de integração.

```csharp
using var scope = app.Services.CreateScope();
var validator = scope.ServiceProvider
    .GetRequiredService<OmniTranslationCatalogValidator<ReportResource>>();
var result = validator.Validate("es", spanish, requireCompleteCatalog: false);
if (result.Issues.Count > 0)
{
    var details = result.Issues.Select(issue => $"{issue.Key}: {issue.Message}");
    throw new InvalidDataException(string.Join(Environment.NewLine, details));
}
```

Quando o idioma estiver pronto para distribuição integral, altere para `requireCompleteCatalog: true`. Isso também acusa chaves ausentes, inclusive as adicionadas por uma atualização do Omni.Report. Por exemplo, se a tradução de `Page {0} of {1}` perder o marcador `{1}`, corrija o texto para que a página atual e o total sejam apresentados. [Teste de validação do Omni.Report](https://github.com/afernandes/Omni.Report/blob/9e1a66e9b0383fbbb4eef577eea3b269b84ae9d3/tests/Blazor/Reporting.Designer.Blazor.Tests/ReportLocalizationTests.cs)

## Se o idioma esperado não aparecer

| Sintoma | O que conferir |
| --- | --- |
| Toda a interface continua em inglês | Confira `CurrentUICulture.Name`, a lista de `AddSupportedUICultures` e o registro de `ReportResource`. No Blazor Server, abra um novo circuito após mudar a preferência. |
| Só alguns controles estão em inglês | Compare as chaves literalmente com o catálogo de referência, incluindo maiúsculas, espaços e pontuação. Execute a validação completa para listar as ausentes. |
| A leitura do JSON falha somente após publicar | Verifique se `Resources/Reports/es.json` existe sob o diretório de conteúdo do aplicativo publicado, com a mesma capitalização do caminho no código. |
| As datas e os números seguem outra convenção | Confira também `CurrentCulture.Name` e as culturas de `AddSupportedCultures`. A URL pode definir a cultura de formatação e a de interface separadamente. |

Para conhecer outros provedores de tradução, consulte a [documentação do Omni Localization](https://github.com/afernandes/Omni.Blazor/blob/main/docs/localization.md).
