---
id: z-lab.stack-2026-decision-1
title: "Roteiro de decisão: pilha 2026 vs Z-Lab (parte 1)"
summary: "Parte 1 de Roteiro de decisão: pilha 2026 vs Z-Lab: 1. Dois sujeitos; 2. Vocabulário; 3. Clients e interfaces; 4. Edge, DNS e tráfego."
kind: reference
tags: [z-lab, stack, decision]
status: stable
updated: 2026-10-16
parent: z-lab.stack-2026-decision
---

# Roteiro de decisão: pilha 2026 vs Z-Lab (parte 1)

## Contexto

Parte 1 de 3 de [Roteiro de decisão: pilha 2026 vs Z-Lab](stack-2026-decision.md). Seções: 1. Dois sujeitos; 2. Vocabulário; 3. Clients e interfaces; 4. Edge, DNS e tráfego; 5. APIs e service layer; 6. Messaging e workflows.

## 1. Dois sujeitos

O pôster descreve um produto distribuído. Este repositório tem dois sujeitos:

- **Operador** — `ZLab.exe`: bandeja WinForms, catálogo JSON em `%AppData%\ZLab\services.json`, acesso ao engine via `DockerCli` (`docker.exe` ou `wsl docker`). [`.docs/technologies.md`](../technologies.md) §1 e §5 já fecham servidor HTTP, barramento, banco e SaaS dentro do exe.
- **Lab** — containers que o operador liga. Habilitados no seed: `9router` (porta 20128) e `omniroute` (20129→20128). O restante de `config/services.default.json` (`../../config/services.default.json`) fica visível e `enabled: false`.

Um **adotar** no lab não autoriza o exe a ganhar API, fila ou banco.

```mermaid
flowchart TB
  poster[Poster_9_camadas]
  poster --> operador[ZLab_exe]
  poster --> lab[Containers_WSL2]
  operador --> json[services_json]
  operador --> cli[DockerCli]
  lab --> gateways[9router_e_omniroute]
  lab --> catalogo[Catalogo_desativado]
```

## 2. Vocabulário

- **Adotar** — já é o caminho, ou entra como regra operacional sem feature nova de produto.
- **Adiar** — só reabre com um gatilho nomeado (quem consome, qual dado, qual dor).
- **Rejeitar** — contradiz a V1 (SPEC §2.3, technologies §1 non-choices, §6) ou empurra SaaS/cloud neste lab.

**Rede:** IPv4 only (`.cursor/rules/no-ipv6.mdc` (`../../.cursor/rules/no-ipv6.mdc`), `scripts/fix-wsl-docker-ipv4.sh` (`../../scripts/fix-wsl-docker-ipv4.sh`)). CloudFront no pôster, neste lab, é o sintoma de `docker pull` quebrado em AAAA — não é componente a adotar.

Cada camada abaixo usa o mesmo miolo: o que o pôster lista, o que existe hoje, veredito do operador, veredito do lab, porquê, gatilho quando o veredito é adiar.

---

## 3. Clients e interfaces

**Pôster:** React, Next.js, Flutter, Swift, Kotlin, React Native.

**Hoje:** UI do operador é WinForms (`net8.0-windows`), bandeja + painel, cópia PT-BR (technologies §1; [`.docs/requirements.md`](../requirements.md) FR-UX). O lab abre dashboards no browser via `openUrl`: `http://localhost:20128` (9Router) e `http://127.0.0.1:20129` (OmniRoute). Hosts locais `9router-local` / `omniroute-local` isolam cookies (SPEC §1.1).

| Sujeito | Veredito |
|---------|----------|
| Operador | **Rejeitar** React, Next.js, Flutter, Swift, Kotlin e React Native. A UI permanece WinForms. |
| Lab | **Adotar** o browser que já abre `openUrl`. Não criar app cliente neste repositório. |

**Porquê:** technologies §1 lista Electron e shell web entre os non-choices da V1. O consumidor do lab já é o browser do operador (e, na LAN, quem alcança a porta exposta — persona “Usuário LAN” na SPEC §3, sem UI própria).

**Gatilho:** nenhum. Um segundo cliente só entra com revisão explícita da SPEC.

---

## 4. Edge, DNS e tráfego

**Pôster:** Cloudflare, AWS Route 53, NGINX, Envoy, AWS CloudFront, HAProxy.

**Hoje:**

- `LanExposeHelper` — `netsh` portproxy + regra de firewall, opt-in por `exposeLan` (FR-LAN; technologies §1).
- 9Router: `exposeLan: true`, regra `ZLab 9Router 20128`; botão Tunnel no card (token CLI). A UI no browser Windows mostra “Local only” — esperado (nota do seed e SPEC §1.1).
- OmniRoute: `exposeLan: true`, porta 20129; Cloud OmniRoute (sync) é distinto do Cloudflare Quick Tunnel, que se liga no dashboard Endpoints e não sobrevive a restart (nota do seed).
- IPv4 only. CloudFront entra na documentação como falha de pull (`dial tcp [2600:…]`), corrigida pelo script de pin A, não como CDN do produto.

| Sujeito | Veredito |
|---------|----------|
| Operador | **Adotar** portproxy, firewall, Tunnel e hosts locais já especificados. **Rejeitar** NGINX, Envoy, HAProxy, Route 53 e CloudFront como parte do exe. |
| Lab | **Adiar** tratar Quick Tunnel / Cloudflare como malha de borda. O uso pontual já está na nota do card. |

**Porquê:** a borda deste lab é o Windows host (portproxy para o IP do WSL, que muda após `wsl --shutdown`). Colocar proxy de serviço ou DNS de cloud dentro do operador duplica o que o catalog item e o script IPv4 já cobrem.

**Gatilho (lab):** um dispositivo fora da LAN precisa alcançar 9Router ou OmniRoute de forma estável, e o Tunnel atual (CLI token / Quick Tunnel que não restaura) deixa de servir. Aí o desenho é operacional (como o operador sobe o túnel), não um novo produto de edge.

---

## 5. APIs e service layer

**Pôster:** REST, GraphQL, gRPC, Kong, Apigee, AWS API Gateway.

**Hoje:** o Z-Lab não é servidor HTTP (technologies §5). Fronteiras locais: `DockerCli`, `ServiceCatalogStore`, `LanExposeHelper`, e `openUrl` aberto pelo SO. No lab, a camada de API de modelos são os gateways habilitados (`category: gateway`). Templates desativados: `generic-api` (placeholder `nginx:alpine` na 8080) e `n8n` (também citado na camada de workflows).

| Sujeito | Veredito |
|---------|----------|
| Operador | **Rejeitar** REST, GraphQL, gRPC, Kong, Apigee e API Gateway dentro do Z-Lab. |
| Lab | **Adotar** 9Router e OmniRoute como a camada de API de modelos. **Adiar** `generic-api` e qualquer gateway novo até existir consumidor. |

**Porquê:** technologies §5 deixa explícito que não há superfície OpenAPI na V1. Os gateways já são o serviço que clientes (Cursor, zteam, browser) chamam. `generic-api` é placeholder para trocar `image` / portas no JSON — não é um contrato.

**Gatilho (lab):** um programa concreto precisa de uma API que não seja 9Router nem OmniRoute. Aí ativa-se ou edita-se `generic-api` no JSON (FR-CAT-06), sem servidor dentro do exe.

---

## 6. Messaging e workflows

**Pôster:** Apache Kafka, RabbitMQ, Amazon SQS, NATS, Temporal, Apache Pulsar.

**Hoje:** nenhum barramento no operador nem no catálogo. technologies §6: não introduzir message bus para o tamanho do catálogo (~10–30 itens). O fluxo de trabalho do time é o zteam — SA → TA → UX → SE → QA (`.zteam/README.MD` (`../../.zteam/README.MD`), topologia em `.zteam/langgraph/README.md` (`../../.zteam/langgraph/README.md`)). Isso é pipeline de desenvolvimento, não runtime do lab. No seed, `n8n` (`enabled: false`, nota “Automação / workflows HTTP”) é o único template de workflow. A nota de `redis` diz “Cache / filas”; o item continua desativado e pertence à camada de dados.

| Sujeito | Veredito |
|---------|----------|
| Operador | **Rejeitar** Kafka, RabbitMQ, SQS, NATS, Temporal e Pulsar. |
| Lab | **Adiar** `n8n` como automação HTTP local. **Rejeitar** barramento distribuído para um operador só. |

**Porquê:** o loop do operador é síncrono e por item (Iniciar, Parar, poll de 8s). O zteam já orquestra o trabalho de implementação via MCP / LangGraph de desenvolvimento; embutir Temporal ou Kafka no exe ou no lab não atende nenhum FR da V1.

**Gatilho (lab):** uma automação repetida (backup externo, webhook, encadeamento entre containers) não cabe num clique do painel nem num script solto. Aí avalia-se ativar `n8n`, não um cluster de mensageria.

---
