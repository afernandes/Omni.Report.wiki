[Início](Home) › [Códigos de barras](Codigos-de-barras) · [Data Matrix](Data-Matrix) · [GS1](GS1) · [Digital Link](GS1-Digital-Link) · [Etiquetas 37–39](Etiquetas-GS1)

A [sintaxe GS1 Digital Link 1.7.0](https://ref.gs1.org/standards/digital-link/uri-syntax/1.7.0/) permite compartilhar os dados por uma URI. O Omni.Report gera a forma não comprimida com a chave 01. O QR Code ou Data Matrix contém a URI em modo comum, sem FNC1. O domínio de demonstração `example.org` é fictício. Um serviço que responda aos links é responsabilidade de quem publica as etiquetas.

### Configurar o domínio

No ASP.NET Core com Reporting.Hosting, configure o serviço no ponto de composição da aplicação.

```csharp
using Reporting.Hosting;

builder.Services.AddReporting(options =>
    options.UseDigitalLink("https://example.org/products"));
```

Em um host Blazor que já configura o Designer separadamente, registre a mesma configuração diretamente na injeção de dependências. Use uma das duas formas.

```csharp
using Reporting.Barcode.Gs1;

builder.Services.AddSingleton(new Gs1DigitalLink("https://example.org/products"));
```

A base aceita um domínio HTTPS e um prefixo opcional com segmentos simples. Use nomes DNS ASCII, sem porta explícita, credenciais, consulta, fragmento, percentuais ou segmentos de navegação. A base tem limite de 512 caracteres. A aplicação pode informar uma instância de `Gs1DigitalLink` em `PaginationRequest.DigitalLink` para uma execução específica. O pedido tem precedência sobre o paginador. Sem base, o diagnóstico `GS112` impede o desenho. O relatório não pode apontar para outro domínio.

### Montar no Designer

1. Na Caixa de ferramentas, insira **QR Code** ou **Código de barras**. No segundo caso, abra o editor e escolha **Data Matrix**.
2. Em **Formato do conteúdo**, escolha **GS1 Digital Link**. Confira o endereço da aplicação.
3. Em **Conteúdo**, cole `(17)271231(01)09520123456788(10)A/B%?&(21)00123`. Clique em **Separar em campos** para editar os valores individualmente. Para valores que contêm parênteses, adicione cada campo manualmente.
4. Use as setas para mudar a ordem das linhas. Confira o resultado e experimente **Desfazer** e **Refazer**. A ordem visual não altera a ordem na URI. A divisão é oferecida apenas para uma entrada literal válida, evitando transformar o resultado de uma expressão em valores fixos.
5. Para usar dados do exemplo 27, substitua o lote por `Fields.Sku`, ative **fx**, clique em **Testar com dados do relatório** e alterne entre registros.
6. Confira o tamanho da URL em bytes, a matriz e os pontos por módulo. A prévia mostra a URL como texto selecionável. Confira os dados antes de aplicar, pois o conteúdo será público para qualquer leitor da etiqueta.

Com o lote original e a base sem prefixo do exemplo Blazor, o resultado é o seguinte.

```text
https://example.org/01/09520123456788/10/A%2FB%25%3F%26/21/00123?17=271231
```

O caminho contém GTIN, lote e série, nessa ordem. Produção, consumo preferencial e validade vão na consulta como 11, 15 e 17. Informe valores originais. Por exemplo, uma barra vira `%2F`, enquanto o texto literal `%2F` vira `%252F`. Os valores isolados `.` e `..` são rejeitados nos qualificadores para evitar que um navegador altere o caminho. Não há consulta de rede na montagem, prévia ou impressão.

### Autoria fluente

```csharp
using Reporting.CodeFirst;
using Reporting.Elements;

var report = ReportBuilder.Create("Products")
    .UseDigitalLink("https://example.org")
    .DataSource("Items", new[] { new { Lot = "A/B%?&", Serial = "00123" } })
    .DetailDataSet("Items")
    .Detail(d => d.Height(45)
        .DigitalLink(fields => fields
            .Value("01", "09520123456788")
            .Bind("10", "Fields.Lot")
            .Bind("21", "Fields.Serial")
            .Value("17", "271231"), Reporting.Elements.BarcodeSymbology.QrCode)
        .Bounds(0, 0, 38, 38))
    .Build();

var document = await report.PaginateAsync();
```

Troque o portador para `Reporting.Elements.BarcodeSymbology.DataMatrix` para usar ECC200 comum. Para QR, o argumento `correction` seleciona a correção de erros. Quando a etiqueta for de varejo, selecione `profile: BarcodeApplicationProfile.RetailPointOfSale` e ajuste a caixa para obter módulos entre 0,396 e 0,743 mm. O QR usa quatro módulos em branco de cada lado e o Data Matrix usa no mínimo um.

### Canvas e codificação independente

```csharp
using Reporting.Barcode.Gs1;
using Reporting.Geometry;
using Reporting.Rendering.Fluent;

static void DrawProduct(CanvasPage page, string lot)
{
    var resolver = new Gs1DigitalLink("https://example.org");
    var data = Gs1Validator.Validate(
        [new("01", "09520123456788"), new("10", lot)],
        Gs1Target.DigitalLinkQr).EnsureValid();
    page.Gs1(data, new Rectangle(Unit.FromMm(5), Unit.FromMm(5),
        Unit.FromMm(38), Unit.FromMm(38)), digitalLink: resolver);
}
```

A extensão `page.Gs1` fica em Reporting.Layout. No Canvas mínimo, use `Gs1Encoder.Encode(data, digitalLink: resolver)` e passe a geometria a `page.MatrixCode`, como no [exemplo de Canvas com elementos GS1](GS1). O endereço está em `result.DigitalLinkUri`. Para obter apenas o texto, use `resolver.Build(data)`. Para ECC200 escolha `Gs1Target.DigitalLinkDataMatrix`.

### Persistência e interoperabilidade

O JSON nativo, pacote, REPX e REPJSON guardam os campos e vínculos. O RDL usa a propriedade personalizada `omni:DigitalLink`. Leitores externos recebem um texto de identificação. O exportador emite `RDL_DIGITALLINK` e o modo estrito cancela antes de gravar. Reabrir o modelo em outro host usa a base daquele host. O REPDOC preserva o desenho pronto com o endereço já codificado. Regere o documento se trocar de domínio.


## Conferir o resultado

Abra o [exemplo 39](Etiquetas-GS1) e leia os dois símbolos. No primeiro registro, o leitor linear deve devolver `9520123456788`. O QR deve devolver `https://example.org/01/09520123456788/10/L000001/21/000001`. O zero inicial completa o GTIN de 14 posições. Na segunda página, lote e série mudam e o GTIN permanece igual.

Para usar o endereço de produção, substitua a base no host, gere um novo documento e confira a URL completa antes de imprimir. Consulte [identificadores aceitos e tratamento de falhas](GS1) e [validação independente](Etiquetas-GS1).

---

[Galeria](Galeria-e-exemplos) · [Rotação de códigos](Rotacao-de-imagens-e-codigos) · [Canvas e documentos](Canvas-e-documentos) · [Implementação no PR #378](https://github.com/afernandes/Omni.Report/pull/378)
