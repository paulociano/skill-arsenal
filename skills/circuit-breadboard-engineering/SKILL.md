---
name: circuit-breadboard-engineering
description: "Converter esquemas e netlists de eletrônica educacional de baixa tensão em layouts de protoboard e instruções de montagem, com confirmação de pinagem, equivalência de conectividade, verificações elétricas e limites de segurança."
---

# Circuit Breadboard Engineering

## Quando usar
Quando o usuário pedir montar, revisar ou converter esquema de circuito educacional de baixa tensão DC em protoboard, gerar lista de componentes, mapa de furos ou guia de montagem. Não usar para diagramas conceituais sem montagem (evidence-driven-interactive-explainers), projeto de PCB para fabricação, rede elétrica, alta tensão, aplicações de alta energia ou sistemas críticos.

## Contrato e limites
Separar esquema lógico confirmado, topologia da placa física, colocação, sequência e validação. Equivalência de netlist prova somente conectividade representada; não comprova funcionamento, dimensionamento, segurança elétrica ou montagem física. Trabalhar com alimentação isolada, baixa tensão e corrente limitada apropriada aos componentes. Não energizar hardware, operar equipamentos ou afirmar medição inexistente. Circuito com tensão/corrente desconhecida, rede elétrica, baterias de alta energia, aquecimento relevante ou função crítica exige avaliação especializada; não entregar instruções de energização para esses casos.

## Workflow
1. **Intake:** identificar objetivo, fonte (imagem/esquema/netlist), alimentação, placa específica, componentes e packages reais. Registrar lacunas. Preferir parsing determinístico de arquivo estruturado quando disponível; reconhecimento visual é hipótese até confirmação. Não enviar foto a serviço externo sem autorização.
2. **Confirmar esquema:** criar BOM e tabela de cada ref/pino/net, valor/unidade, orientação e datasheet do part number/package exato. Distinguir pinos de alimentação ocultos, NC, junções e cruzamentos; não unir redes apenas por mesma tensão nominal ou cor. Fonte ambígua exige confirmação antes de layout conclusivo.
3. **Modelo físico:** mapear strips/rails, divisões de trilhos, canal central, coordenadas dos furos, conectores externos e dimensões/reach de componentes. Verificar a placa real, pois protoboards variam. Definir ocupação e orientação de cada pino; planejar fios e pontos acessíveis.
4. **Verificador independente do placer:** rederivar componentes conectados a partir de topologia da placa e jumpers. Comparar a partição de terminais por conectividade com a netlist confirmada, sem unir internamente pinos de componentes não condutores ideais. Detectar net split, short, conexão inesperada, pino errado, componente ausente/duplicado, colisão, ocupação e alcance. Nomes de nets podem mudar; equivalência é de conjuntos de terminais. Não confiar na saída declarada do algoritmo de colocação.
5. **Electrical sanity:** verificar polaridade, alimentação/terra, tensão lógica e limites de datasheet, resistores de limitação quando exigidos, corrente/potência e proteções aplicáveis, entradas indefinidas e pinos em conflito. Distinguir falhas bloqueantes, avisos e condições desconhecidas. Cálculo simplificado ou ERC não substitui simulação SPICE validada nem revisão de bancada.
6. **Guia de montagem:** listar componentes, mapa coordenado da placa e passos pequenos (alimentação desconectada; trilhos e componentes conforme acessibilidade; fios; revisão final). Cada passo referencia os mesmos IDs do esquema e layout, com orientação e pinos explícitos. Ilustração não substitui tabela de conexões.
7. **Gate antes de alimentar:** revisar datasheets e montagem real com pessoa competente, continuidade/curtos e polaridades com fonte desligada, limites de fonte e sinais esperados. Não instruir alimentação se houver bloqueador ou hipótese crítica não resolvida. Se houver simulação/medições autorizadas, registrar as observações reais e diferenciar resultados previstos.
8. **Entrega:** esquema/netlist confirmada, BOM, layout e passos, relatório de conectividade e sanity, hipóteses e status de testes. Sem runtime/verificador ou placa real, entregar plano e verificação manual proporcional, nunca declarar circuito fisicamente testado.

## Aceitação
Should-trigger: converter circuito didático 5 V já confirmado em protoboard com mapa de terminais e checklist. Near-miss: explicar simbolismo de capacitor sem montagem; instalação elétrica de residência. Prova: fixture abstrata com três nets, comparação de partições esperadas e observadas; variante com jumper ausente deve acusar split, variante com jumper entre duas nets deve acusar short. Testes físicos, simulação e validação de segurança continuam distintos.

## Proveniência
Metodologia adaptada de https://github.com/boraiks/circuitplan.com (README blob f6be3e7c3e1b70760317010c08f46734ec4e1df2; core/src/verify.ts e92e731b751a1cbce520c97464bfd898894748de; core/src/checks.ts 8f99a4e12583ec208e4de717c0b0e1e162a78d56; core/src/steps.ts 2b5adf8bb66624a94c92bf922ad3fb79eaeb16fb; 2026-12-09). Sem copiar código AGPL-3.0, catálogo, assets, MCP, serviço de OCR/Claude ou pressupor simulador, instrumentos e hardware acessíveis. Conferir datasheets originais e topologia de cada placa, sem importar heurísticas específicas como regras universais.
