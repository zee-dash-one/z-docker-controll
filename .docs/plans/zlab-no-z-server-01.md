---
id: z-lab.zlab-no-z-server-01
title: "Z-Lab 2.0: monitor do z-server-01"
summary: "Status: plano do monitor (sem implementação) Exe: ZLab.exe, WinForms, .NET 8, neste repositório — .docs/technologies.md §1 Máquina: z-server-01 (../../../z-server-01/README.md) — Ubuntu,"
kind: index
tags: [z-lab, zlab, no, z, server]
status: stable
updated: 2026-10-19
parent: z-lab
---

# Z-Lab 2.0: monitor do z-server-01

## Contexto

**Status:** plano do monitor (sem implementação)  
**Exe:** `ZLab.exe`, WinForms, .NET 8, neste repositório — [`.docs/technologies.md`](../technologies.md) §1  
**Máquina:** z-server-01 (`../../../z-server-01/README.md`) — Ubuntu, `melchior`, `192.168.2.37`, Compose em `/opt/zlab`  
**Fonte do que roda:** `zlab/docker-compose.yml` (`../../../z-server-01/zlab/docker-compose.yml`) (projeto `zlab`), já copiado em `/opt/zlab`  
**Fora deste arquivo:** código C#, edição de `config/services.default.json` (`../../config/services.default.json`), desligar container no WSL

A SPEC v0.5 (`docs/SPEC-ZLAB.md` (`../../docs/SPEC-ZLAB.md`)) descreve o operador atual, que fala com o Docker do WSL. Este arquivo é o contrato da versão seguinte. Não substitui a SPEC; quem for implementar o 2.0 parte daqui e só altera a SPEC quando o comportamento da V1 mudar de propósito.

O Z-Lab 2.0 continua um programa C# de bandeja. O alvo passa a ser o z-server-01. O engine Docker do WSL deixa de ser o lugar do 9Router, do OmniRoute, do MausBot e do Tailscale.

## Detalhes

```mermaid
flowchart LR
  zlab[ZLab2.exe]
  zlab -->|usuario e senha| ssh[comandos prontos]
  ssh --> server[z-server-01]
  wol[WakeOnLan] --> server
  server --> compose["/opt/zlab compose"]
  server --> host[CPU memoria disco]
```

---

## Partes

| Parte | Quando ler |
| --- | --- |
| [Z-Lab 2.0: monitor do z-server-01 (parte 1)](zlab-no-z-server-01-1.md) | Detalhes; 1. Dois lugares; 2. Login, sempre com usuário e senha |
| [Z-Lab 2.0: monitor do z-server-01 (parte 2)](zlab-no-z-server-01-2.md) | 3. Lista fechada no sudoers; 4. Acesso sem caixa de comando livre; 5. Observabilidade do servidor; 6. Gestão dos containers do Compose |
| [Z-Lab 2.0: monitor do z-server-01 (parte 3)](zlab-no-z-server-01-3.md) | 7. Perfil tailnet, LAN e nomes HTTPS; 8. Ligar pela rede; 9. Desligar ou reiniciar; 10. O que sai do WSL; 11. O que este plano não faz |
