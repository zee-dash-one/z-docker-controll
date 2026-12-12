---
id: z-lab.zlab-no-z-server-01-2
title: "Z-Lab 2.0: monitor do z-server-01 (parte 2)"
summary: "Parte 2 de Z-Lab 2.0: monitor do z-server-01: 3. Lista fechada no sudoers; 4. Acesso sem caixa de comando livre; 5. Observabilidade do servidor; 6. Gestão dos containers do Compose."
kind: reference
tags: [z-lab, zlab, no, z, server]
status: stable
updated: 2026-10-19
parent: z-lab.zlab-no-z-server-01
---

# Z-Lab 2.0: monitor do z-server-01 (parte 2)

## Contexto

Parte 2 de 3 de [Z-Lab 2.0: monitor do z-server-01](zlab-no-z-server-01.md). Seções: 3. Lista fechada no sudoers; 4. Acesso sem caixa de comando livre; 5. Observabilidade do servidor; 6. Gestão dos containers do Compose.

## 3. Lista fechada no sudoers

Observar a máquina, controlar os serviços do Compose e criar um container que já está no arquivo cabem no perfil. Apagar container, volume, imagem ou o arquivo Compose fica de fora. O grupo `docker` é largo demais para isso: quem está no grupo fala com o socket e consegue `docker rm` sem passar pelo sudo. A trava do perfil é o sudoers, não a associação solta ao socket.

Hoje, no servidor, as duas coisas largas existem: `melchior` está no grupo `docker`, e `/etc/sudoers.d/melchior-nopasswd` concede sudo sem senha para o resto. Enquanto isso for verdade, uma sessão SSH interativa ignora qualquer lista estreita. O perfil do monitor só segura de verdade quando esse arquivo genérico sai e a conta deixa o grupo `docker`. O exe, mesmo antes disso, só emite os argv desta seção.

A conta do monitor chama Docker e energia com `sudo`. A lista é `NOPASSWD` só para os comandos abaixo, para a senha da sessão SSH não ser reenviada. Não há `ALL`. Não há curinga que aceite `down`, `rm`, `prune` ou um shell. `visudo` confere a sintaxe no servidor. Os caminhos são os que `command -v` devolver no Ubuntu 26.04 (`docker`, `uptime`, `cat`, `free`, `df`, `shutdown`, `reboot`). Se `reboot` for link para `systemctl`, a entrada nomeia esse caminho invocado pelo botão, não um `systemctl *`.

Prefixo Compose, serviços padrão (`9router`, `omniroute`, `mausbot`):

```text
/usr/bin/docker compose --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml
```

O mesmo prefixo com `--profile tailnet` logo após `compose`, para `tailscale`, `tailscale-9router` e `tailscale-mausbot`. Sem esse perfil o Compose não enxerga os três nós, e um `up -d` não os cria.

| Botão | Argumentos permitidos | O que faz |
|-------|----------------------|-----------|
| Subir | `start <serviço>` | Liga um container que já existe |
| Parar | `stop <serviço>` | Para esse container; o volume fica |
| Atualizar | `pull <serviço>`, depois `up -d <serviço>` | Duas chamadas. A segunda só sai se o pull terminar com código 0. O `up -d` recria o container se a imagem mudou; o volume nomeado permanece |
| Criar | `up -d <serviço>` | Cria o serviço que já está no arquivo e ainda não tem container |
| Estado | `ps -a --format json <serviço>` | Estado desse serviço, inclusive parado |
| Log | `logs --tail 80 <serviço>` | Últimas 80 linhas, uma leitura só, sem `-f` |
| Uso | `docker stats --no-stream --format {{.CPUPerc}}/{{.MemUsage}}/{{.PIDs}} <serviço>` | Uma amostra. Fora do `compose`, no binário `docker` |

`<serviço>` é um dos seis nomes da tabela da seção 1. O programa concatena só esses identificadores. Uso:

```text
/usr/bin/docker stats --no-stream --format {{.CPUPerc}}/{{.MemUsage}}/{{.PIDs}} 9router
```

Observar a máquina, também na lista, uma forma por leitura:

```text
/usr/bin/uptime
/usr/bin/cat /proc/loadavg
/usr/bin/free -h
/usr/bin/df -h /
/usr/bin/df -h /var/lib/docker
/usr/bin/df -h /data
```

`/data` ainda não está montado (Hitachi `sdb`, tarefa 06). A leitura de `/data` só entra quando o ponto de montagem existir; até lá o painel mostra a ausência, sem criar o diretório.

Energia, só estas duas linhas (seção 9):

```text
/usr/sbin/shutdown -h now
/usr/sbin/reboot
```

Fora da lista, e portanto sem botão e sem argv gerável:

- `docker compose down`, `docker compose rm`, `docker rm`, `docker stop` solto
- `docker volume rm`, `docker volume prune`
- `docker image rm`, `docker image prune`, `docker system prune`
- `docker exec` (seria um shell dentro do container)
- apagar ou reescrever `/opt/zlab/docker-compose.yml`
- ler ou gravar `TS_AUTHKEY`
- `sudo -i`, `sudo su`, `sudo bash`, `sudo sh`, qualquer shell de root

Os volumes que o perfil não apaga: `9router-data`, `omniroute-data`, `mausbot-data`, `tailscale-state`, `tailscale-9router-state`, `tailscale-mausbot-state`.

---

## 4. Acesso sem caixa de comando livre

A pessoa aperta botão. Não digita shell.

O executor preferido é um runspace do Windows PowerShell 5 hospedado no processo. Cada botão dispara um script fixo, sem caixa de texto e sem pipeline montado pelo operador. O Wake-on-LAN cabe inteiro nesse runspace: é UDP local, o mesmo pacote da seção 8.

O exe é `net8.0-windows`. O PowerShell 5.1 é .NET Framework. Se o processo não conseguir carregar esse runspace, o fallback é `ssh.exe` com argumentos fixos: usuário, host, opções da seção 2, e um único comando remoto escolhido na tabela da seção 3. Nos dois caminhos a lista é fechada. Não existe campo para um comando novo.

O comando remoto não pede TTY (`-t` fica de fora). Não há `bash -lc` com uma string livre no meio.

---

## 5. Observabilidade do servidor

O painel lê a máquina no intervalo que o operador já usa (`pollSeconds`, padrão 8, em `settings` do catálogo). Cada tick é uma leitura pronta, não um script colado na hora:

| Leitura | Comando | O que o painel mostra |
|---------|---------|------------------------|
| Tempo ligado e carga | `uptime` | Há quanto tempo a máquina está no ar, usuários, carga de 1, 5 e 15 minutos |
| Carga crua | `cat /proc/loadavg` | Os três números, mais o processo em execução |
| Memória | `free -h` | Total, usado, livre, cache |
| Disco `/` | `df -h /` | LV `ubuntu-lv`, 50 GB, ext4 |
| Disco do Docker | `df -h /var/lib/docker` | LV `docker-lv`, 150 GB |
| Disco de dados | `df -h /data` | Quando `/data` existir |

CPU e carga vêm dessas duas primeiras linhas. Não há agente, Prometheus nem Grafana: o contrato do dia a dia continua sendo leitura pontual mais o log e o `stats` por serviço (technologies §1 e o registro [stack-2026-decision.md](stack-2026-decision.md) §11). Health HTTP/TCP de cada porta continua fora, como já está na SPEC (RF20).

---

## 6. Gestão dos containers do Compose

A pasta de trabalho remota é `/opt/zlab`. O `-f` e o `--project-directory` vão em todo argv, para o comando não depender do diretório em que o SSH caiu. O plugin é `docker compose` (com espaço).

Um card por serviço, com os sete botões da seção 3. Exemplo fechado, 9Router:

```text
sudo -n /usr/bin/docker compose --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml start 9router
sudo -n /usr/bin/docker compose --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml stop 9router
sudo -n /usr/bin/docker compose --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml pull 9router
sudo -n /usr/bin/docker compose --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml up -d 9router
sudo -n /usr/bin/docker compose --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml ps -a --format json 9router
sudo -n /usr/bin/docker compose --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml logs --tail 80 9router
sudo -n /usr/bin/docker stats --no-stream --format {{.CPUPerc}}/{{.MemUsage}}/{{.PIDs}} 9router
```

`start` falha se o container ainda não foi criado. O botão Criar é o `up -d` dessa lista. Atualizar é o `pull` e, em seguida, o mesmo `up -d`. Não há `compose down`.

O MausBot no servidor escuta em `127.0.0.1:8799` (UI) e `127.0.0.1:8800` (webhooks). Essas portas não são URL da LAN.

---
