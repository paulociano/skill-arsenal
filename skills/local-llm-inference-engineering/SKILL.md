---
name: local-llm-inference-engineering
description: "Projetar e avaliar inferência local/on-device de LLMs com quantização, offload de pesos, streaming de experts, caching/prefetch, adapters e benchmarks de memória/latência/qualidade sem confundir throughput com experiência real."
---

# Local LLM Inference Engineering

## Objetivo

Executar modelos grandes em hardware limitado com trade-offs explícitos entre memória, armazenamento, latência, throughput e qualidade.

## Quando usar

- inferência local;
- on-device LLM;
- Apple Silicon / mobile / consumer GPU;
- quantização;
- weight offload;
- sparse MoE;
- model streaming;
- adapter serving;
- benchmark de runtime.

## Princípio central

**O limite real é o working set ativo, não necessariamente o tamanho total do modelo.**

## Runtime selection

Escolha o runtime pela natureza do workload, não pela popularidade:

- **desktop/local convenience layer** — quando o objetivo é iniciar modelos facilmente, gerenciar downloads e expor uma API local; Ollama é uma referência desse padrão;
- **embedded/portable inference** — quando integração C/C++, ampla compatibilidade de hardware, quantização e CPU+GPU híbrido importam; llama.cpp é uma referência;
- **high-throughput serving** — quando concorrência, continuous batching, prefix caching, parallelism e serving multiusuário dominam; vLLM é uma referência;
- **model framework / experimentation** — quando treino, fine-tuning, múltiplas modalidades e acesso uniforme a arquiteturas importam; Transformers é uma referência.

Essas categorias podem coexistir no mesmo sistema. Não tratar interface OpenAI-compatible como garantia de feature parity, performance ou segurança.

## Workflow

1. **Workload contract**
   - model architecture;
   - dense vs sparse/MoE;
   - context length;
   - target hardware;
   - RAM/VRAM;
   - storage bandwidth;
   - latency target;
   - quality floor.

2. **Baseline**
   - peak memory;
   - cold/warm prefill;
   - decode throughput;
   - time-to-first-token;
   - end-to-end task latency;
   - quality benchmark at same task settings.

3. **Quantization**
   - bit width;
   - calibration/training method;
   - affected modules;
   - quality delta;
   - keep quality measurement paired with runtime gains.

4. **Offload**
   - identify weights that need not stay resident;
   - SSD/CPU/GPU movement;
   - mmap/streaming when appropriate;
   - active working set budget;
   - cold vs warm behavior.

5. **Prediction/prefetch**
   - when future routing/access can be predicted, overlap I/O with compute;
   - track prediction hit/miss;
   - do not hide stalls with average throughput only;
   - prefetch policy must respect storage pressure and cache size.

6. **Adapters**
   - keep immutable base separate from replaceable adapters when useful;
   - record adapter provenance/version;
   - test base-only vs adapted quality;
   - avoid silent merge when independent swap/versioning matters.

7. **Backend boundary**
   - isolate platform/backend-specific code behind a stable facade;
   - keep model/core semantics independent when practical;
   - platform-native runtimes may differ, but contracts should remain comparable.

8. **Benchmark**
   - same prompt/task;
   - cold and warm runs;
   - memory peak;
   - TTFT;
   - decode;
   - total wall time;
   - energy/thermal behavior when material;
   - matched-quality comparison.

9. **Failure modes**
   - storage thrash;
   - cache pollution;
   - prediction misses;
   - long-context KV growth;
   - adapter incompatibility;
   - platform-specific numerical drift;
   - thermal throttling.

## Regras

- tokens/s alone is not enough;
- cold-start and warm-cache behavior must be separated;
- quantization gain without quality measurement is incomplete;
- benchmark claims from another machine are not guarantees;
- roadmap feature is not current capability;
- local inference reduces network exposure but does not automatically make model/data handling safe;
- model/license terms must be checked before deployment.

## Integração

`codex-cost-efficiency`, `llm-observability-evaluation`, `software-performance-engineering` when available, `crossplatform-mobile-engineering`, `model-routing-gateway`.

## Provenance

Adaptada de Edge0-AI/Edge0. Preserva SSD expert offload, active-set memory budgeting, prerouter/prefetch, adapter separation, backend isolation e matched-quality benchmarking sem presumir Edge0 models, MLX, Vulkan ou hardware específico.

A seleção de runtime foi refinada a partir de Ollama, llama.cpp, vLLM e Hugging Face Transformers, preservando diferenças entre convenience layer, embedded inference, serving de alto throughput e framework de modelos sem importar seus runtimes.

## Treino e inferência com pesos transmitidos por camadas (AirLLM, 2026-10-15)

Quando avaliar execução de modelos muito maiores que a VRAM, estimar separadamente pico de VRAM, RAM host, espaço dos checkpoints originais e convertidos, velocidade do armazenamento, transferência por token e latência total. Distinguir inferência sem quantização de opção de compressão posterior; limites e ganhos declarados por fornecedor não são benchmarks reproduzidos. Para fine-tuning, separar pesos-base congelados em streaming, adapters residentes e estado de otimizador; validar o suporte ao modelo exato, versões de Transformers/CUDA e retenção dos checkpoints antes de configurar descarte de originais. Benchmarks devem medir qualidade e latência matched-task, não apenas memória mínima demonstrada. Referência: https://github.com/lyogavin/airllm (README, 2026-10-15); nenhuma GPU ou dependência foi executada.


## Fronteira entre treinamento e inferencia: MiniMind (2026-10-18)

Para avaliar treinamento ou adaptacao de modelos pequenos, separar o experimento de treino do runtime de inferencia:
1. Definir objetivo, idioma, hardware, orcamento e baseline de qualidade.
2. Separar tokenizer, pretreino, SFT, preferencia (DPO/RLAIF) e treinamento de uso de ferramentas; manter checkpoints de cada fase.
3. Documentar licencas/proveniencia, limpeza, deduplicacao, holdout e formatos de dialogo/tool call.
4. Fixar arquitetura, seeds, configuracao, versoes e GPU; medir custo/tempo reais, nao extrapolar benchmark publicado.
5. Avaliar tarefas do dominio por fase, incluindo regressao, latencia, memoria e tool use.
6. Comparar treino do zero com reutilizacao/quantizacao/adapters de modelos existentes antes de recomendar investimento.
7. So declarar treino executado se houver GPU, dados, logs e checkpoints verificados; caso contrario, entregar plano experimental.

MiniMind e uma referencia didatica PyTorch com modelo de 64M parametros e variante MoE. Custos e duracoes do autor nao sao garantias. Este owner continua responsavel por inferencia; para um projeto extensivo de treinamento, estruturar experimento proprio em vez de confundir etapas.

Proveniencia: https://github.com/jingyaogong/minimind (README da branch master, consultado em 2026-10-18). Metodologia absorvida, sem copiar scripts/datasets/checkpoints.

## Otimização experimental de serving sob limites físicos (2026-11-24)

Para pedidos de tuning de decode/prefill, TTFT, concorrência ou KV cache, usar um ciclo de hill-climbing controlado, não uma lista genérica de flags.

1. Fixar modelo/revisão, engine/build, quantização, hardware, comprimento real de contexto, concorrência, orçamento de memória e piso de qualidade. Medir bandwidth, compute efetivo e estado térmico quando houver hardware disponível.
2. Estimar teto por regime: decode limitado por memória ≈ bandwidth efetivo / bytes efetivamente movimentados por token (pesos ativos, KV, head e overhead); prefill por FLOPs efetivos / FLOPs por token; KV por bytes por token/camada efetiva e orçamento residual. São aproximações condicionais ao gargalo, não limites universais. Em speculative decoding contabilizar custo de draft e verificação por token emitido, não apenas acceptance rate.
3. Registrar baseline, teto estimado, hipótese e configs versionadas. Alterar uma variável por rodada; intercalar controle/candidato/controle, com pelo menos seis amostras de decode quando praticável, mediana e dispersão. Repetir ganhos surpreendentes; aceitar apenas ganho acima do ruído contra ambos controles e sem regressão além do orçamento pré-acordado. Não tornar 3% um limiar universal.
4. Separar startup, TTFT, cold/warm prefill, decode individual/agregado, latência ponta a ponta e memória real (inclusive residência GPU em memória unificada). Contar tokens via tokenizer/usage confiável, nunca chunks SSE. Registrar cache hits, erros, outputs degenerados e interferência de outros jobs.
5. Priorizar knobs reversíveis antes de kernels: caches de compilação, graphs, draft length por contexto/concorrência, KV/admission, chunked prefill e attention backend; usar profiling para justificar trabalho de kernel.
6. Antes de promover: retrieval em contextos intermediário e máximo, soak concorrente no contexto contratado, qualidade representativa e equivalência quando alegar lossless. Rebuild limpo com pesos, engine e dependências pinados; repetir comparação e testes de carregamento, chat e tools quando aplicáveis. Preservar rollback e não parar processos alheios.
7. Ledger por rodada: config, hardware, timestamps, métricas, dispersão, falhas, decisão e motivo. Se ganhos sucessivos estiverem dentro do ruído, declarar plateau e listar hipóteses restantes. Sem GPU/servidor/medição real, entregar plano e fórmulas com inputs ausentes, nunca números inventados.

Should-trigger: otimizar um servidor local sob teto de VRAM e contexto. Near-miss: pedir resposta mais rápida no ChatGPT hospedado; não afirmar controle sobre kernels, pesos ou serving do produto.
Fonte: https://github.com/sybil-solutions/inference-optimisation-skill (README e skills/inference-optimisation/SKILL.md). Metodologia adaptada; harness Python/bash, watchdog, servidores e benchmarks externos não executados nem importados.

## Hierarquia elástica de memória e ciclo idle/wake (Extensa, 2026-12-09)

Para servir modelo MoE em GPU menor que os pesos, medir working set por tier (VRAM, RAM pageable/pinned, SSD, page cache) e bytes/latência de transferência. Separar experts ativos, embedding, KV/prefix cache e draft model; dimensionar por contexto e concorrência, não apenas parâmetros totais. Definir eviction, admission, limites de RAM/SSD e comportamento quando cache frio ou pressão de memória causar page faults/swap. Para prefix cache persistente, chavear por modelo/checkpoint, tokenizer, quantização, configuração e contexto autorizado; isolar usuários e prever expiração/exclusão, pois caches podem conter dados sensíveis. Medir idle release, wake/reload e TTFT após restart/sleep além de cold/warm prefill e decode; testar qualidade e ferramenta/JSON schema em contexto longo com sampling equivalente. Para speculative decoding registrar taxa de aceitação e custo do draft, e comparar distribuição/qualidade com referência. Compatibilidade declarada de API não substitui conformance; não expor serviço sem autorização, autenticação e isolamento adequados.
Should-trigger: dimensionar serving local de MoE com 8 GB VRAM e contexto longo. Near-miss: escolher LLM cloud sem restrição de hardware. Fonte: https://github.com/dialectmaterial/extensa (README blob ad22377e4fe891cc48006f8b5b51ddbbb8f1fdc5). Sem importar C++/CUDA, pesos, servidor ou reproduzir benchmark.
