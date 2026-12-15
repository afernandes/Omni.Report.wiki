## Definição e saída

| Formato | Função |
| --- | --- |
| `.omnireport` | Pacote padrão dos novos documentos na main a partir do PR #347 |
| `.omnireport.json` | Definição autocontida para leitura e revisão |
| `.repx` | Definição OmniReport em XML |
| `.repjson` | Definição OmniReport em JSON |
| `.rdl` | Intercâmbio de definição com SSRS e Report Builder, com cobertura por recurso |
| PDF, XLSX, DOCX, HTML e outros | Saídas para consumo. Para voltar ao Designer, conserve também a definição |

Consulte [Formato nativo e CLI](Formato-nativo-e-CLI) para salvar, converter e versionar. Quem usa o pacote 0.1.1 pode continuar com REPX e REPJSON. O exportador de dados JSON gera uma saída para consumo e não guarda o desenho editável.

## Importe um RDL e mantenha uma cópia editável

```csharp
using Reporting.Serialization;

using var entrada = File.OpenRead("vendas.rdl");
var definicao = new RdlImporter().Import(entrada);

using var saida = File.Create("vendas.repx");
new RepxSerializer().Save(definicao, saida);
```

Para voltar ao ecossistema SSRS, use `RdlExporter.Save` e leia `RdlExporter.Warnings` após a gravação. No importador, verifique os avisos em `Metadata["ImportWarnings"]`. A matriz de compatibilidade descreve o suporte por elemento, expressão e recurso. Uma importação bem-sucedida ainda exige verificação visual e funcional.

## Migração estrita e escopo da matriz no PR #316

Use `new RdlImporter { StrictMode = true }` para rejeitar uma importação com avisos ou `new RdlExporter { StrictMode = true }` para aplicar a mesma política ao gravar. O Designer expõe a opção `StrictRdlMigration`. A exceção `RdlMigrationException` traz os diagnósticos em `Diagnostics`. Para preservar um arquivo existente em caso de rejeição, use `SaveToFile`. Uma chamada anterior a `File.Create` já trunca o destino.

| Aviso | Efeito na exportação permissiva |
| --- | --- |
| `RDL_EXTENSIONS` | As extensões do relatório não têm representação na saída RDL da main após o PR #347. |
| `RDL_DETAIL_SCOPE` | A repetição por registro ou grupo do detalhe vinculado se perde. |
| `RDL_MATRIX_RELATION` | A fonte de vendas permanece, mas a matriz perde o recorte por loja. |
| `RDL_FOOTER_SCOPE` | A matriz do rodapé passa para o corpo do relatório. |

Os filtros de conjunto são aplicados na ordem declarada. `Equal` compara um valor, `In` aceita vários, `Between` inclui os dois limites e `TopN` inclui os empates na posição de corte. Se a intenção é selecionar os maiores valores de um cliente, filtre o cliente antes de aplicar `TopN`. [Comportamento e diagnósticos na revisão](https://github.com/afernandes/Omni.Report/blob/253ffa0e3e90acd6169b09247761b783194185d5/docs/rdl-import.md) · [Exemplo de RDL consolidado](Matrizes-consolidadas-e-por-mestre)

## Roteiro de migração

1. Mantenha o RDL original como referência e inventarie dados, parâmetros, fontes, imagens e sub-relatórios.
2. Importe em um ambiente de teste. Corrija nomes e tipos dos campos, parâmetros e associações de conexão.
3. Gere uma saída com dados conhecidos e confira totais, bordas, paginação, textos e interação.
4. Compare também dados vazios, valores nulos e conjuntos maiores. Se precisar retornar a SSRS, abra e verifique o RDL exportado no ambiente de destino.

[Guia de importação](https://github.com/afernandes/Omni.Report/blob/main/docs/rdl-import.md) · [Matriz de conformidade](https://github.com/afernandes/Omni.Report/blob/main/docs/rdl-spec-compliance.md) · [Lacunas](https://github.com/afernandes/Omni.Report/blob/main/docs/rdl-compatibility-gaps.md)
