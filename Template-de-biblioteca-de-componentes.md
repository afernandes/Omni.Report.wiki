# Criar uma biblioteca de componentes no Visual Studio ou com dotnet new

Use este modelo para que sua biblioteca ofereça o mesmo componente no Designer e no Code First. Ao concluir o tutorial, você terá um componente **RenewalStamp** com uma legenda editável, um método fluente para inseri-lo em uma banda e um identificador que permite reabrir relatórios salvos.

[Personalizar ícones SVG nos dois templates](Icones-SVG-de-componentes)

## 1. Instalar o template e preparar as dependências

Requisitos: SDK .NET 10 e, para seguir o fluxo gráfico, Visual Studio com suporte a .NET 10. Os comandos abaixo usam PowerShell. A versão de desenvolvimento usada pelo [PR #330](https://github.com/afernandes/Omni.Report/pull/330) é `0.2.0-alpha`. A release `0.1.1` é anterior à API de componentes externos.

Se já possui o Designer e o motor dessa revisão, [baixe apenas o pacote dos dois templates](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/pr-330/AndersonN.Omni.Report.Templates.0.2.0-alpha.nupkg), salve em `./omni-feed` e execute as duas últimas linhas abaixo.

Para preparar todo o ambiente, baixe o artefato **nupkgs** da [execução de CI do PR](https://github.com/afernandes/Omni.Report/actions/runs/48869136963) e extraia-o em uma pasta. Se estiver usando o GitHub CLI, os comandos abaixo baixam o artefato, instalam o template e listam o modelo:

```powershell
gh run download 48869136963 --repo afernandes/Omni.Report --name nupkgs --dir ./omni-feed
dotnet new install ./omni-feed/AndersonN.Omni.Report.Templates.0.2.0-alpha.nupkg --force
dotnet new list omni-report-component
```

O pacote contém os dois templates. Use os arquivos desta execução inclusive para o Designer. Builds anteriores também usam a versão de desenvolvimento `0.2.0-alpha`. A opção `--force` reinstala o pacote de templates. Se já usou outro build com a mesma versão, restaure em uma pasta de pacotes nova com `$env:NUGET_PACKAGES = Join-Path $PWD ".nuget-svg"` no terminal de validação.

Adicione a pasta extraída às origens de pacote da solução consumidora. No Visual Studio, abra **Ferramentas → Opções → Gerenciador de Pacotes NuGet → Origens do Pacote**. Mantenha também o nuget.org para as dependências de terceiros. O comando de instalação disponibiliza o modelo no assistente. A origem local permite restaurar o pacote Code First e suas dependências **depois** que o projeto é gerado.

Se o artefato de CI tiver expirado, use o checkout do PR e execute `dotnet pack OmniReport.slnx -c Release -o ./omni-feed` no ambiente de build da solução. [Preparar o ambiente](Desenvolvimento-e-contribuicao).

## 2. Criar pelo Visual Studio

1. Selecione **Criar um novo projeto** e pesquise por **Omni.Report**. Escolha **Omni.Report · Report Component Library** e clique em **Próximo**. Se a janela já estava aberta durante a instalação e o modelo ainda não aparecer, reabra-a e limpe os filtros.
2. No campo **Nome do projeto**, informe `Northwind.Wizard.Components`. Escolha a pasta da solução e avance.
3. Em **Informações adicionais**, preencha **Component name** com `RenewalStamp` e **Persistent component ID** com `northwind.renewal-stamp`. Clique em **Criar** e compile a solução. Use um nome válido em C# e um identificador único no catálogo do seu aplicativo. Preserve esse identificador quando renomear a classe.

![Modelo Omni.Report selecionado na tela Criar um novo projeto](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/template-biblioteca-visual-studio.png)

![Campos Component name e Persistent component ID preenchidos no assistente](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/arquivos/template-biblioteca-parametros.png)

### Alternativa pela linha de comando

Para criar o mesmo projeto em uma pasta nova:

```powershell
dotnet new omni-report-componentlib -n Northwind.Wizard.Components --component-name RenewalStamp --component-id northwind.renewal-stamp
dotnet build ./Northwind.Wizard.Components -c Release
```

O projeto inclui `RenewalStampIcon.svg` e `RenewalStampElement.resx`. Para trocar o ícone, edite o SVG e mantenha o nome do arquivo.

## Adicionar um segundo componente à biblioteca

Execute o comando **na pasta que contém o arquivo de projeto**. Por exemplo, se a biblioteca `Northwind.Wizard.Components` já possui `RenewalStamp`, acrescente um selo de garantia:

```powershell
dotnet new omni-report-component -n WarrantyBadge --namespace Northwind.Wizard.Components --component-id northwind.warranty-badge
dotnet build -c Release
```

O item cria `WarrantyBadgeElement.cs`, `WarrantyBadgeExtensions.cs`, `WarrantyBadgeIcon.svg` e `WarrantyBadgeElement.resx`. [Personalizar ícones SVG nos dois templates](Icones-SVG-de-componentes). O SDK inclui esses fontes na compilação da biblioteca. Use um nome de tipo válido em C#, o namespace real da biblioteca e um identificador persistente diferente para cada componente. Use `--dry-run` para conferir os caminhos antes da geração. Se já houver arquivos que seriam sobrescritos, a CLI interrompe a operação.

Registre os dois tipos no catálogo usado pela toolbox e pelos leitores REPX e REPJSON:

```csharp
using Northwind.Wizard.Components;
using Reporting.Components;

var catalog = ReportComponentCatalog.Empty
    .With<RenewalStampElement>()
    .With<WarrantyBadgeElement>();
```

No Code First, ambos ficam disponíveis na mesma banda:

```csharp
using Northwind.Wizard.Components;
using Reporting.CodeFirst;

var report = ReportBuilder.Create("Contracts")
    .Detail(detail =>
    {
        detail.Height(32);
        detail.RenewalStamp("Original warranty").At(0, 0);
        detail.WarrantyBadge("Renewed contract").At(0, 15);
    })
    .Build();
```

## 3. Usar no aplicativo

Adicione uma referência à biblioteca gerada. O arquivo `RenewalStampElement.cs` define a propriedade `Caption` e o desenho. O arquivo `RenewalStampExtensions.cs` fornece o método fluente.

```csharp
using Northwind.Wizard.Components;
using Reporting.CodeFirst;

var report = ReportBuilder.Create("Renewals")
    .Detail(detail => detail.Height(24).RenewalStamp("Renewal approved").At(8, 4))
    .Build();
```

Para editar o relatório no Designer, configure o catálogo no host. Para abrir um arquivo em outro processo, registre ali o mesmo componente.

```csharp
using Northwind.Wizard.Components;
using Reporting.Components;
using Reporting.Designer.Blazor.ViewModels;
using Reporting.Serialization;

var catalog = ReportComponentCatalog.Empty.With<RenewalStampElement>();
var state = new DesignerState { Components = catalog };
state.LoadDefinition(report.Definition);
var xml = new RepxSerializer(migrations: null, components: catalog);
var json = new RepJsonSerializer(catalog);
```

Passe `state` ao `ReportDesigner` em `InitialState`. Abra a prévia e confira **Renewal approved**. Volte ao layout, insira outra instância pela toolbox em **Extensões**, mude **Caption** e confira os dois textos. Salve em REPX e REPJSON, reabra cada arquivo e exporte para PDF. A ausência do registro ao reabrir gera um diagnóstico que identifica o componente.

[Criar propriedades e personalizar o desenho](Criar-componentes-de-relatorio) · [Editar propriedades e registrar editores](PropertyGrid-e-editores) · [Exemplo do selo de vencimento](Selo-de-vencimento)

[Fontes do modelo nesta revisão](https://github.com/afernandes/Omni.Report/tree/eea32b5be9b2aeaea2e530dad07cd2e3aeca1581/templates)
