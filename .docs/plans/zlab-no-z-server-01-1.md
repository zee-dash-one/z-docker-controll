---
id: z-lab.zlab-no-z-server-01-1
title: "Z-Lab 2.0: monitor do z-server-01 (parte 1)"
summary: "Parte 1 de Z-Lab 2.0: monitor do z-server-01: Detalhes; 1. Dois lugares; 2. Login, sempre com usuário e senha."
kind: reference
tags: [z-lab, zlab, no, z, server]
status: stable
updated: 2026-10-19
parent: z-lab.zlab-no-z-server-01
---

# Z-Lab 2.0: monitor do z-server-01 (parte 1)

## Contexto

Parte 1 de 3 de [Z-Lab 2.0: monitor do z-server-01](zlab-no-z-server-01.md). Seções: Detalhes; 1. Dois lugares; 2. Login, sempre com usuário e senha.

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

## 1. Dois lugares

Hoje o `ZLab.exe` fala com `wsl docker` em `DockerCli.cs` (`../../src/ZLab.Core/Services/DockerCli.cs`). O catálogo em `config/services.default.json` (`../../config/services.default.json`) cria `9router` e `omniroute` com `docker run` no WSL, abre `localhost` e expõe a LAN com portproxy para o IP do WSL. O card Tailscale desse catálogo é um container só: `containerName` `tailscale-9router`, `TS_EXTRA_ARGS` com `tag:9router`, nota de porta 8443 para o OmniRoute.

No servidor o mesmo nome de produto já está em outra forma. Docker CE 29.9.1 e Compose v5.6.0. O arquivo em `/opt/zlab` tem seis serviços. Três sobem no `up` normal. Três só entram com `--profile tailnet`.

| Serviço | Perfil | Container | Imagem | Rede no servidor |
|---------|--------|-----------|--------|------------------|
| `9router` | padrão | `9router` | `decolua/9router:latest` | `20128:20128`, volume `9router-data` |
| `omniroute` | padrão | `omniroute` | `diegosouzapw/omniroute:latest` | `20129:20128`, volume `omniroute-data` |
| `mausbot` | padrão | `mausbot` | `ghcr.io/milind-soni/openmausbot:latest` | `network_mode: host`, volume `mausbot-data` |
| `tailscale` | `tailnet` | `tailscale` | `tailscale/tailscale:latest` | host, userspace, hostname `zlab`, `tag:zlab` |
| `tailscale-9router` | `tailnet` | `tailscale-9router` | `tailscale/tailscale:latest` | host, userspace, hostname `9router-serve`, `tag:ninerouter` |
| `tailscale-mausbot` | `tailnet` | `tailscale-mausbot` | `tailscale/tailscale:latest` | host, userspace, hostname `mausbot-serve`, `tag:mausbot` |

O nome do container coincide com o nome do serviço. O monitor usa essa lista fechada. Não há campo para inventar um sétimo nome.

O PC que abre o exe é o NBPITANG-491 (`192.168.2.36`, Wi-Fi). O shell desse PC é o Windows PowerShell 5: `;` separa comandos, `&&` não existe. O monitor herda essa restrição: atualizar um serviço são duas invocações, nunca uma string com `&&`.

---

## 2. Login, sempre com usuário e senha

Cada sessão pede usuário e senha. A chave SSH sozinha não abre o monitor. A chave `C:\Users\htzc\.ssh\id_ed25519_zserver` continua no PC para o uso humano já documentado no README do servidor; o `ZLab.exe` não a usa para entrar.

O alvo é fixo: `192.168.2.37`, porta 22. A conta que existe hoje é `melchior`. O diálogo ainda pede o usuário, para a sessão não nascer de um arquivo. A senha fica só na memória da sessão (buffer zerado ao fechar o exe ou ao encerrar a sessão). Não entra no Git, não entra em `%AppData%\ZLab\services.json`, não entra no seed `services.default.json`, não entra em log e não aparece em `argv`.

O pedido de senha usa um destes dois caminhos, os dois com a senha fora da linha de comando:

- um askpass de vida curta, ligado por `SSH_ASKPASS` e `SSH_ASKPASS_REQUIRE=force`, que recebe a senha do processo pai por handle herdado ou pela entrada padrão, nunca por argumento;
- uma API SSH dentro do processo, que recebe a senha em memória.

A invocação do cliente, quando o caminho for o `ssh.exe`, leva `PreferredAuthentications=password`, `PubkeyAuthentication=no` e `NumberOfPasswordPrompts=1`. Com isso a chave em disco não satisfaz o login. `StrictHostKeyChecking=yes`: a entrada já conhecida de `192.168.2.37` em `known_hosts` permanece; chave de host nova ou trocada interrompe a sessão.

`TS_AUTHKEY` fica nos `.env` do servidor (`/opt/zlab/tailscale/.env`, `tailscale-9router/.env`, `tailscale-mausbot/.env`), modo 600, fora do Git. O monitor não lê e não grava esses arquivos.

---
