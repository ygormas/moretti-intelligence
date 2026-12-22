# Moretti Intelligence
- Origem: chatgpt · 2026-12-22

Portal editorial e aplicação de referência para Evals. Projeto próprio, bucket personal proposto. Nome público sem prefixo por decisão de nome do G1. Confirmar exceção do §3 com o dono. Não renomear. Trilha M, alvo ASVS L2. Localização privada do Drive registrada no PRO-182, sem expor o link aqui.

Leia STANDARDS.md do ygormas/index, o card, docs/prd.md, docs/backlog/requisitos.json, docs/adr/, docs/arquitetura/ e docs/threat-model.md. No G2 os documentos são propostas. Após aprovação, usar a baseline congelada e os slices do Linear.

Em 22/12/2026 o dono confirmou amostra manual com sínteses e autoria própria, coleta e Security Evals posteriores. Preservar React, TypeScript, Node.js e destino Pages. Não ampliar escopo, alterar controles, dados, custo, datas ou publicar sem autorização. Nenhum segredo, rascunho real ou dado privado. Apenas o dono libera Todo e faz merge. Revisor independente só comenta.

Branch tipo/pro-N-descricao-em-ingles com número real em minúsculas. Conventional Commits com descrição imperativa em português e trailer Origem. PR conforme §10 com executor e revisor.

Validar com Python 3 e o script do repositório irmão tooling-skills, a partir da raiz:

    python3 ../tooling-skills/skills/levantamento-requisitos/scripts/backlog_github.py validar docs/backlog/requisitos.json

Conferir também links, rastreabilidade e escopo. Ainda não existe aplicação executável. Na construção, exigir npm ci e npm run verificar, incluindo camadas, testes, lint, build e checagens de segurança.
