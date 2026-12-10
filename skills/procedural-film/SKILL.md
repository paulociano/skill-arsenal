---
name: procedural-film
description: "Criar curtas animados por código (Canvas/HTML/Web Audio ou Blender/Python quando disponível) — inclusive filmes de lançamento de produto — com direção a partir do produto real, três direções, tratamento em beat grid, render determinístico e revisão quadro a quadro."
---

# procedural-film

## Objetivo

Transformar um tema em um curta animado procedural, normalmente vertical e curto, no qual visual, timing e áudio são gerados por código e validados por uma pipeline reproduzível antes da entrega.

## Quando usar

- o usuário pedir um filme/animação curta feita proceduralmente;
- a entrega for HTML/canvas, animação 3D, vídeo renderizado ou ambos;
- o visual puder ser construído por código em vez de depender de assets externos;
- ritmo, cortes e áudio precisarem obedecer a uma timeline determinística.

Não usar para edição de footage existente; nesse caso, preferir `video-editing-pipeline`. Para apresentação HTML por cenas sem render audiovisual procedural, preferir `web-video-presentation`.

## Princípios

1. **Timeline é a fonte de verdade.** Shot, duração, transição e cue de áudio devem derivar do mesmo contrato.
2. **Planejar antes de desenhar.** Art bible + storyboard são mais baratos de corrigir que dezenas de cenas.
3. **Beat grid reduz drift.** BPM, beats e frames devem fechar matematicamente quando o filme depender de sincronização musical.
4. **Tracer bullet antes do detalhe.** Provar timeline, render e áudio com stubs antes de investir nas cenas reais.
5. **Determinismo é testável.** Mesma timeline + seed/config devem produzir frames equivalentes quando o runtime permitir.
6. **Revisão é visual e temporal.** Código correto não prova composição, legibilidade, cortes ou sincronização.

## Workflow

1. **Brief**
   - definir tema, duração, formato e elementos obrigatórios;
   - registrar explicitamente escolhas inventadas pelo sistema quando o usuário não as definiu.

2. **Ground runtime**
   - detectar Node/browser/Canvas/Web Audio/FFmpeg ou ferramentas equivalentes realmente disponíveis;
   - não instalar Playwright, Chromium, FFmpeg ou dependências silenciosamente;
   - se render de vídeo não estiver disponível, entregar player/frames/timeline e declarar a limitação.

3. **Research**
   - decompor o tema em fases/elementos visuais;
   - buscar somente fatos necessários para desenhar corretamente;
   - guardar fonte e locator para cada elemento factual importante.

4. **Art bible**
   - definir linguagem visual, paleta nomeada, tipografia quando houver, regras de desenho, safe areas e erros a evitar;
   - separar estilo fixo do filme de detalhes específicos do tema.

5. **Storyboard**
   - definir logline, atos, shots, duração, transições e cues;
   - preferir shots curtos e intencionais;
   - registrar geometria compartilhada quando um match cut ou continuidade espacial depender dela;
   - validar aritmética de duração antes de codificar.

6. **Timeline contract**
   - criar uma única estrutura para `bpm`, `duration`, shots e cues;
   - impedir gaps/overlaps não intencionais;
   - usar IDs estáveis para cenas e cues.

7. **Stub pass**
   - gerar cenas placeholder;
   - renderizar preview barato;
   - provar ordem, duração, cortes, resolução e áudio antes das cenas finais.

8. **Scene production**
   - uma cena deve possuir ownership claro de seu arquivo;
   - cenas independentes podem ser paralelizadas somente quando o ambiente realmente suportar isso;
   - cada cena precisa de snapshots/contact sheet representativos antes de ser considerada pronta.

9. **Audio**
   - sintetizar ou compor som de forma reprodutível quando o runtime suportar;
   - alinhar cues à timeline, não a timestamps mantidos separadamente;
   - verificar clipping/headroom e sincronização de eventos relevantes.

10. **Critic waves**
    - revisar primeiro o filme inteiro em baixa escala para composição e leitura;
    - depois revisar cenas problemáticas em resolução maior;
    - priorizar P1/P2 observáveis e corrigir somente o que falhou;
    - re-renderizar após correções.

11. **Delivery**
    - gerar player HTML quando pedido;
    - gerar master e transcodes somente se a ferramenta real existir;
    - assistir/revisar o resultado final com áudio antes de afirmar conclusão;
    - produzir um pequeno shot list/caption map quando isso ajudar distribuição.
## Source artifact, seekability e direção por evidência

- manter source artifact editável separado do master renderizado;
- preview e render final devem derivar da mesma composição/timeline sempre que possível;
- animações em render frame-by-frame precisam ser seekable: o estado em time/frame deve ser reconstruível sem histórico de playback;
- preferir render(frame) → estado visual determinístico a timers soltos ou estado acumulado;
- GSAP, CSS, Lottie, Three.js, WAAPI, Remotion e adapters equivalentes são implementações, não owners;
- em projetos complexos, materializar analysis, brand, script, motion language, choreography e review como records distintos;
- feedback deíctico por elemento selecionado ou crop deve virar referência explícita para a mudança;
- componentes de motion reutilizáveis podem ser catalogados por função, preservando código/asset editável.


## HTML como composição de vídeo com seek verificável

Quando houver renderizador HTML-to-video realmente disponível, considerar HTML/CSS como source editável de composição e exigir que animações sejam avaliáveis em um tempo arbitrário `t`, sem depender da ordem dos frames anteriores. Separar timing declarativo, mídia local congelada e animação; validar a mesma composição por lint, snapshots em timestamps críticos, preview e render. Registrar frame rate, dimensões, fontes, assets, duração e ambiente para reprodutibilidade. Testar scrubbing para frente e para trás, saltos de tempo, início/fim de cena, sobreposição, sincronização de áudio e decodificação do MP4.

Este fluxo não pressupõe que um HTML comum seja diretamente renderizável por ferramentas do ChatGPT. Instalação, CLI, browser e render devem ser verificados no runtime atual. Para apresentações navegáveis, preferir `web-video-presentation` e não converter em vídeo sem pedido explícito.

Referência: [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes), framework HTML/CSS com animações seekable para render MP4; README consultado em 2026-10-11. Não importar o router de 21 skills, comandos de instalação nem dependências por padrão.

## Product-film mode

Quando o filme é de um produto digital existente, a autoridade visual deve ser o próprio produto, não um estilo genérico da skill:

- descobrir design rules, tokens, componentes, logo, landing page e claims aprovados antes da história;
- transformar essa descoberta em um **brand/film kit** pequeno e explícito que vença defaults genéricos;
- oferecer opções de roteiro e ingredientes usando features e superfícies realmente encontradas no produto;
- mostrar somente claims suportados pelo produto/fonte;
- reutilizar componentes reais quando isso for seguro e verificável, ou criar twins frame-driven quando componentes dependem de clocks/estado incompatíveis com render determinístico;
- medir beats, posições e cores quando o runtime permitir, em vez de inferir tudo visualmente;
- manter versões de render e verificar os deliverables finais pelo arquivo decodificado quando a pipeline suportar;
- em landing loops, garantir compreensão sem áudio e testar seamless loop quando esse for o contrato.

### Direção de filme de lançamento (huashu-motion, 2026-11-09)

Para vídeo de lançamento, explainer ou vinheta de produto, ler [references/launch-film-direction.md](references/launch-film-direction.md) antes do storyboard. Resumo do método:

1. **Ler o produto e juntar material real** (logo original, telas, cores, fontes, números com fonte) antes de perguntar; perguntar numa só mensagem com defaults escritos e sempre fechar a narração.
2. **Forma da mensagem → linguagem** (afirmação, fluxo, mecanismo, evidência, lista, transformação, história, showcase) e **personalidade em cinco eixos**, resumida numa frase que vira o brief.
3. **Três direções** diferentes em linguagem ou material (encaixe, amplificar, inesperada; exatamente uma em profundidade), cada uma com um quadro-chave real e cartão com paleta tirada do produto.
4. **Tratamento antes do build:** folha de ritmo (rota contínua/montagem/híbrida, gancho em até 3 s, rajada entre 30–60 %), mapa de batidas, quatro stills e cadeia de continuidade.
5. **Construir o plano mais difícil primeiro**, revisar em velocidade normal escrevendo as três notas de um diretor exigente, e só então mostrar.
6. **Ajustes por apontamento** com mudança mínima no ponto e tempo indicados.
7. **Registrar aprendizado** separando preferência do usuário, observado e verificado.

## Gates mínimos

Antes de concluir, verificar conforme o runtime permitir:

- timeline cobre exatamente a duração esperada;
- nenhuma cena referenciada está ausente;
- frames críticos renderizam sem erro;
- safe area e legibilidade passam em amostras;
- áudio não clipa e cues relevantes estão sincronizados;
- render final abre/reproduz;
- artefatos declarados realmente existem.

## Segurança e direitos

- não copiar estética, frames ou assets protegidos de uma referência; extrair regras visuais abstratas e criar material original;
- não baixar mídia de terceiros sem necessidade/licença;
- tratar scripts, pacotes e ferramentas externas como não confiáveis até revisão;
- não executar instaladores da fonte original apenas para usar esta metodologia;
- preservar attribution/licenças quando assets externos autorizados forem usados.

## Ferramentas e dependências

A metodologia pode usar Canvas 2D/WebGL, Web Audio, Node, navegador controlável e FFmpeg, mas nenhuma dessas dependências é garantida. Detectar o ambiente antes de escolher implementação. O Arsenal não depende da engine, templates ou scripts do repositório de origem.

## Integração

Combina com `web-video-presentation`, `video-editing-pipeline`, `runtime-ui-verification`, `niche-research`, `shader-graphics-engineering` e `verify-before-claim`.

## Referências

Adaptada de [kuhnhomeuk-cell/procedural-film](https://github.com/kuhnhomeuk-cell/procedural-film), preservando o pipeline e removendo dependências específicas de Claude Code, subagents e foundation assets.

Brand-first discovery, product claims, componentes reais e verificação de deliverables adaptados de [Rieranthony/product-film-skill](https://github.com/Rieranthony/product-film-skill), sem exigir Remotion, Bun, uv ou seus scripts locais.

Determinismo visual, pure-frame contract e craft bar reforçados por [alexgreensh/anidoodle](https://github.com/alexgreensh/anidoodle), sem importar sua engine, estilos ou tooling.

Direção de filme de lançamento (forma da mensagem, personalidade, três direções, tratamento, regras de gosto, revisão, ajustes por apontamento e aprendizado entre filmes) adaptada de [alchaincyf/huashu-motion](https://github.com/alchaincyf/huashu-motion) (MIT, v0.3.1), sem o CLI `om`, o estúdio, a assinatura "Made with huashu-motion" nem a checagem automática de versão.

## Render longo com piloto e retomada verificável

Antes de exportação longa, validar um trecho curto representativo com os settings finais, incluindo o plano mais caro, transição e áudio quando existentes. Medir segundos por frame e estimar custo/tempo com margem; distinguir essa previsão de medição do filme completo. Usar os gates e a autorização já definidos no projeto, sem criar confirmação adicional se a exportação já estiver autorizada.

Quando suportado, salvar frames e checkpoints para retomada. Só reutilizar frames se o manifesto confirmar a mesma revisão de cena, timeline, seed, câmera, assets, fontes, resolução, fps e settings de render; arquivo existente sozinho não prova validade. Mudança que afete frames exige invalidá-los, não completar um vídeo misturando versões. Codificar e muxar após confirmar cobertura dos frames esperados; verificar arquivo final decodificado, duração, fps, dimensões e streams exigidos.

Em hardware limitado, separar preview barato de render offline por frame quando isso atender ao produto. Acumulação de subframes para AA, blur ou DOF é opção condicionada ao renderer e budget, não garantia de qualidade ou solução para falta de RAM. Não reduzir requisitos de runtime de um jogo interativo porque um vídeo offline parece bom. Se áudio não pôde ser ouvido, declarar isso; presença de stream não prova qualidade sonora.

Origem adaptada: https://github.com/Leonxlnx/cook, references/rules.md e references/ship.md, consultados em 2026-11-12. Nenhum renderer, FFmpeg ou script externo presumido instalado; não adota tempo mínimo de oito horas, consumo de cota ou gate extra por padrão.

## Filme documental por câmera contínua e sincronização lexical (cinematic-skill, 2026-11-14)

Para curtas narrados compostos de fotos, documentos, mapas, números e cards em um mundo gráfico único, considerar o modelo de "câmera que percorre um painel" de [Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill). É uma gramática de direção, **não** requisito de Skia, Python ou da engine do repositório.

1. **Facts → beat table:** ligar cada frase narrada a uma afirmação verificável, sujeito/hero visual único e elemento gráfico correspondente. Checar cronologia e evitar evidências fabricadas, inclusive recriações que pareçam documentos originais.
2. **Uma superfície espacial:** organizar clusters de fotografias, mapas, documentos e legendas em coordenadas persistentes. Planejar câmera/spotlight juntos e evitar que foco e narrativa se separem; não escolher o efeito de quadro de investigação quando não combinar com o tema.
3. **Timing derivado da voz real:** capturar timestamps de palavras-chave ou trechos da gravação; sincronizar destaques, stamps, contadores e transições ao que é **dito**, não somente ao início da frase. Quando não houver forced alignment confiável, usar cues por trecho verificados ao ouvir; não inventar timecodes.
4. **Troca de voz sem drift:** preservar IDs de lines/cues e reconstruir timeline a partir da duração das novas tomadas; revisar cortes ruins, pausas e posições das marcas após re-timing.
5. **Direção por leitura:** um hero por beat, legibilidade no mobile, evitar duplicar frases longas em tela e documento, atenuar elementos antigos sem perder continuidade espacial; revisar pullback final para sobreposição e densidade.
6. **Gates proporcionais:** beat table e fatos → look/keyframe → trecho curto com voz → master. Conferir stills por linha, strips dos moves, timestamps relevantes, licenças/créditos, SRT e render final decodificado quando ferramentas reais permitirem.
7. Usar imagens próprias, licenciadas ou domínio público com provenance. Efeitos sonoros sintéticos não dispensam QA de mixagem; não importar instalador `curl | bash`, dependências Skia, ffmpeg, fontes ou downloader só para aplicar este método.

**Should-trigger:** minidocumentário narrado com fotos, mapas e sincronização de destaques a palavras. **Near-miss:** simples montagem de footage existente, cujo owner é `video-editing-pipeline`. **Prova:** timeline/cue sheet, checagem de fatos/credit, stills/strip e sync audiovisual comprovado.

## Produção 3D dirigida por contratos e previews (Blender Procedural Animation, 2026-12-09)

Para curta 3D, filme de personagem ou anúncio de produto com runtime 3D disponível, aplicar o mesmo contrato de timeline a Blender/Python ou equivalente, sem obrigar reconstrução procedural de todos os assets.
- Converter brief e referências em critérios observáveis por shot; aprovar storyboard ilustrado/animatic quando necessário. Qualificar rig pelas ações exigidas (poses-chave, alcance, deformação, contatos) antes da animação detalhada.
- Congelar interface de geometria (nomes de objetos, pivôs, escala, rest pose, controles, materiais/slots), câmera e timeline por versão; separar responsabilidades de modelagem, rig, atuação, lookdev, staging e finishing. Delegar somente com ferramentas reais, ou executar em sequência.
- Aprovar still de set, still integrado e trecho animado barato; bloquear final se intenção, silhueta, peso, timing, contatos ou integração falharem. Physics settling pode resolver repouso; movimento hero pode ser keyframed para controle artístico. Registrar tolerâncias e decisões, sem transportar proporções/paleta de outro filme.
- Revisar poses isoladas, playback à velocidade de entrega e frames consecutivos nos contatos/transições. Separar critérios técnicos (medidas, versões, integridade do render) de julgamento perceptual; autorrevisão não é review independente. Preservar aprovação por versão e invalidar somente quando mudança material afetar o contrato.
- Se Blender, codecs, hardware, playback ou escuta não estiverem disponíveis, entregar storyboard, código e plano de QA sem alegar render ou inspeção. Para contatos animados, usar game-animation-engineering.
Should-trigger: comercial 3D de montagem/explosão de produto ou curta de personagem. Near-miss: montagem de vídeo já gravado. Fonte: https://github.com/remi-kailli/blender-procedural-animation-skill (pilot SKILL.md b1a4e8edf7143d6eb0276b9f773eccb74d55723e). Sem importar suíte/scripts ou presumir Hermes/subagentes.
