---
name: design-system-governance
description: "Criar ou evoluir design systems rastreando princípios, decisões, tokens, contratos de componentes, implementação e um contrato DESIGN.md quando útil."
---

# design-system-governance

## Objetivo

Criar e manter um sistema de design rastreável, em que princípios geram decisões, decisões geram tokens e contratos, a implementação pode ser auditada contra essa cadeia e a documentação não compete com o runtime.

## Workflow

1. Contexto: produto, público, stack, componentes, assets e documentação existente.
2. Filosofia: 3 a 7 princípios com trade-offs explícitos.
3. Decision table com ids estáveis.
4. Tokens derivados das decisões.
5. Component contracts com anatomia, estados, acessibilidade e slots.
6. Layout grammar.
7. Build usando o sistema como autoridade.
8. Audit da implementação.
9. Change governance: mudar contrato antes de propagar implementação quando a mudança for deliberada.
10. Manter DESIGN.md/design-system.md sincronizado quando esse artefato for usado pelo projeto.

## Brand model e distribuição

Quando o design system nasce de uma identidade de marca, separar:

1. **brand model** — decisões canônicas da identidade e referências para assets aprovados;
2. **design tokens** — tradução para papéis semânticos de produto;
3. **packages/implementação** — CSS, JS, mobile ou outros formatos derivados;
4. **docs/guidelines** — explicação humana e navegação.

Não fazer o manual competir com tokens nem obrigar o brand model a conhecer detalhes de todos os frameworks consumidores. Quando múltiplas plataformas consomem a marca, preferir uma fonte estruturada e gerar/adaptar outputs por plataforma.

Quando licenças diferirem, separar código/tokens de brand assets proprietários ou não deriváveis; provenance e direitos fazem parte da governança.

## Contrato vivo de design

Quando um repositório se beneficia de documentação persistente para humanos e agentes, manter um DESIGN.md enxuto que aponte para as fontes reais em vez de duplicá-las.

O contrato deve registrar:
- princípios e visual thesis;
- token/component owners;
- layout grammar e breakpoints relevantes;
- motion stance;
- acessibilidade esperada;
- exceções deliberadas;
- caminhos para theme, tokens, components e assets;
- decisões propostas ainda não implementadas claramente marcadas.

### Regras de autoridade

- implementação e fontes canônicas de token são a verdade operacional;
- DESIGN.md é contrato de navegação e decisão, não uma cópia manual de todos os valores;
- drift deve ser reportado e resolvido explicitamente;
- redesign não pode ser "corrigido" apenas editando o documento;
- quando uma decisão muda, atualizar contrato e implementação no mesmo escopo sempre que possível.

## Contratos executáveis e diagnósticos

Quando o stack permitir lint/static enforcement, transformar apenas partes objetivas do design system em contratos:
- propriedades que consumidores podem alterar;
- propriedades que pertencem ao componente;
- tokens e escalas válidas;
- arbitrary values proibidos quando o projeto realmente adota essa regra;
- variants e states que devem ser usados em vez de restyle local.

Um erro deve ensinar o caminho correto: variant, token, parent layout ou owner do componente. Não transformar preferência estética subjetiva em lint rígido.

## Subsistema de ícones

Para famílias de ícones mantidas pelo produto:
- manter um source canônico por ícone;
- gerar derivados a partir dele;
- nunca editar artefatos gerados manualmente;
- definir grid, stroke, joins, optical balance, forms e naming em uma spec;
- buscar ícone existente ou neighbor antes de criar outro;
- validar a fonte e comparar visualmente com vizinhos;
- preservar licença e proveniência.

## Princípios

- decisão visual importante deve ser rastreável a uma razão;
- token sem decisão por trás é suspeito;
- não inventar componente quando já existe contrato equivalente;
- schema green não prova acessibilidade, factualidade, licença ou qualidade visual;
- autorização do design system continua pertencendo ao usuário/proprietário.

## Modelo de design

Ao materializar um design system de referência:
1. distinguir primitives de semantic tokens;
2. manter um design model como fonte única;
3. fazer component contracts apontarem para tokens e princípios;
4. justificar derived components;
5. validar contraste, token references e previews;
6. não afirmar que um fallback pertence à marca original sem evidência.

Quando o sistema também gera CSS/utilities:
- tratar o editor visual como uma interface sobre o modelo, não como a autoridade final;
- garantir export/import portátil e legível quando possível;
- manter escalas fluidas derivadas de poucas restrições explícitas, em vez de dezenas de valores soltos;
- preservar compatibilidade entre tokens semânticos, selectors/component contracts e CSS produzido;
- considerar reduced motion, touch e themes como parte do contrato de saída, não preferências escondidas no editor.


1. distinguir primitives de semantic tokens;
2. manter um design model como fonte única;
3. fazer component contracts apontarem para tokens e princípios;
4. justificar derived components;
5. validar contraste, token references e previews;
6. não afirmar que um fallback pertence à marca original sem evidência.

## Ferramentas e dependências

Não exigir oh-my-design, shadcn lint, Regen Icons ou formato compilado específico. Preservar decisões e rastreabilidade.

## Referências

Adaptada de kwakseongjae/oh-my-design, contratos agent-first inspirados em shadcn-ui/lint, governança de derivados inspirada em kazdenc/regen-icons e living design contracts inspirados em nolly-studio/agent-skills e AgentsORG/DESIGN. Portabilidade de projeto, geração visual de tokens e escalas fluidas refinadas a partir de CoreBunch/Core-Framework.

Brand-model distribution e separação entre tokens, packages, docs e assets refinadas a partir de Better-Conversations/bc-brand, OpenAEC-Foundation/OpenAEC-style-book e Aioverse-HQ/Brand-System-Aiotize-Inc.

Origem local: design-system-governance.docx.

## Reconciliação de tokens entre design e código
Se houver tokens.json, export de Figma, Tailwind, CSS custom properties, TypeScript theme ou SCSS concorrendo como fonte, identificar primeiro o owner canônico. Montar mapa token -> definições derivadas -> usos, classificar: cópias defasadas, hardcodes onde há token equivalente, tokens órfãos e padrões repetidos ainda sem token. Não sincronizar as duas direções automaticamente. Resolver na origem, regenerar derivados e verificar mudanças de valores semânticos; similaridade visual de cor não equivale a identidade e exige revisão. Propor guard lint/CI somente quando executável no projeto, com teste que diferencie exceções intencionais. Nunca excluir tokens órfãos por inferência.

Proveniência incremental: oneWave-AI/claude-skills/design-tokens-sync, avaliação 2026-10-10.

## Drift gate reproduzível de tokens

Para produtos com sistema de design versionado: (1) fixe baseline de tokens aprovado e origem; (2) compare versão candidata em rota, tema, viewport e estado equivalentes; (3) classifique diffs como mudança aprovada, exceção local, violação de token, drift de documentação ou medição inconclusiva; (4) estabeleça limite explícito de valores fora dos tokens apenas se houver regra objetiva; (5) em CI, gere relatório com token observado, owner, superfície e recomendação. **Não aprovar novo baseline só para passar no gate**, nem bloquear redesign deliberado por alteração de valor esperada. O site de marketing e o app compartilham valores identitários e escala, mas podem usar densidade, tipo, motion e tamanho distintos por tarefa; diferença de superfície não é drift por si só. Ferramenta opcional: Dembrandt CLI/Action, somente se instalada, autorizada e validada. Fontes: https://github.com/dembrandt/dembrandt e https://github.com/dembrandt/dembrandt-skills (2026-10-17).

## Design systems agent-ready: Astryx (2026-11-21)

Ao selecionar uma biblioteca UI para projeto React 19+, considerar Astryx opcionalmente, sem substituir decisões de marca e tokens. Validar: componentes reais necessários, contratos e composição, theming com CSS variables, acessibilidade em estados reais, manutenção beta, licença MIT, compatibilidade, custos e bundle. Preservar DESIGN.md como ponte para owners de tokens e componentes, sem transformá-lo em segunda autoridade. CLI, init, swizzle, componentes, themes e AGENTS.md gerado são ferramentas do pacote instalado, **não capacidades nativas do ChatGPT**; não instalar, executar init ou ejetar componentes para avaliar. Pin de versão e diff das configurações antes de executar. Should-trigger: app React escolhendo design system reutilizável. Near-miss: site estático sem React. Fonte: https://github.com/meta/astryx (README e packages/cli/README.md, 2026-11-21).

## Lint de composição e interação baseado no contrato (Systomic, 2026-12-09)

Quando houver design system com componentes reais, estender enforcement além de tokens para anatomia e composição: slots/partes obrigatórias, parents válidos, ícones/props permitidos, overrides, estados de overlay e foco visível. Derivar regras de fonte canônica versionada (component contract/config/anotações), não de preferência do linter. Distinguir erros objetivos que podem bloquear CI de sugestões de motion, geometria, loading e polish que geram warning; não adotar números de duração/tamanho universais nem proibir foco de teclado. Cobrir JSX/CSS conforme stack; validar fixtures positivas/negativas, exceções locais justificadas, false positives e impacto de autofix; nunca alterar comportamento/semântica silenciosamente. Rodar lint incremental e inspecionar UI real (teclado, touch, estados, responsive, reduced motion); lint green não prova acessibilidade ou bom design. Implementar com ferramentas já instaladas, sem presumir Oxlint/Stylelint ou auto-instalar plugins.
Should-trigger: impedir uso incorreto de Dialog/Checkbox fora dos contratos de composição. Near-miss: direção visual de um pôster sem componentes de software. Fonte: https://github.com/iduuck/systomic (README e14cd5f277fc5a0a981619e5dc709aca19623af0). Sem importar pacote, configs ou defaults.
