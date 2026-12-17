> Este guia acompanha o [PR #359](https://github.com/afernandes/Omni.Report/pull/359) na [revisão documentada](https://github.com/afernandes/Omni.Report/tree/faeb155978650690024328aba495c5b3558893af). Use o SDK .NET 10 e os projetos dessa revisão. O pacote NuGet 0.1.1 é anterior ao Rich Text.

## Criar um valor destacado dentro de uma frase

Abra o [aplicativo de exemplos](Rich-Text) e entre em **Designer**. O editor usa a caixa de texto da banda. Use o exemplo 01 para criar um conteúdo do zero ou o 32 para editar um recibo pronto.

1. No exemplo **01 · Vendas**, selecione uma caixa de texto da banda **Detalhe**. Pressione **F2** ou dê dois cliques. Para experimentar sem alterar o relatório, use **Esc** ao final.
2. Selecione o conteúdo e escreva `Total ` com um espaço no fim. Em **Dados**, clique em **Total** ou arraste o campo até a posição desejada. Com o campo selecionado, informe `C2` em **Formato**. Use **fx** ou **F8** para editar a expressão do campo.
3. Selecione só a palavra ou o campo que deseja destacar. Escolha fonte, tamanho, cor, fundo e estilos. Sem seleção, as alterações valem para a próxima digitação. **Limpar formatação** recupera o estilo herdado. Fora do editor, a barra principal altera o padrão da caixa.
4. **Enter** inicia outro parágrafo e **Shift+Enter** quebra a linha. Em **Parágrafo**, ajuste alinhamento, recuo, espaçamentos e marcador. A numeração de marcadores é manual. Habilite o crescimento da caixa se o texto puder ocupar mais linhas.
5. **Ctrl+Z** e **Ctrl+Y** atuam no rascunho. Confirme com **Aplicar** ou **Ctrl+Enter**. O Designer registra a edição como uma única operação. Abra a prévia para conferir os valores por registro e a paginação. Salve em `.omnireport` e volte ao conteúdo por **Propriedades → Dados → Texto formatado**.

Campos são unidades inteiras. Digitar chaves no texto cria texto literal. Use o painel de dados ou **fx** para criar valores dinâmicos. Copiar e colar dentro do editor mantém os trechos da última cópia da sessão. Ao colar de outro aplicativo, somente o texto simples entra no relatório. A disponibilidade de campos depende da banda. Para visualizar o valor de cada venda, use o detalhe associado à fonte.

### Expressões e ações por trecho

No exemplo **01 · Vendas**, abra uma caixa da banda **Detalhe**. Digite `Total `, insira o campo **Total** e selecione apenas o campo. Abra **Expressões e ações**.

1. Em **Propriedade**, escolha **Cor do texto** e pressione **fx**. Informe `IIf(Fields.Total > 26, 'Red', 'Blue')`. Use **Testar** em dois registros. O total de 25 aparece em azul e o de 27,40 em vermelho na prévia. A palavra anterior mantém a cor da caixa.
2. Escolha **Hiperlink** e informe `https://example.org/orders`. Para calcular o endereço por registro, use o **fx** ao lado do destino e informe, por exemplo, `Fields.OrderUrl` em uma fonte que contenha esse campo. Para voltar ao valor fixo, escolha **Destino da ação** e **Remover expressão**.
3. Para navegação interna, selecione o título e escreva `orders` em **Marcador**. Em outro trecho escolha **Ir para marcador** e informe `orders` no destino. Na prévia, clique no trecho ou use **Tab** e **Enter**. O foco vai até o título. Para destinos repetidos, use identificadores distintos por registro.
4. Para detalhamento, escolha **Abrir relatório**, informe o identificador permitido pelo host e adicione os parâmetros. O nome pertence ao relatório de destino. O valor é uma expressão no registro de origem. Use **Herdar ação** para retirar a substituição do trecho.

Dentro do editor, um sublinhado azul identifica uma ação, a borda tracejada indica uma expressão e a barra lateral identifica um marcador. A prévia mostra o resultado da avaliação. Se a seleção tiver configurações diferentes, a propriedade editada muda em todos os trechos selecionados.

| Propriedade | Caminho no Code First | Exemplo de expressão |
|---|---|---|
| Cor do texto | `Style.ForeColor` | `IIf(Fields.Total > 26, 'Red', 'Blue')` |
| Fundo | `Style.BackgroundColor` | `IIf(Fields.Total < 0, '#FFF0EF', '#FFFFFF')` |
| Família | `Style.Font.Family` | `'Arial'` |
| Tamanho em pontos | `Style.Font.Size` | `IIf(Fields.Total > 100, 14, 10)` |
| Estilo | `Style.Font.Style` | `IIf(Fields.Total > 100, 'Bold', 'Regular')` |
| Formato do valor | `Style.Format` | `'C2'` |
| Destino da ação | `Action.Target` | `Fields.OrderUrl` |
| Marcador de destino | `Bookmark` | `Concat('order-', Fields.Id)` |

### Controle da navegação pelo aplicativo

O `ReportViewer` e o `ReportDesigner` aceitam `AllowHyperlink` para restringir URLs e `OpenDetailAsync` para abrir um relatório autorizado. Use um catálogo de destinos conhecidos e valide o acesso do usuário ao registro. Um destino dinâmico inválido fica inativo. O botão **Voltar ao relatório** recupera a navegação anterior.

## Testar uma ação com dados reais do exemplo

1. Carregue **34 · Rich Tablix** na barra do Designer e clique em **Prévia**.
2. Na segunda linha, abra **Open receipt #1042**. Confira o nome Leo Silva e o valor R$ 34,90.
3. Volte à lista e abra **Open receipt #1045**. Confira o nome Ina Costa e o valor R$ 79,50.
4. Se o clique funcionar no exemplo e falhar no seu aplicativo, confira o parâmetro `OpenDetailAsync`. O [exemplo de integração em C#](Rich-Text-em-CSharp) mostra onde autorizar o destino.

## Diagnóstico rápido

| Sintoma | O que verificar |
|---|---|
| O campo aparece com chaves | Insira o campo pelo painel de dados ou pelo editor de expressões. |
| A cor mudou na caixa toda | Selecione o campo dentro do editor antes de aplicar o estilo. |
| O parágrafo termina cortado | Confira a altura, o crescimento, a permissão de quebra e os elementos vizinhos. |
| A prévia e o PDF têm quantidades diferentes de páginas | Confira a família instalada, o medidor registrado e as margens nos dois ambientes. |

[Exemplos 32 a 34](Rich-Text) · [Pesquisa e saídas](Rich-Text-saidas)
