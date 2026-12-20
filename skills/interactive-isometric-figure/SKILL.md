---
name: interactive-isometric-figure
description: "Criar ilustrações técnicas isométricas interativas em HTML/SVG com mecanismos físicos explicativos, controles funcionais, geometria coerente, estado observável e verificação visual."
---

# Interactive Isometric Figure

## Origem e escopo
Metodologias adaptadas de:
- https://github.com/MrBongoC/ai-iso-skill (MIT): projeção, controles e HTML autocontido.
- https://github.com/wheresryan22/anatomy (MIT, consulta em 2026-12-20): objeto físico como explicação, craft de peças, modelo único, movimento, profundidade e auditoria.

Não copiar instaladores, scripts ou ferramentas de Claude Code. O kit de Anatomy é uma implementação **opcional**, a ser utilizada somente em runtime Node/Chromium de confiança quando o usuário pedir código ou artefatos com esse grau de detalhe. Não tratar instruções originais de publicação ou estimativa de horas como autorização.

## Quando usar
Para figuras técnicas isométricas em artigos, produtos, apresentações e páginas web; explicadores interativos; mecanismos, máquinas, instrumentos ou modelos abstratos que ganhem clareza com analogia física. Se o objetivo pedir uma imagem estática simples ou fluxograma, não exigir máquina complexa. Para jogos completos, usar uma skill de desenvolvimento de jogos.

## Contrato antes da geometria
1. Definir a ideia técnica, o público e o fenômeno verificável.
2. Identificar valores, unidades, limites e comportamento reais, separando fatos de simplificações didáticas.
3. Escolher um objeto físico reconhecível cujo funcionamento expresse diretamente o conceito. Descrever em uma frase o que muda e o que a mudança significa.
4. Identificar controles, estado, leitura/resultados, suporte a teclado, foco, toque e reduced motion.
5. Escolher escala pelo objetivo: figura simples (poucos volumes), explicador detalhado (mecanismo com partes reais), hero (conjunto de mecanismos). **Não exigir contagens arbitrárias de peças**; detalhe funcional prevalece sobre decoração.

## Workflow
1. **Inventário estrutural:** decompor base, suportes, mecanismo, controles, articulações, conexões e pontos de leitura. Cada peça existe por uma função e se apoia/encaixa de modo plausível.
2. **Modelo único:** implementar uma função determinística que transforme parâmetros em estado. Usar esse mesmo estado para a animação, geometria, texto, unidades e leitura; evitar números discordantes.
3. **Projeção em mundo 3D:** coordenadas x/y no piso, z vertical; usar projeção isométrica calibrada, `viewBox` calculado e câmera que exponha o mecanismo. Criar faces por projeção de primitivas, não por polígonos arbitrários desconexos.
4. **Acabamento com propósito:** volume, quatro tons coerentes por orientação de face, bordas, juntas, parafusos, escalas e conexões apenas quando apoiam a explicação. No enquadramento pequeno o objeto deve ser legível; no zoom, conexões devem ser plausíveis.
5. **Oclusão correta:** renderizar de trás para frente, dividir geometrias envolventes em frente/trás e ordenar itens móveis por profundidade quando necessário. Tubos e cabos chegam a terminais reais e não atravessam peças.
6. **Layout explicativo:** card com título, indicação de controle e leitura do estado; legenda/caption fora da máquina quando rótulos encobrirem a geometria. Paleta contida e destaque focado no fenômeno relevante.
7. **Movimento consistente:** transições suaves dirigidas pelo modelo, sem saltos; teclado e ponteiro utilizam a mesma função de ação. Pausar quando fora de vista, respeitar `prefers-reduced-motion` e preservar estado estático útil.
8. **Tecnologia proporcional:** primeiro SVG/HTML/CSS/JS sem dependências, se suficiente. React/Next quando já fizer parte do projeto. WebGL apenas para fenômenos que demandam shader (fogo, água, luz etc.) e somente com fallback estático; 3D animado só quando a rotação ou movimento em profundidade explicar algo essencial.
9. **Verificação:** testar clique, teclado, foco, saída do modelo, 390 px, recortes, sobreposição, oclusão em todos os estados, tema claro/escuro e pausas. Inspecionar a 1× e em zoom de 4× as juntas, extremidades, sombreamento curvo e eventuais cortes de textura. Quando houver runtime confiável e scripts auditados, executar checks geométricos e de linha com ferramentas apropriadas; sem runtime, declarar limites e não afirmar auditoria executada.

## Anti-padrões relevantes
- Empilhar caixas rotuladas como pseudo-máquina sem relação com uma operação física.
- Criar detalhes ornamentais que não formam um mecanismo ou ficam suspensos.
- Rótulos demais dentro do desenho; linhas, cabos e texturas que acabam no ar.
- Interpenetração de peças, profundidade arbitrária e animação que não corresponde aos números.
- Usar efeitos WebGL para mascarar problemas de geometria; remover fallback ou acessibilidade.
- Exigir figuras complexas quando uma visualização simples comunica melhor.

## Portabilidade, segurança e publicação
- No ChatGPT, pode-se gerar SVG/HTML como arquivo quando o ambiente disponibilizar escrita e validação local. Controles da própria resposta devem usar as capacidades de UI disponíveis, não presumir browser JS arbitrário.
- Escapar texto externo antes de inseri-lo em SVG/HTML; não usar scripts externos, APIs privadas ou acesso de rede não solicitado.
- O kit original de Anatomy exige Node.js >=20.10 e Chromium para seus testes completos; instalar/copiar apenas quando explicitamente apropriado e após inspeção da versão concreta. Não presumir que o kit está instalado.
- Os scripts originais de browser usam Chrome headless com `--allow-file-access-from-files` e podem executar JavaScript fornecido ao driver: **somente páginas próprias e confiáveis**. Não executar scripts de origem não revisada apenas para avaliar.
- A publicação na galeria externa é um efeito externo separado: exigir pedido explícito e aprovação do conteúdo/destino; nunca publicar automaticamente.
- Conservar atribuição às fontes MIT ao reutilizar código e verificar avisos de licença dos arquivos efetivamente copiados.

## Critérios de aceite
- Usuário reconhece o objeto e entende o fenômeno sem depender de um parágrafo longo.
- Interação altera o modelo e a leitura de forma coerente, inclusive com teclado.
- Projeção, contato e oclusão permanecem plausíveis em estados e viewports relevantes.
- Performance, fallback de movimento e limites dos testes são documentados.

## Referências progressivas
Abrir apenas quando a entrega realmente pedir tal recurso:
- Anatomy `references/craft.md`: detalhes, quatro tons, conexões, tubos e anti-padrões.
- Anatomy `references/motion.md`: animações, estado, acessibilidade.
- Anatomy `references/verify.md`: capturas, checks e revisão de desenhos.
- Anatomy `references/webgl.md`, `references/3d.md`, `references/print.md`: apenas para shaders, rotação 3D e exportação imprimível, respectivamente.
