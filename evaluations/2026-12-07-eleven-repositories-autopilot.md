# Avaliação em lote: 11 repositórios externos

Data: 2026-12-07. Workflow: arsenal-autopilot + skill-security-review + verify-before-claim. Fonte canônica: ARSENAL INDEX.md em master; todas as fontes externas confirmadas com default branch main. Revisão estática e proporcional; nenhum instalador, modelo, MCP, CLI, broker, browser ou SDK externo foi executado. Não representa auditoria completa de segurança nem teste de eficácia.

## Ledger

| Fonte | Classe | Decisão | Owner / motivo |
|---|---|---|---|
| [backnotprop/plannotator](https://github.com/backnotprop/plannotator) | A/D | KEEP_EXTERNAL_REFERENCE | coding-agent-engineering já incorporou review ancorado, versão, feedback e approval em 2026-11-21; README atual não justifica reabertura sem delta comprovado. Hooks, app local e Inbox/MCP externos. |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | A/D | UPDATE_EXISTING + KEEP_EXTERNAL_REFERENCE | design-system-extraction: handoff por snapshot autocontido de estado + DESIGN.md, QA e limites de exportação. Stitch MCP/API key e scripts não importados. |
| [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src) | A/D | KEEP_EXTERNAL_REFERENCE | web-quality-audit já incorpora guidance nativo, browser support, fallback e testes. Catálogo atualizado não é motivo para importar centenas de guias; CLI Node externa. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | D | KEEP_EXTERNAL_REFERENCE | Agente pessoal local com browser, workspace, contas, Vault e aprovações. ai-workflow-automation-engineering, agent-action-governance e computer-use-agent-engineering já são owners dos métodos relevantes; sem novidade comprovada. Preview, credenciais, sandbox, updater e permissões requerem auditoria de runtime. |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | A/D | KEEP_EXTERNAL_REFERENCE | code-review já contém inventário de cobertura, validação de localização, refutação e deduplicação atribuídas à fonte. CLI/LLM remoto, risco de envio de código; não reproduzidos benchmarks. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | A/D | KEEP_EXTERNAL_REFERENCE | niche-research já separa facts/discourse, janela, métricas de engajamento e source health. v4.9.0 depende de engine Python, scripts e credenciais opcionais; busca web comum não equivale à engine. |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | A/D | UPDATE_EXISTING + KEEP_EXTERNAL_REFERENCE | diagnosing-bugs recebe investigação de heap com baseline, repetição, reversão, retenção e reteste; web-quality-audit já tem LCP. Espelho GitHub remete a Chromium upstream. MCP/CLI browser e flags de memória externos, telemetry e CrUX exigem governança. |
| [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | A/D | UPDATE_EXISTING + KEEP_EXTERNAL_REFERENCE | investment-portfolio-analysis: gate de risco antes de screener e pós-mortem de toda saída tática; mantém método sem regras numéricas inventadas, sem broker/API/execução. |
| [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) | A/D | UPDATE_EXISTING + KEEP_EXTERNAL_REFERENCE | generative-ui-engineering: contrato versionado de eventos, lifecycle, recuperação de estado, replay e aprovação host-side; diferenciar conformance de compatibilidade. Não instalar SDK. |
| [meta/astryx](https://github.com/meta/astryx) | D | KEEP_EXTERNAL_REFERENCE | design-system-governance já atualizado em 2026-11-21. Biblioteca React 19+/CSS/CLI em beta, sem mudança metodológica material constatada; init pode alterar instruções locais. |
| [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) | D | UPDATE_EXISTING + KEEP_EXTERNAL_REFERENCE | image-to-svg-vectorization: seleção condicional de reconstrução neural para raster complexo e gates de QA; backend experimental não instalado. Requer GPU BF16/Linux no exemplo, pesos e trust_remote_code; alfa achatado. |

## Evidências de leitura

README dos 11, metadata de branch e listagem de raízes/áreas de candidatos quando necessária. Stitch: plugins/stitch-design/skills/{code-to-design,extract-static-html}/SKILL.md. Nod: SECURITY.md. last30days: skills/last30days/SKILL.md (v4.9.0). Chrome DevTools: skills/memory-leak-debugging/SKILL.md. Trading: workflows/swing-opportunity-daily.yaml e workflows/trade-memory-loop.yaml. AG-UI: spec/README.md, spec/RECONCILIATION.md e listagem spec/1.0. Unlimited-SVG: infer_hf.py. Avaliação anterior: evaluations/2026-11-21-astryx-modern-web-guidance-plannotator.md. Owners lidos para comparação.

## Segurança e portabilidade

CAUTION / static_only para metodologia adaptada. Não autoriza instalar ou operar a infraestrutura. Não auditadas integralmente cadeias de instalação, binários, pesos, licenças de dependências, runtime ou alegações de performance. Sem execução de código externo ou transferência de dados privados. Referências externas continuam condicionais; segurança do backend deve ser verificada antes de uso.

## Implementação e critérios

Cinco alterações incrementais no mesmo lote:
- skills/design-system-extraction/SKILL.md
- skills/generative-ui-engineering/SKILL.md
- skills/diagnosing-bugs/SKILL.md
- skills/investment-portfolio-analysis/SKILL.md
- skills/image-to-svg-vectorization/SKILL.md

Cada seção inclui trigger contextual, near-miss, critérios de verificação, proveniência e limites reais. Nenhuma nova skill/stack; nomes, descriptions e rotas preservados, portanto ARSENAL INDEX.md não requer alteração. Releitura pós-publicação e checagem de diff devem verificar o commit canônico. Não há teste comportamental executado.
