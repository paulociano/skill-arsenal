---
name: web-design-engineer
description: "Construir ou redesenhar interfaces web com pesquisa, direção, estrutura, interação, motion e efeitos contemporâneos, preservando marca, acessibilidade, performance e verificação em runtime."
---

# web-design-engineer

## Objetivo

Projetar, construir ou redesenhar artefatos visuais para navegador com alto acabamento, tratando pesquisa, direção, estrutura, interação, sistema visual e implementação como um único problema.

## Quando usar

- landing pages, dashboards, protótipos, interfaces, visualizações e experiências web;
- redesign de UI existente;
- HTML/CSS/JS/React com exigência visual alta;
- implementação de uma direção visual já decidida;
- websites contemporâneos com motion, scroll storytelling ou creative graphics.

## Pipeline

Escolha somente as fases necessárias:

1. **Research** — contexto, assets, sistema e referências.
2. **Direction** — design-direction quando a linguagem visual ainda não está resolvida.
3. **Contract** — design-system-extraction/governance quando decisões precisam persistir.
4. **Greybox / structure** — macroestrutura, IA visual, proporções, estados e responsividade.
5. **Build** — conteúdo e interação reais.
6. **Narrative motion** — scroll-storytelling quando scroll participa da experiência.
7. **Motion** — ui-motion-design define paradigma e tecnologia.
8. **Creative layer** — motion-asset-engineering ou creative-web-effects quando necessário.
9. **Polish** — interaction-polish depois de estrutura/conteúdo estabilizados.
10. **Runtime verification** — comportamento, acessibilidade e performance antes de concluir.

Projetos pequenos podem combinar fases. Não escolher efeito antes da estrutura e não confundir polish com redesign.

## Workflow

1. Verificar fatos atuais quando o design depende de produto, marca, SDK ou especificação instável.
2. Ler recursos fornecidos: código, screenshots, brand assets, design system e DESIGN.md/design-system.md.
3. Classificar mudança em extension, preserve ou overhaul.
4. Se direção estiver aberta, executar design-direction ou produzir Design Read equivalente.
5. Declarar visual thesis, paleta, type roles, spacing, radius/depth, layout grammar, motion stance e signature elements.
6. Para página nova/redesign estrutural, fazer greybox com regiões, eixo dominante, densidade, navegação, ritmo, responsive behavior e estados.
7. Construir a experiência completa com conteúdo real ou placeholders claramente marcados.
8. Escolher deliberadamente se a página precisa de:
   - scroll storytelling;
   - motion de interface;
   - asset animado;
   - efeito criativo/procedural;
   - nenhum deles.
9. Aplicar interaction-polish somente depois que a interface já funciona sem os efeitos.
10. Verificar no runtime em viewports/inputs/estados relevantes.
11. Fazer revisão final em brand/system fidelity, context mismatch, interface feel e final QA.
12. Remover efeitos cujo custo, competição ou dependência não justifique benefício.

## Engenharia responsiva

Tratar responsividade como parte da estrutura, não como etapa cosmética no fim.

Ordem preferencial de decisão:
1. intrinsic layout e constraints nativas de Grid/Flexbox;
2. valores fluidos limitados com `min()`, `max()` e `clamp()`;
3. container queries quando o componente deve responder ao espaço local;
4. media queries quando a decisão realmente depende do viewport, orientação, input ou preferência;
5. JavaScript somente quando o comportamento não puder ser expresso de forma confiável em CSS.

Evitar breakpoints por modelo de device, `window.innerWidth` como engine de layout, tipografia em viewport units sem limites e correções acumulativas que escondem uma estrutura frágil.

Validar não apenas mobile/tablet/desktop, mas larguras intermediárias, conteúdo extremo/localizado, zoom, reduced motion e ausência de hover quando relevantes.

Para heurísticas, exemplos, anti-patterns e matriz de runtime, consultar [responsive layout engineering](references/responsive-layout-engineering.md).

## Loop visual sobre código real

Quando a interface já existe e o ambiente permite selecionar/inspecionar elementos do runtime, preferir um loop de edição ancorado no artefato real:
1. identificar o elemento e seu owner no código;
2. capturar intenção visual em termos de layout/tokens/estado, não coordenadas frágeis;
3. produzir uma mudança pequena e revisável;
4. inspecionar diff antes de aplicar quando houver efeito material;
5. validar type/lint/build conforme o projeto;
6. verificar a consequência no render real;
7. manter checkpoint/rollback quando a ferramenta real oferecer.

Visual editor é uma interface sobre o código ou modelo canônico, não uma segunda fonte de verdade. Alterações manuais, de agente e visuais devem convergir para representação diffable/versionável quando possível.

## Design constraints versus design dogma

Fontes externas de UI frequentemente trazem listas rígidas de fontes, spacing, radius, backgrounds ou efeitos proibidos. Tratar essas listas como **estilo/opinião da fonte**, não como defaults universais.

Importar somente quando houver valor metodológico:
- um único objetivo/conversão dominante em landing pages;
- message match entre origem do tráfego e hero;
- prova próxima ao claim;
- visual hierarchy e structural variety;
- contraste e acessibilidade verificáveis;
- prototipagem de variantes quando a direção é incerta;
- preservação do design system real do produto.

Não promover para o Arsenal:
- banimentos universais de fontes ou gradientes;
- escalas fixas de spacing/radius sem vínculo com o sistema real;
- uma única receita de hero ou seção;
- motion obrigatório por estética;
- anti-patterns que sejam apenas preferência pessoal sem evidência contextual.

## Contemporary design sem checklist estético

"Moderno" é uma relação entre conteúdo, estrutura, tecnologia e cultura visual atual. Não impor:
- glassmorphism;
- gradients;
- giant typography;
- bento;
- animated borders;
- smooth scroll;
- WebGL;
- cursor customizado.

Em vez disso, procurar uma assinatura coerente e poucas decisões fortes.

## Modo unslop: tela existente com cara de IA

Quando o pedido for limpar, polir ou redesenhar uma tela existente que parece gerada por IA **sem mudar o produto**, seguir [references/unslop-redline-passes.md](references/unslop-redline-passes.md):
1. Ver a tela renderizada (código, cópia de URL ou reconstrução de screenshot).
2. Auditar sinais com localização e fazer triagem: slop pesado → processo completo; slop leve → modo polish restrito ao que a auditoria achou; sem slop → dizer isso e sugerir no máximo 2–3 refinamentos.
3. Escrever a direção em cinco linhas (produto, caráter sem adjetivos de template, mundo, momentos, assinatura) e aguardar o usuário antes de editar.
4. Aplicar os passes na ordem espaçamento → cor → ícones → copy → tipo → layout → detalhes → visuais → motion, cada um na tela inteira.
5. Rerenderizar, comparar com a auditoria e aplicar o teste do template.

Os sinais da referência são hipóteses a confirmar no contexto, e seus valores (grade de 4px, alturas de navegação, raios, pesos) são defaults apenas quando não houver design system real; o sistema e a marca do projeto prevalecem, conforme "Design constraints versus design dogma". Fonte: heydamir/unslop (CC BY 4.0, crédito a Damir Sokolovsky).

## Research-first sem burocracia

Pesquisa é obrigatória apenas quando reduz incerteza material. Para referências externas:
- preferir produtos reais, fontes oficiais e exemplos atuais;
- extrair estrutura, ritmo, type roles, cor, assets, motion e relações;
- não clonar pixels ou identidade;
- registrar provenance das decisões relevantes.

## Greybox e memória de projeto

Em projetos multi-página, pode ser útil manter documento de páginas/estados com objetivo, hierarquia, assinatura, estado, dependências e motion thesis. Deve complementar, não duplicar, DESIGN.md.

## Regras

- Contexto e assets reais vencem estética genérica.
- Código existente é fonte melhor que screenshot para reconstrução.
- Separar defeito objetivo, context mismatch e preferência estética.
- Números de UI devem ser distinguidos entre standard, spec do projeto e heurística.
- Findings precisam de evidência e correção acionável.
- HTML/semântica não deve ser substituído por Canvas/WebGL quando conteúdo precisa ser acessível, indexável ou selecionável.
- Creative effects são enhancement; a experiência base deve continuar coerente sem eles quando possível.

## Fingerprint estrutural

- escolher macroestrutura antes do tema;
- registrar 2–4 knobs como eixo, densidade, hero/conteúdo, navegação e ritmo;
- preservar copy, IA, constraints e marca antes de trocar estrutura;
- extrair relações de referências, não pixels.

## Especializações sob demanda

- design-direction;
- design-system-extraction / design-system-governance;
- landing-craft;
- scroll-storytelling;
- ui-motion-design;
- interaction-polish;
- motion-asset-engineering;
- creative-web-effects;
- shader-graphics-engineering;
- gsap-animation;
- shadcn-ui-engineering;
- ui-ux-catalog;
- runtime-ui-verification;
- web-quality-audit.

## Evidência dos findings

Antes de reportar finding de UI existente, exigir quando aplicável Contract, Runtime e Correction. Reabrir a fonte e tentar falsificar o finding.

## Ferramentas e dependências

Usar leitura/escrita, browser e terminal realmente disponíveis. Não exigir biblioteca criativa apenas porque uma referência a usa. Verificar versão, licença, custo e stack real antes de integrar.

## Referências

Metodologia de direção visual: Anthropic frontend-design. Macrostructure/fingerprint: Nutlope/hallmark. Pipeline estruturado: Firzus, mblode, dawitlabs e nolly-studio. Creative web routing refinado a partir de Motion, Lenis, r3f-scroll-rig, ecossistema pmndrs, React Bits, Animate UI e Magic UI.

Landing-page strategy e discipline de conversão foram revisadas contra [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills), preservando princípios úteis e rejeitando presets rígidos de tipografia, spacing, radius e estética universal. O catálogo [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills), [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills), [MengTo/Skills](https://github.com/MengTo/Skills) e [jakubkrehel/skills](https://github.com/jakubkrehel/skills) foi tratado como radar de capabilities e overlap, não como fonte para importar catálogos inteiros.

Loop visual↔código, seleção de elemento, diff revisável, checkpoints e validação no render refinados a partir de `onlook-dev/onlook`, `SandeepBaskaran/design-mode`, `Kalmuraee/OpenMagic`, `winchxyz/loupe` e `buildingopen/openpage`. Os produtos/runtimes permanecem referências externas e não são presumidos disponíveis.

Origem local: web-design-engineer.docx.

## Catálogo externo de componentes sob demanda

Quando a tarefa se beneficiar de referências concretas de UI para IA, componentes de aplicação, landing pages ou microinterações, consultar [referências de componentes](references/ui-component-references.md): Beautiful UI, OriginKit, coss ui e Bencho. Selecionar por problema e stack existente; registrar licença/dependências do item e validar a integração. A referência não exige instalar bibliotecas nem copiar catálogos.

## Componentes animados e efeitos

Para referências de landing pages, motion e efeitos de superfície, consultar [bibliotecas de componentes animados e efeitos](../creative-web-effects/references/animated-component-libraries.md). Reutilizar somente padrões compatíveis com a arquitetura, acessibilidade e licença do projeto.

## Resizable workspace panels

Quando dashboards, IDEs ou workspaces usarem painéis redimensionáveis:
- separar engine de resizing da camada visual/framework;
- medir o espaço real disponível em vez de assumir a largura total do container;
- suportar min/max, pixel e percentage sizes quando isso corresponder ao produto;
- folding/collapse/snap devem animar o layout real, não apenas aplicar opacity/transform decorativo;
- nesting, reordering e separator intersections precisam de regras explícitas;
- keyboard e RTL continuam requisitos de interação;
- motion deve preservar previsibilidade durante resize, não competir com o controle do usuário.

Padrão refinado a partir de letstri/motion-panels, sem exigir Motion ou React.

## Produtos e runtimes como referência

Quando o projeto exigir editor Office embutido, conhecimento documental, CRM WhatsApp, visualização geográfica ou agentes de equipe, consultar [produtos web e limites de integração](references/office-knowledge-agent-products.md). Distinguir componente, produto completo e serviço externo; escolher somente quando o requisito justificar operação, licenças e dependências.

## Projetos HTML e CSS

Para páginas estáticas, HTML único, componentes sem framework JS e efeitos CSS, consultar [referências HTML/CSS](references/html-css-component-references.md). Diferenciar snippets, tokens, frameworks, temas e dependências de build; preservar a stack existente e validar comportamento além da aparência.

## Pesquisa visual e templates

Para referências como Dribbble, Canva, galerias de sites e fluxos de apps, consultar [bibliotecas de referências de design](../design-direction/references/design-reference-libraries.md). Extrair estrutura e comportamento conforme design-direction; usar o catálogo HTML/CSS para implementação quando essa for a stack do projeto.
## Produto, superfície e QA limitado (Impeccable)

Para redesign, build ou revisão de UI com múltiplas decisões, distinguir três camadas sem criar documentos redundantes:
1. **Verdade durável do produto**: público, tarefa, proposta, restrições, conteúdo verificável e evidências. Quando fizer sentido persistir, usar PRODUCT.md ou documentação equivalente do próprio projeto; não confundir essas decisões com preferência de layout.
2. **Direção visual por superfície**: classificar a experiência como persuadir (marketing), operar (ferramentas), ler (conteúdo) ou experimentar (portfólio/galeria). Uma única aplicação pode combinar modos em superfícies distintas. DESIGN.md continua apontando para os tokens e componentes reais, não os duplicando.
3. **Verificação por tipo**: distinguir inspeção técnica automatizável (acessibilidade estática, tokens, contraste calculável, overflow observável) de crítica humana/heurística (hierarquia, ressonância, confiança). Um detector não prova qualidade global; passar no lint não implica aprovação de UX.

Quando o artefato puder rodar, usar **QA visual em passagens limitadas**: construir a solução completa, inspecionar desktop/mobile e estados relevantes em uma rodada agrupada, corrigir achados priorizados e fazer no máximo mais uma passagem de confirmação, salvo defeito crítico ainda presente. Evitar loops intermináveis de micro-polish sem ganho mensurável. Acessibilidade, testes funcionais e requisitos obrigatórios não são dispensados pelo limite de polimento.

Para revisão de interface existente, distinguir explicitamente **refinamento** (preserva identidade e comportamento atuais) de **redesign** (mantém verdade do produto e funcionalidades, substitui linguagem visual após decisão de escopo). Não alterar copy factual ou alegações de produto sem evidência/autorização.

**Gates em camadas com dispensa registrada (Hallmark v2).** Classificar cada regra de qualidade em uma camada: **Piso** (nunca dispensável: contraste, foco, movimento reduzido, fatos inventados, layout mobile quebrado, formulário que confirma sem enviar); **Reflexo** (padrões em que modelos caem por default, como eyebrow acima de todo título, label em caixa alta espaçada, uma palavra colorida no headline; dispensável só com motivo específico da página registrado no código, citando a evidência que justifica); **Acabamento** (detalhe de ofício, reportado e respondido, nunca bloqueia). Dispensa genérica, curta ou repetida entre páginas não vale; a mesma dispensa em três builds seguidos é estilo da casa e vai para o DESIGN.md. Reportar falhas de Piso e Reflexos não respondidos separadamente, para que "zero falhas de Piso" continue sendo uma afirmação verdadeira. Fonte: [Nutlope/hallmark](https://github.com/Nutlope/hallmark) v2, `references/gates.md` (2026-11-10); sem instalar sloplint, hooks ou geração de imagem via Together AI.

Metodologia incremental adaptada de [pbakaus/impeccable](https://github.com/pbakaus/impeccable), `skill/SKILL.src.md` e `PRODUCT.md`. Não requer CLI, binário, instalação automática, extensão de navegador ou hooks Impeccable. Suas proibições estéticas categóricas são opiniões e não regras universais do Arsenal.

## Gate obrigatório: Impeccable para sites e landing pages

Em **toda criação, redesign, melhoria ou auditoria de sites e landing pages**, consultar [pbakaus/impeccable](https://github.com/pbakaus/impeccable) e aplicar obrigatoriamente sua metodologia.

1. **init**: definir ou recuperar verdade do produto, público, objetivo, restrições e marca. Ler PRODUCT.md / DESIGN.md quando existirem.
2. **shape / craft**: resolver arquitetura, hierarquia, composição, conteúdo, responsividade e estados antes de decoração e motion.
3. **critique**: revisar clareza, hierarquia, legibilidade, confiança, coerência visual e experiência.
4. **audit / harden / adapt / optimize**: testar, quando houver runtime, acessibilidade, teclado, contraste, responsividade, zoom, reduced motion, erros, overflow e performance.
5. **polish**: corrigir achados prioritários, revalidar e declarar limites de verificação.

**Obrigatório é o método, não a instalação do software**: executar CLI, hooks, extensão ou detectores Impeccable apenas quando realmente disponíveis. Caso contrário, aplicar as etapas equivalentes com as ferramentas do ChatGPT. Nunca afirmar execução de testes ou comandos não realizados; não instalar executáveis implicitamente. Preservar marca, design system, fatos do produto e decisões contextuais em vez de adotar proibições estéticas genéricas.

Para páginas de conversão, aplicar também landing-craft. Mesmo em mudanças menores, percorrer o gate com profundidade proporcional ao escopo.

## Modern Web Platform: escolha orientada por compatibilidade

Para UI/CSS/JS no navegador, quando a feature ou o suporte entre browsers for relevante, consultar primeiro orientação atual e pontual da plataforma (MDN, web.dev, Chrome Developers e dados Baseline/Web Features) em vez de repetir receitas de código antigas. Fonte de metodologia: [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance), especialmente o fluxo search → retrieve → verify. Não pressupor CLI `npx` instalado ou rede disponível; usar leitura direcionada do guia hospedado quando possível.

1. Traduzir o requisito para um recurso de plataforma (p. ex. dialog, popover, container queries, view transitions, scroll-driven animation), sem misturar perguntas heterogêneas.
2. Procurar guia/compatibilidade específicos; **não inventar IDs ou regras** quando a fonte não estiver acessível.
3. Comparar solução nativa com dependência externa em semântica, acessibilidade, peso e manutenção. Preferir a solução menor que atende ao contrato.
4. Registrar browser support target do projeto; para recursos Baseline Widely available, normalmente dispensar fallback específico; para Newly available/limited, testar feature detection, progressive enhancement ou fallback real segundo o público-alvo, não uma regra universal.
5. Em React/SSR, preservar lifecycle e boundaries: DOM de cliente em efeitos/refs, IDs únicos por instância, sem remover atributo moderno apenas por tipagem defasada.
6. Verificar o comportamento no navegador efetivamente suportado e conferir regressões de teclado, foco, reduced motion, layout e performance.
7. Usar scans automáticos de padrões legados apenas para modernização ampla; validar falsos positivos manualmente e **não** interpretar uma varredura parcial como auditoria completa.

Exemplo de should-trigger: implementar popover acessível com requisitos Safari/Firefox. Near-miss: alterar SQL, pipeline CI ou apenas traduzir texto de uma página. Evidência: implementação compatível + testes/inspeção no runtime; leitura de documentação sozinha é `static_only`.


## Onboarding de produto sem confundir briefing e design (Flawless UI/UX 3.0)

Complementa o init do gate Impeccable, sem criar outro gate ou documento obrigatório.

- **Inicialização explícita:** recuperar o registro de produto autoritativo no escopo do projeto (PRODUCT.md, docs/product.md ou equivalente indicado pelo usuário). Inspecionar rotas, copy, assets e stack antes de perguntar. Se não houver registro substantivo ou ele for apenas um template vazio, confirmar com o usuário somente lacunas materiais (até três questões agrupadas por rodada, ou uma confirmação breve da leitura do produto). Respostas já fornecidas e delegações explícitas contam; não tratar silêncio como confirmação de fatos desconhecidos.
- Registrar propósito, público, tarefas prioritárias, oferta/capacidades reais, restrições, fatos de marca, fontes e decisões abertas, distinguindo observado, confirmado, delegado e hipótese. Reutilizar o documento existente; se necessário e autorizado, criar PRODUCT.md. Não duplicar registros, inventar métricas/social proof/integrações, incluir segredos ou preencher DESIGN.md como efeito colateral. Reabrir e conferir o registro após salvar. Se somente leitura, indicar persistência pendente.
- Init isolado termina com o registro do produto, sem desenhar ou construir tela. Se o init foi necessário para uma criação ampla/redesign, retomar a tarefa original com o contexto confirmado sem repetir perguntas. Para ajuste pontual ou review-only, usar o contexto existente e não bloquear o trabalho com onboarding nem editar arquivos durante revisão.
- Antes de criação/redesign amplo cuja macroestrutura esteja aberta, considerar internamente três organizações de conteúdo realmente distintas (não três paletas), escolher pela tarefa prioritária e sustentar a mesma tese nas regiões e estados restantes. Não apresentar alternativas ou reabrir escolhas aprovadas sem necessidade. Em UI de dados, conferir escopo de agregação, períodos, unidades, sinais e valores ausentes antes de alterar composição; semântica correta precede polish.

**Origem:** [smokeeaasd/flawless-ui-ux](https://github.com/smokeeaasd/flawless-ui-ux), v3.0.0, SKILL.md e references/init.md/project-context.md, 2026-12-18. Adaptado ao contexto e ferramentas disponíveis, sem CLI, hooks ou diretório .flawless-ui-ux. Should-trigger: criar produto amplo sem briefing substantivo ou inicializar contexto explicitamente. Near-miss: alterar contraste de um botão, revisar sem editar ou aplicar marca aprovada.
