# Flawless UI/UX — avaliação de 2026-12-18

## Fonte e revisão

- [Repositório original](https://github.com/smokeeaasd/flawless-ui-ux), licença MIT (Copyright 2026 smokeeaasd), package.json v3.0.0.
- Revisão observada: [51306a66a8e7419e9eab2cd2b42fef097b632b07](https://github.com/smokeeaasd/flawless-ui-ux/commit/51306a66a8e7419e9eab2cd2b42fef097b632b07).
- Lidos README, SKILL.md, referências init/project-context/inspection, docs/product-aware-workflows, manifesto, LICENSE, installer Bash, entrypoint Node, evals/README; revisão estática seletiva dos módulos install, flow, consistency e verify. Não se trata de auditoria exaustiva de código/dependências.
- Stack: evaluate-and-import-skill; skill-security-review; comparação com web-design-engineer, design-direction, interaction-polish, web-quality-audit e runtime-ui-verification.

## Classificação e decisão

**B — boa metodologia; ABSORB_METHOD_ONLY.** O componente CLI é **D — skill técnica**, mantido como referência opcional, não instalado. Não criar novo owner nem stack.

A skill aborda setup de contexto do produto, criação, redesign, refinamento e review de UI web, mobile nativa e desktop. Orienta composição, tipografia, cor, conteúdo, estados, interações, acessibilidade e auditoria contextual; 27 referências e estudos são material sob demanda. O CLI local lê contexto/source e inspeciona navegador, produzindo evidência JSON e HTML opcional, screenshots, comparações e cobertura. A aplicação das correções continua sendo do agente, não do CLI.

O método é útil sobretudo em criação ampla sem conhecimento persistente do produto, redesign que deve preservar fatos/fluxos e múltiplas telas com componentes compartilhados. Não é necessário para ajustes pontuais nem tarefas de backend. O benefício é tornar explícita a passagem de contexto, limites da intervenção e equivalência da evidência, não garantir que todo design será bom.

## Overlap e ganho incremental

| Capacidade | Owner atual | Decisão |
|---|---|---|
| Contexto produto/design, tipos de superfície, anti-slop, preservação de marca, QA | web-design-engineer (incl. Impeccable), design-direction | Incorporar somente onboarding explícito com recuperação/record substantivo, confirmação proporcional, retomada automática da tarefa e gate de composição de três alternativas internas quando aberto. |
| Tipografia, layout, cor, sistemas, estados e microinterações | design-direction, web-design-engineer, interaction-polish | Já cobertos; não importar biblioteca de referências nem presets. |
| Acessibilidade, performance, evidência e limites de ferramenta | web-quality-audit, runtime-ui-verification | Já cobertos; não duplicar scanner ou score. |
| Comparar mesmo papel/variante entre rotas/estados e revalidar por identidade de caso | runtime-ui-verification | Incorporar inventário contextual, roteiro selecionado explicitamente, comparação com categoria não revalidado. |
| CLI install/update/doctor/context/inspect/verify | ferramenta opcional | Referência D, não instalar nem copiar código. |

## Segurança e portabilidade

**CAUTION / static_only** para o pacote executável, **APPROVE / static_only** para a adaptação textual de baixo privilégio. package.json declara Node >=22.12, Playwright 1.64.1, axe-core/playwright 4.14.0, Clack prompts 1.8.1; Bun é toolchain de desenvolvimento. O installer Bash copia arquivos para diretórios de agentes locais/globais e recusa destinos existentes; o CLI tem instalação/update que escrevem cópias e registros. O README oferece execução via npx/pnpm/bunx, inclusive latest e modo --yes (escopo potencialmente amplo). Não executar instalação, downloads de browsers, update ou código da fonte. Dependências e cadeia npm não foram auditadas em profundidade. A versão publicada e o runtime local não foram testados.

Inspeção renderizada depende de servidor do projeto e Chromium compatível. O fluxo explícito documenta bloqueios de escrita HTTP, WebSockets e popups, mas ações podem executar código cliente e navegar; reports/screenshots podem capturar dados sensíveis. O manifesto não deve autorizar replay ou seleção de executável; manter ambiente permitido, dados fictícios, escopo mínimo e revisão de alvos. Sem runtime, registrar lacunas. Não presumir capacidades nativas iOS/Android ou certificação WCAG. Não persistir diretório .flawless-ui-ux nem comandos próprios de outros agentes. Nenhuma mudança em projetos consumidores.

## Implementação publicada

- [skills/web-design-engineer/SKILL.md](../skills/web-design-engineer/SKILL.md) — onboarding de produto sem confundir briefing e design; condições de entrada/saída, retomada, escopo, composição e semântica de dados. Commit [88c0f861493678882e1d9762b3aa60b5ac829904](https://github.com/paulociano/skill-arsenal/commit/88c0f861493678882e1d9762b3aa60b5ac829904).
- [skills/runtime-ui-verification/SKILL.md](../skills/runtime-ui-verification/SKILL.md) — consistência multi-superfície com identidade de caso e evidência comparável, replay declarativo autorizado, cobertura inconclusiva explícita. Commit [adfa4e4ba3a58b1cc20dede1d676fe6c8cb7802c](https://github.com/paulociano/skill-arsenal/commit/adfa4e4ba3a58b1cc20dede1d676fe6c8cb7802c).

O índice não mudou: nomes/descriptions e roteamento permanecem válidos. Nenhum owner duplicado. Releitura dos dois arquivos no GitHub confirmou conteúdo exato e frontmatter original preservado.

## Aceite e limites

- Should-trigger: nova UI ampla sem contexto substantivo → confirmar apenas lacunas, registrar produto antes de escolher design e retomar o pedido; não criar documento concorrente.
- Near-miss: revisão sem alterações ou pequeno ajuste local → não fazer onboarding nem mutar arquivos.
- Should-trigger: correção de componente compartilhado em rotas distintas → comparar roles/variantes equivalentes e revalidar mesmos casos.
- Near-miss: apenas análise estática ou alvo ausente no reteste → declarar cobertura desconhecida, não alegar correção.

Os casos acima são critérios de comportamento propostos, não testes executados. A fonte contém estudos e avaliações manuais com cobertura e resultados parciais/pêndencias; não se reproduziu benchmark de qualidade visual, execução de CLI, instalação ou testes de navegador. Validação desta adoção: static_only (comparação de ownership, leitura, revisão de texto e confirmação de publicação).
