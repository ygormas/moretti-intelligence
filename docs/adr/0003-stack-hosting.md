# 0003 — Stack e hospedagem
- Origem: chatgpt · 2026-12-22
- Status: aceita em 2026-12-23 · complementa 0001 e 0002
- Requisitos: RF-001, RF-002, RNF-001, RS-001 a RS-005

## Contexto
Leitura pública sem sessão, amostra aprovada antes do build, revisão por PR e limite de gasto incremental zero. A aplicação precisa reproduzir a versão entregue e funcionar sob /moretti-intelligence/.

## Decisão
Usar Node.js com TypeScript no build e React com TypeScript no navegador. Um único contrato de conteúdo, validado em tempo de execução antes da renderização. React atende navegação e alternância de tema. Roteamento por fragmento evita depender de reescrita do servidor. Aplicar as regras da trilha M e o padrão do tooling-template-app. Fixar versões e lockfile na construção. Sem API, banco ou autenticação no MVP.

Hospedar a saída estática no GitHub Pages do repositório público. O job de deploy só consome a reconstrução validada da main. O ambiente github-pages exige o dono como revisor e restringe a branch a main. Desabilitar bypass administrativo. Caso o fluxo impeça o próprio iniciador de aprovar, exigir iniciador distinto do dono e manter publicação bloqueada até resolver a configuração. Sem liberação automática.

## Alternativas consideradas
- Django ou Go com React permitiriam geração estática e futuras APIs. Hoje duplicariam tipos, ferramentas e manutenção sem demanda de servidor.
- HTML gerado sem React reduziria o JavaScript inicial, mas afastaria o portal da stack aprovada e do modelo de testes compartilhado.
- Hospedagem estática com controle de cabeçalhos HTTP facilitaria uma CSP por resposta. Exigiria outro provedor, integração de identidade e revisão de custos. Reavaliar se proteção contra enquadramento for indispensável.
- Um servidor próprio permitiria conteúdo dinâmico, com operação e atualização contínuas fora do recorte aprovado.

## Consequências e custo incremental
Estimativa de planejamento em 22/12/2026: R$ 0 por mês em hospedagem e execução adicional, enquanto o repositório for público, forem usados somente runners padrão e não houver armazenamento cobrado, domínio novo, serviços ou APIs pagos. Não inclui trabalho humano nem assinaturas existentes. Compatível com G1. Sem autorização de despesa.

| Recurso | Condição e limite de projeto |
|---|---|
| [Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) e [limites](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) | Repositório público em GitHub Free. Site até 1 GB, banda com limite flexível de 100 GB/mês. Orçamento interno proposto de 5 MiB para o HTML. |
| [Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions) | Execução padrão em repositórios públicos sem cobrança por minuto. Proibir runners maiores. Evitar caches e reter artefatos somente pelo menor prazo necessário. |
| [Ambientes](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) | Verificar proteção e aprovação obrigatória antes do primeiro deploy. |

Fontes oficiais consultadas em 22/12/2026. Antes da ativação, o dono verifica plano, orçamento e disponibilidade dos controles. Suspender se houver previsão de cobrança, excedente ou mudança de visibilidade. Não migrar automaticamente.
