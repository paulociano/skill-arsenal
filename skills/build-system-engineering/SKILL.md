---
name: build-system-engineering
description: "Projetar e otimizar build systems e monorepos com dependency graphs, hermetic inputs, incremental execution, content-addressed caching, remote execution e reproducibility sem confundir cache hit com correção."
---

# Build System Engineering

## Objetivo

Tornar builds grandes previsíveis, reproduzíveis e incrementais por dependências explícitas e inputs controlados.

## Quando usar

- monorepo;
- Bazel/Pants-like build;
- slow builds;
- build caching;
- hermetic builds;
- remote execution;
- dependency graph;
- reproducible artifacts.

## Princípio central

**Um build só pode reutilizar resultado se todos os inputs que afetam o output estiverem modelados.**

## Workflow

1. **Graph**
   - targets;
   - source inputs;
   - generated inputs;
   - dependencies;
   - outputs.

2. **Hermeticity**
   - toolchain/version explicit;
   - environment variables controlled;
   - no undeclared host files;
   - network access minimized/declared.

3. **Incrementality**
   - rebuild affected graph only;
   - avoid global invalidation;
   - generated outputs content-addressed when suitable.

4. **Caching**
   - key from true inputs;
   - local/remote cache;
   - cache poisoning/corruption handling;
   - clean-build comparison periodically.

5. **Parallelism**
   - independent targets concurrently;
   - resource limits;
   - critical path visibility.

6. **Remote execution**
   - deterministic actions;
   - explicit platform/toolchain;
   - artifact transport;
   - retry semantics.

7. **Monorepo**
   - ownership boundaries;
   - dependency visibility;
   - affected tests/builds;
   - avoid forcing every package into same release lifecycle.

8. **Metrics**
   - clean build;
   - incremental build;
   - cache hit rate;
   - critical path;
   - queue/execution time;
   - flake/failure rate.

## Regras

- cache hit does not prove output correctness if key is incomplete;
- hermeticity is a spectrum but hidden host dependency is technical debt;
- remote cache should not store secrets;
- monorepo is organizational choice, not automatic best practice;
- build optimization starts with critical path measurement.

## Integração

`software-testing-engineering`, `production-go-live`, `software-supply-chain-engineering`, `codebase-design`, `software-observability-engineering`.

## Provenance

Consolidada de Bazel, Pants and Dagger patterns: dependency graph, hermetic/repeatable execution, content-addressed caching and explicit artifacts. Não exige nenhum desses runtimes.

## Preflight Rust e gates não mascaráveis (OhMyRust, 2026-12-09)

Em projeto Rust, inventariar toolchain/edition/targets, lockfile, workspace, linker, RUSTC_WRAPPER e cache antes de configurar. Escolher uma estratégia de wrapper compatível, evitando sobreposição não documentada; medir build clean/incremental e uso de target por worktree. Limpeza de cache deve ser escopada, reversível quando possível e autorizada; não remover artefatos de outros trabalhos.
- Revisar riscos de código Rust conforme contexto: panic por unwrap/expect em fluxos recuperáveis de produção, erros descartados, clones usados para ocultar problemas de ownership, locks síncronos através de await e bloqueio do executor. Exigir invariantes justificadas para unsafe e waivers de lint específicos, com motivo e escopo; não impor ban universal a testes ou invariantes comprovadas.
- Definir gates de fmt, clippy, testes/doctests, dependências/licenças e unsafe (Miri ou equivalente quando aplicável). Registrar comando, versão, exit status, config, commit e cobertura; skipped/unavailable/degraded não são PASS. Não afrouxar lints, apagar testes ou mudar features para produzir green falso.
- Migração para Rust exige profiling e equivalência de contratos/fixtures antes de substituir módulos; toolchain e crates opcionais só conforme docs da versão.
Should-trigger: Rust workspace com builds lentos e agentes alterando gates. Near-miss: projeto não Rust sem intenção de migração. Fonte: https://github.com/agnogad/ohmyrust (SKILL.md blob 10a7c8b26371a8532caaed73a94cd7037151d0ca). Sem instalar CLI/MCP, wrappers, hooks ou alterar projetos consumidores.
