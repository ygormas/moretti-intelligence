# 0001 — Publicação estática
- Data: 2026-12-20
- Status: proposta

## Contexto
O portal deve funcionar no subdiretório do projeto sem servidor dedicado.
## Decisão
Gerar o índice de conteúdo em Node.js e montar React com TypeScript em /moretti-intelligence/. GitHub Actions verifica o PR sem permissão de publicação. Somente a revisão aprovada na main pode gerar o artefato de Pages. Publicação sujeita à autorização do dono.
## Alternativas consideradas
Uma API persistente permitiria consultas dinâmicas, mas exigiria operação adicional. Consultas diretas às fontes no navegador dificultariam a revisão editorial prévia.
## Consequências
Cada atualização exige build. Estimativa incremental mensal de R$ 0 condicionada aos recursos incluídos na conta. Confirmar limites antes de ativar o fluxo e interromper se exigir contratação.
