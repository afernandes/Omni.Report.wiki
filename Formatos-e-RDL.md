## Definição e saída

| Formato | Função |
| --- | --- |
| `.repx` | Definição OmniReport em XML |
| `.repjson` | Definição OmniReport em JSON |
| `.rdl` | Intercâmbio de definição com SSRS e Report Builder, com cobertura por recurso |
| PDF, XLSX, DOCX, HTML e outros | Saídas para consumo. Para voltar ao Designer, conserve também a definição |

Use REPX ou REPJSON para persistir a definição do OmniReport. Para revisar alterações em Git, prefira o formato que sua equipe conseguir comparar e teste o ciclo salvar e reabrir quando fizer alterações relevantes. O exportador de dados JSON tem finalidade diferente de `RepJsonSerializer`.

## Importe um RDL e mantenha uma cópia editável

```csharp
using Reporting.Serialization;

using var entrada = File.OpenRead("vendas.rdl");
var definicao = new RdlImporter().Import(entrada);

using var saida = File.Create("vendas.repx");
new RepxSerializer().Save(definicao, saida);
```

Para voltar ao ecossistema SSRS, use `RdlExporter.Save` e leia `RdlExporter.Warnings` após a gravação. No importador, verifique os avisos em `Metadata["ImportWarnings"]`. A matriz de compatibilidade descreve o suporte por elemento, expressão e recurso. Uma importação bem-sucedida ainda exige verificação visual e funcional.

## Roteiro de migração

1. Mantenha o RDL original como referência e inventarie dados, parâmetros, fontes, imagens e sub-relatórios.
2. Importe em um ambiente de teste. Corrija nomes e tipos dos campos, parâmetros e associações de conexão.
3. Gere uma saída com dados conhecidos e confira totais, bordas, paginação, textos e interação.
4. Compare também dados vazios, valores nulos e conjuntos maiores. Se precisar retornar a SSRS, abra e verifique o RDL exportado no ambiente de destino.

[Guia de importação](https://github.com/afernandes/Omni.Report/blob/main/docs/rdl-import.md) · [Matriz de conformidade](https://github.com/afernandes/Omni.Report/blob/main/docs/rdl-spec-compliance.md) · [Lacunas](https://github.com/afernandes/Omni.Report/blob/main/docs/rdl-compatibility-gaps.md)
