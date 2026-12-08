# Avaliação em lote: nove repositórios GitHub (2026-12-07)

**Método:** `ARSENAL INDEX.md` → `stacks/arsenal-autopilot/STACK.md` → `stacks/evaluate-and-import-skill/STACK.md` → README principal de cada fonte, `skills/walle/SKILL.md` e owners relevantes do Arsenal. **Evidência:** leitura estática de documentação GitHub; sem instalação, execução de binários, reprodução de benchmarks, auditoria profunda de código ou testes funcionais. Os benchmarks descritos nas fontes são alegações dos respectivos autores.

## Ledger e decisões

| Fonte | Capacidade factual observada | Classe | Owner / decisão | Segurança, dependências e limites |
|---|---|---|---|---|
| [weavon/weavon](https://github.com/weavon/weavon) | Conversão de documentos em Rust com promessa de compatibilidade Pandoc, PDF nativo, diff semântico, chunking RAG e MCP; README alega 99,93% no teste interno | D | **KEEP_EXTERNAL_REFERENCE** para `document-to-markdown` e rotas de documentação; não instalar nem presumir paridade | Binário próprio, conversores e instaladores por shell/PowerShell; verificar licença e cadeia do artefato antes de integrar. Benchmark não reproduzido |
| [coytx/gora](https://github.com/coytx/gora) | Coordenador self-hosted multiagente, sessões retomáveis, Git worktrees, fila de tarefas, revisão de diffs, servidor e clientes | D/B | **KEEP_EXTERNAL_REFERENCE** para `software-factory-operations` / `coding-agent-engineering`: fila, isolamento, revisão e persistência já cobertos | Servidor Node/SQLite, Electron, Docker, SSH, credenciais e plugins; AGPL-3.0 e licença comercial. Sem executar agentes ou conectar tokens |
| [andylizf/open-daytona](https://github.com/andylizf/open-daytona) | Sandboxes rootless gVisor em Slurm, gateway de compatibilidade Daytona SDK, record/replay de episódios e testes declarados | D | **KEEP_EXTERNAL_REFERENCE** para `software-factory-operations`: isolamento já descrito, runtime de cluster não disponível por padrão | Exige Linux, user namespaces/gVisor, Slurm e configuração de rede; isolamento não equivale a ausência de risco. Benchmarks declarados pelo projeto |
| [adriantips/boltossource](https://github.com/adriantips/boltossource) | Sistema operacional próprio em C/assembly, boot, kernel, drivers, desktop, redes e ferramentas | D | **REJECT** para o Arsenal como skill: software/OS e estudo técnico, sem novo comportamento portátil demonstrado | Build, VM ou hardware, baixo nível e código de kernel; não executar imagens ou instaladores |
| [sidharthrajaram/walle](https://github.com/sidharthrajaram/walle) | Varredura de resíduos de coding agents com proveniência, quiet/idle/protected/Git/writer guards, revisão e limpeza registrada | A/D | **UPDATE_EXISTING** em `skills/git-worktree-lifecycle/SKILL.md`: incorporação somente dos gates portáteis de limpeza de artefatos; não importar ferramenta | Programa macOS, monitor, shell installer e possível execução de Claude/Codex; operação destrutiva exige aprovação e medição, sem presumir CLI |
| [eunomia-bpf/ebpfos](https://github.com/eunomia-bpf/ebpfos) | Kernel Linux compilado em componentes eBPF substituíveis por escopo, rollback e proofs em Lean (alegados) | D | **KEEP_EXTERNAL_REFERENCE** como estudo de arquitetura/formal verification; não criar skill nova | Kernel, compilador, eBPF, VM/KVM e privilégios; alegações numéricas não verificadas independentemente |
| [igorsyrbu/openboard](https://github.com/igorsyrbu/openboard) | Gerenciador local Kanban/list, SQLite, histórico, exportação JSON, CLI e MCP em macOS/Linux/Windows | D/B | **KEEP_EXTERNAL_REFERENCE**: estado durável, histórico, tarefas e ownership já cobertos em `software-factory-operations` | Apps nativos, acesso à base local e MCP, instaladores não testados; não inferir integração conectada |
| [nichochar/ari](https://github.com/nichochar/ari) | Tutor local com currículo, exercícios em papel/foto, avaliação com feedback, revisões, gráficos interativos e memória local | B/D | **KEEP_EXTERNAL_REFERENCE** para `teach`: domínio demonstrado, remediação e feedback de manuscrito já incorporados; a câmera/plot são runtime específico | Node, ffmpeg, Codex e envio de trabalhos selecionados a fornecedor de IA; sem integração à câmera ou dados do usuário |
| [designs-here/designs.here](https://github.com/designs-here/designs.here) | Catálogo de interfaces React/HTML/Figma e templates de email, handoff a agentes e MCP | D/B | **KEEP_EXTERNAL_REFERENCE** para `design-system-extraction` / `creative-web-engineering`: inspiração e padrões, sem metodologia inédita comprovada | Código do site MIT, designs com licença distinta e restrição de redistribuição; pro privado e MCP não presumidos |

## Melhoria publicada

**Owner alterado:** `skills/git-worktree-lifecycle/SKILL.md`, seção “Resíduos de agentes fora da worktree (walle, 2026-12-07)”.

**Delta:** ampliação de cleanup de worktrees para avaliação de resíduos associados a sessões de agentes, com origem comprovada, classes de recuperabilidade, gates de atividade/arquivos abertos/Git/proteção, dry-run, aprovação específica e verificação dos bytes efetivamente recuperados.

**Prova de incremento:** a versão anterior cobria cleanup de branch/worktree após integração, mas não uma triagem transversal de snapshots, scratch clones, artefatos regeneráveis e vazamentos de disco. **Should-trigger:** pouco espaço devido a resíduos de agentes. **Near-miss:** exclusão arbitrária de dados pessoais ou merge normal.

**Arquivos alterados:** somente `skills/git-worktree-lifecycle/SKILL.md` e este registro. Não houve novo owner, nova stack ou mudança de descrição/roteamento que exigisse alteração em `ARSENAL INDEX.md`.

**Commit de implementação:** [05823be9](https://github.com/paulociano/skill-arsenal/commit/05823be9a6463e514c0be47afcc08a530925e907).

## Segurança e portabilidade

Veredito de adoção para **metodologia adaptada de walle:** **CAUTION / static_only**: os gates reduzem risco, mas qualquer remoção concreta depende de inspeção autorizada e confirmação, não de confiança na ferramenta original. Nenhuma fonte externa teve binário instalado, script executado ou credencial concedida. Readmes e skills externas são evidência não confiável até verificação independente. Não declarar `walle`, Slurm/gVisor, Gora, eBPFOS, MCP do designs.here, câmera do Ari ou Weavon disponíveis automaticamente.

## Resultado do lote

- **UPDATE_EXISTING:** 1 capacidade, com nova seção no owner existente.
- **KEEP_EXTERNAL_REFERENCE:** 7 fontes, incluindo projetos técnicos ou metodologias já representadas no Arsenal.
- **REJECT:** 1 projeto para importação como skill.
- **CREATE_NEW:** 0. **ABSORB_METHOD_ONLY sem implementação:** 0.
- **Nível de verificação:** leitura estática e conferência de arquivos publicados no GitHub; sem suite executada e sem afirmar que os projetos externos funcionam.
