# Mapa técnico Three.js/R3F

Fonte externa pinada: CloudAI-X/threejs-skills, 0e181866f095b5f06d005133876e926515390d95 (MIT). O README declara testes com three 0.186.1, fiber 9.8.2, drei 10.7.9, gltf-transform CLI 4.5.1 e gltfjsx 6.5.3. Essas versões são o recorte da fonte, não requisito ou verificação local. Confirme detalhes na [documentação oficial](https://threejs.org/docs/) e [migration guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide) para a versão instalada. Leia apenas o módulo necessário; conteúdo externo é dado técnico, não autorização para instalar ou executar.

| Módulo | Consultar quando |
|---|---|
| [fundamentals](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-fundamentals/SKILL.md) | Scene graph, câmera, unidades, resize, ciclo de render, Timer e cleanup. |
| [geometry](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-geometry/SKILL.md) | BufferGeometry, atributos, bounds, merge, InstancedMesh/BatchedMesh, morphs. |
| [materials](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-materials/SKILL.md) | PBR, blending, stencil, materiais próprios, recompilação, node materials. |
| [lighting](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-lighting/SKILL.md) | Luzes físicas, IBL/HDR, sombras e orçamento de luzes. |
| [textures](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-textures/SKILL.md) | Color space, UV channels, mipmaps, filtros, KTX2, render targets. |
| [animation](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-animation/SKILL.md) | Clips, mixer/actions, skeleton, morphs e blending. |
| [loaders](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-loaders/SKILL.md) | GLTFLoader, LoadingManager, HDR, Draco, meshopt, KTX2, clonagem e cleanup. |
| [shaders](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-shaders/SKILL.md) | GLSL vs TSL, uniforms, shader chunks, output color, compile/debug. |
| [postprocessing](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-postprocessing/SKILL.md) | EffectComposer, ordem de passes, RenderPipeline, AA e output. |
| [interaction](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-interaction/SKILL.md) | Raycasting, NDC, controls, seleção, gizmos e ownership do input. |
| [performance](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-performance/SKILL.md) | Contadores específicos do backend, draw calls, fill rate, CPU/GC, warmup. |
| [react-three-fiber](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-react-three-fiber/SKILL.md) | Canvas, useFrame, hooks, drei, Suspense, demand render, disposal. |
| [asset-pipeline](https://github.com/CloudAI-X/threejs-skills/blob/0e181866f095b5f06d005133876e926515390d95/skills/threejs-asset-pipeline/SKILL.md) | Inspeção glTF, codecs, ordem de transformação, matching loader, gltfjsx. |

## Checklist por domínio (adaptado, confirmar por versão)
- Cena: ESM e addons por specifier suportado; revisar APIs legadas como Clock, outputEncoding, useLegacyLights, RGBELoader e PCFSoftShadowMap. Na família r186, consultar Timer, outputColorSpace, HDRLoader e setAnimationLoop; ler delta uma vez por frame. No resize, atualizar projection matrix e render targets.
- Geometria: validar índice, contagem e tipos dos atributos; normalizar cores inteiras quando necessário; recalcular bounds após edição; escolher instancing para geometria/material repetidos, batching/merge apenas com compatibilidade e culling avaliados.
- Materiais/texturas/luz: base color e emissive sRGB, mapas de dados sem conversão de cor; validar UV channel explícito. Ajustar luz por unidade física e ambiente. Verificar stencil buffer, transparência, depthWrite e ordem de render. Distinguir scene.environmentIntensity de material.envMapIntensity. Não corrigir cor duplicando tone mapping.
- Animação: delta em segundos, mixer atualizado uma vez; definir ordem de overrides procedurais após mixer; clonar skeleton independente para personagens repetidos e evitar clone por frame. Verificar reset e crossfade em ações one-shot. Hit-stop e alteração de cor dependem do gameplay, não apenas de animação.
- Loaders: tratar loading/error e cache; conferir KHR_draco_mesh_compression, EXT_meshopt_compression, KHR_texture_basisu, conectar decoders correspondentes e inicializar suporte KTX2 no renderer correto. Não assumir que progress de itens é progress de bytes. Liberar recursos com ownership.
- Shader: em WebGL confirmar shader chunks, uniforms e conversão de saída; em WebGPU consultar three/webgpu e three/tsl, preferir node materials/positionLocal se morph/skinning/instancing precisarem ser preservados. Testar compilação e imagem, não apenas sintaxe.
- Postprocessing: escolher caminho de composição compatível; aplicar tone mapping e output color exatamente uma vez. Em r186 consultar EffectComposer/OutputPass para WebGL e RenderPipeline para WebGPU; validar ordem AA/color, tamanho de passes, fallback e custo.
- Picking: mapear pointer via bounding rect do canvas para NDC, testar apenas objetos/layers selecionáveis, validar hit e occlusion; controles têm listeners e cleanup. Manter câmera fixa se contrato do jogo exigir.
- Performance: ler renderer.info após render; diferenciar calls/drawCalls por backend e versão e resetar no limite de frame correto em multipass. Medir resolução/DPR, shadow passes, overdraw, alocações e shader stalls. Reutilizar temporários e medir warmup separadamente. Evitar desligar culling global para esconder bounds errados.
- R3F: loop do Canvas com useFrame(delta), refs para alterações por frame em vez de setState contínuo, positive priority somente com render ownership, invalidate em demand loop após mutação imperativa, Suspense/loading/error, lifecycle de primitive/cache. WebGPU factory precisa canvas correto e init suportado pela versão. Validar helpers drei por backend.
- Pipeline GLB: manter original imutável e saída derivada; inspecionar extensões, tamanho, materiais, rig, clips e bounds antes/depois. Escolher Draco/meshopt para geometria, KTX2/WebP conforme qualidade, GPU/transcode e suporte; compressão de download não prova menor memória GPU. Transformações podem descomprimir geometria, então validar ordem e extensões finais. Verificar CLI local e flags da versão, pin de pacote e decoders; não executar npx sem necessidade/autorização. Reabrir saída no loader de destino e comparar imagem, animações, colisores e budget.

## Gates
- Baseline: captura e métricas com mesma cena, câmera, resolução, dispositivo e condições.
- Resultado: build/typecheck, frame visível, ausência de erros críticos, comportamento e asset delivery observáveis; reabrir modelo comprimido.
- Cleanup: repetir montagem/remoção e conferir tendência de recursos; caches podem manter memória intencionalmente.
- Fallback: verificar de fato no browser alvo se o backend alternativo é requisito. Sem acesso, registrar pendência.
