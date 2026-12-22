# Regras-base da trilha M

Valem para todo projeto criado a partir deste modelo. O projeto acrescenta as suas
regras em `docs/arquitetura/regras.md`, cada uma apontando o ADR de onde veio.

## Camadas (portas e adaptadores)

- **B01.** O código mora em `src/dominio/`, `src/casos/`, `src/portas/`,
  `src/adaptadores/` e `src/tela/`. A dependência só aponta para dentro:
  domínio ← casos ← portas ← adaptadores e tela. Verificada pelo
  `dependency-cruiser` (`npm run camadas`) no pipeline.
- **B02.** O domínio é TypeScript puro, sem biblioteca externa.
- **B03.** Toda porta tem um adaptador de memória em `src/adaptadores/memoria/`.
  Testes de caso de uso usam esse adaptador, com dado inventado. Só arquivos
  `*.test.ts` podem importar adaptadores a partir de `src/casos/`.
- **B04.** Um slice entrega um caso de uso de ponta a ponta, com teste.

## Segurança

- **B05.** Texto vindo de fora é exibido como texto. `dangerouslySetInnerHTML`,
  `innerHTML`, `eval` e `new Function` são barrados pelo lint.
- **B06.** Nenhum segredo no código nem no repositório (`gitleaks` no PR).
- **B07.** Dependências com versão exata (`save-exact`) e lock versionado;
  atualizações pelo Dependabot, toda semana. Versão nova só entra depois de 7 dias
  publicada (`min-release-age` no npm e `cooldown` no Dependabot).
- **B08.** O Semgrep CE roda em todo PR e falha em qualquer achado.

## Entrega

- **B09.** O build gera um único `dist/index.html`, sem CDN em tempo de execução.
- **B10.** `npm run verificar` reproduz localmente o que o pipeline faz.
