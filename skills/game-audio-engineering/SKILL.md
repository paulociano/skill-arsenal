---
name: game-audio-engineering
description: "Projetar e validar áudio de jogos com eventos, buses/mixers, spatialization, concurrency, adaptive music, ducking, pooling, DSP budget e integração observável com gameplay."
---

# Game Audio Engineering

## Objetivo

Tratar áudio como sistema de feedback e mix em tempo real, com roteamento, prioridade, espacialização e orçamento, não como chamadas soltas de PlaySound.

## Quando usar

- SFX e ambience;
- audio mixer/buses;
- spatial/3D audio;
- adaptive music;
- voice/dialogue playback;
- ducking;
- audio pooling/concurrency;
- DSP/native audio;
- mix e performance.

## Workflow

1. **Audio contract**
   - evento de gameplay;
   - asset/event de áudio;
   - bus;
   - priority;
   - spatial/non-spatial;
   - concurrency;
   - lifecycle/stop behavior.

2. **Routing**
   - Master;
   - Music;
   - SFX;
   - Voice;
   - UI;
   - Ambience;
   - sub-buses quando realmente necessários.

3. **Concurrency**
   - limite por event/family;
   - steal policy;
   - cooldown/random variation;
   - evitar centenas de instâncias idênticas.

4. **Spatial audio**
   - attenuation curve;
   - min/max distance;
   - listener model;
   - occlusion/obstruction apenas onde o custo justificar;
   - HRTF/vendor spatializer atrás de capability/config explícita.

5. **Adaptive music**
   - separar musical state de gameplay signal;
   - transitions em beat/bar quando necessário;
   - layers/stems ou sections;
   - hysteresis para evitar troca nervosa.

6. **Ducking**
   - sidechain ou snapshot/state;
   - voice/dialogue pode reduzir music/SFX de forma controlada;
   - attack/release coerentes;
   - accessibility options preservadas.

7. **Asset policy**
   - compression/streaming por duração e plataforma;
   - mono/stereo coerentes;
   - loudness/peak QA;
   - loop points verificados;
   - sample rate sem exagero sem benefício audível.

8. **Runtime**
   - preload versus stream;
   - pool somente quando churn justificar;
   - release/stop handles corretamente;
   - pause/resume e scene transitions.

9. **Profile**
   - voices ativas;
   - DSP/CPU;
   - memory;
   - streaming stalls;
   - clipping;
   - mixer headroom.

10. **Verify**
    - headphones/speakers relevantes;
    - low/high volume;
    - overlapping events;
    - pause/resume;
    - scene reload;
    - target device quando áudio/platform backend importar.

## Regras

- aumentar volume não corrige mix;
- compressor/limiter não substitui headroom;
- audio event precisa de lifecycle;
- spatialize tudo é caro e desnecessário;
- música adaptativa sem hysteresis tende a oscilar;
- plugin/backend específico não deve contaminar gameplay code.

## Integração

`game-development-engineering`, `game-animation-engineering`, `game-performance-engineering`, `xr-game-engineering` e `library-version-grounding`.

## Provenance

Consolidada de FMOD for Unity, Unity Native Audio Plugin SDK e práticas de mixers/event systems. O Arsenal absorve routing, event lifecycle, spatialization e profiling sem presumir FMOD, Wwise ou plugin nativo disponível.

## QA perceptual e síntese procedural orientada por evidências (earshot)

Ao validar SFX, trilhas ou áudio sincronizado com vídeo:
1. Fixar cena, contexto e referência; medir LUFS, true peak, envelope, espectro, duração, onset e sincronização com cortes/frames quando ferramentas estiverem disponíveis.
2. Revisar versões A/B e fazer escuta humana. Classificações, similaridade semântica e espectrogramas são pistas, não oráculos de emoção, realismo ou qualidade percebida.
3. Para síntese por código, manter receita, seed, parâmetros e render reproduzíveis, registrar licença/proveniência, medir clipping, aliasing, clicks, transientes e caudas truncadas.
4. Testar mix completo, headroom, concorrência e dispositivos-alvo; registrar diferenças objetivas e avaliação auditiva, sem confundir score de arquivo isolado com experiência do jogo.
5. Não pressupor CLI, MCP, modelos de áudio, dataset de SFX ou capacidade de escuta que não estejam realmente acessíveis.

Metodologia inspirada em https://github.com/Leonxlnx/earshot (2026-10-18), sem importar sua infraestrutura ou banco de efeitos.

## Partitura procedural e música adaptativa reproduzível (Walzer)

Quando trilha original programática agregar valor, separar composição/receita (BPM, compasso, duração em barras, seed, instrumentos, notas, camadas) de partitura compilada e backend de reprodução. A partitura inspecionável é o contrato musical; validar eventos, duração, intensidade por camada, limites de ganho e loop antes do render.
- Mapear sinal de gameplay a intensidade musical com smoothing/hysteresis, transições de frase ou barra, layers com fades e fallback. A música não controla regras do jogo.
- Comparar render de referência e playback de destino nas mesmas fixtures e versão do motor; testar determinismo quando prometido, ausência de clicks na emenda, clipping, headroom, áudio sob pause/resume e custo de engine + samples. Não confundir render offline correto com equivalência comprovada em device.
- Versionar sintaxe/API e conferir licenças do motor e de cada sample/asset separadamente. Só produzir música original ou material licenciado. Usar biblioteca específica apenas quando realmente instalada ou em projeto cuja integração foi pedida, com docs da versão; sem motor disponível, entregar score/receita ou código sem afirmar reprodução/escuta.
**Should-trigger:** trilha original de boss que ganha camadas conforme intensidade e mantém loop contínuo. **Near-miss:** escolher música pronta sem síntese.
**Fonte:** https://github.com/DominikScholz/walzer (README blob 4ca2d36e3b3b4fff2990f3e1642a73fce46db313; 2026-12-09). Sem importar motor WASM, samples ou pacote.
