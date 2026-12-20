# Fluxo crítico · revisão pendente
```mermaid
flowchart TD
 A[Fonte externa] --> B[Curadoria privada]
 B --> C[Revisão humana]
 C --> D[Resumo aprovado em PR público]
 D --> E[Validação isolada]
 E --> F[Merge pelo dono]
 F --> G[Build da main]
 G --> H[GitHub Pages]
```

| Fronteira | Risco | Controle e teste de aceite |
|---|---|---|
| Fonte para curadoria | Conteúdo enganoso ou ativo | Conferir original e autoria. Aceitar texto simples e links HTTPS de origens autorizadas. Testar rejeição de origem ausente. |
| Curadoria para Git | Exposição em histórico público | Revisar antes do primeiro push. Usar apenas exemplos sintéticos para simular rascunhos. |
| PR para publicação | Alteração sem revisão | Isolar credenciais do deploy e verificar que PR não publica. Exigir lint, testes, Gitleaks e Semgrep. |
| Build para leitor | Métrica sem evidência | Conferir SHA e identificador da execução. Omitir placar incompleto. |

Risco residual de erro editorial. Registrar correção datada e permitir retorno ao último artefato aprovado. Reavaliar antes de adicionar coleta automática.
