# Personalizar o ícone SVG de um componente

Para trocar o ícone, **substitua o conteúdo do arquivo `<Nome>Icon.svg`, mantenha o nome e recompile a biblioteca**. O Designer mostra o ícone na caixa de ferramentas, na árvore **Estrutura** e no cabeçalho de **Propriedades**. O desenho do componente na página e no PDF continua sob controle do código do componente.

Use os [templates e o Designer do PR #330](Template-de-biblioteca-de-componentes). Se a biblioteca já existe, vá direto ao exemplo correspondente. Se você ainda vai criá-la, execute os dois exemplos na ordem abaixo.

## 1. Template de biblioteca · calendário azul

No Visual Studio, crie um projeto **Omni.Report · Report Component Library** chamado `Northwind.Wizard.Components`. Preencha **Component name** com `RenewalStamp` e **Persistent component ID** com `northwind.renewal-stamp`. A alternativa pelo terminal é executar este comando na pasta da solução.

```powershell
dotnet new omni-report-componentlib -n Northwind.Wizard.Components --component-name RenewalStamp --component-id northwind.renewal-stamp
```

Abra a pasta **Northwind.Wizard.Components** e substitua todo o conteúdo de **RenewalStampIcon.svg** pelo calendário abaixo. Deixe `RenewalStampElement.resx` como foi gerado.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
     stroke="#2563eb" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
  <rect x="3" y="5" width="18" height="16" rx="2"/>
  <path d="M7 3v4 M17 3v4 M3 10h18 M8 15l3 3 5-5"/>
</svg>
```

## 2. Template de item · escudo verde

Abra o terminal **na pasta que contém Northwind.Wizard.Components.csproj**. Use o mesmo namespace da biblioteca e um identificador próprio para o novo componente.

```powershell
dotnet new omni-report-component -n WarrantyBadge --namespace Northwind.Wizard.Components --component-id northwind.warranty-badge
```

Substitua o conteúdo de **WarrantyBadgeIcon.svg** pelo escudo abaixo. O arquivo `WarrantyBadgeElement.resx` aponta para esse SVG. O calendário do primeiro componente permanece intacto.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
     stroke="#0d9488" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
  <path d="M12 2 3 6v6q0 6 9 10 9-4 9-10V6Z"/>
  <path d="M8 12l3 3 5-6"/>
</svg>
```

## Conferir no Designer

1. Salve os arquivos em UTF-8 e execute `dotnet build -c Release` na pasta da biblioteca.
2. Confira o [registro dos dois tipos no catálogo](Template-de-biblioteca-de-componentes). Se já estão registrados, a troca do SVG dispensa alterações no C# e no identificador persistente.
3. Recompile e reinicie o aplicativo que hospeda o Designer. Se ele consome a biblioteca por NuGet, atualize a referência para a versão recompilada.
4. Em **Caixa de ferramentas → Extensões**, procure o calendário azul em **RenewalStamp** e o escudo verde em **WarrantyBadge**. Adicione os dois à banda, confira **Estrutura** e selecione cada um para comparar o ícone em **Propriedades**.

## Bibliotecas criadas antes do suporte a SVG

Para um componente chamado `RenewalStampElement`, copie o [recurso do template](https://github.com/afernandes/Omni.Report/blob/eea32b5be9b2aeaea2e530dad07cd2e3aeca1581/templates/component-library/SampleBadgeElement.resx) para `RenewalStampElement.resx` ao lado de `RenewalStampElement.cs`. Dentro do recurso, troque apenas `SampleBadgeIcon.svg` por `RenewalStampIcon.svg`. Crie esse SVG na mesma pasta usando o primeiro exemplo. Preserve a chave `ToolboxIcon` e a referência de texto em UTF-8. Não é preciso gerar a classe de novo.

O SDK incorpora o texto do SVG à biblioteca durante a compilação. O [Designer procura o recurso pelo tipo](https://github.com/afernandes/Omni.Report/blob/eea32b5be9b2aeaea2e530dad07cd2e3aeca1581/src/Blazor/Reporting.Designer.Blazor/Icons/ComponentIconResource.cs) e exibe a imagem sem exigir uma pasta pública no aplicativo.

| Sintoma | O que conferir |
|---|---|
| Só foram gerados arquivos C# | Instale o pacote do PR #330. Atualizar os templates afeta as próximas criações. Para classes existentes, siga a adaptação acima. |
| Aparece o ícone do catálogo | Confira o namespace da classe, o nome do `.resx` e a chave `ToolboxIcon`. Quando o recurso está ausente ou vazio, vale o terceiro argumento de `[ReportComponent]`. |
| O ícone está vazio ou cortado | Abra o SVG no navegador. Use um desenho simples com `viewBox`, cores explícitas e sem dependências externas. O Designer usa uma imagem, por isso o CSS da página não controla os traços internos. |
| Ainda aparece a versão anterior | Confirme que o aplicativo carregou a biblioteca recompilada e reinicie o host. O Designer mantém o ícone em memória por tipo. |

[Como criar o componente e definir seu desenho](Criar-componentes-de-relatorio) · [Designer visual](Designer-visual)
