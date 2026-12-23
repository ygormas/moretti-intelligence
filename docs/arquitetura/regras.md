# Regras de implementação · trilha M
- Origem: chatgpt · 2026-12-22

Aplicar [B01–B10](regras-base.md) do tooling-template-app. Regras propostas, ainda sem pipeline executável.

| Regra | Verificação na construção | Decisão |
|---|---|---|
| I01. Domínio puro e casos de uso sem conhecimento de React, arquivos ou GitHub. Adaptadores concretos montados apenas na composição. | dependency-cruiser bloqueia importação externa no domínio e dependência de camada interna para a externa. Testar portas com adaptadores de memória. | [0003](../adr/0003-stack-hosting.md) |
| I02. Uma validação de contrato no build. Campos externos sempre como texto. Não copiar HTML do protótipo. | Testes com lote vazio, misto e inválido. Lint B05. | [0001](../adr/0001-static-publishing.md) |
| I03. Metadados do build separados do índice editorial. Nunca usar o identificador documental como versão executada. | Comparar permalink, evento e checkout. | [0002](../adr/0002-evidence.md) |
| I04. Gerar um dist/index.html com CSS e JS locais, hashes da CSP calculados sobre os blocos finais estáticos, sem handlers HTML ou estilos inline dinâmicos. Dados serializados com escape seguro e separados do código. | Testar CSP efetiva no Chromium, recarga e navegação sob o subdiretório. | [0003](../adr/0003-stack-hosting.md) |
| I05. PR, build confiável e deploy em contextos distintos. | Testar permissões, falha e recuperação com publicador falso, sem token de produção. | [0001](../adr/0001-static-publishing.md) |
