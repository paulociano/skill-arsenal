# Avaliação em lote — Theta, Dew, Blender, TSTT, Extensa, Zword, OhMyRust, Unrender, FastSH (2026-12-09)

Stack: arsenal-autopilot. Fonte canônica: ARSENAL INDEX.md, owners existentes, README/root e arquivos centrais das fontes em main. Classificação e decisão por capacidade, sem executar código externo.

| Fonte | Classe / decisão | Evidência consultada, ganho e dependências |
|---|---|---|
| [Theta](https://github.com/weightspacelabs/theta) | B/D / UPDATE_EXISTING ml-production-engineering | README dc9fa29099d859bef03534264857860d06cd539f, MIT; avaliação funcional de transformações de pesos, held-out, custo total versus passos; Python/PyTorch, modelos externos e licença de pesos a verificar. |
| [Dew](https://github.com/computer-agent-labs/dew) | D / KEEP_EXTERNAL_REFERENCE | README b6a39a8b3196dbe03093a7b1b19085e1481bdb32, MPL-2.0; macOS 15+ Apple silicon, app oficial para recursos de IA não incluídos no build público. Permissão por site, sessão real, handover e stop já cobertos por computer-use-agent-engineering; não presumir acesso a logins/abas ou instalar CLI. |
| [Blender Procedural Animation](https://github.com/remi-kailli/blender-procedural-animation-skill) | A/D / UPDATE_EXISTING procedural-film e game-animation-engineering | README 8ea6d8aa2f34e3b9bf6516c54c9fc5e7e39ccae6, pilot b1a4e8edf7143d6eb0276b9f773eccb74d55723e, hands-contacts 466057bacfcee99a57c674fd8de9a4a49972c5a5; frontmatter MIT, licença dos assets e componentes deve ser conferida; contratos congelados, poses/rig, gates de still/preview, âncoras transportadas pelo alvo. Blender/Python, scripts, codecs, GPU, Hermes e agentes não presumidos. |
| [tstt](https://github.com/spelabs-ai/tstt) | B/D / UPDATE_EXISTING video-editing-pipeline | README 1f459dd3ebe56bd91720101ab763b925c19d6575, MIT; comparação ASR offline por RTF, WER/CER, memória e precisão temporal; C99/WASM, compilador, conversão e modelos com licenças próprias. Privacidade efetiva não testada. |
| [Extensa](https://github.com/dialectmaterial/extensa) | B/D / UPDATE_EXISTING local-llm-inference-engineering | README ad22377e4fe891cc48006f8b5b51ddbbb8f1fdc5, Apache-2.0; cache persistente isolado, hierarquia de memória, idle/wake, especulação e conformance. C++20/CUDA, pesos, SSD, server/API; performance depende de hardware/workload. |
| [Zword](https://github.com/sai2fast/zword) | A/D / UPDATE_EXISTING legacy-system-reconstruction | README 4357bfd576dbb289c320ca2c5a1a79d027a0862d, Apache-2.0; evidência byte/offset, inferência explicitada e cobertura parcial. CLI/MCP Rust externo; somente análise defensiva autorizada, sem execução de binários desconhecidos ou bypass. |
| [OhMyRust](https://github.com/agnogad/ohmyrust) | A/D / UPDATE_EXISTING build-system-engineering | README 88532da59002494eaae97cd3fa729f5d8bdce21f e SKILL.md 10a7c8b26371a8532caaed73a94cd7037151d0ca, MIT; preflight de wrappers, gates e receipts honestos, lint contextual. Cargo, CLI/MCP, caches, hooks, ferramentas adicionais; não aplicar auto-install ou clean sem autorização. |
| [Unrender](https://github.com/chingswy/unrender) | A/D / UPDATE_EXISTING procedural-3d-reconstruction | README f8ac3622925124ae1f47ce060e1c3030bea5e988 e SKILL.md 92989e3e5acd5ea774688a33c3139c2b5b1e8562, MIT; câmera/layout/geometria neutra/material/luz/efeitos por gates e views ocultas tratadas como hipótese. Blender/Cycles, Python, tmux, Codex, FFmpeg; não executar instalador pipe-to-shell nem publicar fotos privadas. |
| [FastSH](https://github.com/QwinkleTee/fastsh) | B/D / UPDATE_EXISTING coding-agent-engineering | README 00006960dd4129d537d116c746d76bd6370cb6ed, MIT; distinguir overhead, EOF, timeout, lifecycle, batching independente e freshness de cache. Binário Windows/Rust e MCP externo; shell/env/rede são permissões sensíveis, não assumir instalação. |

## Alterações publicadas

- skills/ml-production-engineering/SKILL.md — 9babbcec646671f47343ab96a6bb22094164ff8f
- skills/procedural-film/SKILL.md — ac44dfa28eb5a5871761d4b28a60c2edccd84936
- skills/game-animation-engineering/SKILL.md — 4c4131f3d09ba06381e06cc47a3eea50cda5e0df
- skills/video-editing-pipeline/SKILL.md — dee554dce7218db0ab78b17a9612c935b62ff4f6
- skills/local-llm-inference-engineering/SKILL.md — 48af58c74cfe4e0d655b58dc3085e2cb040201c6
- skills/legacy-system-reconstruction/SKILL.md — f56bece7bc468ec1fd372808c316f4ea33139a45
- skills/build-system-engineering/SKILL.md — 5ac23a64eb35abf4006879e8686033898d2240bd
- skills/procedural-3d-reconstruction/SKILL.md — 6aa29b2f413667939468240d469be8d0233b6e90
- skills/coding-agent-engineering/SKILL.md — 21c3f7ae7b8165cd91354cffd0bb7771e38bdea5
- ARSENAL INDEX.md — rotas Blender/Python de curta e reconstrução: 7685da6916facb15e12bb72b8ad3ef54cc0f90c1

## Segurança e evidência

Revisão documental manual, static_only. CAUTION para todos os runtimes: não houve auditoria completa de código, cadeia de instaladores, binários, dependências, modelos, licenças de assets, telemetria ou scanner. Não instalar, executar, baixar pesos, editar projetos consumidores, iniciar MCP ou acessar dados privados. Benchmarks e resultados são claims das fontes, não reproduzidos. Oito fontes originaram metodologia reescrita em nove owners existentes, um repositório ficou como referência externa. Nenhuma nova skill ou stack. Should-trigger/near-miss registrados nos owners, não executados; não alegar testes comportamentais, render, transcrição, inferência, descompilação ou build verificado.