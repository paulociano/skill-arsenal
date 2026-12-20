# Avaliação — wheresryan22/anatomy

- **Data:** 2026-12-20
- **Fonte:** https://github.com/wheresryan22/anatomy
- **Arquivos consultados:** `SKILL.md`, `README.md`, `SECURITY.md`, `references/craft.md`, `references/publish.md`, `scripts/publish.mjs`, estrutura de `scripts/`.
- **Licença declarada:** MIT.
- **Classificação:** **D — skill técnica**, com metodologia valiosa que pode ser absorvida por uma skill existente.
- **Decisão:** **ADAPT_EXISTING**, sem copiar/instalar runtime, adicionando partes incrementais em `skills/interactive-isometric-figure/SKILL.md`.
- **Owner existente:** `skills/interactive-isometric-figure/SKILL.md`, antes derivado de `MrBongoC/ai-iso-skill`.
- **Revisão de segurança:** **CAUTION / static_only**; não é uma aprovação do código para execução.
- **Status:** adotada na skill existente; sem instalação do kit externo.

## O que o projeto oferece realmente

Anatomy é tanto instrução para agentes quanto um kit de engenharia de ilustrações técnicas isométricas e interativas. Disponibiliza projeção, primitivas SVG, extrusão, lathe para peças curvas, roteamento de tubos/cabos, auditoria de encaixe/oclusão, animações, shader WebGL opcional, modo 3D beta, verificação por Chromium, impressos e exemplos completos. Não é uma API nativa de geração de imagens nem simples prompt de estilo.

A ideia central: o objeto físico funciona como explicação técnica. Cada medida e leitura é derivada do mesmo modelo que movimenta o objeto. O diferencial adicional está na direção de arte (mecanismo reconhecível, peças e juntas plausíveis, detalhe útil, sombreamento) e QA de geometria, linhas, shaders, temas e movimento, e não na alegação de que todo desenho deve ter dezenas de peças.

## Quando usar

Em um explicador técnico interativo, hero diagram de engenharia, instrumento/máquina isométrica com estado observável, representação didática de um algoritmo com correspondência física e ilustração interativa em HTML/SVG. Não usar para simples fluxogramas, figura plana estática ou desenho editorial que não ganhe clareza com o instrumento físico.

## Sobreposição e valor incremental

`interactive-isometric-figure` já cobre projeção em SVG, controles, estado, acessibilidade e HTML autocontido. Anatomy acrescenta:
1. modelo físico realista em vez de abstratos prismas sem mecanismo;
2. inventário de peças funcionais com conexões plausíveis;
3. modelo único para leitura, movimento e geometria;
4. oclusão, suportes, curvas, roteamento e terminais;
5. inspeção 1×/4×, contraste, tematização, estados e validação;
6. uso proporcional e opcional de shader e 3D.

Logo não justifica uma skill duplicada. O conteúdo aproveitável foi inserido diretamente na owner existente.

## Dependências e adaptação

A fonte exige Node.js >=20.10, Chrome/Chromium para checks e pressupõe fluxo de agente codificador (Claude Code/Codex e similares); React é opcional para integração web. O kit e os scripts do repositório não foram instalados, copiados ou executados. No ChatGPT, a abordagem pode ser aplicada para artefatos HTML/SVG gerados localmente onde houver suporte, e interatividade direta da resposta deve permanecer limitada aos controles realmente expostos. Evitam-se estimativas/execução em background e publicação sem aprovação explícita.

## Segurança e limites da verificação

Leitura manual de arquivos de instrução, segurança e publicação; **sem scanner**, sem auditoria integral do código e sem testes dinâmicos. Há scripts que lançam Chrome headless com `--allow-file-access-from-files` e um driver que executa JS fornecido. `publish.mjs` interage com arquivos locais, subprocessos e `git/gh`, podendo publicar código na galeria externa após aprovação. São capacidades sensíveis, mas contextualizadas. O uso recomendado é somente em páginas e diretórios confiáveis, após revisão dos arquivos executados, com publicação opt-in e sem compartilhamento de credenciais. Não foi encontrada justificativa para importação cega desses scripts.

**Veredito:** CAUTION, evidência `static_only`. Cautela se refere às superfícies de execução/publicação; o método textual isolado é apto a adaptação.

## Alteração aplicada e validação

- Skill atualizada: `skills/interactive-isometric-figure/SKILL.md`.
- Commit da melhoria: `fa0c5d63377e186f76d87bbc1dd56086e9718467`.
- Índice: preservado, pois a skill já consta e mantém o mesmo nome/escopo geral.
- A avaliação não implica que o runtime Anatomy tenha sido instalado, que algum desenho tenha sido produzido ou que os testes do kit tenham sido executados.
