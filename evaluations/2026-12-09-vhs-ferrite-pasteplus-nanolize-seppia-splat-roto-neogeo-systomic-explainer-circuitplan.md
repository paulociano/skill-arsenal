# Avaliação em lote — 2026-12-09

Stack: arsenal-autopilot. Fonte canônica: ARSENAL INDEX.md, owners existentes e fontes originais nas branches padrão. Revisão documental, sem instalação ou execução de código de terceiros.

| Fonte | Classe / decisão | Evidência, ganho e limitações |
|---|---|---|
| [VHS Productions](https://github.com/dmitrykurash/vhs-productions) | A/D / UPDATE_EXISTING shader-graphics-engineering | README 3519aa0e811b11e440f1696f5b44b7378a850275, MIT; cadeias de sinal/dispositivo/óptica, receitas e determinismo de frames. Node, WebGL2, WebCodecs, Remotion e mídia/licenças externas. |
| [Ferrite](https://github.com/lxe/ferrite) | B/D / UPDATE_EXISTING behavior-contract-validation | README e3d51d7273cbc9adfbdf83f6bc8cb0f83559cde4, MIT; compatibilidade ABI por replay diferencial de mesmos binários/config; kernel Rust, QEMU/KVM, hardware e flags de benchmark não presumidos. |
| [PastePlus](https://github.com/k7airos/PastePlus) | D / KEEP_EXTERNAL_REFERENCE | README fcf2f27443ae251803bfa15d8c5b877d33ad6bd0, GPL-3.0/comercial; utilitário clipboard/captura/recording nativo; risco de dados sensíveis, acessibilidade e captura de tela. Não presumir controle local nem instalar. Sem owner novo. |
| [Nanolize](https://github.com/NVlabs/nanolize) | A/D / UPDATE_EXISTING codebase-design, integra behavior-contract-validation | README 8df9f7fc840743fa31bf7d9b2596b3338915cdb3, simplify-code 2d526bbb37ecfbbd8c023ef88a6db67292bb19e2 e entry 26725e2acde47e9d3d6912702c08a57c5806826f; Apache-2.0. Grafo de capacidades, escopo explícito, baseline congelado, holdout e métrica de simplicidade; Python, MCP, runners, credenciais, rede e possíveis leituras locais abrangentes. Não instalar nem ativar unattended/public review. |
| [Seppia](https://github.com/sfumato-ai/seppia) | D / KEEP_EXTERNAL_REFERENCE | README 0466ea6751674b9928a9c482b822ff0a57ae64e2; LICENSE a07cf139848c042df885bfb153505a7145aee19c, BUSL-1.1; restrições de produção por Total Finances e hospedagem, pesos com licença própria. Sobreposição com local-llm-inference-engineering (Extensa); C++/CUDA, pesos, caches e servidor. Não executar install.sh/ps1; números não replicados. |
| [Splat Walkthrough](https://github.com/michaelrubloff/splat-walkthrough) | A/D / UPDATE_EXISTING cinematic-visual-direction | README c647a58128c071e36dcdb7f544d6fba403c43177, SKILL 00dff22503140fdc73ae86e9744cc646cf218b00 e story 900fec8d606c4a609fe466162270b0b5e2379ce4, Apache-2.0; rota/escala/gaze, gates de motion/som, QA por frames e transparência de captura. GPU, scan, renderer, codecs e TTS não presumidos. |
| [Roto](https://github.com/qiayuanl/roto) | B/D / UPDATE_EXISTING game-animation-engineering | README f3e256d8a983d8e396526b8565462a843f122114, Apache-2.0; otimização de trajetória completa e limites físicos. Python/C++, MuJoCo, dados/rigs externos; somente metodologia de animação, sem controlar robôs. |
| [Neo Geo Launcher](https://github.com/vornoff/neogeo-launcher) | B/D / UPDATE_EXISTING behavior-contract-validation | README 313d766645934d214b64f380896a47ff5ae4f436 e LICENSE e73334301b6b4b1575c07f20af8d2fec92139908, MIT com terceiros separados; tradução estática incremental e fallback interpretado, invalidação de cache, equivalência de estado; sem ROMs, BIOS, binários ou bypass. |
| [Systomic](https://github.com/iduuck/systomic) | A/D / UPDATE_EXISTING design-system-governance | README e14cd5f277fc5a0a981619e5dc709aca19623af0, MIT; anatomia/parents/slots/overrides verificáveis e severidade objetiva. Oxlint/Stylelint/npm externos; não importar defaults arbitrários. |
| [Explainer Video](https://github.com/kaomei/explainer-video) | A/D / UPDATE_EXISTING explainer-video-production | README c7c17d0c5fca71036df47d0076ae322e0459e0b6, SKILL 5a8a403b720576cd25ef8c39920d199289b7abf2, MIT; linguagem visual por conceito, texto registrado, composição multi-aspect, repo-to-launch com claims reais. Node, Three.js, templates, TTS, browser e FFmpeg não instalados. |
| [CircuitPlan](https://github.com/boraiks/circuitplan.com) | A/D / CREATE_NEW circuit-breadboard-engineering | README f6be3e7c3e1b70760317010c08f46734ec4e1df2, verify.ts e92e731b751a1cbce520c97464bfd898894748de, checks.ts 8f99a4e12583ec208e4de717c0b0e1e162a78d56, steps.ts 2b5adf8bb66624a94c92bf922ad3fb79eaeb16fb, AGPL-3.0. Nova capacidade: equivalência elétrica por partição de terminais em protoboard + montagem guiada; CAD e explainers não são owners dessa tarefa física. Escopo educacional de baixa tensão, sem alegar segurança/energização/simulação. Sem copiar código, catálogo, serviço de visão ou MCP. |

## Alterações publicadas

- skills/shader-graphics-engineering/SKILL.md — 8cd54ccb076709292231eac54fe3032ea404b037
- skills/behavior-contract-validation/SKILL.md — 6e0c35c6724af2e15c9e0ba670ced0c88ee1c69a
- skills/codebase-design/SKILL.md — c4e94528cd6c71238b3cf1beb8d3ffd17fd57526
- skills/cinematic-visual-direction/SKILL.md — 4d0b7af9d62d010353d594cd3ab25b2e10642dda
- skills/game-animation-engineering/SKILL.md — 71942d0f2c89b74f11f95333eed0bfeb8d946ce2
- skills/design-system-governance/SKILL.md — 4bb1b5902ee0a99ae2b3c0ac9212662f87bdbf96
- skills/explainer-video-production/SKILL.md — 170a34f68ba0c86f9591a6eadf5d8064a49e1ad2
- skills/circuit-breadboard-engineering/SKILL.md — 67d9f43bbcf5e366211393c6432252b868de806f
- ARSENAL INDEX.md — cafc159d37f01d211a420c8ac60dd8a51498ed6f

## Segurança e evidência
Revisão manual documental static_only, CAUTION para todos os runtimes externos. Não houve auditoria integral de dependências, licenças transitivas, instaladores, binários, telemetria, modelos ou código; nenhum scanner, benchmark, render, simulação de circuito, teste físico, controle de robô ou execução de software externo. Should-trigger/near-miss nos owners e na skill nova; não equivalem a teste comportamental executado. Nove fontes forneceram metodologia, duas ficam como referência, sete owners existentes atualizados, um novo, nenhuma stack nova. Não alterados projetos consumidores.