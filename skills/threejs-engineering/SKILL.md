---
name: threejs-engineering
description: "Implementar, depurar e validar cenas, jogos e experiências 3D web em Three.js ou React Three Fiber com grounding de versão, WebGL/WebGPU/TSL, scene graph, assets glTF, interação, animação, lifecycle GPU e profiling."
---

# Three.js Engineering

## Escopo e gatilho
Use para implementar, migrar ou depurar runtime Three.js/R3F: cena, câmera, geometria, materiais, luz, texturas, animação, loaders, picking, efeitos, compressão e desempenho. Não usar para escolher tecnologia de jogo sem requisitos, gerar imagem estática, HTML comum ou lógica de combate independente de engine.

## Contrato de ownership
- Gameplay, simulação, física e estado: game-development-engineering; câmera de gameplay: game-camera-cinematics-engineering; animação semântica: game-animation-engineering.
- Reconstrução visual por referência: procedural-3d-reconstruction. Shaders como técnica: shader-graphics-engineering. Direção de efeitos web: creative-web-effects. Performance cross-engine: game-performance-engineering.
- Este owner trata a implementação e os bugs específicos da API Three/R3F, incluindo lifecycle e asset delivery.

## Workflow
1. **Ground:** ler package.json, lockfile, imports e renderer real; identificar versões de three, React, fiber, drei e codecs. Não atualizar silenciosamente. Consultar library-version-grounding e documentação/migration guide correspondentes à versão. A referência r186 é uma hipótese técnica, não a versão do usuário.
2. **Contract:** declarar unidade/escala, eixos, camera/framing, target device, frame budget, orçamento de download/GPU, fallback e resultado observável; preservar constraints do jogo ou site. Three.js não é physics engine.
3. **Choose runtime:** manter WebGLRenderer ou WebGPURenderer existente se atender requisito; escolher TSL/node materials para WebGPU, GLSL ShaderMaterial/RawShaderMaterial para WebGL quando apropriado. Validar suporte do browser, fallback e addons; não presumir paridade entre renderizadores. Usar R3F apenas quando o projeto React justificar.
4. **Minimal scene:** estabelecer renderer, câmera, resize/aspect, loop único e delta em segundos, luz/material mínimos; comprovar transformação local/world e pivot. Separar fixed timestep da apresentação quando gameplay exigir. Não adicionar OrbitControls a câmera de gameplay fixa sem requisito.
5. **Load only needed reference:** consultar [mapa técnico e anti-padrões](references/runtime.md) e somente módulo externo pinado pertinente; validar APIs antes de copiar exemplos. Manter tratamento de erro, loading e ownership de assets.
6. **Build incrementally:** integrar um sistema por vez; material/texture color space explícitos, animação e hit feedback desacoplados do estado de gameplay, picking limitado a objetos elegíveis. Para GLB, verificar extensões e decoders; preservar escala, nomes, pivots, rig e clips.
7. **Lifecycle:** distinguir recursos próprios de compartilhados/cacheados. Remover listeners, interromper loop, liberar controls, mixers, geometria, materiais, texturas, render targets e decoders quando não houver outros consumidores; não liberar textura ou mesh compartilhada prematuramente. Em R3F respeitar lifecycle declarativo e ownership de primitive/caches.
8. **Profile:** baseline por dispositivo/cena, CPU/GPU frame time, p95, draw calls, triângulos, memória e download; medir antes/depois. Escolher instancing/batching/LOD, qualidade de sombras, DPR, redução de passes e compressão conforme gargalo real, sem degradar silenciosamente qualidade ou jogabilidade.
9. **Verify:** build/typecheck se disponíveis, smoke render, console, resize, interação, load failure, mount/unmount/reload, animation delta e regressão visual. Testar backend real e fallback quando relevantes. Medir o mesmo cenário antes/depois. Não declarar render, FPS ou compatibilidade verificados sem evidência de runtime.

## Entrega
Diagnóstico da versão/backend, decisões e trade-offs, patch ou código com dependências explícitas, checks e resultados observados, limitações e próximos testes. Sem acesso ao projeto/browser/GPU, entregar análise estática e plano de teste; não prometer instalação nem executar comandos externos por padrão. Em aplicações web, preservar conteúdo semântico/acessível fora do canvas quando necessário.

## Cenários
- Should-trigger: "Meu cenário Three.js fica preto após migrar para WebGPU"; identificar versão, backend, materiais e pipeline de saída, reproduzir com cena mínima.
- Should-trigger: "Otimize GLBs e centenas de meshes em um jogo R3F"; analisar baseline, codecs/loader, instancing, ownership e comparar runtime.
- Near-miss: "Crie sprites 2D para meu boss" ou "defina regras de combate" sem implementação Three.js; usar owner correspondente.

## Proveniência
Adaptado de [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills/tree/0e181866f095b5f06d005133876e926515390d95) (MIT), revisão 0e181866f095b5f06d005133876e926515390d95; metodologia e referências seletivas, não instalação do pacote de terceiros. Consulte a avaliação em [evaluations](../../evaluations/cloudai-x-threejs-skills-2026-12-07.md).

## Look development cinematográfico e diagnóstico temporal (Three.js Cinematic Scenes, 2026-12-09)

Para uma cena Three.js com objetivo cinematográfico, começar por brief de referência (lente/FOV, perspectiva, iluminação, atmosfera, paleta, escala, materiais, formato e hardware). Estabelecer hero camera e blockout, depois separar luz, materiais, atmosfera e passes de lente; confirmar color management/tone mapping e ordem de passes. Escolher somente efeitos necessários e testar A/B com câmera, exposição e tempo fixos; não importar parâmetros de golden hour, film grain ou cadeia completa como defaults universais, especialmente em jogos estilizados.
- Inspecionar crops em resolução adequada, frames vizinhos e sequências em tempo real: shimmer, banding, ghosting em bordas de profundidade, vazamento de blur, sombras incoerentes e clipping de highlights. Diagnosticar causas por desativação isolada de passes. Distinguir efeitos físicos, aproximações e custo.
- Para trailer seekable, explicitar relógio mestre, seed e sampling determinístico. Simulação dependente do histórico exige checkpoints/replay, não mera função de tempo. Render offline com subframes não demonstra FPS interativo; comparar profiles e verificar build/variant realmente aprovado.
- Referência sintética de lookdev pode propor mudanças de iluminação e material, mas não prova geometria ou fidelidade; preservar composição/identidade contratadas. Publicação exige autorização. Sem browser/GPU/encoder, entregar código e checks previstos, não alegar render.
Should-trigger: recriar concept art em cena cinematográfica Three.js e investigar motion blur com halos. Near-miss: sprite 2D ou lógica de gameplay sem renderer. Fonte: https://github.com/michaelheina/threejs-cinematic-skill-for-agents (SKILL.md blob 8e1293607c55dd90959d67dadbeef162fb1b2a0b). Sem importar shaders, assets, presets ou scripts.
