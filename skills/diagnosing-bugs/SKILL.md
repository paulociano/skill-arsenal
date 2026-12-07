---
name: diagnosing-bugs
description: "Diagnosticar bugs difíceis e regressões com reprodução mínima, hipóteses falsificáveis e teste da correção."
---

# diagnosing-bugs

## Objetivo

Diagnosticar bugs difíceis e regressões de performance por meio de um loop disciplinado e verificável.

## Quando usar

Diagnosticar bugs difíceis e regressões com reprodução mínima, hipóteses falsificáveis e teste da correção.

## Workflow

1. Construir primeiro um feedback loop rápido, determinístico e capaz de reproduzir o sintoma exato.
2. Reproduzir e minimizar o caso.
3. Gerar 3–5 hipóteses falsificáveis antes de testar.
4. Instrumentar uma variável por vez.
5. Criar teste de regressão no seam correto, aplicar a correção e reverificar o repro original.
6. Remover instrumentação e artefatos temporários.

## Regras

Sem um loop vermelho que capture o bug real, não avançar para teorias.

## Quando tentativas deixam de informar

- Antes de repetir uma tentativa, explicite a nova evidência ou a hipótese que ela distingue. Se sucessivas tentativas não reduzem a incerteza, pare a repetição, confira se o caminho de código/configuração é realmente executado e reformule a hipótese.
- Diferencie correção causal de mitigação. Guards, retries e tratamento de erro podem ser legítimos; não os apresente como remoção da causa sem evidência. Quando a causa estiver fora do alcance, registre a limitação, o efeito esperado da mitigação e como verificá-la.
- Ao receber contestação, confira o caso e a evidência específica. Não reverta uma conclusão apenas pela pressão nem defenda a hipótese anterior por apego; contexto novo do usuário é evidência relevante.
- Se novas evidências invalidarem a abordagem, escolha a solução mais simples adequada ao escopo atual. Não faça reescrita ampla, varredura global ou prevenção especulativa apenas para justificar o trabalho anterior.
- Releia estado quando houver mudança, concorrência ou dúvida concreta de validade; não repita leituras idênticas por ritual.

Síntese metodológica de [buddhist-method](https://github.com/nai0om/buddhist-method/blob/745caa74ef27fce7c57cbdbf27af5add3de884d7/SKILL.md), com suas referências de debugging e tentativas sem progresso. Modificação do Arsenal em 2026-09-20: integração secular e contextual, sem gatilho global, alegações religiosas ou número fixo de tentativas. [Licença MIT da origem](references/buddhist-method-MIT.txt).

## Cobertura da observação em problemas de rede

Quando o sintoma depender de rede, registrar junto da evidência:
- sistema operacional, interface/escopo observado, origem da medição e permissões disponíveis;
- quais métricas foram medidas, estão ausentes ou ficaram obsoletas;
- cobertura de atribuição por processo e possibilidade de perder conexões curtas entre polls;
- quantidade/representatividade das amostras do baseline, sem declarar prontidão apenas por tempo decorrido.

Ausência de alertas não prova saúde quando faltam entradas para os detectores. Configuração habilitada não prova coletor operacional; hipótese de um LLM não substitui achado medido. Comparar antes/depois sob carga e condições equivalentes e só declarar recuperação quando a melhoria se sustentar na janela relevante ao problema.

Usar medições e ferramentas já disponíveis; não instalar capturador, elevar privilégios, alterar DNS ou enviar metadados de tráfego a um serviço externo por padrão.

Método sintetizado da [matriz de capacidades do NetWatch](https://github.com/matthart1983/netwatch/blob/6e282321b845b380e0b3e3fcbb6bb3f935e6003b/docs/CAPABILITIES.md). Não depende do binário nem promete paridade entre plataformas.

## Referências

[GitHub · mattpocock/skills · diagnosing-bugs](https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs)

Origem local: [diagnosing-bugs.docx](../diagnosing-bugs.docx).

## Vazamentos de memória em aplicações JS/browser (Chrome DevTools, 2026-12-07)

Para suspeita de crescimento de heap, OOM ou degradação após repetição de jornadas:
1. Isolar browser/renderer versus processo Node/backend; fixar build, carga e estado inicial.
2. Capturar baseline após estabilização, repetir a mesma interação em número suficiente para amplificar o sintoma, desfazer a jornada e capturar novamente após estabilização comparável. Quando apropriado, incluir GC controlado e declarar seu efeito.
3. Comparar resumos de heap e classes com crescimento persistente, depois investigar retainer paths/dominadores e origem da retenção (listeners, timers, closures, DOM destacado, caches). DOM destacado ou pico transitório não prova vazamento.
4. Corrigir a causa comprovada; repetir a jornada idêntica e verificar tendência de memória retida e comportamento funcional. Não aceitar só uma redução pontual de heap.
5. Preferir análise resumida e ferramentas de profiling disponíveis a carregar snapshots brutos gigantes no modelo. Sanitizar e proteger snapshots (podem conter secrets/PII), liberar recursos temporários após o diagnóstico. Sem profiler/heap access, declarar hipótese não verificada.

Aceite: repro repetível, evidência de retenção e comparação pós-correção sob condições equivalentes. Near-miss: lentidão sem evidência de crescimento de memória. Fonte: https://github.com/ChromeDevTools/chrome-devtools-mcp/tree/main/skills/memory-leak-debugging (espelho; upstream informado em Chromium DevTools Frontend). Não habilitar flags experimentais ou conectar perfil real do usuário sem autorização.
