# Designer no celular e no tablet

Recursos da [main após o PR #333](https://github.com/afernandes/Omni.Report/tree/8d0c4e9e697101120674e82a1f61e8be8cc70716). A versão 0.1.1 é anterior a esta entrega.

Abra o exemplo de vendas em **/designer** e selecione uma caixa de texto. Para alterar a fonte, toque em **Propriedades** e expanda **Aparência → Fonte**. Para conferir o resultado, abra **Prévia**, informe as datas e toque em **Executar**. O botão **Designer** volta ao desenho.

[Guia do espaço de trabalho](Designer-espaco-de-trabalho) · [Edição de componentes](Editores-de-componentes) · [ReportViewer](ReportViewer)

## Como usar

O Designer usa as dimensões do contêiner. Reserve largura e altura para o componente, por exemplo com `height: 100dvh` em uma página dedicada. Abaixo de 600 px de largura a navegação passa para a parte inferior. Abaixo de 480 px de altura, em larguras de 600 a 1023 px, os painéis são laterais e a barra de ações compartilha a linha das guias. Em tablets com mais altura, os painéis ficam sobrepostos até 1023 px. O tamanho do papel no arquivo permanece o mesmo.

- Toque no nome do documento para trocar de relatório. O ponto ao lado do nome indica alterações pendentes.
- Use **Adicionar** para inserir um componente na banda ativa. Em **Dados**, edite fontes e parâmetros. Use **Estrutura** para selecionar itens pequenos ou sobrepostos e **Propriedades** para editar valores ou expressões.
- Toque novamente no botão ativo para fechar o painel. Em retrato, arraste o puxador do painel ou use as setas para cima e para baixo com o puxador em foco. As alturas de referência são 30%, 55% e 90% da área de trabalho, respeitando o espaço mínimo dos controles.
- Arraste a área livre para navegar. Para mover um componente, selecione-o antes de arrastar. **Mover tela** permite navegar inclusive sobre a seleção. Dois toques abrem a edição e um toque prolongado abre o menu de contexto.
- O ajuste inicial limita a ampliação a 100%. Use o percentual na barra para ajustar à página, à largura ou à seleção. A pinça e os percentuais fixos ativam o zoom manual, que se mantém ao girar o dispositivo. O intervalo de zoom do layout é de 25% a 400%. Papéis muito largos podem exigir rolagem mesmo no zoom mínimo.
- A identificação das bandas e as réguas podem ser alternadas pelo menu de ações. Os tamanhos de fonte na guia **Código** afetam a leitura do script. Na **Prévia** do relatório preparado, o celular inicia com ajuste à largura. Use o menu de opções para localizar texto, atualizar os dados e acessar os parâmetros disponíveis.

## Validação manual

Carregue o exemplo de vendas no Designer. Com 393 × 852 px, reserve 10 px em cada borda do host. Verifique se a folha A4 cabe sem rolagem horizontal, gire para 852 × 393 e volte. Repita em 125% e confirme que o percentual se mantém. Selecione, mova e desfaça uma ação. Interrompa um segundo movimento e confira a geometria e o histórico. Abra uma expressão pelo botão fx e alterne entre **Campos**, **Exemplos** e **Editor**. Verifique a prévia com parâmetros, a exportação e o retorno ao layout. Em dispositivo físico, repita o fluxo com o teclado virtual aberto e confira a área segura nas duas orientações.
