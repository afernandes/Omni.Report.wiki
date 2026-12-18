# Trabalhar com o Designer

Recursos da [main após o PR #362](https://github.com/afernandes/Omni.Report/tree/8ad24df70ac090ae5543ea736250847249358d34). A versão 0.1.1 é anterior a esta entrega.

[Designer visual](Designer-visual) · [Celular e tablet](Designer-movel) · [Grade de propriedades](PropertyGrid-e-editores)

Este guia acompanha a implementação do [plano de evolução](https://github.com/afernandes/Omni.Report/blob/8ad24df70ac090ae5543ea736250847249358d34/docs/plano-evolucao-designer.md). A aplicação de demonstração está em [Reporting.Samples.BlazorServer](https://github.com/afernandes/Omni.Report/tree/8ad24df70ac090ae5543ea736250847249358d34/samples/Reporting.Samples.BlazorServer). Abra a rota `/designer` no host interativo.

## Criar um relatório

- [Escolher o modelo, configurar os dados e conferir a prévia](Assistentes-de-relatorios). O exemplo 23 permite comparar uma matriz consolidada com matrizes por loja. O assistente também oferece formulários vazios, listas tabulares e agrupadas, mestre e detalhe, etiquetas, comprovantes de 58 ou 80 mm e faturas.
- [Adicionar modelos externos no Designer e no Code First](Modelos-personalizados). O exemplo inclui um formulário A5 de compras e um gerador de vendas com opções próprias.

## Organizar o espaço

- Mude entre **Layout**, **Código** e **Prévia**. A tela acompanha o tamanho do contêiner, inclusive quando o Designer ocupa apenas parte da janela. Abaixo de 1024 px, abra um painel por vez sobre a área de desenho. Com menos de 750 px de largura, o botão **Menu** reúne Arquivo, Editar, Exibir, Organizar, Relatório e Ajuda. Abra um grupo e role a lista para acessar os últimos comandos. A lupa continua disponível mesmo quando o texto de busca não cabe.
- Com o foco na barra, use as setas para navegar entre grupos e ações. **Home** e **End** vão ao primeiro e ao último item. **Enter** ou **Espaço** acionam a opção. **Esc** fecha o grupo e devolve o foco. No modo compacto, pressione **Esc** novamente para fechar o menu.
- Arraste os divisores ou foque um deles e use as setas. Use as preferências para controlar grade, distância, guias, tolerância, réguas, margens, limites, elementos ocultos, unidade e precisão. Restaure os padrões para recuperar a configuração inicial.
- Use o ajuste à largura, à página ou à seleção. Ctrl + roda amplia no cursor. Com zoom manual, o papel pode exigir rolagem interna. Essas alterações de visualização preservam as dimensões físicas do relatório.
- Em **Estrutura**, pesquise um trecho do conteúdo, selecione o resultado e confira o destaque no desenho. F2 renomeia o componente na árvore e abre o editor no desenho. Alt + ↑/↓ altera a ordem. Alt + Shift + ↑/↓ transfere para outra banda compatível. A edição do nome atualiza referências reconhecidas pelo Designer.
- Use Ctrl + clique para selecionar vários itens. A barra de formatação mostra ações compatíveis. Valores diferentes aparecem como mistos. Aplique, por exemplo, negrito e use Ctrl + Z para restaurar os valores individuais. Um item bloqueado protege a operação em lote. Para substituir um valor calculado, edite a expressão pelo **fx**.
- Na guia **Propriedades**, passe o mouse sobre o nome para consultar a origem do valor. Clique na estrela para marcar ou remover uma favorita. Use a lista abaixo da busca para filtrar e o botão **A–Z** para alternar entre a ordem alfabética e as categorias. Confira o escopo antes de redefinir uma categoria.

| Atalho | Ação no Designer |
|---|---|
| Ctrl + K | Abrir a paleta de comandos |
| Ctrl + S / Ctrl + Shift + S | Salvar / salvar como |
| Ctrl + Shift + L | Alternar tema |
| F8 | Editar expressão |
| F5 | Abrir prévia |
| Esc | Voltar da prévia |

Em campos de edição, os atalhos de texto pertencem ao editor ativo.

## Encontrar problemas e conferir o resultado

Abra **Problemas** pela barra de status. Filtre por gravidade e origem. A análise estática verifica o documento sem consultar dados nem executar scripts. Com o painel aberto, alterações próximas são agrupadas antes da nova análise. A prévia fornece também diagnósticos de preparação. Os avisos de sobreposição são informativos, pois uma composição pode ser intencional.

Escolha uma ocorrência para localizar seu componente, módulo ou configuração, quando a origem estiver disponível. Para um componente fora dos limites, confira o tamanho e confirme a ação de mover para dentro. Desfaça com Ctrl + Z. Use **Histórico** para rever as últimas edições e **Saída** para investigar falhas de geração.

A prévia usa o ReportViewer e o documento preparado pelo Designer. Informe os parâmetros solicitados. Navegue pelas páginas, alterne entre SVG com texto selecionável e PNG e use a busca ou as miniaturas para localizar dados. Ao voltar de uma ocorrência impressa ao componente de origem, a edição afeta todas as repetições desse componente. Atualize os dados para preparar novamente. Os formatos de exportação e a impressão dependem dos serviços do host.

## Gerar a mesma definição no Code First

O gerador usa o esquema. Registre os dados de execução com o mesmo nome antes de preparar o documento. O exemplo a seguir gera a definição e enumera os diagnósticos estáticos.

```csharp
using Reporting.Authoring;
using Reporting.Data;
using Reporting.Layout.Analysis;
using Reporting.Paper;

var orders = new DataSourceDefinition("Orders", Fields: new([
    new("Store"), new("Month"), new("Amount", typeof(decimal))
]));

var blueprint = new ReportBlueprint(
    "Monthly sales", ReportTemplate.Matrix, PageSetup.A4Portrait,
    Source: "Orders", Fields: ["Store", "Month", "Amount"],
    Group: "Store", Column: "Month", Total: "Amount");

var report = blueprint.Build([orders]);
foreach (var issue in new ReportAnalyzer().Analyze(report))
{
    Console.WriteLine($"{issue.Code} {issue.Property} {issue.Message}");
}
```

Consulte [ReportBlueprintTests](https://github.com/afernandes/Omni.Report/blob/8ad24df70ac090ae5543ea736250847249358d34/tests/Blazor/Reporting.Designer.Blazor.Tests/ReportBlueprintTests.cs) para os oito modelos, os esquemas mestre/detalhe, a configuração de etiquetas, a reabertura em `.omnireport` e `.omnireport.json` e a geração de PDF.

## Integrar ao host

Use uma chave estável por espaço de trabalho, por exemplo `<ReportDesigner PreferencesKey="orders" />`. O armazenamento local pertence ao perfil do navegador. Em máquinas compartilhadas, forneça uma chave isolada e implemente `IDesignerPreferencesStore` para associar as preferências ao usuário autenticado. As larguras dos divisores ficam no navegador. As preferências ficam fora dos [arquivos de relatório](Formato-nativo-e-CLI).

Sem `IReportStorage`, salvar baixa o arquivo. Com o serviço registrado, a biblioteca lista e abre documentos do host. Implemente autorização de leitura e gravação por usuário. Trate o nome como chave lógica. Quando `createOnly` for verdadeiro, rejeite colisões atomicamente. Salvar como cria uma nova entrada. Baixar uma cópia permite obter o arquivo localmente sem trocar a associação. Uma falha ao salvar mantém a indicação de alterações pendentes.

As extensões são escolhidas pela aplicação. O arquivo do relatório não registra tipos executáveis. O exemplo [DeliveryWindowEditorExtensions](https://github.com/afernandes/Omni.Report/blob/8ad24df70ac090ae5543ea736250847249358d34/samples/Reporting.Samples.PropertyEditors/DeliveryWindowEditorExtensions.cs) reúne os registros. Para experimentá-lo, referencie o projeto de exemplo e chame uma vez na configuração do host.

```csharp
using Reporting.Samples.PropertyEditors;

builder.Services.AddDeliveryWindowEditors();
```

| Contrato | Responsabilidade |
|---|---|
| `IDesignerAction` | Fornecer identificador exclusivo, descrição, disponibilidade e operação reversível |
| `IDesignerToolbarProvider` | Selecionar identificadores de comandos aplicáveis à seleção |
| `IDesignerPanel` | Acrescentar uma guia ao painel inferior |
| `IReportResourceProvider` | Oferecer fontes e cores da organização |
| `IReportTemplateProvider` | Adicionar modelos à galeria |
| `IReportWizard` | Criar uma definição com as opções do assistente e o esquema recebido |
| `IReportAnalyzer` | Retornar ocorrências estruturadas e respeitar cancelamento |
| `IReportStorage` | Listar, ler e salvar documentos |
| `IDesignerPreferencesStore` | Ler e persistir preferências por chave |

O [comando do selo de vencimento](https://github.com/afernandes/Omni.Report/blob/8ad24df70ac090ae5543ea736250847249358d34/samples/Reporting.Samples.PropertyEditors/ExpiryBadgeAction.cs) implementa os dois primeiros contratos. Selecione apenas o selo, alterne a legenda e desfaça. A ação respeita expressões existentes. Serviços que guardam estado de usuário devem ter escopo compatível com a sessão. Reserve registros singleton para serviços sem estado compartilhado de edição.
