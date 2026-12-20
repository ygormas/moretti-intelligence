# 0002 — Evidências por versão
- Data: 2026-12-20
- Status: proposta

## Contexto
Uma alteração de gabarito pode mudar o resultado sem mudança do agente.
## Decisão
Fixar casos, gabarito e critérios antes da inferência. Associar cada execução ao SHA, versão das ferramentas, identificador do conjunto e tipo de execução. Separar replay de inferência nova. Publicar somente evidências revisadas e apontar para o Moretti Labs quando disponíveis.
## Alternativas consideradas
Um placar agregado sem histórico impede conferir quais entradas foram usadas.
## Consequências
Comparar apenas execuções compatíveis. Qualquer troca de gabarito inicia outra série. Sem execução, mostrar “Aguardando avaliação”.
