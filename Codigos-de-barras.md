[Início](Home) › [Códigos de barras](Codigos-de-barras) · [Data Matrix](Data-Matrix) · [GS1](GS1) · [Digital Link](GS1-Digital-Link) · [Etiquetas 37–39](Etiquetas-GS1)

## Qual código escolher?

| Objetivo | Escolha | Comece por |
| --- | --- | --- |
| Identificar uma posição de estoque ou peça | Data Matrix ECC200 comum | [Criar um símbolo e testar por registro](Data-Matrix) |
| Identificar um volume pelo SSCC | GS1-128 | [Elementos GS1](GS1) e exemplo 37 |
| Rastrear produto por lote, validade e série | GS1 DataMatrix | [Campos GS1 e expressões](GS1) e exemplo 38 |
| Manter o EAN-13 no caixa e oferecer uma URL no celular | EAN-13 e QR Code GS1 Digital Link | [Configurar o domínio](GS1-Digital-Link) e exemplo 39 |
| Usar uma URI em Data Matrix | GS1 Digital Link em Data Matrix | [Configuração e leitura](GS1-Digital-Link) |

## Primeira etiqueta em cinco minutos

1. Na raiz do código-fonte da `main` com o .NET 10, execute `dotnet run --project samples/Reporting.Samples.BlazorServer`.
2. Abra o endereço informado pelo terminal e acesse `/designer`. Selecione **38 · Product traceability** e abra a matriz com dois cliques.
3. Confira o vínculo do lote com `Fields.Lot`. Use **Testar com dados do relatório** e compare o primeiro registro com o segundo. A mudança de `L000001` para `L000002` deve acompanhar a série.
4. Compare a quantidade de pontos por módulo nas resoluções disponíveis e confira a margem livre. A análise de DPI é uma simulação. Aplique e abra **Prévia** para ver as páginas.
5. Compare com `/report/gs1-traceability` e `/report/gs1-traceability-canvas`. Use o [tutorial de etiquetas](Etiquetas-GS1) para gerar PDFs, reabrir REPDOC e conferir os valores com um leitor.

## Diagnóstico rápido

| Sintoma | Ação |
| --- | --- |
| O leitor devolve os parênteses literalmente | Confira **Formato do conteúdo**. Um código comum não ativa GS1 pela aparência do texto. |
| O lote perdeu zeros | Mantenha lote e série como texto desde a fonte de dados. |
| O conteúdo cabe em um registro e falha em outro | Teste o registro mais longo em modo automático e verifique a capacidade da matriz fixa. |
| O código aparece no PDF, mas a captura da tela não é lida | Aumente o zoom do Viewer. Para impressão, valide o tamanho físico e os pontos por módulo com escala de 100%. |
| O Digital Link está sem domínio | Configure `UseDigitalLink` no host e gere novamente o documento. |
| A impressora só oferece A4 | Configure a mídia no driver e confira a largura impressa com ajuste à página desativado. |

Os exemplos usam identificadores fictícios. A leitura digital permite verificar o conteúdo. Para homologar uma etiqueta, teste também o equipamento e a mídia reais.

---

[Galeria](Galeria-e-exemplos) · [Rotação de códigos](Rotacao-de-imagens-e-codigos) · [Canvas e documentos](Canvas-e-documentos) · [Implementação no PR #378](https://github.com/afernandes/Omni.Report/pull/378)
