---
name: procedural-3d-reconstruction
description: "Reconstruir objetos e cenas de imagens como modelos procedurais Three.js ou Blender/Python quando disponível por estágios e comparação visual com a referência."
---

# procedural-3d-reconstruction

## Objetivo

Reconstruir um objeto ou personagem de uma imagem de referência como modelo 3D procedural em Three.js, usando um pipeline por estágios, evidência visual e gates de qualidade.

## Quando usar

- image → Three.js procedural;
- prop/game object/character reconstruído por código;
- necessidade de hierarquia animável, pivots, sockets, materiais e interação;
- reconstrução que precisa preservar silhouette, proporções e detalhes identificadores.

## Princípios

- reconstrução por código, não fotogrametria ou mesh extraction;
- uma única imagem não revela geometria oculta: marcar baixa confiança em vez de inventar;
- observação antes de inferência;
- qualidade definida antes de gerar código;
- construir em passes, não one-shot;
- revisão visual precisa comparar o render com a referência.

## Workflow

1. **Validate** — verificar se a referência é adequada ao objetivo 3D.
2. **Analyze** — decompor macro → meso → micro, materiais, silhouette, relações e áreas invisíveis.
3. **Quality contract** — declarar fidelidade esperada, complexidade, orçamento e features críticas.
4. **Spec** — componentes, hierarquia, materiais, pivots, sockets, anchors e topology rationale. Para objetos físicos/fabricáveis, separar intent imutável de uma cena semântica mutável e registrar ownership de features, interfaces, dimensões e materiais antes de compilar geometria.
5. **Build passes** — blockout → structural → form → material → surface → lighting → interaction → optimization.
6. **Review** — capturar viewpoints, comparar silhouette/proporções/materiais/detalhes e registrar correções.
7. **Bounded correction loop** — corrigir apenas falhas observadas; limitar iterações e preservar evidência.
8. **Verify final** — validar artefato, comportamento, performance e aproximações declaradas. Quando o destino for fabricação, incluir checks pertinentes de espessura real, conectividade, interferência/clearance, orientação de impressão, fit e readback do formato exportado; uma preview renderizada não substitui esses checks.

## Regras

- textura/material convincente não substitui geometria estrutural ausente;
- para superfícies específicas da referência, preferir evidência/projeção real quando o ambiente permitir;
- uma única câmera frontal não prova qualidade 3D: usar múltiplos viewpoints;
- declarar quando o resultado é aproximado, stylized ou low-poly;
- manter state/artifacts fora da conversa quando o ambiente de projeto permitir retomada multi-sessão.

## Ferramentas e dependências

Usar leitura e escrita de arquivos e execução de código pelo terminal disponível. Localizar os runtimes e bibliotecas fornecidos pelo ambiente antes de usá-los; verificar separadamente SDKs, CLIs e dependências do projeto. Para páginas web, usar o navegador controlável disponível e sua API documentada; separar inspeção de DOM, evidência visual e estado de aplicação. Controle de navegador não implica controle de aplicativos nativos ou dispositivos móveis. Verificar Three.js e suporte gráfico do projeto. Não exigir scripts forge/; quando não houver render executável, entregar spec/código e separar isso de validação visual.

## Referências

Adaptada de img2threejs/img2threejs v2.0.0.

Origem local: [procedural-3d-reconstruction.docx](../procedural-3d-reconstruction.docx).

## Blender como runtime editável de cenas (blender-ai-mcp-addon)

Se o projeto usa Blender, tratar a cena como estado observável e mutável, e não apenas script gerador: (1) inspecionar objects, hierarquia, transform, materiais e câmera antes de alterar; (2) especificar operações pequenas, ordem, snapshot/undo e resultado visual esperado; (3) para workflows de agentes, separar manager, executor e reviewer com checks após cada mutação e limite de retries; (4) validar screenshots reais de mais de uma perspectiva e reabrir arquivo/export final; (5) exigir aprovação antes de executar Python arbitrário, imports remotos, apagar objetos ou exportar dados externos. Código Python do addon não equivale a sandbox, mesmo com validação. Usar integração MCP somente se realmente instalada e autenticada; caso contrário, entregar scripts Blender e instruções de testes, sem afirmar execução na UI. Fonte: https://github.com/LiCinCan/blender-ai-mcp-addon (2026-10-18), Windows/Blender 4.2+ e serviços opcionais externos.

## Peças nomeadas e contrato de exportação

Para objetos construídos por operações geométricas, nomear peças, faces, arestas e anchors; expressar encaixes em frames locais e relações entre peças em vez de espalhar coordenadas absolutas. Declarar unidades de autoria e exportação, eixos, repouso, pose atual e hierarquia. Separar montagem estática de joints: registrar pai/filho, pivot, eixo, tipo e limites e testar repouso, extremos e transformação espelhada quando aplicável.

Escolher o formato pelo que precisa sobreviver e reabrir no consumidor real: malha, materiais, árvore, joints, limites, pose e identidade. Metadados extras em GLB não garantem rig funcional em engine; IFC triangulado com proxies não garante semântica BIM nem identidade estável. Não usar IDs derivados de geometria/posição como identidade persistente sem contrato explícito.

sand3d é backend opcional para objetos procedurais sobre bpy, não substituto automático de rigging orgânico ou reconstrução neural. Confirmar compatibilidade Python/bpy/sand3d antes de gerar código específico; no backend consultado autoria usa mm por padrão e export declara metros, GLB guarda joints em extras, URDF exporta repouso e IFC pose atual sem joints. Verificar esses contratos na versão usada. Sem runtime, entregar programa/spec e declarar ausência de validação de malha e exportação.

Origem: https://github.com/Sandflow-ai/sand3d (README.md e docs/api.md, 2026-11-12); sem instalar biblioteca ou copiar código.

## Variações procedurais reproduzíveis

Ao gerar vegetação, terreno ou outras famílias com aleatoriedade, registrar seed por etapa geradora, parâmetros e versões do backend e do exportador. Preservar a configuração de uma variante aprovada para reconstruí-la e mudar apenas o seed da etapa que se quer variar. Para validar uma regeneração, comparar contagens, limites espaciais e encaixes no mesmo ambiente. Exigir igualdade de bytes só se o contrato do exportador a garantir. Um modelo estático sem aleatoriedade dispensa esse controle. Referência metodológica: https://github.com/Sandflow-ai/sand3d, README e API consultados em 2026-12-16.

## Rodadas comparáveis por referência

Para builds visuais guiados por referências, criar uma matriz curta: referência, vista, câmera/FOV, enquadramento, proporção, iluminação/horário e atributos a preservar. Distinguir reprodução autorizada de composição de inspiração; o brief define o que comparar, sem impor cópia de todo elemento. Fixar presets por vista e reutilizá-los em cada rodada. Comparações lado a lado devem preservar aspecto e explicitar letterbox/crop, nunca esticar a imagem para parecer equivalente.

Priorizar feedback específico do usuário e depois a maior falha observável por vista/dimensão: composição, luz, cor, materiais e detalhe próximo/distante. Registrar rodada, arquivos/configuração, evidência, diferença localizada, correção e melhor versão verificável. Reabrir brief, matriz de vistas e últimas rodadas ao retomar, sem reconstruir o que já funciona.

Se a cor divergir, investigar espaço de cor de saída, tone mapping, exposição e névoa antes de repintar materiais. Médias de saturação/brilho em regiões comparáveis são sinais diagnósticos, não métricas suficientes de semelhança; câmera, máscara, resolução e gerenciamento de cor precisam ser compatíveis.

Crítica independente, quando autorizada e disponível, deve receber imagens e critérios, sem o histórico de esforço ou a nota do construtor. Sem ela, declarar autorrevisão. Não apresentar nota subjetiva como porcentagem medida nem aplicar offset numérico universal a partir de uma opinião. Feedback do usuário vira correção concreta e evidência de aceite.

Parar por critérios verificáveis e budget do projeto, não por piso artificial de horas ou nota inalcançável. Preservar a melhor versão e investigar regressões visuais antes de expandir. Não importar bans estéticos, proibição de assets ou ausência de texto sem requisito do usuário.

Origem adaptada: https://github.com/Leonxlnx/cook, SKILL.md e referências de target, rounds e rules, consultados em 2026-11-12. Sem instalar script, exigir críticos/subagentes ou prometer operação noturna.

## Reconstrução por camadas e views não observadas (Unrender, 2026-12-09)

Para reconstruir foto de objeto/cenário como cena 3D editável, escolher Blender/Python, Three.js ou outro runtime conforme entregável e disponibilidade. Em reconstrução code-first, manter fonte versionada de cena e parâmetros; arquivo renderizado/exportado é derivado. Em edição nativa de cena aprovada, manter contrato de ownership e não sobrescrever a fonte.
- Gate L0 câmera: estimar pose, focal/FOV e perspectiva com linhas e dimensões conhecidas; declarar escala ou calibração incerta. L1 layout: blockout e relações espaciais. L2 geometria: modelo neutro sem materiais, comparação de contornos, proporções, profundidade e contatos. L3/L4 materiais e luz: validar separadamente. L5 efeitos de captura: exposição, tone mapping, blur/noise somente após resolver estrutura.
- Em cada gate, renderizar da câmera de referência com aspecto preservado e vistas complementares/turntable para revelar profundidade incorreta, backs ausentes, interseções e geometria disfarçada por textura. Registrar diferenças localizadas e revisar antes de avançar; não tratar métrica de pixels como aceite perceptual.
- Distinguir superfícies observadas, inferidas e não verificáveis; referências sintéticas de vistas ocultas são propostas, não evidência. Usar assets/modelagem neural quando melhor atender ao brief, sem importar proibições do projeto-fonte. Preservar privacidade e direitos das fotos/texturas.
- Entregar código/cena editável, render comparativo e vistas adicionais apenas conforme escopo e capacidade real; verificar clean rebuild/export quando possível. Sem Blender/Cycles/browser/renderer, entregar código e plano de validação, não declarar fidelidade visual medida.
Should-trigger: reconstruir quarto de fotografia com câmera equivalente e orbit. Near-miss: edição raster sem pedido 3D. Fonte: https://github.com/chingswy/unrender (SKILL.md blob 92989e3e5acd5ea774688a33c3139c2b5b1e8562). Sem executar curl|sh, tmux, Codex externo ou scripts.

## Gates de acabamento e diagnóstico de malha (FormFrame, 2026-12-09)

Para modelagem 3D que exige qualidade de produção, validar progressivamente: blockout/silhueta → volumes secundários e continuidade de superfície → acabamento de junções, arestas e normais → retopologia/UV/bake → framing/export. Usar visualizações diagnósticas adequadas (wireframe, zebra/reflexo, curvature, normal, depth, UV checker e silhueta), além de beauty render, para localizar pinching, faces degeneradas, ilhas indevidas, interseções, seams e densidade de texel desigual.
- Definir critérios por estilo e uso: watertight só quando necessário; bordas cortantes podem ser intencionais; bevels hierárquicos e parting lines são escolhas de design, não regras universais. Medir silhouette/proporções em views alinhadas; métricas e thresholds não substituem revisão visual.
- Preservar master; QA read-only gera findings com locator, evidência, severidade, tolerância e patch sugerido; aplicar mudanças isoladas e revalidar. Retopologia deve preservar seams, shading, deformações, skin weights, morph targets e demais atributos exigidos, ou declarar perda explicitamente. Conferir bake e reimportação no consumidor real.
- Se houver backends CPU/GPU, comparar os mesmos inputs, seed e passes, tolerâncias por output, memória e custo incluindo warmup. Não presumir equivalência por fallback. Sem renderer, entregar spec e validação estática, não declarar AOVs produzidos.
Should-trigger: refinar hard-surface game prop com pinching e UVs inconsistentes. Near-miss: layout de imagem raster. Fonte: https://github.com/sungkue/FormFrame (README 864e7b4f92fffc52d3aa12a564738598772492cb e docs/ai/modeling.md b6dd1e51a2b61ac7dcb0537cc39459de76c2fb49). Sem importar CLI, Forma, renderizador, código AGPL ou recursos comerciais.
