---
name: game-animation-engineering
description: "Projetar, integrar e validar animação de personagens e objetos em jogos com state graphs, blending, root motion, rigging/IK, events, procedural layers e ownership explícito entre gameplay, physics e animation."
---

# Game Animation Engineering

## Objetivo

Construir animação como sistema de estado e movimento integrado ao gameplay, evitando graphs opacos, transições frágeis e conflito entre Animator, physics e code-driven motion.

## Quando usar

- locomotion/idle/run/jump/combat;
- animation state machines;
- blend trees/layers;
- root motion;
- IK/rig constraints;
- procedural animation;
- animation events;
- retargeting;
- animation performance/debugging.

## Princípio central

**Gameplay decide intenção; animation apresenta e, quando explicitamente escolhido, contribui movimento.**

## Workflow

1. Definir contract por estado: trigger/condition, entrada, saída, interruptibility e observable result.
2. Declarar ownership do deslocamento: transform/controller, physics ou root motion.
3. Separar logical state de animation state quando não forem equivalentes.
4. Usar blend contínuo para parâmetros contínuos; usar transição explícita para mudanças semânticas.
5. Evitar transições globais que possam disparar de estados inesperados.
6. Rig/IK entra como camada sobre pose base, com weight e fallback claros.
7. Animation events servem como sinais de presentation/gameplay cuidadosamente delimitados; lógica crítica não deve depender de frame/evento impossível de reproduzir.
8. Sincronizar hit windows, VFX/SFX e movement windows por timeline/state verificável.
9. Tratar cancel/interruption, hit reaction, death e reload como estados reais, não exceções espalhadas.
10. Validar no runtime com slow motion/debug overlay quando útil.

## Root motion

Se root motion controla deslocamento:
- gameplay ainda valida colisão/authority;
- rede precisa de estratégia de replication/prediction compatível;
- clips precisam de velocidade/escala coerentes;
- transition blending não pode introduzir drift não intencional.

## Rigging e IK

- constraint hierarchy clara;
- world/local spaces explícitos;
- weights animáveis;
- chain limits;
- target loss fallback;
- ordem de avaliação importa;
- medir custo em personagens numerosos.

## Performance

- animation LOD/culling;
- reduzir rig constraints fora de relevância;
- limitar layers e masks;
- compression e sampling proporcionais ao asset;
- medir CPU por character e worst-case crowd.

## Regras

- Animator graph não substitui gameplay state;
- root motion e physics não podem disputar a mesma transformação sem contrato;
- animation event não é barramento global;
- visual blend correto não prova timing de gameplay correto;
- mudanças em skeleton/avatar/retargeting exigem revalidação de clips.

## Integração

`game-development-engineering`, `unity-game-engineering`, `game-ai-engineering`, `game-networking-engineering`, `game-performance-engineering` e `behavior-contract-validation`.

## Provenance

Consolidada de Unity Animation Rigging, Unity.Animation.Samples e padrões de runtime animation observados em Animancer. Preserva state/blending, rig constraints, ownership de movimento e validation sem exigir package específico.

## Poses-chave e contatos transportados pelo alvo (Blender Procedural Animation, 2026-12-09)

Para interação animada com mãos, pés, garras ou outros apoios, definir intenção, alcance do rig e fases approach → establish → hold → release. Aprovar poses-chave por silhueta, peso, suporte e intenção antes de interpolar.
- Nomear owner de corpo/rig/extremidades e espaço de referência. Durante hold em objeto móvel, expressar anchor no referencial local do alvo e transportar pela transformação avaliada; não fixar arbitrariamente em world space ou suavizar o apoio após lock.
- Definir tolerâncias proporcionais à escala antes da revisão; testar alcance, orientação/normal (palma/polegar quando aplicável), distância, deslizamento relativo e interpenetração. Ponto próximo não prova contato de superfície completo; inspecionar malha avaliada, crops, ângulos e frames intermediários.
- Se alvo for inalcançável, propor ajuste de pose, prop ou rig com owner responsável; não alongar membro ou mudar design silenciosamente. Retestar após alteração de pai, escala, rig, alvo ou câmera; não confundir contato visual com hitbox de gameplay.
Should-trigger: personagem segurando alavanca móvel ou pisando em plataforma. Near-miss: troca de sprite sem contato/rig. Fonte: https://github.com/remi-kailli/blender-procedural-animation-skill (three-d-hands-contacts SKILL.md 466057bacfcee99a57c674fd8de9a4a49972c5a5). Nenhum script, rig ou Blender importado.

## Retargeting por trajetória completa (Roto, 2026-12-09)

Em transferência de mocap ou animação para rig com proporções/DOF diferentes, fixar fps/unidades/eixos, rest pose, mapeamento de landmarks e orientações, limites do rig e superfícies. Separar objetivos suaves (semelhança, continuidade, postura) de restrições duras (limites de juntas, velocidade, não penetração e contatos exigidos); definir tolerâncias antes de resolver.
Quando correção frame a frame produzir jitter, foot sliding ou transições incoerentes, avaliar otimização temporal sobre janela/clip com regularização de velocidade/aceleração e constraints ao longo da trajetória, ou solução equivalente compatível com runtime. Não suavizar sobre apoio bloqueado. Relatar resíduos, frames inviáveis, violações e razão de parada; solver que converge não prova plausibilidade/qualidade. Revisar contatos, continuidade, alcance, deformações e custo no runtime de destino. Para robótica, simulação/retargeting não certifica estabilidade, torque, colisão ou segurança de hardware; exigir validação especializada independente antes de qualquer movimento real.
Should-trigger: retargetar clip de corrida para personagem de proporções diferentes sem deslizamento. Near-miss: animação 2D por troca de sprites sem skeleton. Fonte: https://github.com/qiayuanl/roto (README f3e256d8a983d8e396526b8565462a843f122114). Sem importar SQP, MuJoCo, modelos, datasets ou controlar robôs.

## QA de clips orientado à intenção e patches reversíveis (FormFrame e Just Add Z, 2026-12-09)

Antes de avaliar motion, registrar ação, membro, direção, deslocamento/in-place, duração, loop e janelas de anticipation/tell, hit e recovery quando relevantes. Definir faults invariantes versus exceções dependentes da intenção (pés no ar em salto são esperados; em idle não). Avaliar a malha deformada e transforms em toda a cobertura de frames, incluindo pés, mãos, roupas, caudas e props; medir penetração, floor clearance, foot sliding, descontinuidades, drift e plausibilidade de root/facing. Um relatório zerado sem movimento esperado ou cobertura válida é inconclusivo, nunca PASS.
- Gerar findings por intervalo/frame, controles e regiões, com tolerâncias e visualização das vistas frontal/lateral/contato e frames críticos; revisar também clips sem achados. Combinar métrica com playback e leitura da ação. Proxies/pontos não provam colisão completa de malha.
- Propor patches locais e reversíveis, congelar poses/eventos de impacto e contatos intencionais; reavaliar após edição, retarget, rig change, decimate ou export. Verificar ordem de layers, IK, reach, physics e compressão, e transições de loop/concatenação sem drift.
- Exportar somente conforme contrato (eixos/unidades, rig/weights, clips, root motion, eventos e atributos preservados); reimportar e observar engine de destino se disponível. Metadados extras não garantem eventos lidos pela engine. Não confundir frame de impacto visual com autoridade de gameplay.
Should-trigger: corrigir caminhada com mãos dentro das pernas ou ataque com hit pose perdida no retiming. Near-miss: sprite estático sem animação. Fontes: https://github.com/sungkue/FormFrame (docs/ai/motion.md dce2c23cfe75d965c149ddcaad21604c1b037f81) e https://github.com/lurkar/just-add-z (skills/check-work/SKILL.md c1d209bd0c4aa7305de8a092c9edae67e513451996685de357f8e604e27ab6dc; README a4cf1955bd77b333a5ba87d2c1c5ce2a29cc3261b9b3ebd1a3575bd57f6f17dd). Sem instalar plugins, motores de mocap/IA, baixar pesos ou presumir GPU.
