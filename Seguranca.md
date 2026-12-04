## Definições de relatório têm acesso a recursos do host

- **Expressões com C# embutido.** Mantenha `Expressions.Roslyn` desativado para definições de origem desconhecida. Quando habilitado, o código roda no processo do host e não tem sandbox.
- **Credenciais.** Use referências de segredo e um `ISecretResolver` no aplicativo. Revise definições antes de compartilhá-las. Credenciais, caminhos internos e consultas sensíveis podem aparecer em definições ou diagnósticos.
- **Rede e arquivos.** Restrinja servidores, protocolos e diretórios que o host pode consultar. Imagens externas e fontes web podem iniciar requisições. Use os controles de rede da aplicação e permissões mínimas.
- **Isolamento de dados.** Autorize relatórios, conexões, parâmetros e downloads no contexto do usuário. Limite o volume processado, o tempo de execução e o acesso ao armazenamento temporário.

## Versões e avisos de dependência

O projeto está em uma fase pré-1.0. Consulte a política do repositório, as releases e a auditoria NuGet antes de escolher a versão para produção. Na verificação do tutorial com os pacotes `0.1.1`, o NuGet apontou `NU1902` para `NCalc.Core` e `NCalcSync` `5.12.0`. Avalie a dependência resolvida para a sua versão e mantenha o aviso visível no processo de revisão. [Aviso GHSA-3w5p-95mh-gq75](https://github.com/advisories/GHSA-3w5p-95mh-gq75)

## Reportar uma vulnerabilidade

Abra um relato privado no GitHub com a versão, o pacote afetado, o impacto e uma reprodução mínima sem segredos. Para problemas de uso que possam ser discutidos publicamente, use as issues.

[Relato privado de vulnerabilidade](https://github.com/afernandes/Omni.Report/security/advisories/new) · [Política de segurança](https://github.com/afernandes/Omni.Report/blob/main/SECURITY.md)
