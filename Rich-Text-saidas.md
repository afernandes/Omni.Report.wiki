> Guia do [PR #360](https://github.com/afernandes/Omni.Report/pull/360) para .NET 10, na [revisão documentada](https://github.com/afernandes/Omni.Report/tree/3a93ec850e88674fce0429a53798530314c123ec). Use essa revisão do código ou pacotes gerados localmente a partir dela. A versão 0.2.0 foi validada localmente e não foi publicada nesta entrega.

Para girar parágrafos e preservar as áreas de navegação, veja [o exemplo 36B](Rotacao-de-texto#texto-formatado).

## Gerar as quatro saídas de demonstração

```powershell
dotnet run --project samples/Reporting.Samples.CodeFirst -- --sample rich-text out
```

Substitua `rich-text` por `32`, `33` ou `34` para gerar apenas um exemplo. O [gerador](https://github.com/afernandes/Omni.Report/blob/3a93ec850e88674fce0429a53798530314c123ec/samples/Reporting.Samples.CodeFirst/Reports/RichText/RichTextExample.cs) salva cada definição em `.omnireport`, reabre o pacote, associa os dados locais e gera `.repdoc`, PDF e XLSX. Abra o pacote no Designer para editar. O aplicativo reconhece as fontes de demonstração pelo nome. Em uma aplicação própria, forneça os registros e autorize os destinos de navegação no host.

O arquivo `.repdoc` contém o desenho já paginado. A versão Canvas gera os três arquivos de saída com o sufixo `-canvas`. Ela não cria uma definição de bandas editável.

## Pesquisar e copiar

Abra o [recibo 32](Rich-Text) no [ReportViewer](ReportViewer). Pesquise `Receipt #1041`. A ocorrência atravessa o número em negrito. Em SVG, arraste para selecionar e pressione **Ctrl+C**. Para testar a navegação, abra o contrato 33 e acione **Back to parties** na última página com o mouse ou com **Tab** e **Enter**.

O motor determina as quebras antes de gerar a página. Cada fragmento conhece seu intervalo de caracteres, retângulo, fonte, cores e destino de navegação. O Viewer e o PDF utilizam os mesmos limites visíveis, incluindo os recortes da caixa. Os documentos editáveis usam a grade das caixas e mantêm o texto em ordem lógica.

| Saída | Comportamento | Limites |
|---|---|---|
| Viewer SVG | Busca na caixa inteira e destaca as partes da ocorrência selecionada. Usa as métricas do navegador para refinar o destaque. Copiar dentro de um bloco identificado preserva as quebras explícitas. | Se a seleção atravessar caixas ou a estrutura SVG for ambígua, vale a cópia nativa do navegador. A busca não une caixas nem páginas. |
| Viewer PNG | A pesquisa e os links utilizam a geometria dos fragmentos. | O destaque abrange o fragmento, sem seleção de caracteres na imagem. |
| PDF | Texto vetorial extraível. URLs absolutas permitidas e referências a marcadores se tornam anotações. | A abertura depende do leitor de PDF. O callback de detalhamento pertence à aplicação. |
| Impressão | Reproduz o desenho e as posições da página preparada. | A saída de impressão não mantém links interativos. O driver, as fontes e a área imprimível podem alterar o resultado. |
| Word | Trechos editáveis, fonte, tamanho, cor, negrito, itálico, sublinhado, tachado, fundo, quebras explícitas, hiperlinks e marcadores. | O Word recompõe as linhas dentro da tabela. A paginação pode mudar. |
| Excel | Uma célula por caixa em cada página, com trechos formatados. Valores escalares compatíveis mantêm o tipo. As fórmulas continuam exigindo metadados explícitos e autorização. | A célula admite um destino e um fundo. Links parciais ou distintos não são ampliados. A altura da linha é limitada a 409 pontos. Em textos longos, consulte a barra de fórmulas ou use o PDF para leitura. |

## Escolher o formato de arquivo

- Para editar amanhã, salve a definição `.omnireport`. Ao reabrir, forneça novamente os registros. Para controle de versão também existe `.omnireport.json`.
- Para conservar a emissão, use [REPDOC v3](Documento-repdoc). Texto simples e formatado usam o mesmo pacote. As linhas e os trechos preservam posições e estilos. Mantenha as fontes disponíveis na reprodução.
- Para intercâmbio com RDL, guarde a definição nativa e examine os diagnósticos de conversão. O modo estrito permite recusar perdas. A validação do esquema e a reabertura pelo Omni.Report não garantem execução em um servidor SSRS. Consulte a [cobertura de RDL](https://github.com/afernandes/Omni.Report/blob/3a93ec850e88674fce0429a53798530314c123ec/docs/plano-p1-3-texto-formatado.md#persistência-e-intercâmbio).

## Planejar um lote grande

Uma expressão numérica isolada permite que o Excel mantenha o tipo da célula. Se a planilha for usada para cálculos, coloque o valor em uma coluna própria. Reserve as frases formatadas para colunas de apresentação.

Na [comparação de desempenho](https://github.com/afernandes/Omni.Report/blob/3a93ec850e88674fce0429a53798530314c123ec/docs/benchmarks.md#otimizações-g1-e-g2), o lote misto de 100 mil registros gerou 2.273 páginas. Após as otimizações, a paginação levou 3,02 s e o XLSX, 5,54 s na mediana de três execuções locais. O pico do processo ainda foi de cerca de 1 GiB. Repita o teste com seus dados, fontes e ambiente antes de definir capacidade.

**Leitura de documentos grandes.** Na [homologação do REPDOC v3](https://github.com/afernandes/Omni.Report/blob/3a93ec850e88674fce0429a53798530314c123ec/docs/benchmarks.md#repdoc-v3), o caso formatado ocupou 4,41 MiB no disco e cerca de 210 MiB expandidos. Use `OpenPackage` para consultar por página. A carga integral com `Load` excederia o orçamento padrão de 32 MiB.

[Galeria de Rich Text](Rich-Text) · [Autoria em C#](Rich-Text-em-CSharp)
