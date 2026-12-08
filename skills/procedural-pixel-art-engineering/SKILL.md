---
name: procedural-pixel-art-engineering
description: "Projetar e validar cenas, animações e jogos pixel art procedurais por camadas, formas, materiais, iluminação e movimento, com consistência de pixel grid e QA de frames; usar engine externa apenas se realmente disponível."
---

# Procedural Pixel Art Engineering

## Objetivo

Construir pixel art autoral e consistente a partir de um briefing ou referência, distinguindo composição procedural e iluminação computada de geração raster e montagem de sprite sheets.

## Quando usar

Use em pedido de pixel art 2D com parallax, animação, ciclos, iluminação, cenários, personagens, UI retro ou jogo com visual pixelado quando modelagem por primitivas e frames reprodutíveis agregarem valor. Não ativar automaticamente para jogo 3D, fotografia, vetor, ícone isolado ou simples empacotamento de frames; para este último, usar `sprite-sheet-pipeline`.

## Contrato de entrada

Registrar: tipo de entrega (still, loop, personagem, HUD ou jogo), conteúdo, direção de câmera, dimensões, tamanho do pixel lógico, paleta, referências/autorização, duração/fps (se animado), ferramenta disponível e formatos finais. Uma referência do jogo do usuário prevalece sobre defaults estéticos.

## Construção por seis famílias

1. **Planos:** separar profundidades, recortes e relações de oclusão; parallax só quando melhora leitura.
2. **Formas:** fixar silhueta legível e proporções no pixel grid; descrever massas e contornos antes de texturizar.
3. **Formas de superfície:** indicar orientação, relevo e normais quando a técnica/renderizador comportar iluminação dinâmica.
4. **Materiais:** usar ramps/paleta restrita e padrões por direção e escala, não ruído indiscriminado.
5. **Iluminação:** decidir luz principal, preenchimento, fontes locais e sombras; quando o renderer suporta passes de albedo/normais/luz, depurar cada passe separadamente. Caso contrário, declarar iluminação pintada, sem fingir luz computada.
6. **Movimento:** definir pivôs, amplitudes, fases e ciclos em frames inteiros; usar sementes estáveis em procedural e conferir fechamento de loops.

Especificar por elemento `plano | silhueta | superfície | material | luz | movimento`. Primeiro realizar blockout de massas; depois refinar materiais, luz e animação em ciclos curtos.

## Critérios visuais e QA

- **Pixel grid:** pixels lógicos coerentes, escala inteira no preview quando exigida, sem antialiasing/resampling acidental.
- **Paleta:** rampas consistentes, variação explicável por material ou iluminação, ausência de ruído que destrua clusters.
- **Silhueta e profundidade:** sujeito identificável em 1×, oclusão e parallax sem cruzamentos inesperados.
- **Loops:** primeiro e último estados compatíveis sem salto, flicker ou jitter subpixel, com timing verificável.
- **Interação:** em jogos, testar o movimento da câmera, leitura de colisões, HUD e contraste do personagem com o fundo.
- **Evidências:** renderizar ou inspecionar frames representativos e registrar resolução, timing, arquivos e limitações. Código-fonte ou mockup não equivale a frame renderizado.

## Ferramentas e portabilidade

O projeto [xikhar/pixelcore](https://github.com/xikhar/pixelcore) é uma implementação externa opcional com engine WebGL2, scripts Node e Chrome headless. Sua metodologia de seis famílias, especificação e rodadas de inspeção pode ser aplicada com renderizadores próprios ou ferramentas disponíveis. **Não presumir instalação ou disponibilidade do engine, scripts, Node 22+, Chrome ou ffmpeg no ChatGPT.** Não importar automaticamente os 146 módulos do engine, assets, presets ou comandos `npx skills add`; revisar versão, licença, execução, permissões e resultados antes de usar no projeto consumidor.

Quando a entrega exigir sprite sheets geradas a partir dos frames, passar os frames aprovados para `sprite-sheet-pipeline`; quando exigir um jogo, coordenar com `game-development-cycle`, sem confundir visual com gameplay.

## Should-trigger / near-miss

**Should-trigger:** "Monte um cenário pixel art 480×270 com planos de parallax e luzes dinâmicas, em loop contínuo" → definir plano visual, escolha real de engine, frame e testes.

**Near-miss:** "Organize estes quatro PNGs já prontos em uma grade 2×2 transparente" → somente `sprite-sheet-pipeline`.

## Proveniência

Metodologia adaptada da skill externa [xikhar/pixelcore](https://github.com/xikhar/pixelcore/blob/main/skills/pixelcore/SKILL.md), consultada em 2026-12-07. Adota abstrações e QA, não o runtime ou arquivos da implementação original.
