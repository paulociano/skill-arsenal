---
name: behavior-contract-validation
description: Validar aplicações, CLIs, APIs e artefatos como caixa-preta contra um contrato de comportamento observável, separando evidência de runtime de revisão de implementação.
---

# Behavior Contract Validation

## Objetivo
Verificar o que o sistema realmente faz pela superfície visível ao usuário ou operador, sem depender da implementação interna.

## Quando usar
Use para validar:
- aplicações web em runtime;
- CLIs;
- APIs;
- fluxos end-to-end;
- arquivos ou artefatos gerados;
- correções em que a prova precisa ser independente da implementação.

## Workflow
1. Obtenha um contrato de comportamento. Se não existir, derive um contrato curto a partir da solicitação do usuário.
2. Liste cada cláusula observável, setup necessário, resultado esperado e evidência exigida.
3. Teste somente por superfícies externas: browser, CLI, API, arquivo gerado, logs públicos ou acessibilidade.
4. Para cada cláusula, registre `pass`, `fail`, `blocked` ou `out_of_scope`.
5. Use probes anti-falso-positivo:
   - varie os dados;
   - teste vazio e inválido;
   - repita ou atualize;
   - verifique persistência quando relevante;
   - confirme que ações produzem efeito real, não apenas mensagem de sucesso.
6. Capture evidência reproduzível do comportamento observado.
7. Relate lacunas contra o contrato, sem inferir causa interna sem evidência adicional.

## Separação de responsabilidades
- Esta skill valida comportamento externo.
- `code-review` avalia implementação e diff.
- `runtime-ui-verification` pode fornecer a interação/runtime quando a tarefa for especificamente UI.
- Use ambos quando for importante provar comportamento e também explicar a causa no código.

## Reconstrução e engenharia reversa com evidências
Quando validar uma funcionalidade reconstruída a partir de um artefato distribuído ou de investigação tipo REA:
- definir o contrato por entradas, ações, saídas, erros e efeitos observáveis no **artefato original autorizado**;
- anotar versão/hash do original e ambiente de cada observação;
- manter separadas evidências estáticas (pseudocódigo, módulos, strings, referências) das evidências runtime (resultados efetivamente reproduzidos);
- comparar o original e a implementação em casos normais, negativos e limites, registrando divergências e cobertura;
- não afirmar equivalência integral quando só se observou uma amostra; reportar desconhecidos e hipóteses;
- se REA MCP/CLI ou outro analisador não existir no ambiente, não declarar que a decompilação foi executada.

Referência metodológica: https://github.com/morluto/rea; avaliação `evaluations/2026-10-11-morluto-rea.md`.

## Receita de verificação reutilizável por projeto

Quando o mesmo app será verificado repetidamente, registrar uma receita curta somente depois de provar um fluxo real uma vez (perfil isolado ou dados temporários, nunca dados vivos do usuário):
1. **Launch** — comando exato, dados isolados, sinal de pronto.
2. **Doctor** — uma checagem somente leitura com mensagem de falha acionável.
3. **Drive** — nomes estáveis, alvos de acessibilidade, rotas ou comandos; nunca coordenadas de tela gravadas.
4. **Evidence** — ação, estado resultante e efeito colateral relevante.
5. **Cleanup** — encerrar só o que a execução iniciou; preservar a evidência.
6. **Feature map** — no máximo três fluxos provados, cada um com caminho, receita, prova de sucesso e pegadinha conhecida.
7. **Maintenance** — quando o app mudar, rodar Doctor e o fluxo afetado; atualizar instruções que derivaram, sem esconder falha de produto.
Sem forma confiável de iniciar ou dirigir o fluxo, reportar o pré-requisito em vez de inventar comandos ou seletores. Adaptado de `skills/create-verification-skill` em [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) (Apache-2.0), 2026-11-10.

## Guardrails
- Não declarar sucesso sem cobrir todas as cláusulas relevantes.
- Não transformar conhecimento do código em atalho para uma validação que deveria ser black-box.
- Se a validação exigir fonte interna, marque a limitação e mude explicitamente de modo antes de inspecionar a implementação.
- Não registrar segredos em evidências, screenshots ou logs.

## Origem adaptada
Metodologia inspirada em `openclaw/agent-skills`, especialmente `behavior-validator`, adaptada às ferramentas reais do ChatGPT.


## Migração por replay diferencial (Go Anything, 2026-12-07)

Em port de linguagem/framework ou substituição de implementação, congelar uma versão autorizada do original e capturar contratos por unidade/rota antes da reescrita. Registrar entradas, retornos, tipos de erro, stdout/stderr e efeitos relevantes em fixtures sintéticas ou redigidas; controlar relógio, RNG, timezone e dependências quando possível. Rodar original e substituto em ambiente de teste isolado, nunca em dados vivos. Comparar casos normais, limites, traps semânticos e holdout não usado na implementação; normalizar somente diferenças explicitamente aceitas (não descartar mensagens de erro automaticamente). Preservar fallback para o original, ativar gradualmente e medir desempenho end-to-end incluindo bridge/serialização. Gate exige paridade observada, testes próprios, ausência de stubs/respostas hardcoded e contrato de integração; divergência bloqueia promoção. Registrar cobertura e desconhecidos, não alegar equivalência universal. Se não houver runtime, fornecer plano e fixtures, sem declarar replay executado.

Should-trigger: migrar serviço Python para Go preservando comportamento. Near-miss: escrever serviço novo sem original, usar contrato de requisitos. Fonte: https://github.com/boracomet/go-anything (README, skills/go-anything/SKILL.md, docs/STATUS.md); não instalar CLI/MCP, não assumir suporte de todos os comandos ou linguagens.

## Compatibilidade de ABI e migração com fallback observável (Ferrite e Neo Geo Launcher, 2026-12-09)

Para implementar camada de compatibilidade, runtime, VM ou port autorizado de software legado, especificar contratos de ABI/protocolo (arquitetura, formatos, chamadas, erros, estado persistente e timing relevante) e matriz explícita de suportado, omitido, parcial e não testado. Usar mesmos fixtures/binários autorizados e configuração equivalente em referência e candidato, de preferência ambientes isolados; comparar resultados, side effects, erros, estado e timing separadamente. Sucesso ao iniciar um app ou self-host não prova compatibilidade global. Fixar flags, versões e hardware para benchmarks, sem sacrificar controles de segurança em produção.
Quando houver tradução estática ou migração gradual, preservar referência/interpretação original como fallback autorizado, registrar contagem de rotinas/fallbacks, identidade e invalidação de cache por versão/entrada/config, e verificar equivalência de estado na troca entre caminhos. Testar falha de compilação e retorno ao caminho conhecido; evitar duplicação de efeitos. Não alegar execução nativa integral se periféricos ainda forem emulados; não obter ROMs/BIOS não autorizados, contornar licenças ou executar binários desconhecidos no host.
Should-trigger: portar runtime próprio mantendo compatibilidade de chamadas e fallback de rotinas não traduzidas. Near-miss: refatoração interna sem contrato externo. Fontes: https://github.com/lxe/ferrite (README e3d51d7273cbc9adfbdf83f6bc8cb0f83559cde4) e https://github.com/vornoff/neogeo-launcher (README 313d766645934d214b64f380896a47ff5ae4f436). QEMU/KVM, kernel, tradutor, emulador e ROMs não importados nem executados.
