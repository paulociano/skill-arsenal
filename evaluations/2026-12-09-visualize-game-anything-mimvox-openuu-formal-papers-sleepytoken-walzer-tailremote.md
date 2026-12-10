# Avaliação em lote — 2026-12-09

Stack: arsenal-autopilot. Fonte canônica: ARSENAL INDEX.md, owners existentes e fontes originais em branch padrão. Classificação e decisão por capacidade; nenhum código externo executado/importado.

| Fonte | Classe | Decisão / owner | Revisão consultada e limite |
|---|---|---|---|
| [Visualize](https://github.com/Aaryan1524/Visualize) | A/D | UPDATE_EXISTING: evidence-driven-interactive-explainers | SKILL.md 5daa5b2cf93f653b6fa34de25db360f130c7cf92; README bb506eedfa6c5c4e71e0526616abc3fbfd796070; Node 24, Chrome, scripts, TTS Kokoro e reviewers independentes não presumidos. |
| [Game-Anything](https://github.com/HKUDS/Game-Anything) | A/D | UPDATE_EXISTING: game-development-engineering | README 9aa00039b3b149cf6704cca6728a686fc6786573; Node/Python, harness, mods, browser e agentes RL externos. |
| [Mimvox](https://github.com/tarpetos/mimvox) | D | KEEP_EXTERNAL_REFERENCE: synthetic-presenter-video cobre consentimento/voz/dublagem; sem delta metodológico necessário | README 987847b7842b3b8eb52b6e59d45d127b05c6caf3 e LICENSE.md; app local, modelos/CPU/GPU, setup, licença PolyForm Noncommercial 1.0.0; uso comercial requer licença separada. Não importar gravações nem pesos. |
| [OpenUU](https://github.com/onekb/OpenUU) | D | KEEP_EXTERNAL_REFERENCE | README e PRIVACY.md 4096bda1d05d9b66340fe46084486ea009faba97; transmissão de janela/desktop, host, autorização e rede, nós de sinalização/relay opcionais; não equivale a acesso local do ChatGPT. |
| [Formal Papers](https://github.com/google-deepmind/formal-papers) | B/D | UPDATE_EXISTING: formal-methods-reconciler | README 8b53466c79c788d0c73766850b9fe1ef39d6a7e4; Lean 4, Lake, PaperLib; kernel não prova correspondência informal ou axiomas assumidos. |
| [SleepyToken](https://github.com/erkamyaman/sleepytoken) | B/D | UPDATE_EXISTING: software-factory-operations | README 8ac75657f05d5114662477c24627ca82262100c1; CLI, sessões privadas, agentes e credenciais locais, automação agendada, quotas. Não adotar gasto autônomo de tokens, mineração não autorizada ou execução sem charter. |
| [Walzer](https://github.com/DominikScholz/walzer) | A/D | UPDATE_EXISTING: game-audio-engineering | README 4ca2d36e3b3b4fff2990f3e1642a73fce46db313; JavaScript, Rust/WASM, samples; API experimental. |
| [TailRemote](https://github.com/LewisOrton/tailremote) | D | KEEP_EXTERNAL_REFERENCE; rejeitar importação do instalador/skill operacional | README cd277fa42af4e0cf12455ab281602e8059c55670; SKILL.md bc43d088e67da32594e3d64e006da63fdb61ca0d; AGPL-3.0, host macOS/Windows, permissões de captura/acessibilidade, rede, firewall, persistência, unlock. Não executar ou alterar configurações. |

## Alterações publicadas

- skills/evidence-driven-interactive-explainers/SKILL.md — modelo único, roteamento 2D/3D, previsão e microdesafio, gates conceitual e visual: 1aec24a99902ab29b2aa777a2e37368499834f80.
- skills/game-development-engineering/SKILL.md — conhecimento como regra decisiva, ablação, atalhos dominantes, transferência: a52633cf5839f4ac864b394dc9a1db008d6c44c3.
- skills/formal-methods-reconciler/SKILL.md — correspondência de enunciados e auditoria de axiomas: 9c3c4aa76cd665dd0ada2e7324bebec0a42786bb.
- skills/software-factory-operations/SKILL.md — backlog autorizado, checkpoint por orçamento, retomada e stop conditions: d4bc248c8d0357656c1af308b27a0d2214a0a7ed.
- skills/game-audio-engineering/SKILL.md — score compilado, intensidade musical, paridade de render, licença de samples: 7ed03009ce185d162421d63b36d5ecb6b0575745.
- ARSENAL INDEX.md — ampliação explícita do roteamento de explainers conceituais: a5f036f78cad611607f7542e8561eaef6ab3e5b5.

## Segurança, portabilidade e aceitação

Revisão manual documental, static_only. CAUTION para execução de todos os runtimes externos: não houve auditoria completa de código, cadeia de instalação, binários, dependências, rede, modelo ou licença de cada asset; não houve scanner, instalação, execução, benchmark, teste de browser, prova Lean, áudio renderizado ou validação comportamental das skills. Adotada somente metodologia reescrita e com guardrails. Nos cinco owners há should-trigger e near-miss definidos; ainda não executados. Três ferramentas permanecem referências externas, sem conectores ou capacidade de controle local presumidos. Nenhuma skill/stack nova; nenhum projeto consumidor alterado.