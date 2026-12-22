# Moretti Intelligence · proposta da v0.1.0
- Origem: chatgpt · 2026-12-22
- PRO-182 · G2 em revisão · trilha M · alvo ASVS L2

## Problema e decisão de produto
O leitor brasileiro precisa distinguir o que uma fonte internacional informou da interpretação editorial em português. Quem avalia a engenharia precisa identificar a versão entregue e reproduzir as verificações.

Em 22/12/2026, após o parecer sobre 9f62a84, o dono aprovou dividir o resultado do G1 em etapas e incluir os dois tipos de matéria. A v0.1.0 entrega a leitura de uma amostra aprovada manualmente e a rastreabilidade do build. Adia coleta automática e Security Evals para permitir verificar publicação e versão antes de automatizar a entrada e medir alterações. O objetivo original continua válido. A primeira versão sozinha não demonstra a eficácia de um agente.

## Experiência e limites
A primeira edição propõe no mínimo duas matérias, uma de cada tipo. O destaque é a mais recente por data editorial, com desempate pelo menor ID. A lista exibe todas as restantes sem repetição. O leitor pode abrir cada item e retornar à capa. O estado vazio atende um índice válido sem matérias, não substitui a amostra de lançamento.

- Síntese externa tem crédito institucional, Data original, Data editorial, link e blocos “O que diz a fonte” e “Leitura editorial”. O editor confronta os blocos com a fonte antes do push. O validador só verifica estrutura.
- Autoral usa assinatura Moretti Labs, rótulo “Autoral” e Data editorial. Não exigir referência inexistente. Declarar uso ou ausência de IA no texto e, se incorporadas futuramente, nas imagens. Exibir correções datadas com motivo e trecho afetado.
- Engenharia aberta exibe SHA do build, permalink e passos de reprodução. Até existir execução verificável, usar “Aguardando avaliação”. Sem contas ou telemetria próprias.

## Matriz de evidências do G2.2
HTML conferido pelo executor e pelo revisor. SHA-256
`8ff7f02c67ac03cea1154795e8d030e2fa62cdbfb9ba0853e8060f633b6199ff`

| Observado | Requisito | Prova pendente |
|---|---|---|
| Três sínteses e uma peça própria, capa com imagens | RF-001 | Rotular as datas por extenso, testar lista, ausência, autoria, avisos, correções e rejeição editorial. |
| Engenharia aberta aponta para ab8d0d2 | RF-002 | Substituir referência documental pelo SHA do build e reproduzir em checkout limpo. |
| Marca Intelligence v2.1 e temas responsivos | RNF-001 | Medir contraste, atalho, teclado nos dois sentidos e caminho do projeto. |
| Laboratório local com entradas fictícias | RS-001, RS-003 | Testar contrato do lote e política de conteúdo na implementação. Não reutilizar HTML dinâmico do protótipo. |
| HTML independente | RS-002, RS-004, RS-005 | Evidenciar CI, isolamento, aprovação, integridade, recuperação e proteção da conta. |

## Backlog e arquitetura
[JSON de trabalho](backlog/requisitos.json) · [Publicação](adr/0001-static-publishing.md) · [Evidências](adr/0002-evidence.md) · [Stack e custos](adr/0003-stack-hosting.md) · [Regras](arquitetura/regras.md) · [Ameaças](threat-model.md).

V2 e V3 no JSON indicam prioridade futura, não versões semânticas ou datas. RF-003 e RF-004 preservam coleta com aprovação humana e Security Evals. RF-005 trata de Evals editoriais posteriores. Reexaminar fontes, direitos, privacidade e custos antes de cada integração. Busca, voz, imagens, filtros, catálogos e laboratório interativo são demonstrações sem compromisso de entrega na v0.1.0. Não há confirmação da qualidade sonora.

## Esforço e tetos propostos
Estimativa técnica de 22/12/2026, sem histórico de velocidade deste portal. Cada linha corresponde a uma sessão com implementação, teste e registro do executor. Estimativa central considera reutilização do modelo e material editorial já curado. Margem para ajustes locais até o teto. Não inclui espera, revisão independente, produção de conteúdo ou correção extensa.

| Entrega provável | Cobertura | Estimativa | Teto de tempo | Gasto novo máximo |
|---|---|---:|---:|---:|
| Verificação de PR com amostra fictícia e separação de permissões | RS-002, RS-004 | 3 h | 4 h | R$ 0 |
| Validar as duas modalidades e rejeitar lote inválido | RF-001, RS-001 | 3 h | 4 h | R$ 0 |
| Ler capa, lista e matéria com correção nos dois temas | RF-001, RNF-001, RS-003 | 3 h | 4 h | R$ 0 |
| Conferir revisão e reproduzir build | RF-002, RS-004 | 2 h | 3 h | R$ 0 |
| Ensaiar liberação, falha e recuperação fora de produção | RS-002, RS-005 | 2 h | 3 h | R$ 0 |
| Total | | 13 h | 18 h | R$ 0 |

Interromper ao atingir o teto ou prever gasto, registrar desvio e replanejar com o dono. Hipóteses de planejamento sujeitas a aceite, sem habilitar o laço ou reservar agenda. Cotas e fontes no ADR 0003.

## Aceite e medição
Conferir completude de crédito e datas por matéria externa e reproduções bem-sucedidas por tentativa em checkout limpo. Registrar numeradores, denominadores e SHA. Denominador zero significa sem dados. Exigir todos os critérios MVP demonstrados para aceite da entrega. Antes da construção, concluir revisão de G2, aceite das decisões e tetos, criação dos slices e baseline por PR próprio.
