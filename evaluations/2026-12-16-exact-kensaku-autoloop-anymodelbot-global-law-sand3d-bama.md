# Reavaliação de sete repositórios — 2026-12-16

A rodada compara as fontes atuais com [a avaliação do lote de novembro](2026-11-12-agent-media-law-native-batch.md) e [a avaliação do Kensaku](2026-11-12-kensaku.md). Roteamento pelo [índice canônico](../ARSENAL%20INDEX.md), com revisão de deltas pelo Arsenal Evolution Engine e aplicação pelo Arsenal Autopilot.

| Fonte | Classe | Decisão | Capacidade, pré-requisitos e encaixe |
|---|---|---|---|
| [expo/exact](https://github.com/expo/exact) | D/B | Manter adoção anterior | O runtime Rust/Bun e os SDKs por plataforma ficam externos. Relógio virtual, rastreabilidade de build e verificação por host já têm cobertura em `runtime-ui-verification`. |
| [yjid/kensaku](https://github.com/yjid/kensaku) | D/B | Manter adoção anterior | Busca local por nome, texto, OCR e significado depende do aplicativo/índice e do transporte MCP ou CLI. Cobertura, completude e delimitação de escopo já estão em `retrieval-quality-engineering`. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | D/B | Incorporar ao owner existente | O README atual documenta contagem por regra e motivo de retomada. `durable-workflow-engineering` ganha diagnóstico por timer, resposta humana e evento externo, com consumo ausente explícito. Daemon, agentes CLI e canais continuam referências externas. |
| [modelflare-ai/AnyModelBot](https://github.com/modelflare-ai/AnyModelBot) | D/B | Manter adoção anterior | Automação desktop com provedores e canais externos. Orçamento, observação e persistência da entrega já estão em `ai-workflow-automation-engineering`. Changelog 0.1.53 documenta telemetria diária ativada por padrão e 0.1.52 descreve WhatsApp via dispositivo vinculado e transcrição externa. Essas funções ficam como referência técnica, sem presumir integração disponível. |
| [lexifina/global-law](https://github.com/lexifina/global-law) | D/B | Incorporar ao owner existente | O MCP documenta correções posteriores da data de versões registradas. `legal-temporal-research` passa a distinguir vigência reconstruída e evidência disponível à época. O corpus continua auxiliar e a fonte oficial continua necessária. |
| [Sandflow-ai/sand3d](https://github.com/Sandflow-ai/sand3d) | D/B | Incorporar ao owner existente | A API descreve seeds em operações procedurais independentes. `procedural-3d-reconstruction` passa a registrar seeds por etapa, configuração e versão para reconstruir variantes de vegetação/terreno e verificar equivalência geométrica. Python/Blender continuam opcionais. |
| [daveebbelaar/bama](https://github.com/daveebbelaar/bama) | A/D | Manter adoção anterior | O README coincide com o blob anterior. Swift/macOS e scripts ficam externos. `swiftui-modern-ui` já contém fixtures, store isolado e verificação da janela e dos modos claro/escuro. O método de captura atende apps próprios ou referências autorizadas. |

## Proveniência
- [expo/exact README](https://github.com/expo/exact/blob/main/README.md) — blob `8bcf0e8248b609b9d685f549335cbd3b56e8c18a`.
- [yjid/kensaku README](https://github.com/yjid/kensaku/blob/master/README.md) — blob `e9bcb57d23ec2599fa2a79c8bb702cb29534e94e`; [arquivo complementar](https://github.com/yjid/kensaku/blob/master/docs/AGENTS.md) — blob `e0b39b3b92a25f9842f8bbd55806ebca1723b227`.
- [KKKKhazix/agent-autoloop README](https://github.com/KKKKhazix/agent-autoloop/blob/main/README.md) — blob `d0bf428b93851618804f00719dff23ce0129ea50`; [arquivo complementar](https://github.com/KKKKhazix/agent-autoloop/blob/main/README.en.md) — blob `6714ef5ff6fdfc8eb3bfe833d42eb9f6b068ae5f`.
- [modelflare-ai/AnyModelBot README](https://github.com/modelflare-ai/AnyModelBot/blob/master/README.md) — blob `296b4990b462be6402c8c87719877aae4cbca2b8`; [arquivo complementar](https://github.com/modelflare-ai/AnyModelBot/blob/master/CHANGELOG.md) — blob `17a8d59148ba5341770eac52e5dcabad411be3cb`.
- [lexifina/global-law README](https://github.com/lexifina/global-law/blob/main/README.md) — blob `dfaa6d4371a71b616d653c842340b84241f8385c`; [arquivo complementar](https://github.com/lexifina/global-law/blob/main/MCP.md) — blob `7468a61b68badea098d317fb058f02298be2a5b3`.
- [Sandflow-ai/sand3d README](https://github.com/Sandflow-ai/sand3d/blob/main/README.md) — blob `a2704b2f4c6d96d9b858b37f8cc39a1dc24b01ac`; [arquivo complementar](https://github.com/Sandflow-ai/sand3d/blob/main/docs/api.md) — blob `7e61a699844f42fd83cdd3bb86e11aa73c95abec`.
- [daveebbelaar/bama README](https://github.com/daveebbelaar/bama/blob/main/README.md) — blob `1f773e723063b282f87ad6d5467d7ea7cb617973`; [arquivo complementar](https://github.com/daveebbelaar/bama/blob/main/skills/ship/build-and-verify/SKILL.md) — blob `491fb1bb96ada9ebf2e51c743296bfe0d9c1a6a9`.

## Verificação do ganho

- [Workflows duráveis](../skills/durable-workflow-engineering/SKILL.md). O caso positivo é uma regra reativada muitas vezes por seus próprios timers entre duas aprovações. A saída esperada distingue as causas, localiza turnos e marca consumo ausente. Uma execução síncrona isolada dispensa o diagnóstico.
- [Pesquisa jurídica temporal](../skills/legal-temporal-research/SKILL.md). Uma correção publicada anos depois altera a data atribuída a uma versão. A pesquisa identifica a data corrigida e, quando solicitada, busca a evidência disponível na data de corte. Uma consulta ao texto atual sem questão histórica dispensa a segunda linha do tempo.
- [Reconstrução procedural 3D](../skills/procedural-3d-reconstruction/SKILL.md). Ao ajustar só a distribuição de vegetação, a versão aprovada pode ser recriada com o conjunto original de parâmetros e seeds. O teste verifica contagens, limites e encaixes, sem presumir igualdade de bytes. Uma malha fixa dispensa controle de seeds.

## Segurança e portabilidade

Revisão documental, `static_only`. Exact, Autoloop, Kensaku, AnyModelBot e BAMA exigem instalação ou runtime com acesso local. O índice do Kensaku contém dados sensíveis. Autoloop usa subprocessos, persistência e canais que exigem autorização própria. AnyModelBot pode enviar conteúdo ao gateway, a modelos e a serviços de transcrição, além da telemetria descrita no changelog. Global Law hospedado recebe consultas e os corpora têm cobertura e termos próprios. sand3d usa código Python e Blender, com termos distintos para datasets. Nenhum executável, script externo, corpus, conta ou integração foi instalado ou operado. Os casos de aceitação descrevem o comportamento esperado e ficaram sem execução em runtime.

As três mudanças foram feitas em owners existentes, preservando as descriptions e as rotas do índice.
