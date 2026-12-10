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
