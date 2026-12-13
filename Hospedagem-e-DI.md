## ASP.NET Core

O pacote `AndersonN.Omni.Report.Hosting.AspNetCore` oferece `AddReporting` para compor o motor. Na versão 0.1.1, o registro inclui Skia e os exportadores PDF e XLSX por padrão. Na `main`, selecione os exportadores que o host oferece com as extensões dos respectivos pacotes. Para o exemplo abaixo, referencie o projeto ou pacote `Output.Docx`. [Guia de migração](https://github.com/afernandes/Omni.Report/blob/main/docs/migracao-hosting-p1.md)

```csharp
using Reporting.Hosting;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddReporting(reporting => reporting.UseDocxOutput());
var app = builder.Build();
app.Run();
```

O host define os próprios endpoints, autenticação, autorização e regras de parâmetros. Para um download, resolva a fonte autorizada, monte um `PaginationRequest`, passe o cancelamento da requisição e retorne o stream ou arquivo com o tipo de conteúdo correto. Para relatórios preparados, mantenha o documento e seu armazenamento disponíveis até terminar a saída.

Use `AddReporting(reporting => reporting.UseFunctions(...))` para publicar funções da aplicação no editor e no paginador do host. [Exemplo completo de registro de funções C#](Expressoes-e-formatacao#registrar-funções-c-da-aplicação)

Para registrar famílias privadas em `AddReporting`, definir uma fonte padrão para o Designer ou isolar um trabalho com `ReportFonts.Use`, siga o [guia de fontes da aplicação](Fontes-e-tipografia).

Para oferecer cores corporativas ou resolver a marca por empresa, veja [paletas da aplicação e registro de `ReportPalette`](Cores-e-preenchimentos).

## Blazor Web App e MAUI Hybrid

- Em Blazor Server, use os serviços Razor e a renderização interativa, com os assets mapeados. A amostra registra Designer, Viewer, exportadores e impressão.
- Em MAUI Hybrid, adicione os serviços Razor e o `BlazorWebView` no aplicativo e registre os drivers permitidos por plataforma. O driver Windows usa o spooler da máquina em que o processo roda.
- Em aplicações que usam apenas Viewer ou Designer, registre explicitamente as integrações necessárias. Para opções de navegador e driver, veja [Impressão](Impressao).

Evite guardar no registro compartilhado dados privados de uma requisição ou sessão. Quando a fonte depender de usuário ou locatário, resolva-a em escopo compatível com essa identidade e monte o registro da execução.

[Registro de serviços do host](https://github.com/afernandes/Omni.Report/tree/main/src/Hosting/Reporting.Hosting.AspNetCore) · [Amostra Blazor](https://github.com/afernandes/Omni.Report/blob/main/samples/Reporting.Samples.BlazorServer/Program.cs) · [Amostra MAUI](https://github.com/afernandes/Omni.Report/tree/main/samples/Reporting.Samples.MauiHybrid)
