# 0001 — Publicação estática e separação de permissões
- Origem: chatgpt · 2026-12-22
- Data inicial: 2026-12-20
- Status: aceita em 2026-12-23
- Requisitos: RF-001, RNF-001, RS-001, RS-002

## Contexto
O portal público precisa manter crédito e contexto editorial, funcionar sob /moretti-intelligence/ e preservar a edição anterior se o novo conteúdo falhar. Material de terceiros justifica a trilha M. O objetivo ASVS L2 ainda exige verificação dos controles aplicáveis.

## Decisão
1. A equipe confere autoria, condições de uso, datas e síntese em ambiente privado. Só conteúdo liberado entra no Git público. Um campo de aprovação no JSON não substitui a revisão humana do diff.
2. Node.js e TypeScript leem o lote em um adaptador de arquivos. A regra editorial pura valida o contrato de [RS-001](../backlog/requisitos.json) antes de emitir o índice. Falha em qualquer item interrompe o lote. Ausência de arquivo é erro. Lista vazia válida produz a capa sem edição.
3. React recebe dados estáticos e renderiza campos como texto. Separar casos de uso de leitura e de consulta de evidência. O núcleo não importa React, rede nem sistema de arquivos. Verificar a direção das dependências no CI. Usar caminhos relativos à base do projeto, inclusive em acesso direto e recarga.
4. O PR executa verificações com leitura mínima, sem segredos nem autorização de publicação. Fixar ações externas por SHA, usar lockfile e conferir título, Gitleaks, lint, testes, dependências internas, Semgrep e build. O dono confirma Dependabot e regras de proteção com check obrigatório.
5. Após merge pelo dono, reconstruir e validar o SHA da main aprovada. Não reutilizar artefato de PR. Somente o job de publicação autorizado pelo dono recebe permissões de Pages e identidade de curta duração. Testar isolamento sem publicar externamente.

## Alternativas consideradas
Uma API persistente facilitaria atualizações imediatas, mas exigiria operação adicional. Acesso a feeds pelo navegador impediria garantir a mesma seleção revisada para todos.

## Consequências
Cada edição exige build. Custo e tetos aprovados no [ADR 0003](0003-stack-hosting.md) e no [PRD](../prd.md). Falha prévia mantém a versão no ar. Se o problema surgir depois, reverter por PR e publicar a reconstrução do último conteúdo aprovado com nova autorização. Não apagar histórico.

## Aprovação e ensaio
O dono autoriza cada deploy pelo ambiente github-pages com revisor obrigatório, branch main e bypass desabilitado. Sem essas proteções não publicar. O PR de fork usa pull_request com leitura mínima, sem segredos ou execução privilegiada. Não consumir artefato nem cache de origem não confiável no deploy.

O ensaio usa um adaptador em memória com a edição A ativa, candidato B e falha simulada entre a validação e a troca. Verificar que A permanece ativa, B não é promovida e a falha é registrada. Repetir com autorização ausente, branch distinta e integridade divergente. O controle positivo autorizado promove B. Sem chamadas ao Pages. O ensaio não comprova atomicidade do provedor. Na ativação, conferir o SHA servido e executar o plano de recuperação se necessário.
