---
id: z-lab.stack-2026-decision-2
title: "Roteiro de decisão: pilha 2026 vs Z-Lab (parte 2)"
summary: "Parte 2 de Roteiro de decisão: pilha 2026 vs Z-Lab: 7. Data, storage e cache; 8. Search, vector e retrieval; 9. AI, RAG e agents; 10. Evaluation, compute e deployment."
kind: reference
tags: [z-lab, stack, decision]
status: stable
updated: 2026-10-16
parent: z-lab.stack-2026-decision
---

# Roteiro de decisão: pilha 2026 vs Z-Lab (parte 2)

## Contexto

Parte 2 de 3 de [Roteiro de decisão: pilha 2026 vs Z-Lab](stack-2026-decision.md). Seções: 7. Data, storage e cache; 8. Search, vector e retrieval; 9. AI, RAG e agents; 10. Evaluation, compute e deployment.

## 7. Data, storage e cache

**Pôster:** PostgreSQL, MySQL, MongoDB, DynamoDB, Redis, Amazon S3.

**Hoje:** persistência do operador é arquivo — seed `config/services.default.json`, runtime `%AppData%\ZLab\services.json`, backups em `settings.backupFolder` com `volumeCopy` (technologies §4; FR-CAT, FR-BKP). Sem ORM e sem banco (technologies §1). Templates desativados no seed: `postgres` (16, `backup.mode: none`, nota aponta `pgDump` como V2), `mysql` (8), `mongodb` (7), `redis` (7, `volumeCopy`). DynamoDB e S3 não aparecem.

| Sujeito | Veredito |
|---------|----------|
| Operador | **Adotar** JSON + volumes Docker + `volumeCopy`. **Rejeitar** Postgres, MySQL, Mongo, DynamoDB e S3 como persistência do catálogo. |
| Lab | **Adiar** `postgres`, `mysql`, `mongodb` e `redis` até um serviço habilitado precisar deles. |

**Porquê:** o catálogo tem dezenas de itens, não um domínio relacional. SPEC §10 reserva `pgDump` e health de engine para V2; o pôster não antecipa essa rampa. Backup diário e anti-flicker seguem o plano local [flicker-and-daily-backup.md](flicker-and-daily-backup.md), ainda no operador, sem banco.

**Gatilho (lab):** um container habilitado precisa de estado que o volume do próprio serviço não guarda (ou precisa de cache compartilhado). Aí ativa-se o template correspondente no JSON, com senha fora de `CHANGE_ME`, e `backup.mode` revisto. `pgDump` continua mudança de SPEC (RF20), não efeito deste pôster.

---

## 8. Search, vector e retrieval

**Pôster:** Elasticsearch, OpenSearch, Milvus, Pinecone, Weaviate, pgvector.

**Hoje:** nenhum item de busca ou vetor no catálogo, nenhum cliente no código do Z-Lab, nenhum corpus descrito na SPEC ou nos requirements.

| Sujeito | Veredito |
|---------|----------|
| Operador | **Rejeitar** motor de busca ou vetor dentro do exe. |
| Lab | **Rejeitar** Elasticsearch, OpenSearch, Milvus, Pinecone e Weaviate agora. **Adiar** retrieval até existir corpus e uma pergunta. |

**Porquê:** não há documentos nem consulta para indexar. Pinecone (e qualquer SaaS de vetor) ainda esbarra na regra de não puxar SaaS para a V1 (technologies §1 e §7).

**Gatilho (lab):** há um conjunto de documentos e uma pergunta que o gateway de modelos precisa responder com trechos desses documentos. Se reabrir, o candidato local é `pgvector` em cima do template `postgres` já presente no seed — um container a mais no lab, não um serviço gerenciado.

---

## 9. AI, RAG e agents

**Pôster:** OpenAI, Claude, Gemini, LangGraph, LlamaIndex, MCP.

**Hoje:**

- Lab habilitado: `9router` e `omniroute`, ambos `category: gateway`, `managed: true`, backup `volumeCopy`. São o acesso a modelos (provedores entram por esses gateways, não por SDK dentro do Z-Lab).
- Desativado: `ollama` (`category: llm`, porta 11434; nota pede GPU/recursos). Mídia no mesmo seed, fora do pôster: `comfyui`, `whisper`, `piper-tts` — permanecem adiar, sem promoção por este registro.
- Desenvolvimento: LangGraph e MCP são o orquestrador zteam (workflow `docs` / `feature` / `tests` / `full`), com modelos em `.zteam/config.json`. Não são serviço do lab nem biblioteca do exe.

| Sujeito | Veredito |
|---------|----------|
| Operador | **Rejeitar** embutir runtime de agente, RAG ou SDK de provedor no exe. |
| Lab | **Adotar** 9Router + OmniRoute como acesso a modelos. **Adiar** `ollama` e qualquer RAG (LangGraph, LlamaIndex ou MCP como produto do lab). |

**Porquê:** o problema que a SPEC §2.2 resolve é operar containers, não responder com recuperação de contexto. O zteam já usa LangGraph/MCP para construir o Z-Lab; duplicar isso como container “porque o pôster lista” mistura pipeline de time com runtime.

**Gatilho:** `ollama` quando um fluxo precisar de modelo local e a máquina tiver recurso (a nota do seed já condiciona GPU). RAG quando o gatilho da camada 8 disparar (corpus + pergunta) — a orquestração fica no lab ou no cliente que chama o gateway, não no `ZLab.exe`.

---

## 10. Evaluation, compute e deployment

**Pôster:** AWS Lambda, Kubernetes, GitHub Actions, Docker, Google Cloud Run, Terraform. A faixa também nomeia “Evaluation”.

**Hoje:** containers no Docker Engine 29.x dentro do WSL2 Ubuntu 24.04 (SPEC §1.1). Build e teste no README: `dotnet test ZLab.sln -c Release` e `dotnet publish … -r win-x64` a partir do SDK WSL 8.0.425, saída local `publish/ZLab`. technologies §9 descreve a ordem lint → test → build; não há workflow em `.github/` no repositório. Sem Lambda, Kubernetes, Cloud Run ou Terraform. Sem suite de avaliação de prompts ou agentes.

| Sujeito | Veredito |
|---------|----------|
| Operador | **Adotar** Docker no WSL2 e o publish `win-x64` atual. **Adiar** um job único de CI (lint → test → build). **Rejeitar** Lambda, Kubernetes, Cloud Run e Terraform para este desktop. |
| Lab | **Adotar** Docker como o compute dos itens. **Adiar** evaluation de prompts/agentes até existir fluxo de IA estável para medir. |

**Porquê:** technologies §3 fixa hosting em processo Windows local, sem cloud. CI “single job” já é a expectativa escrita (§9) e ainda não está materializada — adiar nomeia essa lacuna sem inventar plataforma. Evaluation sem um fluxo fechado (gateway + tarefa) mede ruído.

**Gatilho (CI):** o exe precisa ser publicado para outra máquina, ou um contribuidor quebra `dotnet test` sem um gate. O job espelha §9.3–§9.4; Docker-in-CI continua fora (testes mockam `DockerCli`).  
**Gatilho (evaluation):** 9Router ou OmniRoute tem um conjunto fixo de chamadas cujo resultado o operador quer comparar entre modelos. Aí a avaliação é um artefato à parte (script ou teste), não um cluster.

---
