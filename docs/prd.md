# Moretti Intelligence · visão da v0.1.0
- Origem: chatgpt · 2026-12-22
- Estado: proposta de G2 · PRO-182 · trilha M · alvo ASVS L2

## Para quem e para quê
Um leitor brasileiro quer entender uma notícia internacional de IA ou segurança, identificar o que a fonte afirmou e distinguir a interpretação editorial. Um avaliador técnico quer identificar a versão que está vendo e reproduzir a verificação sem confiar apenas em um placar.

## Primeira entrega proposta
A capa apresenta uma síntese aprovada manualmente. A matéria mantém texto em português, crédito, datas e acesso à fonte. A seção Engenharia aberta leva ao commit do build, aos passos para reproduzi-lo e ao estado da avaliação. A interface usa a identidade Intelligence v2.1 da família Moretti Labs em dois temas. Sem edição, informar a ausência. Em caso de falha de validação, preservar a edição anterior.

Os [cinco requisitos e seus critérios](backlog/requisitos.json) definem a proposta. As [decisões de publicação](adr/0001-static-publishing.md), [evidências](adr/0002-evidence.md) e o [modelo de ameaças](threat-model.md) aguardam revisão independente.

## Conferência do protótipo G2.2
Referência de UX de 20/12/2026. Acesso pelo PRO-182. SHA-256 do HTML conferido em 22/12/2026

`8ff7f02c67ac03cea1154795e8d030e2fa62cdbfb9ba0853e8060f633b6199ff`

| Experiência observada | Vínculo | Limite da evidência |
|---|---|---|
| Capa ilustrada, três sínteses históricas do NIST e um texto autoral | RF-001 | Atribuição demonstrada. Distinguir autoria própria de fonte externa. Falta comprovar acervo vazio. Imagens e volume não são critérios de aceite. |
| Engenharia aberta e Evals | RF-002 | ab8d0d2 identifica documentos. Falta o SHA de um build real e a reprodução limpa. |
| Marca, dois temas, teclado e larguras | RNF-001 | Testes parciais do HTML. Repetir na aplicação publicada sob o subdiretório, inclusive o percurso reverso. |
| Laboratório de cinco etapas com três entradas | RS-001 | Simula fonte e aprovação. Não valida o índice, a origem da URL ou o pacote final. |
| HTML independente | RS-002 | Não comprova controles do PR, permissões, deploy ou recuperação. |

## O que fica fora desta versão
- Demonstrado para discussão de UX: ilustrações, busca, navegação temática, catálogos de frameworks, regulação e certificações, leitura em voz e laboratório interativo. A reprodução sonora não foi confirmada. Manter texto acessível e controle de interrupção se a voz avançar.
- Evolução prevista: coleta automática com aprovação humana, deduplicação e ranking, Security Evals com evidências no Moretti AI Security e, posteriormente, Evals editoriais. Reavaliar fontes, direitos de uso, privacidade e custos antes de integrar.
- Ideias sem compromisso de entrega: trilhas, glossário, vídeos e comparadores. Sem contas, rastreamento ou serviços pagos nesta proposta.

## Como conferir o resultado
Registrar matérias externas com crédito e datas completos sobre o total publicado, além de verificações reproduzidas sobre tentativas em checkout limpo. Publicar contagens e versão. Denominador zero significa sem dados. Exigir todos os casos obrigatórios aprovados para o aceite. Separar qualidade do código, resultado do agente e preferência de leitura.

## Decisões pendentes
O dono valida a experiência e o recorte após o parecer independente. Confirmar se algum recurso demonstrativo entra na primeira versão e estimar impacto antes de mudar o JSON. Só após aceite registrar ADRs aceitos, dividir o trabalho no Linear e congelar os requisitos com seus IDs em PR próprio. Antes do laço, estabelecer teto de tempo e gasto por entrega.
