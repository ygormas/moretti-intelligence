# Modelo de ameaças · edição, publicação e leitura
- Origem: chatgpt · 2026-12-22
- Trilha M · alvo ASVS L2 · G2 aprovado em 23/12/2026 · SCR-065

## Dados e limites de confiança
Proteger material ainda privado, integridade da edição, identidade do aprovador e versão servida. Cada travessia entre blocos exige nova verificação. O Git público já é divulgação, mesmo antes do deploy.

```mermaid
flowchart TD
 subgraph EXT[Externo não confiável]
 F[Fonte] 
 X[Fork público]
 end
 subgraph PRIV[Curadoria privada]
 R[(Rascunhos)]
 H{Revisão humana}
 R --> H
 H -->|Reter| R
 end
 subgraph PUB[Git público e CI sem privilégios]
 P[(PR público)]
 C[Verificação isolada]
 P --> C
 end
 subgraph TRUST[Branch protegida e build confiável]
 M[(main)]
 B[Validar e reconstruir]
 D[(Artefato e digest)]
 M --> B --> D
 end
 subgraph PROD[Ambiente protegido]
 A{Aprovação do dono}
 S[(Pages)]
 A -->|Autorizado| S
 end
 F -->|Texto e origem| R
 H -->|Só material liberado| P
 X -->|Contribuição não confiável| P
 C -->|Checks e merge pelo dono| M
 D -->|SHA e digest verificados| A
 S -->|HTML com CSP| L[Navegador do leitor]
```

## Decisões STRIDE
Mitigada designa controle especificado para a construção. Não significa controle implementado ou testado. Apenas A9 foi aceita pelo dono, sob a condição abaixo.

| ID · classe | Travessia e impacto | Decisão e prova exigida | Requisito · checklist |
|---|---|---|---|
| A1 · S/T | Fonte → curadoria. Falsa atribuição ou opinião misturada à síntese, alta | Mitigada. Editor confronta original e separação dos blocos. Editor confere autoria e destino final após redirecionamentos antes do envio público. Reter destino incerto ou externo. Build sem rede para URLs editoriais. Validar com WHATWG URL, HTTPS na porta padrão, sem credenciais, host DNS válido nist.gov ou subdomínio .nist.gov. Recusar falsonist.gov e nist.gov.exemplo.com. Publicar href normalizado. | RS-001, RS-005 · SCR-067 |
| A2 · I | Privado → Git. Exposição de segredo ou material retido, alta | Mitigada. Revisar antes do push, verificar segredos localmente e no PR. Só exemplos sintéticos. Parar e revogar em caso de exposição. | RS-002, RS-005 · SCR-039 |
| A3 · E | Fork → CI. Obtenção de permissão de escrita ou credencial, alta | Mitigada. PR sem segredos, token somente leitura, sem checkout de fork em evento privilegiado. Conferir permissões e isolamento de cache. | RS-002 · SCR-066, SCR-067 |
| A4 · T | Registro de pacotes e ações → build. Substituição de componente, alta | Mitigada. SHA integral das ações, lockfile, versões exatas, análise de manutenção e Dependabot. Ensaiar recusa de versão não fixada. | RS-004 · SCR-044, SCR-045, SCR-046, SCR-047 |
| A5 · S/E | Conta → ambiente. Aprovação fraudulenta, alta | Mitigada. MFA, proteção de main, dono como revisor, sem bypass. Verificar recusa de ator indevido. Se houver suspeita, suspender deploy, revogar sessões e revalidar SHA em canal confiável. | RS-002, RS-005 · SCR-066, SCR-067 |
| A6 · R/T | Build → Pages. Troca do pacote ou negação da autoria, alta | Mitigada. Validar SHA e digest contra registro do job confiável. Preservar ator, hora e execução em histórico restrito. Não interpolar entrada livre nos logs. | RS-004, RS-005 · SCR-047, SCR-056, SCR-057 |
| A7 · T/E | Índice → navegador. Execução de script não autorizado, alta | Mitigada. Texto literal, lint B05 e CSP. Confirmar bloqueio de script sem hash em HTML de ensaio. | RS-001, RS-003 · SCR-066, SCR-067 |
| A8 · D | Lote → build. Excesso de volume ou falha na entrega, média | Mitigada. Limites antes do processamento, falha fechada e teste com publicador em memória. | RS-001, RS-002 · SCR-066, SCR-067 |
| A9 · T | Página em quadro de terceiro. Apresentação enganosa, baixa para leitura sem transação | Aceita pelo dono em 23/12/2026 apenas para a versão estática de leitura, sem transações. Reavaliar risco e hospedagem antes de qualquer função sensível, inclusive contas ou escrita. | RS-003 · SCR-066 |

## Política de conteúdo e recuperação
No início de head, depois do charset e antes de recursos, usar meta http-equiv="Content-Security-Policy". Gerar os hashes SHA-256 em base64 dos blocos finais confiáveis, sem incluir campos editoriais em código executável. Substituir os marcadores abaixo no build. Bloquear emissão com marcadores vazios ou literais.

```text
default-src 'none'; script-src 'sha256-HASH_JS'; style-src 'sha256-HASH_CSS'; img-src data:; font-src data:; base-uri 'none'; form-action 'none'; object-src 'none'; connect-src 'none'
```

Não depender de cabeçalhos personalizados. [A CSP em meta](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) não implementa [frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors). Referências consultadas em 22/12/2026. O protótipo usa handlers e HTML dinâmico e não serve de base executável para produção.

Se o problema surgir após publicar, seguir [ADR 0001](adr/0001-static-publishing.md) e registrar correção. A reversão não remove informação já exposta. Reabrir o modelo antes de ingestão automática, síntese remota de voz ou tratamento de dados pessoais.
