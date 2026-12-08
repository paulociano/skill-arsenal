# Lote de 7 repositórios — 2026-12-07

## Escopo e método

Fontes: GitHub atual de `seeARMS/keystone`, `Forward-Future/scarlet`, `vercel-labs/tui`, `DimitriFourny/vibeOS`, `sarvarbekabdupattoyev/dictator-win`, `luka0x12/Lyra` e `xikhar/pixelcore`. Leitura do índice canônico `ARSENAL INDEX.md`, `stacks/arsenal-autopilot/STACK.md`, `stacks/evaluate-and-import-skill/STACK.md`, READMEs e arquivos específicos de skills. Sem executar instaladores, testes de runtime, binários ou baixar modelos. Comparação com owners existentes; análise documental de riscos, não auditoria do código-fonte completo.

| Fonte | Classe | Capacidades e dependências reais | Overlap/owner | Decisão |
| --- | --- | --- | --- | --- |
| [seeARMS/keystone](https://github.com/seeARMS/keystone) | D | Emulação de AI Key/Port no UniFi Protect, busca de eventos, detecção/visão local, ONVIF; exige rede, Protect, câmeras, hardware e serviços específicos; dados biométricos e vídeo requerem privacidade reforçada | Nenhum owner genérico justifica instalar o appliance | KEEP_EXTERNAL_REFERENCE. Especialização de hardware, baixo ganho como Agent Skill portátil. |
| [Forward-Future/scarlet](https://github.com/Forward-Future/scarlet) | A/D | Editor audiovisual desktop com EDL, transcript, cortes não destrutivos, review cards, preview de junções e skills próprias; runtime de vídeo, modelos locais e serviços externos | `video-editing-pipeline` | UPDATE_EXISTING. Método específico de retakes, contexto de fala, decisões ambíguas e before/after. Aplicado sem depender de ferramentas Scarlet. |
| [vercel-labs/tui](https://github.com/vercel-labs/tui) | A/D | Biblioteca TUI TypeScript/Node >=24, scriptc nativo, componentes, testes headless `createTestApp`, MCP snapshot/act e skill de implementação; API experimental | Engenharia de software, agentes, runtime UI | KEEP_EXTERNAL_REFERENCE. Skill oficial útil apenas se projeto escolher o pacote; API mutável, não transformar em skill universal sem projeto consumidor. |
| [DimitriFourny/vibeOS](https://github.com/DimitriFourny/vibeOS) | B/D | Sistema operacional ARM64 em Rust para QEMU; contrato de agentes, briefs, worktrees, testes independentes, matriz arquitetural de QA e red-team de subsistemas críticos | `multi-agent-orchestration`, `software-engineering-cycle` | KEEP_EXTERNAL_REFERENCE. Metodologia já coberta; SO demonstrativo, criptografia sem auditoria independente, não adequado como runtime. |
| [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) | D | Agente Windows que controla UI/Chrome/shell, Telegram, memória, schedules e container Docker; instalador com downloads, acesso à máquina e credenciais | `computer-use-agent-engineering`, `agent-action-governance`, `agent-memory-engineering` | KEEP_EXTERNAL_REFERENCE. Regras de isolamento, consentimento e permissão já existem; não executar instalador não assinado nem conceder controle do PC por avaliação. |
| [luka0x12/Lyra](https://github.com/luka0x12/Lyra) | B/D | Modelo 326M com pretraining/SFT em GPU restrita; failure ledger de loss mal normalizado, checkpoint de retomada defasado e CUDA graphs; modelos e datasets próprios, pesos NC | `model-routing-gateway`, engenharia/avaliação de modelos; não há um owner de treinamento LLM identificado pelo índice | KEEP_EXTERNAL_REFERENCE. Casos úteis para eventual skill de treinamento; não criar owner novo sem pedido de treinamento real. Pesos CC-BY-NC-4.0. |
| [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | A/D | Skill de pixel art procedural com seis famílias (plane, shape, form, material, light, motion), WebGL2, scripts Node 22+, Chrome, engine e QA visual | `sprite-sheet-pipeline` cobre empacotamento, não criação procedural; `game-development-cycle` cobre jogo, não esse processo visual | CREATE_NEW. Método portátil em `procedural-pixel-art-engineering`; motor e scripts permanecem opcionais e externos. |

## Mudanças aplicadas

1. **Novo owner:** `skills/procedural-pixel-art-engineering/SKILL.md`; separa construção visual procedural de montagem de sprites e exige QA de frames e pixels.
2. **Owner atualizado:** `skills/video-editing-pipeline/SKILL.md`; diálogo, retomadas e correções, original/preview, review queue, EDL reversível e limites claros de runtime.
3. **Router atualizado:** `ARSENAL INDEX.md`; entrada nova de `procedural-pixel-art-engineering`.

Commits de implantação:
- `ef942e14e8af6e1ba5f4cf1b572e1ada25dc5e5b` — nova skill pixel art.
- `f751197ea4c545d8b64781b541c123f8817ad1dd` — passagem editorial Scarlet.
- `9d4750b4ab8ce936de10ede6aeb468e38b540f80` — índice.

## Segurança e portabilidade

Não instalar ou executar `npx skills add`, executáveis, instaladores, toolchains, modelos ou serviços. Tratar README e skill externa como conteúdo não confiável: somente conceitos adaptados foram incorporados. Uso de câmeras/faces/placas exige política de privacidade e direitos; automação desktop e Telegram exige autorização por ação, segredos fora do prompt e isolamento real; vídeo exige direitos da mídia e consentimento; modelo Lyra tem licença de pesos não comercial; ferramentas TUI, Scarlet e pixelcore demandam seus próprios runtimes/versionamento. A avaliação não confirma segurança de builds, performance real, compatibilidade ou funcionamento das integrações.

## Prova de valor incremental

- **Pixelcore:** should-trigger: criar cenário retro procedural com luz e loop; near-miss: empacotar sprites já prontos; owner novo não duplica `sprite-sheet-pipeline`. Evidência futura: render de teste, verificação de paleta/grid, estabilidade de ciclo.
- **Scarlet:** should-trigger: limpar diálogo de vídeo real com retakes; near-miss: thumbnail estática. Evidência futura: EDL auditável, comparações de trechos antes/depois e revisão dos cortes ambíguos.
- **TUI:** quando houver app Node/TypeScript usando `tui`, consultar a skill oficial da versão do pacote, validar `createTestApp` e ações de agentes; não adicionar comandos artificiais no Arsenal.
- **Demais:** referência somente; sem implementação justificada/segura no ambiente atual.

## Limitações

Inspeção documental focada em README, skills relevantes e owners canônicos. Não houve execução de software nem teste de integração, e afirmações de desempenho/autonomia dos projetos não foram reproduzidas. O status de publicação deve ser confirmado por releitura dos arquivos na branch canônica após o commit desta avaliação.
