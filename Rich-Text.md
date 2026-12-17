> Este guia acompanha o [PR #359](https://github.com/afernandes/Omni.Report/pull/359) na [revisão documentada](https://github.com/afernandes/Omni.Report/tree/faeb155978650690024328aba495c5b3558893af). Use o SDK .NET 10 e os projetos dessa revisão. O pacote NuGet 0.1.1 é anterior ao Rich Text.

Use o exemplo 32 para destacar valores dentro de uma frase, o 33 para distribuir um texto longo entre páginas e o 34 para repetir um modelo de célula com dados e ações diferentes. Todos usam dados locais fictícios. Os valores monetários são calculados em `decimal` e exibidos em pt-BR.

## Abrir no navegador

Na raiz do repositório, execute o aplicativo de demonstração.

```powershell
dotnet run --project samples/Reporting.Samples.BlazorServer --no-launch-profile --urls http://127.0.0.1:5187
```

No menu **Rich Text**, escolha um dos três relatórios. Para editar, abra [Designer](http://127.0.0.1:5187/designer?culture=pt-BR&ui-culture=pt-BR), escolha o botão numerado na barra de exemplos e abra **Prévia**. Para voltar à autoria, escolha **Layout**. Uma caixa com vários trechos pode ser editada em **Propriedades → Dados → Texto formatado**. Consulte também o [guia do editor](Rich-Text-no-Designer).

| Exemplo no Viewer local | O que conferir |
|---|---|
| [32 · Rich receipt](http://127.0.0.1:5187/report/rich-text/rich-receipt) | Pesquise `Receipt #1041`. A ocorrência atravessa o texto normal e o número em negrito. Confira o desconto de R$ 20,00 e o total de R$ 139,90. |
| [33 · Rich contract](http://127.0.0.1:5187/report/rich-text/rich-contract) | Siga a cláusula 6 até a página seguinte e clique em **Back to parties** ao final. Com Arial e Skia, a referência local tem duas páginas. |
| [34 · Rich Tablix](http://127.0.0.1:5187/report/rich-text/rich-tablix) | Compare **Discount applied** e **Full price**. Abra **Open receipt #1042**, confira Leo Silva e R$ 34,90, volte e abra o recibo 1045 de Ina Costa. |


## 32 · Recibo com valor em destaque

![Recibo da Maya Chen com desconto e total pago](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/images/rich-text/receipt.png)

O [recibo completo](https://github.com/afernandes/Omni.Report/blob/faeb155978650690024328aba495c5b3558893af/samples/Reporting.Samples.CodeFirst/Reports/Sample32_RichReceipt.cs) calcula o total em decimal antes de formatar o valor. Compare o pedido 1041, com desconto, ao 1042, sem desconto. A cor do desconto é calculada para o registro atual.

## 33 · Contrato com várias páginas

![Primeira página do contrato com trechos em negrito e rodapé numerado](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/images/rich-text/contract.png)

O [contrato](https://github.com/afernandes/Omni.Report/blob/faeb155978650690024328aba495c5b3558893af/samples/Reporting.Samples.CodeFirst/Reports/Sample33_RichContract.cs) contém uma caixa com crescimento e quebra habilitados. Os parágrafos controlam recuo e espaçamento. O cabeçalho e o rodapé ficam em bandas próprias. Use a mesma fonte e o mesmo medidor na prévia e na geração do PDF.

## 34 · Tablix com recibo por registro

![Cinco linhas com pagamentos, descontos e links próprios](https://raw.githubusercontent.com/wiki/afernandes/Omni.Report/images/rich-text/tablix.png)

O [modelo da tabela](https://github.com/afernandes/Omni.Report/blob/faeb155978650690024328aba495c5b3558893af/samples/Reporting.Samples.CodeFirst/Reports/Sample34_RichTablix.cs) contém uma linha de cabeçalho e uma de detalhe. Cada registro fornece a expressão do valor, a cor e o identificador enviado ao relatório de destino. Veja também o [editor visual do Tablix](Editor-visual-do-Tablix).

## Escolha o próximo tutorial

- [Editar campos, parágrafos, ações e expressões no Designer](Rich-Text-no-Designer)
- [Gerar PDFs com Code First e Canvas Low Level](Rich-Text-em-CSharp)
- [Pesquisar, exportar, salvar e medir o desempenho](Rich-Text-saidas)
