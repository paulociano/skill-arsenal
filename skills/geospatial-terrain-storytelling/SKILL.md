---
name: geospatial-terrain-storytelling
description: "Construir maquetes topográficas e narrativas cartográficas históricas em 3D a partir de dados geográficos reais, preservando georreferenciamento, escala, proveniência, cronologia e limites de precisão."
---

# Geospatial Terrain Storytelling

## Quando usar
Mapas históricos interativos, maquetes digitais de relevo, comparação temporal de paisagens, exposições geográficas ou documentários que exigem terreno baseado em dados reais. Para terreno fictício de jogo, usar procedural-game-content; para visualização de conceito não geográfico, evidence-driven-interactive-explainers; para implementação Three.js e filmes, combinar apenas os owners necessários. Não usar como substituto de levantamento topográfico, cadastro legal, projeto de engenharia ou análise de risco geotécnico.

## Contrato
Definir área de interesse, coordenadas/extent, CRS horizontal e datum vertical, resolução e unidades, datas dos layers, escala desejada, público, interatividade ou vídeo, licenças e limites de precisão. Distinguir elevação medida, interpolada, ausente e reconstrução artística. Uma maquete de terreno atual com mapa antigo não reconstrói automaticamente a topografia histórica.

## Workflow
1. **Fontes:** selecionar DEM/DTM/DSM adequado ao propósito, mapas históricos de acervos oficiais ou outras fontes licenciadas, metadados e referências documentais verificáveis. Confirmar cobertura real e data de levantamento/publicação; não presumir que USGS cobre países fora dos EUA. Para Brasil, investigar fontes oficiais e arquivos pertinentes à área, sem inventar disponibilidade. Registrar URLs, versão, data, licença, resolução, CRS, datum e no-data.
2. **Georreferenciamento:** alinhar layers no mesmo extent e projeção apropriada à escala local; se houver mapas escaneados, registrar pontos de controle e erro residual, distorção e lacunas. Não confundir latitude/longitude, metros e unidades de cena nem usar distância em Web Mercator como métrica física sem correção. Validar landmarks independentes e orientação.
3. **Terreno canônico:** decodificar elevação sem conversão de cor indevida; reamostrar com método apropriado e tratar no-data explicitamente. Uma função de transformação versionada alimenta mesh, marcadores e overlays; manter alturas físicas separadas da exageração vertical e soft cap visual. Exibir escala horizontal e declarar exageração, resolução e recortes. Não inventar relevo ausente nem alterar altura por cidade para induzir impressão enganosa.
4. **Temporalidade:** mapear cada layer e acontecimento à sua data real e evidência. Exibir anos explícitos e distinguir fotografia/mapa, fato documentado, inferência e reconstrução. Crossfade é transição editorial entre documentos, não observação contínua nem prova de mudança no intervalo. Evitar cronologia artificial para períodos sem dados.
5. **Narrativa espacial:** escolher landmarks verificados e eventos realmente associados a suas coordenadas; pin de região ampla deve declarar imprecisão, não inventar ponto exato. Planejar orientação inicial, percurso, revelação e encerramento, com enquadramento que preserva leitura de mapa e contexto. Controlar oclusão de câmera e labels, profundidade, tilt e pacing. Não impor paleta, escala de tile ou exageração da fonte a todos os projetos.
6. **Implementação:** escolher runtime conforme entregável, orçamento e hardware real. Manter manifest por lugar, layers, extent, transformação, landmarks, fontes, timeline e settings. Prever carregamento parcial, erros de rede, cache versionado, alternativa 2D/textual, controles acessíveis, resize e reduced motion. Para vídeo, usar mesma transformação/timeline do explorer quando aplicável; verificar export de cada aspecto pedido, não presumir codec/browser disponível.
7. **Verificação:** testar landmarks, bordas e amostras conhecidas de elevação no espaço geográfico e no render; detectar inversão de eixo, offset, seams, erro de escala, oclusão e labels fora do mapa. Validar datas/citações, atribuição de fontes e licenças. Testar troca de layers, timeline, navegação, fallback e frames/export quando runtime disponível. Não apresentar render ou precisão medidos sem execução.
8. **Entrega:** maquete ou código/spec, manifest de fontes e transformações, legenda/escala, relatório de QA e limites; separar análise factual de acabamento artístico. Privacidade e direitos de fontes/locais sensíveis são requisitos. Sem dados/runtime, fornecer plano reproduzível e lacunas, não simular download, georreferenciamento ou vídeo.

## Aceitação
Should-trigger: comparar mapas históricos de um bairro com terreno derivado de DEM e marcos datados. Near-miss: gerar montanhas fictícias para um RPG ou um mapa esquemático de processo. Prova: fixture com coordenadas e elevações conhecidas, testar transformação round-trip e projeção de marcadores, detecção de eixo invertido e no-data, e conferir que mudança de exageração não altera coordenadas geográficas. Testes e tolerâncias dependem dos dados e do objetivo.

## Proveniência
Adaptada de https://github.com/alexanderchen/paper-terrain (README blob 68684f99a7ddd121976be00ffeda8017d97e6358; skills/paper-terrain/SKILL.md blob 81b8fd2f6c271e3cdc1a7985b7b6ebefe4c23e68; 2026-12-09, MIT). Nenhum código, dataset, tile, template, fonte, script, renderizador ou serviço importado; metodologia reescrita para capacidades reais do ambiente.
