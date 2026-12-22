# Modelo de ameaças · fluxo editorial crítico
- Origem: chatgpt · 2026-12-22
- Estado: proposta para revisão independente · trilha M · alvo ASVS L2

```mermaid
flowchart TD
 A[Fonte externa] --> B[Curadoria privada]
 B --> C{Aprovação humana}
 C -->|Pendente| D[Reter em privado]
 C -->|Liberado| E[PR público]
 E --> F[CI somente leitura]
 F -->|Falha| G[Bloquear alteração]
 F -->|Passou| H[Merge pelo dono]
 H --> I[Build da main e SHA]
 I -->|Inválido| J[Preservar edição]
 I -->|Válido| K[Autorização do dono]
 K --> L[Pages e leitor]
```

| Fronteira e ativo | Risco | Controle e evidência exigida |
|---|---|---|
| Fonte → curadoria · autoria | Conteúdo falso, sem atribuição ou sem permissão | Editor confere original, datas e autorização antes do Git. RF-001 verifica o crédito visível. |
| Curadoria → Git · confidencialidade | Rascunho, segredo ou dado pessoal exposto no primeiro push | Manter material privado fora do repositório. Inspeção local prévia. Gitleaks no PR é complementar e tardio para prevenir exposição inicial. Testar só com dados fictícios. |
| Lote → índice · integridade | Texto ativo, URL enganosa ou aprovação forjada | RS-001 verifica campos, origem HTTPS exata e aprovação. Comparar com revisão humana. Testar texto literal e rejeição de lote misto sem artefato. |
| PR → main · credenciais | Código não revisado obtém acesso ao deploy | RS-002 exige jobs separados, permissões mínimas, regras da branch e aprovação. Inspecionar permissões efetivas e retenção da versão anterior em falha simulada. |
| Build → leitor · rastreabilidade | SHA incorreto ou simulação apresentada como resultado | RF-002 compara metadados com checkout e permalink. Divergência impede distribuição. Sem execução, nenhuma pontuação. |

**Risco residual.** A fonte pode mudar depois da revisão. Registrar correção datada e seguir a recuperação do [ADR 0001](adr/0001-static-publishing.md). Em exposição de segredo, interromper a publicação e acionar revogação pelo dono. Reverter conteúdo não desfaz a exposição. Reavaliar fronteiras antes de coleta automática, voz remota ou integração de IA.
