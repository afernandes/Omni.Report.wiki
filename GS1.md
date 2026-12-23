[Início](Home) › [Códigos de barras](Codigos-de-barras) · [Data Matrix](Data-Matrix) · [GS1](GS1) · [Digital Link](GS1-Digital-Link) · [Etiquetas 37–39](Etiquetas-GS1)

Os [exemplos 37, 38 e 39](Etiquetas-GS1) demonstram impressão e leitura em três resoluções. O Omni.Report permite validar os dados e desenhar etiquetas no Designer, no Code First e no Canvas. O modo comum continua sendo o padrão, inclusive quando o texto começa com parênteses.

**Escolha do símbolo** — use GS1 DataMatrix para uma matriz ECC200 compacta e GS1-128 para barras lineares. Selecione explicitamente o formato Elementos GS1. Para gravar uma URL HTTPS, escolha **GS1 Digital Link** em QR Code ou Data Matrix. A aplicação precisa fornecer a base HTTPS.

## Designer

1. Abra um código de barras com dois cliques e escolha Data Matrix ou Code 128. Em **Formato do conteúdo**, escolha **Elementos GS1**.
2. Para uma conferência rápida, informe `(01)09520123456788(10)0007` em **Conteúdo**. Também é possível usar `Fields.Label` ou `Parameters.Label` com a cadeia inteira.
3. Para montar os dados separadamente, use **Adicionar campo GS1**. Adicione 01 com o literal `09520123456788`. Adicione 10, ative **fx** e digite `Fields.Lot`. Enquanto houver campos estruturados, eles substituem a entrada única. Ao remover o último, a entrada única volta a ser usada.
4. Clique em **Testar com dados do relatório** e escolha o registro. Para o lote textual `0007`, confira a legenda `(01)09520123456788(10)0007`. Se houver erro, corrija o primeiro campo indicado e teste novamente.
5. Confira o tamanho do módulo e os pontos por módulo na resolução da impressora. Ajuste a área e o perfil antes de aplicar. A legenda abaixo da prévia permite conferir os valores mesmo com o texto impresso desativado. A opção **Texto** reserva espaço para a legenda no relatório.
6. Para uma etiqueta logística, selecione Code 128 e distribuição geral. Use uma caixa de 110 × 40 mm para o exemplo `(00)106141411234567897`. Confirme as dimensões reais na saída antes de produzir o lote.

O perfil sem restrições adicionais permite validar a sintaxe básica. O perfil de varejo permite Data Matrix e Digital Link em QR ou Data Matrix. O de distribuição geral permite GS1-128 e GS1 DataMatrix. Para Digital Link, informe os campos associados ao GTIN. A validação não acessa a rede.


Veja [como configurar e gerar Digital Link](GS1-Digital-Link) para leitores que esperam uma URL.

## Code First para elementos GS1

```csharp
using Reporting.CodeFirst;
using Reporting.Elements;
using Reporting.Layout;

var report = ReportBuilder.Create("Inventory")
    .DataSource("Items", new[] { new { Lot = "0007" } })
    .DetailDataSet("Items")
    .Detail(d => d.Height(25).DataMatrix("").Gs1(new Gs1Definition
    {
        Fields = new(new Gs1Field[]
        {
            new("01", "09520123456788"),
            new("10", "Fields.Lot", IsExpression: true)
        })
    }).Bounds(0, 0, 40, 20))
    .Build();

var request = new PaginationRequest
{
    Definition = report.Definition,
    DataSources = report.DataSources
};
var element = report.Definition.Detail.Elements.Single();
var result = await new ReportPaginator().TestBarcodeAsync(request, element.Id, 0);
var label = result.Gs1!.EnsureValid().HumanReadable;
var document = await new ReportPaginator().PaginateAsync(request);
```

A definição guarda uma chave estável por linha. A expressão é avaliada uma vez por campo em cada ocorrência da banda. O resultado é dado literal. O JSON nativo, pacote, REPX e REPJSON preservam a configuração. Para Data Matrix em RDL, a extensão do Omni.Report preserva os campos na reabertura pelo próprio produto. Leitores externos podem ignorar a extensão.

## Canvas Low Level

O Canvas recebe valores já resolvidos. O exemplo usa apenas os pacotes Barcode e Canvas com a dependência transitiva Drawing. Aplique as regras de impressão à área efetiva antes do desenho.

```csharp
using Reporting.Barcode;
using Reporting.Barcode.Gs1;
using Reporting.Rendering.Fluent;

static void DrawLabel(CanvasPage page, string lot)
{
    var data = Gs1Validator.Validate(
        [new("01", "09520123456788"), new("10", lot)],
        Gs1Target.DataMatrix).EnsureValid();

    var result = Gs1Encoder.Encode(data);
    var symbol = result.Geometry ?? throw new InvalidDataException(result.ErrorMessage);
    var print = BarcodePrintAnalysis.Measure(symbol, BarcodeFamily.Matrix, 40, 20, 300);
    if (Gs1Encoder.CheckPrint(data, print) is { } issue)
        throw new InvalidDataException(issue.Message);

    page.MatrixCode(symbol.NormalizedBars(), symbol.ViewBoxWidth, symbol.ViewBoxHeight,
        box => box.At(2, 3).Size(40, 20));
}
```

Se a aplicação já referencia Reporting.Layout, a extensão `page.Gs1` reúne essas operações. Ela valida as dimensões, gira os módulos e a legenda e interrompe o desenho antes de emitir tinta em caso de erro. No exemplo abaixo, a caixa tem os eixos invertidos para 90°.

```csharp
using Reporting.Barcode.Gs1;
using Reporting.Geometry;
using Reporting.Rendering.Fluent;

static void DrawPallet(CanvasPage page)
{
    var data = Gs1Validator.Parse("(00)106141411234567897",
        Gs1Target.Code128, Gs1Profile.GeneralDistribution);
    page.Gs1(data, new Rectangle(Unit.FromMm(5), Unit.FromMm(5),
        Unit.FromMm(40), Unit.FromMm(110)), angle: 90, showText: true);
}
```

Para conferir um texto colado, use `Gs1Validator.Parse`. Cada trecho `(AI)` inicia um campo. Se o valor em si contiver parênteses, informe-o como campo estruturado. A legenda não é um formato de persistência. Os tokens separam o FNC1 inicial e os separadores funcionais dos dados. Digital Link não gera esses tokens. Nunca envie a legenda ao codificador comum como substituição do símbolo.

## Capacidade e impressão

O ECC200 inclui a palavra-código 232 na primeira posição e nos separadores funcionais. A seleção automática considera essa sobrecarga. O GS1-128 escolhe entre os conjuntos B e C para reduzir o número de palavras-código e calcula o verificador do símbolo. Os parênteses da legenda não entram na codificação dos AIs.

| Aplicação | Símbolo | Módulo X | Margem mínima |
|---|---|---|---|
| Varejo | GS1 DataMatrix | 0,396 a 0,743 mm | 1 X em cada lado |
| Distribuição geral | GS1 DataMatrix | 0,743 a 0,990 mm | 1 X em cada lado |
| Distribuição geral | GS1-128 | 0,495 a 1,016 mm | 10 X à esquerda e à direita |

O GS1-128 admite até 48 caracteres de dados com AIs e separadores, excluindo o FNC1 inicial. A largura máxima é 165,10 mm com margens. O perfil de distribuição exige 31,75 mm de barras, sem contar a legenda. Aplicamos os limites gerais das [tabelas de especificação GS1](https://ref.gs1.org/standards/genspecs/26.0.0/), sem exceções para embalagens pequenas. O perfil sem restrições adicionais não verifica a faixa de X nem a altura setorial. Evite redimensionar no driver de impressão.

## Regras e tratamento de falhas

| AI | Entrada |
|---|---|
| 00 | SSCC com 18 dígitos e verificador válido. Fora do recorte de varejo e Digital Link. |
| 01 | GTIN com 14 dígitos e verificador válido. Para converter explicitamente um GTIN-8, 12 ou 13 válido, use `Gs1Validator.NormalizeGtin`. |
| 10 e 21 | Lote e série de 1 a 20 caracteres do repertório GS1 X. Preserve os zeros usando texto. |
| 11, 15 e 17 | Produção, consumo preferencial e validade. Aceitam AAMMDD, DateOnly, DateTime ou DateTimeOffset sem mudança de fuso. |

O recorte exige 01 para lote, série ou datas e rejeita qualquer AI repetido. O ano de referência padrão é o ano UTC atual. A janela vai de 49 anos antes até 50 anos depois. Dia 00 representa dia não especificado nestes AIs na sintaxe geral. Não há validação regulatória setorial. A validação do dígito não comprova titularidade.

O primeiro erro invalida o conjunto inteiro. `GS103` identifica um AI catalogado ainda sem suporte e `GS104` um desconhecido. A prévia continua e retém a primeira ocorrência por controle e código para limitar a memória. Os diagnósticos não incluem os valores. Para bloquear um lote, use `StrictBarcodes = true` em `PaginationRequest`. Em `StreamPagesAsync`, o paginador prepara o documento em armazenamento temporário antes de liberar a primeira página. Os códigos `GS115` a `GS121` apontam excesso de dados, largura, margens, altura ou módulo incompatíveis. A aplicação deve aguardar a validação antes de abrir o trabalho de impressão.

## Referências e reprodução

O [dicionário de 27/01/2026](https://github.com/gs1/gs1-syntax-dictionary/tree/2026-01-27) fornece os intervalos de AIs. A [atribuição](https://github.com/afernandes/Omni.Report/blob/main/src/Reporting.Barcode/ATTRIBUTION.md) registra hash, origem e licença. A comparação manual utilizou o [GS1 Barcode Syntax Engine 1.4.1](https://github.com/gs1/gs1-syntax-engine/releases/tag/1.4.1) com 16 entradas. Para repetir, passe as oito entradas válidas e as oito primeiras inválidas de `Gs1ValidatorTests` a `gs1_encoder_setAIdataStr`. Nas válidas, compare `gs1_encoder_getDataStr` com os vetores esperados, onde `^` denota FNC1. Nas inválidas, confira a rejeição. Os testes automatizados usam os vetores fixos, sem carregar a DLL.

```powershell
dotnet test tests/Reporting.Barcode.Tests --filter FullyQualifiedName~Gs1
dotnet test tests/Reporting.CodeFirst.Tests --filter FullyQualifiedName~Gs1
dotnet test tests/Blazor/Reporting.Designer.Blazor.Tests --filter FullyQualifiedName~Gs1
```

## Verificação independente

Os testes em Windows geram uma página por simbologia com quatro rotações. O relatório vincula o lote a um registro e o Canvas usa os mesmos valores resolvidos. O teste compara as coordenadas e reabre o desenho em REPDOC. O verificador usa Edge para SVG, PDFium para PDF e as imagens do Skia e do GDI para conferir a reprodução. Para reproduzir, com as dependências de `tools/quality/fidelity-requirements.txt` e Edge instalados, execute na raiz do repositório.

```powershell
$env:OMNIREPORT_DATAMATRIX_DIR = Join-Path $env:TEMP "omni-gs1"
dotnet test tests/Reporting.Barcode.Tests -c Release
dotnet test tests/Rendering/Reporting.Rendering.Gdi.Tests -c Release
python -B tools/quality/datamatrix.py $env:OMNIREPORT_DATAMATRIX_DIR
```

O ZXing-C++ deve reconhecer `]C1` e `]d2` e devolver os bytes de `010952012345678810ABC1`, seguidos de ASCII 29 e `2112345`. As 32 leituras digitais cobrem 0°, 90°, 180° e 270°. A homologação física continua dependente de mídia, impressora, leitor e verificador de qualidade.

No exemplo 27 do Designer, substitua o conteúdo do código por `(01)09520123456788(10)ABC1(21)12345` no modo Elementos GS1. O leitor independente recuperou os dados dos dois símbolos nas prévias do editor e do relatório no Edge. Na página ajustada à janela, o GS1-128 da caixa de 54 mm ficou abaixo da resolução necessária para leitura da captura. Aumentar o zoom permitiu recuperar os mesmos dados. O zoom muda a amostragem da tela e conserva as dimensões do documento. Essa caixa é pequena demais para o perfil de distribuição geral.

Para Digital Link, o mesmo verificador lê outros 32 símbolos em quatro orientações. As leituras esperadas são `]Q1` no QR Code e `]d1` no Data Matrix. Os bytes devem preservar exatamente a URI, sem FNC1. Na validação local, o GS1 Barcode Syntax Engine 1.4.1 recebeu as 32 URIs lidas por ZXing-C++ via `gs1_encoder_setDataStr`. A chamada `gs1_encoder_getAIdataStr` recuperou `(01)09520123456788(10)A/B%?&(21)00123(11)240229(15)261231(17)271231` em todas elas. A biblioteca nativa é usada apenas nessa conferência independente.

---

[Galeria](Galeria-e-exemplos) · [Rotação de códigos](Rotacao-de-imagens-e-codigos) · [Canvas e documentos](Canvas-e-documentos) · [Implementação no PR #378](https://github.com/afernandes/Omni.Report/pull/378)
