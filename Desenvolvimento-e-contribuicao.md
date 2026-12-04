## Ambiente e validação

Use o SDK .NET 10 e confira `global.json`. Para reproduzir o build completo em Windows, instale a workload da amostra MAUI. A partir da raiz:

```bash
dotnet workload install maui-windows --skip-manifest-update
dotnet restore OmniReport.slnx
dotnet build OmniReport.slnx -c Release --no-restore
dotnet test OmniReport.slnx -c Release --no-build
dotnet pack OmniReport.slnx -c Release --no-build -o artifacts
```

Em Linux, consulte o workflow `ci.yml`, que monta uma solução com os projetos compatíveis em `src` e `tests`. Ele exclui GDI, Windows Spooler e o projeto Android e instala Fontconfig. Os testes de bancos usam Docker Linux num workflow próprio. Cobertura, binários e resultados de testes são artefatos locais.

Para compilar o driver Android em um ambiente com a workload e SDK Android instalados:

```bash
dotnet build src/Printing/Reporting.Printing.Android/Reporting.Printing.Android.csproj -c Release -p:OMNIREPORT_BUILD_ANDROID=true
```

## Como contribuir

1. Abra uma branch a partir de `main`. Registre no PR o cenário, a alteração e como verificá-la.
2. Coloque o código na família correspondente e espelhe os testes em `tests`. Atualize `OmniReport.slnx` ao adicionar projetos.
3. Para correções de relatório, prefira um caso pequeno que verifique o resultado observável, como valores de uma célula, quantidade de páginas, texto no PDF ou round-trip da definição.
4. Rode os projetos afetados. Mudanças que envolvem Windows, Linux ou Android devem indicar em quais ambientes houve verificação.
5. Consulte os checks do PR e revise compatibilidade de API e de formatos antes do merge.

O empacotamento valida a API pública com uma versão de referência. A publicação por tag é separada, conforme o workflow de release. Para investigar desempenho, use o harness BenchmarkDotNet em `benchmarks/Reporting.Benchmarks` e registre a máquina e o cenário.

[Guia de contribuição](https://github.com/afernandes/Omni.Report/blob/main/CONTRIBUTING.md) · [CI](https://github.com/afernandes/Omni.Report/blob/main/.github/workflows/ci.yml) · [Release](https://github.com/afernandes/Omni.Report/blob/main/.github/workflows/release.yml) · [Roadmap](https://github.com/afernandes/Omni.Report/blob/main/ROADMAP.md)
