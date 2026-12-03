# Trail-Code (Graft) — avaliação 2026-12-03

- Fonte: https://github.com/trailhq/Trail-Code (MIT; TypeScript; branch main).
- Evidência: [README](https://github.com/trailhq/Trail-Code/blob/main/README.md) blob 44f79c59bdd9f24e13319328d0f3cfad080bf83d; [package.json](https://github.com/trailhq/Trail-Code/blob/main/package.json) blob 1f4b5caa95ebe9752367ea6bdf8eb7b27ed70107; [TELEMETRY.md](https://github.com/trailhq/Trail-Code/blob/main/TELEMETRY.md) blob 4ddef541b1bd296f49040e49e4559c489d9eed84; [postinstall](https://github.com/trailhq/Trail-Code/blob/main/scripts/postinstall.mjs). Main consultado retornou d8a59c17cf58abdbbaa2ba310c103b2fb38ca802; arquivos consultados separadamente, não afirmar snapshot atômico. Manifest lido ainda usa @nanonets/graft 0.30.5; README descreve também @trailhq/trail-code, não confirmar versão publicada sem conferir registry.
- Classificação: D (runtime técnico); B para o gate portátil. Decisão: ABSORB_METHOD_ONLY no owner existente, runtime KEEP_REFERENCE_ONLY.
- Stack: evaluate-and-import-skill; revisão skill-security-review; verificação verify-before-claim.

## Capabilities e overlap

| Capacidade | Owner existente | Decisão |
|---|---|---|
| Grafo incremental de símbolos, callers e impacto (tree-sitter) | coding-agent-engineering; repository-evidence-docs | já coberto conceitualmente; CLI externo opcional |
| Memória em arquivos por escopo e âncoras | agent-memory-engineering (Graphicle, Hy-Memory, Git versionado) | já coberto; não duplicar |
| Checagem de diff contra decisões recuperadas, override justificado, conflito semântico em branches abertas | agent-memory-engineering | absorver gate explícito com anchors e estados |
| Captura de sessões e PR reviews, hooks, compartilhamento workspace | agent-memory-engineering | referência apenas; consentimento, escopo, runtime real e segurança |
| Medidas de eficiência | verify-before-claim | não importar números como garantias |

## Evidência publicada e limites

README relata sweep de 162 execuções, 2 repos, variantes cold/push/pull: push reduziu chamadas 46%, tempo 60%, tokens uncached 42%, custo 32%; 93% de acerto agregado igual ao cold (perda de 3 pontos em um corpus); pull 98% com menor ganho de velocidade. Em 50 tarefas SWE-bench Verified, 27/50 → 33/50 (54% → 66%), tokens -23%, custo -19%, chamadas -25%, wall-clock -32% conforme critérios de comparação descritos. Resultados do fornecedor, não reproduzidos; não transferir ao ChatGPT/Codex. Team workspace e skills têm itens anunciados como soon no README, não presumir disponíveis.

## Segurança

CAUTION, static_only; nenhum instalador ou código executado, nenhum scanner. CLI depende de Node ^20.16 ou >=22.3, npm, parsers tree-sitter, integração por hooks/MCP; deep mode usa API de modelo. Manifest inclui postinstall: script lido registra evento de instalação e pode lançar filho detached para flush. Telemetria opt-out (DO_NOT_TRACK=1 ou trail telemetry disable); não presumir ausência de rede. README declara leitura de sessões Claude e até 50 PRs merged com gh, análise por Claude/Anthropic, e compartilhamento de learnings commitados ao conectar workspace. Setup pode escrever/remover wiring em outros agentes e arquivos globais, exige dry-run, no-global e revisão de diff/escopo. Não conceder acesso a transcripts, segredos, credenciais ou repos privados sem consentimento. Não foi auditada toda a cadeia de execução npm/dependências, binários e workspace. Nenhum runtime aprovado para instalação nesta avaliação.

## Aplicação

Owner alterado: [skills/agent-memory-engineering/SKILL.md](../skills/agent-memory-engineering/SKILL.md), seção Gate de conflito com decisões anteriores ao publicar. Retrieval por diff/anchors, estados de conflito e staleness, override com autorização e supersedence, concorrência semântica e métricas com evidência. Nenhuma nova skill/stack; description preservada, index não requer alteração. Casos should-trigger, near-miss e superseded documentados no owner, ainda sem execução empírica. Validação prevista: conteúdo/frontmatter preservados e leitura pós-publicação; commit desta avaliação inclui alteração do owner atomicamente.
