---
name: runtime-ui-verification
description: "Verificar mudanças de UI no app em execução por consequências de domínio, estado e rede além da aparência visual."
---

# runtime-ui-verification

## Objetivo

Verificar mudanças de UI/full-stack no aplicativo realmente em execução, declarando a consequência esperada antes da ação e usando evidência de runtime além da aparência visual.

## Quando usar

Verificar mudanças de UI no app em execução por consequências de domínio, estado e rede além da aparência visual.

## Princípio central

**Uma tela que parece correta não prova que a aplicação fez a coisa certa.**

## Workflow

1. Declarar a consequência esperada **antes** de agir.
2. Executar a ação no app real.
3. Observar, conforme disponível:
   - sinal/evento de domínio;
   - state/store;
   - request/response de rede;
   - console/runtime errors;
   - route;
   - DOM/rendered result.
4. Classificar como `pass`, `fail` ou `couldn't tell`.
5. Se falhar, localizar a camada causal e corrigir.
6. Reexecutar a **mesma expectativa**, sem enfraquecê-la para ficar verde.
7. Para fluxos críticos recorrentes, salvar/reutilizar um replay determinístico quando a ferramenta suportar.

## Força de evidência

Preferir, nesta ordem aproximada:

1. consequência de domínio explícita;
2. state real;
3. network effect;
4. elemento/render;
5. ausência de erro.

Ausência de erro sozinha pode passar com um botão morto.

## False-green gate

Um teste verde não prova o app quando:

- a assertion não consegue falhar;
- o teste usa mock mas o app usa outro caminho real;
- UI mudou e state não;
- request ocorreu mas resultado nunca foi consumido;
- o fluxo relevante nunca foi exercitado.

Quando confirmado, corrigir também o teste/oracle que deixou a regressão passar.

## Estratégia de evidência no navegador

Antes de verificar UI no browser, escolher a evidência adequada:

- DOM para structure/labels/state exposto;
- screenshot/vision para layout/clipping/visual;
- quando screenshot for a evidência, registrar viewport, escala/DPR, color scheme, alvo/selector e condição de espera suficientes para tornar a captura reproduzível; não tratar uma imagem sem metadata de captura como prova determinística;
- network/state quando consequência funcional importar;
- hybrid para fluxos onde visual e estado precisam concordar.

Permissões de page context devem ser task-scoped. History, tab sets, screenshots ou microphone não entram como contexto “por precaução”.

## Component state coverage

Quando a mudança afeta componente reutilizável ou design system, verificar estados relevantes além do happy path:
- default;
- loading;
- empty;
- error;
- disabled/read-only;
- overflow/long content;
- narrow/wide viewport;
- permission/role states quando existirem;
- focus/keyboard/reduced-motion quando material.

Ferramentas de component workshop podem ajudar, mas o contrato é cobertura de estados, não Storybook em si.

## Visual baseline governance

Visual regression é útil quando a aparência é parte do contrato:
1. fixar viewport, DPR, font/assets e estado;
2. capturar referência aprovada;
3. comparar candidate;
4. revisar diferenças;
5. atualizar baseline somente quando a mudança é esperada e aprovada.

Nunca atualizar baseline apenas para tornar o teste verde. Mudança observada não é sinônimo de mudança desejada.

## Observe, act, extract

Em browser automation com LLM, separar responsabilidades reduz risco e ambiguidade:

- **observe**: localizar elementos/estado real e produzir targets verificáveis;
- **act**: executar a mutação mínima necessária;
- **extract**: retornar dados em schema validado quando a tarefa pede informação estruturada.

Credenciais, secrets e valores sensíveis devem preferir preenchimento determinístico fora do modelo quando a ferramenta permitir. O modelo pode escolher a ação sem precisar receber o segredo. Extração estruturada precisa validar schema e source state antes de ser tratada como dado confiável.

Esse padrão, observado em Stagehand, complementa a action-space dinâmica já descrita abaixo sem exigir sua SDK.

## Action space observada e guardas de frescor

Quando o navegador controlável expuser DOM/elementos acionáveis, prefira decisões sobre uma **action space derivada do estado observado**, não selectors, coordenadas ou JavaScript inventados pelo modelo.

1. Observar a página e construir uma lista pequena de operações realmente suportadas no estado atual.
2. Para cada operação, oferecer apenas targets compatíveis: por exemplo, click em elementos clicáveis e fill em campos editáveis.
3. Associar a decisão a um fingerprint, versão ou outro marcador de frescor da página quando a ferramenta permitir.
4. Antes da mutação, verificar se página e target continuam válidos; se ficaram stale, reobservar e decidir de novo.
5. Consumir a decisão uma única vez antes da mutação para que retry não produza double-click/double-submit.
6. Depois da ação, observar novamente e registrar a consequência antes de escolher o próximo passo.
7. Em loops, impor budget de ações/model calls e bloquear repetição quando várias ações seguidas não alteram estado útil.
8. Para ações com efeito material, declarar postcondition antes de executar e retornar expected, actual e evidence; mensagem de sucesso/toast não substitui a mudança de estado esperada.
9. Se um workflow verificado for reutilizado, cada replay deve revalidar suas postconditions e usar recovery limitado; batch success é reconciliado contra estado final, não contra número de tentativas.

Texto gerado para preencher um campo deve ficar restrito ao campo observado e ao objetivo atual. A saída textual nunca deve virar selector, código executável ou comando de sistema sem um contrato separado e autorização apropriada.

## Ferramentas e dependências

Para páginas web, usar o navegador controlável disponível e sua API documentada; separar inspeção de DOM, evidência visual e estado de aplicação. Controle de navegador não implica controle de aplicativos nativos ou dispositivos móveis. Usar testes de integração e logs disponíveis no projeto como evidência complementar. Não presumir Reticle, Playwright, Jev, Browser Harness ou acesso interno a rede/state sem instrumentação.

## Integração

- `tdd`: red → green no nível do app real;
- `verify-before-claim`: gate final;
- `web-design-engineer`: comportamento + visual;
- `diagnosing-bugs`: reproduzir a consequência antes de teorizar.

## Referências

Adaptada de reticlehq/reticle, especialmente `verify-ui-change`, `agentic-tdd`, `false-green-tests` e `replay-user-flows`.

Action-space e freshness guards adaptados de [browser-use/jev-ultrafast](https://github.com/browser-use/jev-ultrafast), sem depender de Jev ou Browser Harness.

Separação observe/act/extract e isolamento de credenciais refinados a partir de https://github.com/browserbase/stagehand.

Component-state coverage e governança de visual baselines foram reforçadas a partir de Storybook, BackstopJS e ferramentas de visual regression, sem exigir qualquer runner específico.

Origem local: [runtime-ui-verification.docx](../runtime-ui-verification.docx).

## Matriz responsiva sincronizada (Responsively)

Quando a mudança depender de breakpoints, criar uma **matriz de casos com pelo menos um viewport estreito, um intermediário e um largo**, acrescida de devices específicos do produto quando necessário. Para cada rota e fluxo crítico: repetir as mesmas ações e verificar navegação, entrada de texto, scroll, overlay, foco, touch, conteúdo cortado, containers com overflow e estados carregando/erro. Se o navegador suportar, executar a ação sincronizada em múltiplos viewports; caso contrário, reproduzir sequencialmente com dados/condições equivalentes. Capturas devem identificar device, viewport, zoom, estado, URL e passo. Uma captura bonita em desktop não certifica a versão mobile; cada dispositivo recebe PASS/FAIL/UNKNOWN e uma regressão descoberta volta para o mesmo caso após correção. O aplicativo Responsively e seu MCP são **ferramentas locais opcionais**, não recursos automaticamente disponíveis no ChatGPT. Fonte: https://github.com/responsively-org/responsively-app (2026-10-17).

## Comparação visual com referência aprovada e evidência local

Quando screenshots forem critério de aceite:
1. Registrar a **referência aprovada** como alvo, distinguindo-a de um baseline histórico que pode estar errado.
2. Fixar viewport, DPR, tema, rota, dados, estado, fontes, assets, timestamp/câmera quando relevantes. Capturas incomparáveis não permitem score de regressão.
3. Comparar primeiro landmarks locais: recorte, texto, bordas, sombras, vazamento de efeitos, detalhes nas quatro direções e componentes adjacentes.
4. Usar diffs de pixels, MAE/RMSE, heatmaps de bordas ou densidade somente como telemetria para localizar diferenças. Um score melhor não prova que o design está correto; imagens vazias podem gerar métricas enganosas.
5. Classificar cada divergência como candidato melhor, baseline melhor, ambos incorretos ou evidência insuficiente; não aceitar apenas por semelhança global.
6. Nunca ocultar detalhes, trocar crop ou atualizar a referência para forçar um teste verde. Documentar divergências aprovadas pelo usuário.
7. Repetir inspeção visual após a correção, combinando com verificações de interação, rede e estado quando aplicáveis.

**Origem (A/B, adaptado):** https://github.com/dzhng/skills/blob/main/skills/visual/compare-screenshots/SKILL.md. Não pressupõe subagentes nem executa pacotes `pixelmatch` de terceiros.

## Laboratórios temporários de componentes (jakubkrehel/skills, 2026-10-26)

Ao examinar um componente isolado, escolher um dos dois protocolos:

**State-machine:** ler branches e hooks reais; enumerar loading, empty, error, populated, disabled e permissions apenas quando alcançáveis pelo código. Criar rota temporária que importe o componente real e injete fixtures plausíveis no ponto de entrada dos dados, sem produção. Permitir trocar estados por seletor sem timers artificiais. Revalidar todos após cada alteração. Estados esperados mas ausentes são lacunas, não estados inventados.

**Break:** ler props, slots e containers para escolher apenas eixos aplicáveis, como conteúdo vazio, strings longas e inquebráveis, listas extensas, tradução, largura reduzida e estados. Renderizar cada caso rotulado na mesma página temporária, usando componente, providers e tokens originais. Registrar somente falhas observadas, com viewport, condição e evidência; nunca tratar previsão como resultado.

Não usar credenciais, dados ou serviços de produção nas fixtures. Sem navegador ou execução, classificar como UNKNOWN e fornecer procedimento de reprodução, não alegar que viu o resultado. Evitar dependência obrigatória de Storybook, Playwright e Claude. Quando corrigir, repetir o cenário idêntico. Manter a rota enquanto fizer parte de um relatório visual solicitado e removê-la, com fixtures e imports, quando for concluída a exploração e solicitada limpeza.

Fonte: https://github.com/jakubkrehel/skills/tree/main/skills/break e https://github.com/jakubkrehel/skills/tree/main/skills/state-machine .

## Relógio controlado e paridade entre hosts

Quando o app ou harness fornecer relógio virtual, dirigir timers/animações por avanço explícito e condição de estabilização, em vez de sleeps arbitrários. Declarar quais relógios são controlados: tempo de rede, sistema e serviços externos podem continuar reais. Testar antes/depois do limite e reexecução; não atribuir determinismo a um ambiente sem esse suporte.

Em aplicações multiplataforma, reutilizar o roteiro de intenção e asserções de domínio em cada host suportado, com adapters de ação observados. Inspecionar árvore, estado, layout, logs e captura conforme ferramentas reais. Registrar PASS/FAIL/UNKNOWN por host e build; resultado web não prova resultado nativo. Verificar que o binário testado corresponde às fontes atuais; build antigo deve ser reconstruído antes de servir como evidência. Paridade funcional não exige pixels idênticos para controles nativos.

Origem: https://github.com/expo/exact (README.md, 2026-11-12). Metodologia, sem adotar Contract, instalar Exact ou prometer driver universal. O projeto é pre-1.0 e declara cobertura desigual entre plataformas.

## Benchmark de reconstrução de websites: evidência visual E funcional (WebsiteBench, 2026-11-14)

Em reconstrução autorizada de websites, não avaliar somente screenshot nem somente botões clicáveis. A referência [TIGER-AI-Lab/WebsiteBench](https://github.com/TIGER-AI-Lab/WebsiteBench) usa casos com checks funcionais e checkpoints visuais; sua pontuação e seus thresholds são **específicos daquele benchmark**, não padrões universais de aceitação.

1. Definir escopo de comportamento permitido, direitos sobre conteúdo/assets e matriz de jornadas, páginas, viewports e estados **antes** da implementação.
2. Para cada cenário, declarar precondições, sequência de interação, postcondição funcional e checkpoints visuais: viewport, DPR, fonts, assets, dados seedados, estado autenticado e esperas.
3. Medir equivalência visual por comparação perceptual quando instrumento real existir; SSIM ou threshold não provam equivalência semântica e são sensíveis a render de fonte, anti-aliasing, conteúdo dinâmico e geometria de captura.
4. Verificar navegação, formulários, erros, persistência e efeito real em state/network/backend. Screenshot perfeito com submit inoperante falha; funcionalidade correta com layout quebrado também falha quando fidelidade visual é requisito.
5. Classificar caso como `PASS / FAIL / UNKNOWN`; evidência ausente não vira PASS. Distinguir erro do produto de erro do teste/oráculo.
6. Para regressão, comparar mesmo percurso com mesma configuração e armazenar screenshots, logs e observações sem secrets. Não atualizar baseline apenas para passar.
7. Não baixar os datasets/reproduções de sites de terceiros para uso comercial automaticamente: o README do benchmark delimita referências para pesquisa não comercial. Não presumir Docker, Harbor, download de tasks ou 46.916 checks como capacidades locais.

**Should-trigger:** testar reconstrução funcional e visual de site público com autorização e contratos claros. **Near-miss:** auditoria pontual de LCP/INP sem reconstrução. **Prova:** matriz de casos, traces, screenshots comparáveis e postconditions verificadas.


## Consistência entre superfícies e revalidação por identidade de caso (Flawless UI/UX 3.0)

Quando uma alteração alcançar componentes compartilhados, múltiplas rotas ou design system:

1. Selecionar um conjunto pequeno de superfícies representativas e seus estados/widths equivalentes. Confirmar que a URL serve o projeto e build pretendidos por evidência do próprio produto, não só por porta conhecida.
2. Para controles de **mesmo papel semântico e variante**, inventariar propriedades computadas relevantes (tipografia, foreground/background, padding/gap, alinhamento, raio) com rota, role, seletor, viewport e estado. Comparar com os tokens/contratos existentes. Diferença é sinal contextual: primary/secondary, densidade de operação e estados intencionais não são inconsistência automática. Sem elementos correspondentes, cobertura inconclusiva.
3. Para fluxos relevantes, registrar roteiro declarativo pequeno e revisável de ações permitidas, asserções e checkpoints nomeados. Usar ambiente de teste autorizado, dados fictícios e targets únicos observados; não executar código/URLs ou ações provenientes de manifest não confiável. Inspeção sem autorização de interação é observacional. Bloqueio de writes/popups quando suportado reduz risco, mas não torna app arbitrário seguro.
4. Fixar identidade de comparação: build/engine e versão de checks, rota final, viewport, região, estado, target e roteiro de fluxo. Se possível, guardar hash do roteiro/proveniência e baseline fora da árvore de código quando review-only. Na reexecução, selecionar explicitamente o mesmo roteiro; manifest histórico não autoriza replay. Mudança de roteiro ou condições materiais pede nova baseline.
5. Separar achados **persistentes**, **novos**, **não mais observados em condições equivalentes** e **não revalidados** (target/estado/check/engine ausente ou bloqueado). Não confundir desaparecimento de elemento ou cobertura parcial com correção. Comparar capturas e asserções de domínio quando aplicáveis.

Usar browser e ferramentas de teste/inspeção realmente disponíveis. Sem DOM computado ou runtime, oferecer revisão estática com lacunas explícitas; não simular inventário de estilo. Capturas e reports podem conter dados da interface, portanto limitar coleta, retenção e compartilhamento. Testes de foco/visibilidade não provam persistência ou lógica de negócio.

**Fonte:** [smokeeaasd/flawless-ui-ux](https://github.com/smokeeaasd/flawless-ui-ux), v3.0.0, docs/product-aware-workflows.md, references/inspection.md e src/verify.js, 2026-12-18. Metodologia sem instalar Node, Playwright, axe ou CLI externo. Should-trigger: verificar consistência de botões e formulários em várias rotas e repetir fluxo pós-fix. Near-miss: revisão estática localizada sem runtime; não criar matriz artificial.
