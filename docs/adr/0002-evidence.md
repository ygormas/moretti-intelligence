# 0002 — Evidências por versão
- Origem: chatgpt · 2026-12-22
- Data inicial: 2026-12-20
- Status: aceita em 2026-12-23
- Requisitos: RF-002, RS-002

## Contexto
A revisão de documentos, um exercício local e uma inferência de IA produzem evidências diferentes. Um placar isolado não permite verificar o efeito de uma mudança.

## Decisão
Na v0.1.0 gerar metadados a partir do checkout usado no build. Confirmar o SHA completo contra o evento autorizado da main. Gerar permalink pelo repositório fixo e pelo SHA, sem aceitar URL editorial. Omitir placar e mostrar “Aguardando avaliação” quando não houver execução verificável. Ausência ou divergência do SHA do build bloqueia a publicação.

Em Engenharia aberta, informar versão exata do Node, gerenciador, lockfile e passos de reprodução. Validar em checkout limpo do mesmo commit a instalação, a verificação e a geração do site. Conferir a base de URLs e o SHA exibido. Os comandos finais serão testados na construção antes de serem publicados. O protótipo G2.2 identifica somente uma revisão documental.

### Contrato futuro para Security Evals
Antes da inferência, fixar conjunto reservado, gabarito, critérios e versões. Registrar por execução identificador, SHA, versão da ferramenta e do modelo, configuração, identificador do conjunto, modo, data, decisão humana e referência da evidência sanitizada. Não enviar conteúdo sensível para a seção pública.

Distinguir simulação didática, replay de saída gravada e inferência independente. Vincular versão inicial, triagem, revisão, diff e reteste. Comparar apenas séries compatíveis. Troca de gabarito inicia outra série. Informar denominadores, omissões e limitações. A integração com Moretti AI Security e os Evals editoriais estão fora da primeira entrega.

## Alternativas consideradas
Um link para main muda com o tempo. Um painel agregado sem origem não permite reproduzir o resultado.

## Consequências
A rastreabilidade exige conservar versões e revisar o material divulgado. Uma mudança no código pode corrigir um teste sem demonstrar melhora do agente.
