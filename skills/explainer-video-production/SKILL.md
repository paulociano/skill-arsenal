---
name: explainer-video-production
description: "Produzir vídeos explicativos narrados sincronizando roteiro, voz e mudanças visuais por beats ou palavras, com inspeção de frames, legibilidade, áudio e render verificáveis."
---

# Explainer Video Production

## Objetivo
Produzir vídeos explicativos em que a narração define o relógio e o visual responde a beats verificáveis, preservando factualidade, legibilidade, sincronização e revisão antes do render final.

## Quando usar
- vídeo educativo ou técnico narrado;
- product demo explicativo;
- motion explainer com cenas/diagramas;
- vídeo em que texto, ícones ou UI precisam aparecer no momento exato da fala.

Para Reel puramente short-form use `ai-reels-production`. Para direção de shots use `cinematic-visual-direction`. Para edição de footage use `video-editing-pipeline`.

## Workflow
1. Ground facts: pesquisar somente o necessário; não inventar números, features ou claims.
2. Narration first: escrever roteiro para o ouvido, com cenas curtas e uma ideia por beat.
3. Voice/timing: obter voz e medir duração real e, quando possível, timestamps por palavra.
4. Visual plan: mapear mudanças para palavra, marker ou beat explícito.
5. Scene build: manter poucos elementos, texto curto e continuidade espacial.
6. Inspect: gerar stills/contact sheets e revisar clipping, sobreposição, vazios e progressão.
7. Small-player check: testar legibilidade em escala reduzida e safe areas.
8. Render/verify: verificar loudness, silêncio anômalo, black frames, inteligibilidade e sincronização.
9. Delivery: reportar duração, artefato, checks e limites.

## Princípios
- A narração determina o relógio; o visual responde ao relógio.
- Mudança visual acompanha significado, não preenche tempo.
- Product demos usam labels/features reais; dados fictícios precisam parecer exemplos.
- Imagens geradas exigem inspeção própria; texto deve permanecer editável quando possível.

## Integração
`cinematic-visual-direction`, `short-form-video-engineering`, `synthetic-presenter-video`, `character-continuity`, `verify-before-claim`.

## Provenance
Adaptada de https://github.com/vincentsch/explainroo, preservando narration-first timing, word/marker synchronization, still/contact-sheet review e audiovisual verification sem exigir Kokoro, Whisper, Chrome, FFmpeg ou o runtime original.

## Linguagem visual, composição multi-aspect e QA de texto (Explainer Video, 2026-12-09)

Para filme explicativo por código, escolher representação conforme conceito: gráfico preciso quando escala numérica importar, metáfora espacial/3D quando relação causal ou proporção se beneficiar, diagrama quando topologia dominar, UI real para demo. Fazer storyboard com um foco por beat, transições motivadas pelo significado e gancho factual; não impor estética de criador, ritmo fixo ou dashboards proibidos universalmente. Metáfora rotulada não substitui escala ou evidência; números e features devem vir de fontes reais.
- Registrar textos/labels com IDs, bounding boxes, cue temporal e hierarquia; validar clipping, sobreposição, contraste, leitura em tamanho final e duração útil. Compor 16:9 e 9:16 separadamente quando ambos pedidos; não assumir crop serve. Verificar frames representativos, transições, blank/frozen frames inesperados e legibilidade de captions.
- Usar timeline determinística (tempo explícito, RNG seeded, eventos sonoros) com timestamps de voz realmente medidos, não inventados. Definir loudness conforme destino e mix, não fixar -14 LUFS universal. Procedural Foley e trilhas requerem direitos e revisão de mix.
- Repositório → launch film: auditar README/demo e claims reais, escolher recursos comprováveis, evitar UI inventada apresentada como produto; nunca executar código do repo só para gerar trailer. Aplicar procedural-film para implementação/render. Sem browser/GPU/TTS/FFmpeg disponíveis, entregar script/storyboard/código conforme pedido, não prometer MP4 ou custo zero total.
Should-trigger: vídeo comparando milhão e bilhão com escala física e composição vertical/horizontal. Near-miss: explicação textual simples. Fonte: https://github.com/kaomei/explainer-video (SKILL.md 5a8a403b720576cd25ef8c39920d199289b7abf2). Sem instalar templates, CLI, MCP ou assets.
