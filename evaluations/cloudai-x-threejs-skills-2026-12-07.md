# Avaliação: CloudAI-X/threejs-skills (2026-12-07)

- Fonte: https://github.com/CloudAI-X/threejs-skills/tree/0e181866f095b5f06d005133876e926515390d95
- Revisão: 0e181866f095b5f06d005133876e926515390d95 (2026-10-19); README, LICENSE e os 13 SKILL.md recuperados pelo conector GitHub.
- Licença MIT, copyright 2026 CloudAI-X. Adaptação em português por síntese; não redistribui o catálogo integral.
- Stack: arsenal-autopilot + evaluate-and-import-skill, security review estática proporcional, source-to-skill/skill-builder.
- Classificação: A/D (valor metodológico real, dependência técnica de runtime), CREATE_NEW para um owner de API Three.js/R3F. Não instalar 13 skills; KEEP_EXTERNAL_REFERENCE para exemplos extensos versionados.
- Fonte declara verificação contra three 0.186.1, fiber 9.8.2, drei 10.7.9, gltf-transform 4.5.1 e gltfjsx 6.5.3. Não reproduzida nesta avaliação.

## Ledger de capacidades e decisão
| Candidata | Ação / owner |
|---|---|
| threejs-fundamentals | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; Scene graph, câmera, unidades, resize, ciclo de render, Timer e cleanup. |
| threejs-geometry | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; BufferGeometry, atributos, bounds, merge, InstancedMesh/BatchedMesh, morphs. |
| threejs-materials | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; PBR, blending, stencil, materiais próprios, recompilação, node materials. |
| threejs-lighting | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; Luzes físicas, IBL/HDR, sombras e orçamento de luzes. |
| threejs-textures | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; Color space, UV channels, mipmaps, filtros, KTX2, render targets. |
| threejs-animation | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; Clips, mixer/actions, skeleton, morphs e blending. |
| threejs-loaders | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; GLTFLoader, LoadingManager, HDR, Draco, meshopt, KTX2, clonagem e cleanup. |
| threejs-shaders | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; GLSL vs TSL, uniforms, shader chunks, output color, compile/debug. |
| threejs-postprocessing | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; EffectComposer, ordem de passes, RenderPipeline, AA e output. |
| threejs-interaction | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; Raycasting, NDC, controls, seleção, gizmos e ownership do input. |
| threejs-performance | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; Contadores específicos do backend, draw calls, fill rate, CPU/GC, warmup. |
| threejs-react-three-fiber | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; Canvas, useFrame, hooks, drei, Suspense, demand render, disposal. |
| threejs-asset-pipeline | ABSORB_METHOD_ONLY em threejs-engineering + referência pinada; Inspeção glTF, codecs, ordem de transformação, matching loader, gltfjsx. |
| Instalação Claude/.claude, npx skills add, cópia integral | REJECT para o Arsenal; não executar nem instalar. |

Overlap: game-development-engineering mantém gameplay; game-camera-cinematics-engineering câmera semântica; game-animation-engineering animação de gameplay; procedural-3d-reconstruction fidelidade/reconstrução; creative-web-effects direção; shader-graphics-engineering técnica GLSL/TSL; game-performance-engineering profiling geral; library-version-grounding versão real. Novo owner resolve implementação de scene graph/renderer/GLB/R3F e diferenças de backend, sem substituir esses owners.

## Security & portability
CAUTION / static_only. Árvore da fonte contém README, licença e 13 arquivos Markdown; não há scripts/manifests próprios na árvore examinada. Leitura de estrutura e seções Common Mistakes, triagem textual de comandos/rede, sem scanner independente nem revisão executável de cadeia npm/CDN. Exemplos incluem CDN e comandos npx, que podem baixar/executar dependências; não reproduzir automaticamente. Sem promessa de GPU, Node, browser, CLI, instalação local ou benchmark. Pin e conferir manifest/lockfile, licenças, versão e fontes oficiais no projeto real. Nenhum código da origem executado. A aprovação de adoção metodológica não é auditoria de segurança do pacote.

## Implementação
- skills/threejs-engineering/SKILL.md
- skills/threejs-engineering/references/runtime.md
- ARSENAL INDEX.md (nova rota)
- skills/game-development-engineering/SKILL.md e skills/creative-web-effects/SKILL.md (ponte para owner específico)
- Este registro.

Should-trigger: migrar cena Three.js para WebGPU; otimizar GLBs e instâncias R3F. Near-miss: arte 2D ou lógica de jogo independente do renderer. Ganho esperado: prevenir incompatibilidade de API e lifecycle; evidência necessária: fixture na versão real, console, teste de render, baseline/reteste. Cenários definidos, não executados. Verificação desta publicação limitada a estrutura, rotas e leitura GitHub após commit; sem benchmark nem validação de runtime.
