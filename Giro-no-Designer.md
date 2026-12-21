# Giro interativo e componentes externos

[Execute o aplicativo de exemplos](Primeiros-passos) e abra `/designer`. Os exemplos desta página usam o código da `main` a partir do [PR #373](https://github.com/afernandes/Omni.Report/pull/373).

| Quero fazer | Exemplo |
| --- | --- |
| Girar um texto simples por registro | [36 · Etiquetas](Rotacao-de-texto) |
| Preservar a seleção e o link de cada trecho | [36B · Rich Text](Rotacao-de-texto#texto-formatado) |
| Girar um logotipo, Code 128 ou QR Code | [36C · Imagens e códigos](Rotacao-de-imagens-e-codigos) |
| Girar a etiqueta inteira com uma origem comum | [36D · Etiquetas agrupadas](Agrupamento-e-rotacao-de-conteineres) |
| Habilitar o giro no meu componente | [29 · Selo de vencimento](#componente-externo) |

## Designer

Selecione um controle no exemplo **29 · Expiry badge**, **36 · Etiquetas rotacionadas**, **36B · Texto formatado girado** ou **36C · Imagens e códigos girados**.

- O botão circular aparece acima do controle selecionado. A área de interação mantém 24 px ao alterar o zoom. O giro modifica o conteúdo dentro da caixa e mantém as bordas, o tamanho e a posição.
- Arraste ao redor do centro. O indicador acompanha o ângulo durante o movimento. Para texto simples, mantenha Shift pressionado para encaixar em múltiplos de 15°. Imagens, códigos e texto formatado usam quartos de volta. Quando a altura automática permite apenas meia-volta, o passo é de 180°.
- Use Tab para focar o manipulador e consulte os atalhos abaixo. Soltar o ponteiro confirma a edição. Esc durante o arraste cancela sem criar uma entrada no histórico.
- O selo de vencimento demonstra como um componente da aplicação oferece ângulos livres.
- Use Ctrl ou Shift ao clicar para selecionar vários controles. O manipulador aplica o mesmo ângulo a todos, cada um em sua própria caixa. Vale a restrição mais forte da seleção. Um único desfazer restaura os ângulos individuais.

| Ação | Comportamento |
| --- | --- |
| Clique no manipulador | Avança até o próximo quarto de volta ou meia-volta permitido |
| Direita ou cima | Avança 1° ou um passo permitido |
| Esquerda ou baixo | Recua 1° ou um passo permitido |
| Shift + seta | Ajusta 15° no modo livre |
| Page Up / Page Down | Avança ou recua 90° ou 180° conforme a restrição |
| Enter ou Espaço | Avança um quarto de volta ou meia-volta |
| Home / End | Vai a 0° ou ao último grau inteiro permitido |
| Ctrl+Z / Ctrl+Y | Desfaz ou refaz a operação |

Se um dos componentes estiver bloqueado, sem suporte a rotação, com uma expressão em `Angle` ou com uma restrição incompatível, o manipulador fica indisponível. Edite a expressão pelo **fx**. A partir do [PR #374](https://github.com/afernandes/Omni.Report/pull/374), entre no grupo com **Enter** ou dois cliques para manipular os filhos no nível ativo. Veja [agrupamento e rotação de contêineres](Agrupamento-e-rotacao-de-conteineres).

### Como conferir o resultado

Selecione o título e um código de barras do exemplo 36C. Arraste até perto de 90°. O ângulo comum passa a 90° e as caixas continuam nas posições originais. Use Ctrl+Z para desfazer. Já o botão na barra de formatação soma 90° a cada orientação individual. Se quiser definir um valor absoluto, use a lista da barra ou o manipulador.

## Componente externo

Se ainda não criou uma biblioteca, siga o [tutorial de componentes externos](Criar-componentes-de-relatorio). Para um componente que projeta um controle nativo, derive de `RotatableReportComponentElement`. A classe base oferece `Angle` e aceita quartos de volta por padrão. Habilite `AllowFreeRotation` somente se a representação nativa admitir o ângulo escolhido. O motor valida a projeção depois de avaliar as expressões.

```csharp
using System.Globalization;
using Reporting.Components;
using Reporting.Elements;

[ReportComponent("warehouse.stamp", "Warehouse stamp", "box")]
public sealed record WarehouseStamp : RotatableReportComponentElement
{
    protected override bool AllowFreeRotation => true;

    public override ReportElement CreateVisual(CultureInfo culture) =>
        new LabelElement { Text = "Checked" };
}
```

Registre o tipo no catálogo do host, por exemplo com `ReportComponentCatalog.Empty.With<WarehouseStamp>()`. Use o mesmo catálogo para reabrir a definição. O componente herda o editor de ângulo e o manipulador. O contrato `IRotationTarget` expõe o ângulo, a capacidade de giro livre, a cópia imutável e a validação. O Designer não precisa conhecer o tipo concreto do componente.

## Code First e Canvas Low Level

O exemplo 29 oferece duas sobrecargas de `ExpiryBadge` no namespace `Reporting.Samples.ExpiryBadge`. No Code First, o ângulo pode ser literal ou associado a uma expressão.

```csharp
using Reporting.CodeFirst;
using Reporting.Samples.ExpiryBadge;

var report = ReportBuilder.Create("Expiry")
    .Detail(b => b.Height(40)
        .ExpiryBadge(new DateOnly(2030, 6, 30))
        .Bounds(4, 4, 64, 30)
        .Angle(23.5))
    .Build();
```

No callback de desenho do Canvas, forneça o valor já calculado e as coordenadas físicas. O exemplo compartilha a formatação da data com o componente e usa `page.Context` para desenhar a borda e o texto.

```csharp
using Reporting.Geometry;
using Reporting.Samples.ExpiryBadge;

var bounds = new Rectangle(4.Mm(), 4.Mm(), 64.Mm(), 30.Mm());
page.ExpiryBadge(bounds, new DateOnly(2030, 6, 30), angle: 23.5);
```

O método do Canvas pertence ao exemplo. A biblioteca de desenho permanece independente do Core. Componentes novos precisam oferecer sua própria rotina de desenho direto quando desejarem esse tipo de autoria.

Consulte [o selo](https://github.com/afernandes/Omni.Report/blob/main/samples/Reporting.Samples.ExpiryBadge/ExpiryBadgeElement.cs), [as duas extensões](https://github.com/afernandes/Omni.Report/blob/main/samples/Reporting.Samples.ExpiryBadge/ExpiryBadgeExtensions.cs) e [os testes de persistência e paridade](https://github.com/afernandes/Omni.Report/blob/main/tests/Blazor/Reporting.Designer.Blazor.Tests/Features/Creation/ExpiryBadgeTests.cs).
