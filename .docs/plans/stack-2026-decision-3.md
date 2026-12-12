---
id: z-lab.stack-2026-decision-3
title: "Roteiro de decisão: pilha 2026 vs Z-Lab (parte 3)"
summary: "Parte 3 de Roteiro de decisão: pilha 2026 vs Z-Lab: 11. Security e observability; 12. Matriz; 13. O que este registro não faz."
kind: reference
tags: [z-lab, stack, decision]
status: stable
updated: 2026-10-16
parent: z-lab.stack-2026-decision
---

# Roteiro de decisão: pilha 2026 vs Z-Lab (parte 3)

## Contexto

Parte 3 de 3 de [Roteiro de decisão: pilha 2026 vs Z-Lab](stack-2026-decision.md). Seções: 11. Security e observability; 12. Matriz; 13. O que este registro não faz.

## 11. Security e observability

**Pôster:** OAuth 2.0, OpenID Connect, Prometheus, Grafana, Datadog, HashiCorp Vault, OpenTelemetry.

**Hoje:** sem autenticação in-app — operador local confiável (technologies §8). Elevação só em `LanExposeHelper`. Segredos ficam no JSON de runtime (`INITIAL_PASSWORD`, `CHANGE_ME`); não vão para log nem notificação (NFR-04). Backup avisa que pode conter chaves (FR-BKP-06). Proibido prune e apagar volume (NFR-05, RNF06). Observabilidade do operador: `StatusWatcher` a cada `pollSeconds` (default 8), notificação só em transição de item `managed && enabled`, logs com `logTailLines` (default 80), stats quando Up. Health V1 é `health.type: docker`. HTTP/TCP é Could V2 (SPEC RF20, FR-OUT-01). Sem Prometheus, Grafana, Datadog, Vault ou OpenTelemetry.

| Sujeito | Veredito |
|---------|----------|
| Operador | **Adotar** confiança local, higiene de segredo e o poll/logs/bandeja atuais. **Rejeitar** OAuth 2.0, OpenID Connect, Datadog, Vault e OpenTelemetry como produto V1. |
| Lab | **Adotar** logs e status por item como a observabilidade do dia a dia. **Adiar** health HTTP/TCP (já V2 na SPEC), sem puxar Prometheus ou Grafana antes disso. |

**Porquê:** OAuth protegeria um servidor que o Z-Lab não é. Telemetria SaaS está na lista “No” de technologies §7. Métricas de cluster não mudam o contrato de notificação (transição, baseline silencioso no primeiro poll).

**Gatilho:** health HTTP/TCP quando o estado Docker deixar de bastar para um item habilitado (container Up e serviço morto). Isso é RF20 / V2, com campo `health` já reservado — ainda local, ainda sem stack de métricas. Prometheus/Grafana só voltam à mesa se vários itens habilitados no dia a dia precisarem de histórico que o tail de logs não dá.

---

## 12. Matriz

| Camada | Operador | Lab | Gatilho que reabre o adiar |
|--------|----------|-----|----------------------------|
| 1. Clients e interfaces | Rejeitar frameworks do pôster; ficar em WinForms | Adotar browser via `openUrl` | Nenhum sem revisão da SPEC |
| 2. Edge, DNS e tráfego | Adotar portproxy, firewall, Tunnel, hosts locais. Rejeitar NGINX, Envoy, HAProxy, Route 53, CloudFront no exe | Adiar malha Cloudflare; uso pontual já está na nota do card | Acesso estável fora da LAN, além do Tunnel atual |
| 3. APIs e service layer | Rejeitar servidor HTTP / gateway no exe | Adotar 9Router e OmniRoute. Adiar `generic-api` | Uma API que não seja esses dois gateways |
| 4. Messaging e workflows | Rejeitar barramento no exe. zteam permanece pipeline de desenvolvimento | Adiar `n8n`. Rejeitar Kafka, Rabbit, SQS, NATS, Temporal, Pulsar | Automação repetida que não cabe no painel nem num script |
| 5. Data, storage e cache | Adotar JSON + volumes + `volumeCopy`. Rejeitar banco/S3 para o catálogo | Adiar `postgres`, `mysql`, `mongodb`, `redis` | Item habilitado precisa de estado ou cache que o próprio volume não guarda |
| 6. Search, vector e retrieval | Rejeitar motor de busca no exe | Rejeitar os motores do pôster agora. Adiar retrieval | Corpus e uma pergunta a responder; candidato local `pgvector` no template Postgres |
| 7. AI, RAG e agents | Rejeitar agente/RAG/SDK no exe | Adotar os dois gateways. Adiar `ollama` e RAG de produto. Mídia do seed (`comfyui`, `whisper`, `piper-tts`) continua adiar | Modelo local com recurso de GPU; RAG quando o gatilho da camada 6 disparar |
| 8. Evaluation, compute e deployment | Adotar Docker WSL2 + publish `win-x64`. Adiar CI lint→test→build. Rejeitar Lambda, Kubernetes, Cloud Run, Terraform | Adotar Docker. Adiar evaluation de prompts | Publicar o exe noutra máquina ou segurar `dotnet test`; conjunto fixo de chamadas a comparar |
| 9. Security e observability | Adotar confiança local, higiene de segredo, poll e logs. Rejeitar OAuth, OIDC, Datadog, Vault, OpenTelemetry na V1 | Adotar logs/status por item. Adiar health HTTP/TCP (V2, RF20) | Container Up com serviço morto; Prometheus/Grafana só se o tail deixar de bastar |

---

## 13. O que este registro não faz

- Não altera [`.docs/todo.md`](../todo.md). Os sete slugs da V1 seguem o critério de pronto que já está lá.
- Não autoriza `@zteam` / `workflow: full` para “implementar a pilha”.
- Não ativa itens do catálogo e não edita a SPEC para caber no pôster.
- Não trata CloudFront, Datadog, Pinecone, Vault ou API Gateway como próximo passo operacional. O próximo passo operacional de rede continua a ser IPv4 only quando um pull falhar em AAAA.

Quem for implementar alguma linha **adotar** que ainda não está no código deve partir do FR/RF citado — não deste pôster. Quem for reabrir uma linha **adiar** precisa do gatilho da matriz escrito no pedido, mais a SPEC se o comportamento da V1 mudar.
