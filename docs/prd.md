# Moretti Intelligence · escopo aprovado da v0.1.0
- Origem: chatgpt · 2026-12-22
- PRO-182 · G2 aprovado em 23/12/2026 · trilha M · alvo ASVS L2

## Problema e decisão de produto
O leitor brasileiro precisa distinguir o que uma fonte internacional informou da interpretação editorial em português. Quem avalia a engenharia precisa identificar a versão entregue e reproduzir as verificações.

Em 22/12/2026, após o parecer sobre 9f62a84, o dono aprovou dividir o resultado do G1 em etapas e incluir os dois tipos de matéria. A v0.1.0 entrega a leitura de uma amostra aprovada manualmente e a rastreabilidade do build. Adia coleta automática e Security Evals para permitir verificar publicação e versão antes de automatizar a entrada e medir alterações. O objetivo original continua válido. A primeira versão sozinha não demonstra a eficácia de um agente.

## Experiência e limites
A primeira edição propõe no mínimo duas matérias, uma de cada tipo. O destaque é a mais recente por data editorial, com desempate pelo menor ID. A lista exibe todas as restantes sem repetição. O leitor pode abrir cada item e retornar à capa. O estado vazio atende um índice válido sem matérias, não substitui a amostra de lançamento.

- Síntese externa tem crédito institucional, Data original, Data editorial, link e blocos “O que diz a fonte” e “Leitura editorial”. O editor confronta os blocos com a fonte antes do push. O validador só verifica estrutura.
- Autoral usa assinatura Moretti Labs, rótulo “Autoral” e Data editorial. Não exigir referência inexistente. Declarar uso ou ausência de IA no texto e, se incorporadas futuramente, nas imagens. Exibir correções datadas com motivo e trecho afetado.
- Engenharia aberta exibe SHA do build, permalink e passos de reprodução. Até existir execução verificável, usar “Aguardando avaliação”. Sem contas ou telemetria próprias.

## Registro de aceite · 23/12/2026
O dono aprovou o [G2 e as três decisões arquiteturais](https://github.com/ygormas/moretti-intelligence/pull/1#issuecomment-8005314514) sobre o commit cd217282879d08a8bd9dd3e96e9d8c094db69bdd. A [decisão posterior](https://github.com/ygormas/moretti-intelligence/pull/1#issuecomment-8005538214) substitui o G2.4 pelo G2.5 sem alterar as demais decisões.

- Protótipo aceito: `Moretti-Intelligence-G2.5.html`. SHA-256 dos bytes do HTML: `28ab592db6b0c4d13d52eb23cf5ed9cb87e307875c1c9752a795e3466ac31d08`.
- A [conferência independente](https://github.com/ygormas/moretti-intelligence/pull/1#issuecomment-8005516556) confirmou a correção do contraste na capa clara. O protótipo orienta a UX. Recursos demonstrativos não ampliam o MVP.
- ADRs 0001, 0002 e 0003 aceitos. A9 aceito exclusivamente para leitura estática. Reavaliar antes de qualquer função sensível.
- Sínteses externas da v0.1.0 usam somente fontes oficiais HTTPS de nist.gov e subdomínios, segundo RS-001. Antes do envio público, a revisão humana confirma autoria e destino final após redirecionamentos. O build valida a URL localmente sem acessá-la e publica o href normalizado (HTTPS, porta padrão, sem credenciais).
- Exceção ao §3 do STANDARDS aprovada para manter `moretti-intelligence` sem prefixo e preservar o nome público. MIT apenas para código. Conteúdo autoral, identidade visual e marcas têm direitos reservados. Preservar licenças de terceiros.
- Autorizados cards e baseline em PR separado. Construção depende de priorização do portfólio e liberação do dono. Sem autorização de publicação.

## Matriz de evidências do G2.5

| Observado | Requisito | Prova pendente |
|---|---|---|
| Três sínteses e uma peça própria, capa com imagens | RF-001 | Revalidar rótulos de datas na implementação e testar lista, ausência, autoria, avisos, correções e rejeição editorial. |
| Engenharia aberta aponta para ab8d0d2 | RF-002 | Substituir referência documental pelo SHA do build e reproduzir em checkout limpo. |
| Marca Intelligence v2.1 e temas responsivos | RNF-001 | Medir contraste, atalho, teclado nos dois sentidos e caminho do projeto. |
| Laboratório local com entradas fictícias | RS-001, RS-003 | Testar contrato do lote e política de conteúdo na implementação. Não reutilizar HTML dinâmico do protótipo. |
| HTML independente | RS-002, RS-004, RS-005 | Evidenciar CI, isolamento, aprovação, integridade, recuperação e proteção da conta. |

## Backlog e arquitetura
[JSON de trabalho](backlog/requisitos.json) · [Publicação](adr/0001-static-publishing.md) · [Evidências](adr/0002-evidence.md) · [Stack e custos](adr/0003-stack-hosting.md) · [Regras](arquitetura/regras.md) · [Ameaças](threat-model.md).

V2 e V3 no JSON indicam prioridades futuras. O G2 da v0.1.0 não autoriza construir S06–S08. Cada horizonte exige novo aceite formal e nova baseline conforme §13.2. RF-003 e RF-004 preservam coleta com aprovação humana e Security Evals. RF-005 trata de Evals editoriais posteriores. Reexaminar fontes, direitos, privacidade e custos antes de cada integração. Busca, voz, imagens, filtros, catálogos e laboratório interativo são demonstrações sem compromisso de entrega na v0.1.0. Não há confirmação da qualidade sonora.

## Esforço e tetos aprovados
Estimativa técnica de 22/12/2026, sem histórico de velocidade deste portal. Cada linha corresponde a uma sessão com implementação, teste e registro do executor. Estimativa central considera reutilização do modelo e material editorial já curado. Margem para ajustes locais até o teto. Não inclui espera, revisão independente, produção de conteúdo ou correção extensa.

| Entrega provável | Cobertura | Estimativa | Teto de tempo | Gasto novo máximo |
|---|---|---:|---:|---:|
| Verificação de PR com amostra fictícia e separação de permissões | RS-002, RS-004 | 3 h | 4 h | R$ 0 |
| Validar as duas modalidades e rejeitar lote inválido | RF-001, RS-001 | 3 h | 4 h | R$ 0 |
| Ler capa, lista e matéria com correção nos dois temas | RF-001, RNF-001, RS-003 | 3 h | 4 h | R$ 0 |
| Conferir revisão e reproduzir build | RF-002, RS-004 | 2 h | 3 h | R$ 0 |
| Ensaiar liberação, falha e recuperação fora de produção | RS-002, RS-005 | 2 h | 3 h | R$ 0 |
| Total | | 13 h | 18 h | R$ 0 |

Interromper ao atingir o teto ou prever gasto, registrar desvio e replanejar com o dono. Planejamento aprovado em 23/12/2026, sem habilitar o laço ou reservar agenda. Cotas e fontes no ADR 0003.

## Aceite e medição
Conferir completude de crédito e datas por matéria externa e reproduções bem-sucedidas por tentativa em checkout limpo. Registrar numeradores, denominadores e SHA. Denominador zero significa sem dados. Exigir todos os critérios MVP demonstrados para aceite da entrega. O registro do G2 se completa com os cards e a integração de docs/baseline/scope-v1.json na main por PR próprio.
