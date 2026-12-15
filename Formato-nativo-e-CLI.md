> **Disponibilidade** — [PR #347](https://github.com/afernandes/Omni.Report/pull/347) na `main` do Omni.Report para .NET 10. As novas APIs não integram o [pacote 0.1.1](https://www.nuget.org/packages/AndersonN.Omni.Report.Serialization/0.1.1). Para reproduzir os exemplos, use referências aos projetos do repositório. A versão 1.0 identifica o formato do arquivo.

## Escolha do formato

O Designer cria documentos em **`.omnireport`**. Cada relatório mantém uma página de desenho. A quantidade de folhas impressas continua dependendo dos dados e da paginação. A [especificação 1.0](https://github.com/afernandes/Omni.Report/blob/110f59d98739c9614c844b04d34b8ecda688142f/docs/refatoracao-r5b.md) descreve o contrato.

| Necessidade | Escolha |
|---|---|
| Distribuir um único arquivo | `.omnireport`, pacote ZIP com manifesto, definição, imagens e scripts |
| Revisar ou gerar JSON diretamente | `.omnireport.json`, com scripts em texto e recursos incorporados |
| Revisar o código Lua e os recursos em Git | Diretório de projeto com `manifest.json`, `report.json` e arquivos auxiliares |
| Recuperar modelos anteriores | Abrir REPX ou REPJSON e salvar uma cópia no novo formato |
| Trocar modelos com SSRS | Usar o importador e o exportador RDL e revisar os avisos |
| Reabrir o desenho já preparado do Canvas | [Gravar e reabrir um .repdoc](Canvas-e-documentos) |

## Designer e aplicativos existentes

Abra [Vendas por Cliente](https://github.com/afernandes/Omni.Report/blob/110f59d98739c9614c844b04d34b8ecda688142f/out-novos/01-vendas-por-cliente.omnireport.json) em **Arquivo → Abrir relatório**. Escolha **Baixar pacote do relatório**, abra o arquivo baixado e use **Prévia**. No aplicativo de exemplos, os dados em memória são vinculados novamente pelo host. Um modelo contém a descrição da fonte. A aplicação fornece os registros.

**Salvar** respeita o formato do documento aberto. **Salvar como** aceita os quatro sufixos de autoria e acrescenta `.omnireport` quando necessário. **Baixar JSON do relatório** gera uma cópia independente, sem mudar o formato de trabalho. Ao integrar `OnSaved`, trate o conteúdo como bytes binários. Bancos de dados e serviços de armazenamento que pressupõem XML devem aceitar também ZIP e JSON. Preserve o sufixo completo `.omnireport.json`.

```csharp
using Reporting.Serialization;

var definition = ReportFormats.Read(content, out var extension);
definition.SaveReport(Path.Combine(directory, "Orders" + extension));
```

`DesignerState.Save()` segue o documento ativo. Para produzir uma cópia com formato explícito, use `SavePackage()` ou `SaveOmniJson()`. O serviço de armazenamento do aplicativo precisa aceitar os novos nomes.

Se o armazenamento ainda grava todos os arquivos como XML, atualize o tipo da coluna e o tratamento do conteúdo antes de ativar o novo padrão.

## Code First

Com referências a `Reporting.CodeFirst` e `Reporting.Serialization`, salve a definição construída pelo aplicativo. O arquivo tem o mesmo contrato usado pelo Designer.

```csharp
using Reporting.CodeFirst;
using Reporting.Serialization;

var report = ReportBuilder.Create("Orders").Build();
report.Definition.SaveReport("Orders.omnireport");
var reopened = ReportFormats.Open("Orders.omnireport");
reopened.SaveReport("Orders.omnireport.json");
```

Para um exemplo com dados, scripts e PDF, execute o [exemplo 28](https://github.com/afernandes/Omni.Report/blob/110f59d98739c9614c844b04d34b8ecda688142f/docs/exemplo-28-scripts-de-pedidos.md). Ele reabre o pacote antes da paginação. Abrir o modelo não executa scripts. O host autoriza o código separadamente.

### Componentes externos

Registre os tipos conhecidos no host. O [exemplo Sales](https://github.com/afernandes/Omni.Report/blob/110f59d98739c9614c844b04d34b8ecda688142f/schemas/omni/1.0/examples/Sales.omnireport.json) contém um selo de vencimento dentro de uma célula de matriz.

```csharp
using Reporting.Components;
using Reporting.Samples.ExpiryBadge;
using Reporting.Serialization;

var catalog = ReportComponentCatalog.Empty.With<ExpiryBadgeElement>();
var sales = ReportFormats.Open("schemas/omni/1.0/examples/Sales.omnireport.json", catalog);
sales.SaveReport("Sales.omnireport", catalog);
var project = new ReportProject(catalog);
project.Unpack("Sales.omnireport", "SalesProject");
```

O atributo `ReportComponent` identifica o componente e declara a versão de seus dados por `Version`, inicialmente `"1.0"`. A leitura exige uma versão compatível com o catálogo. A CLI distribuída não carrega assemblies externos. Use a API com catálogo nesses projetos. Metadados adicionais do relatório ou de um elemento podem ser guardados em `Extensions`. Cada chave identifica uma extensão e cada valor contém um objeto JSON. O leitor conserva os objetos sem interpretar seu conteúdo. Propriedades desconhecidas fora desse espaço podem bloquear a abertura.

## CLI e projetos em diretório

No checkout, gere e instale o pacote local em uma pasta dedicada. Se a configuração do NuGet restringir as origens, associe o pacote local à pasta de saída.

```powershell
dotnet pack tools/OmniReport.Cli -c Release -o artifacts/tools
$feed = (Resolve-Path artifacts/tools).Path
"<configuration><packageSources><clear/><add key='local' value='$feed'/></packageSources></configuration>" |
    Set-Content artifacts/tools.config -Encoding utf8
dotnet tool install AndersonN.Omni.Report.Cli --prerelease --tool-path artifacts/cli --configfile artifacts/tools.config
$cli = "./artifacts/cli/dotnet-omni-report.exe"
& $cli validate schemas/omni/1.0/examples/Receipt
& $cli pack schemas/omni/1.0/examples/Receipt artifacts/Receipt.omnireport
& $cli unpack artifacts/Receipt.omnireport artifacts/ReceiptProject
& $cli validate artifacts/ReceiptProject
& $cli convert out-novos/01-vendas-por-cliente.repx artifacts/Sales.omnireport.json
```

No Linux e macOS, use o executável sem `.exe`. O código de saída é 0 em caso de sucesso, 1 para falha de operação e 2 para uso inválido. Escolha destinos novos. O empacotamento inclui apenas os arquivos declarados. Edite o módulo Lua na pasta extraída e execute `pack` para gerar outro pacote. A API equivalente oferece `ReportProject.Create`, `Open`, `Pack` e `Unpack`.

`validate` abre o modelo e usa o validador de expressões de layout para verificar referências, fases e ciclos. Ele não renderiza o relatório, acessa fontes ou executa código. Os testes de JSON Schema são independentes da leitura tipada .NET. Uma validação bem-sucedida não comprova que o ambiente possui fontes, credenciais ou provedores de script.

## Integridade e migração

- O pacote aceita por padrão até 512 entradas, 32 MiB por entrada, 128 MiB no total descompactado e 128 MiB de arquivo. O host pode configurar `ReportPackageLimits`. A leitura rejeita caminhos inseguros, entradas duplicadas e arquivos alheios ao manifesto e ao relatório.
- Use referências como `Password={secret:ORDERS}` e registre o resolvedor de segredos no host. O formato nativo rejeita senhas literais reconhecidas na conexão. O pacote não é criptografado. Revise também consultas, scripts, URLs e dados livres antes de distribuir.
- Arquivos com versão futura ou componente não registrado falham na abertura. Para versões antigas do JSON nativo, forneça passos `OmniMigration` ao serializador. A cadeia deve avançar até a versão atual sem lacunas. A gravação por arquivo usa um temporário na pasta do destino e só o substitui após concluir a escrita.
- Na conversão dos exemplos, os pares 06, 07, 08, 09 e 11 já divergiam entre REPX e REPJSON. O exemplo 06 apresentava diferenças em filtros, ordenação e mensagem de ausência de dados. As cópias distribuídas partiram do REPX. Os originais foram mantidos. Para migrar uma instalação, converta cada origem separadamente e confira a saída antes de substituir arquivos.
- A [R5A](https://github.com/afernandes/Omni.Report/blob/110f59d98739c9614c844b04d34b8ecda688142f/docs/refatoracao-r5a.md) isolou a escrita e leitura do Tablix. Na R5G, a importação RDL passou a separar a análise dos eixos e a inferência dos totais da criação das medidas. O [caso de referência](https://github.com/afernandes/Omni.Report/blob/110f59d98739c9614c844b04d34b8ecda688142f/tests/Reporting.Serialization.Tests/Tablix/Fixtures/unsupported-matrix.rdl) reúne ramos paralelos, mesclagem, título dinâmico e total personalizado. O modo permissivo registra avisos em `Metadata["ImportWarnings"]`. Com `StrictMode = true`, a mesma sequência aparece em `RdlMigrationException.Diagnostics`. Extensões do relatório sem representação RDL também geram aviso de exportação.

## Solução de problemas

| Sintoma | O que verificar |
| --- | --- |
| A prévia abre sem registros | Reassocie as fontes pelo nome no host. Confira os filtros e os parâmetros da sessão. |
| Componente não registrado | Use o mesmo catálogo no Designer e na leitura pelo serviço. Confira o identificador e a versão. |
| A CLI recusa o destino | Escolha um arquivo ou diretório novo. A CLI evita substituir um projeto existente. |
| O XML não abre após salvar | Confira a extensão e use `ReportFormats.Read` para identificar os bytes enviados pelo Designer. |

Continue em [Designer visual](Designer-visual), [Formatos e RDL](Formatos-e-RDL) ou [Galeria de exemplos](Galeria-e-exemplos).
