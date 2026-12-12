---
id: z-lab.zlab-no-z-server-01-3
title: "Z-Lab 2.0: monitor do z-server-01 (parte 3)"
summary: "Parte 3 de Z-Lab 2.0: monitor do z-server-01: 7. Perfil tailnet, LAN e nomes HTTPS; 8. Ligar pela rede; 9. Desligar ou reiniciar; 10. O que sai do WSL."
kind: reference
tags: [z-lab, zlab, no, z, server]
status: stable
updated: 2026-10-19
parent: z-lab.zlab-no-z-server-01
---

# Z-Lab 2.0: monitor do z-server-01 (parte 3)

## Contexto

Parte 3 de 3 de [Z-Lab 2.0: monitor do z-server-01](zlab-no-z-server-01.md). Seções: 7. Perfil tailnet, LAN e nomes HTTPS; 8. Ligar pela rede; 9. Desligar ou reiniciar; 10. O que sai do WSL; 11. O que este plano não faz.

## 7. Perfil tailnet, LAN e nomes HTTPS

Os três nós Tailscale estão no perfil `tailnet`. Todo verbo Compose deles leva `--profile tailnet`. Exemplo, nó do 9Router:

```text
sudo -n /usr/bin/docker compose --profile tailnet --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml start tailscale-9router
sudo -n /usr/bin/docker compose --profile tailnet --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml pull tailscale-9router
sudo -n /usr/bin/docker compose --profile tailnet --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml up -d tailscale-9router
sudo -n /usr/bin/docker compose --profile tailnet --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml ps -a --format json tailscale-9router
sudo -n /usr/bin/docker compose --profile tailnet --project-directory /opt/zlab -f /opt/zlab/docker-compose.yml logs --tail 80 tailscale-9router
sudo -n /usr/bin/docker stats --no-stream --format {{.CPUPerc}}/{{.MemUsage}}/{{.PIDs}} tailscale-9router
```

O mesmo molde vale para `tailscale` e `tailscale-mausbot`. Parar troca `start` por `stop`. Criar é o `up -d` com o perfil. A auth key continua só no `.env` do nó; sem ela o `up -d` do perfil não autentica, e o monitor não pede a chave para completar.

Tailnet `mandrill-court.ts.net`. Cada nó publica só o 443 do próprio hostname, com o `serve.json` que já está no repositório do servidor. Sem Funnel.

| Nó | Tag | Nome HTTPS | O 443 encaminha para |
|----|-----|------------|----------------------|
| `tailscale` | `tag:zlab` | `https://zlab.mandrill-court.ts.net` | OmniRoute em `http://127.0.0.1:20129` |
| `tailscale-9router` | `tag:ninerouter` | `https://9router-serve.mandrill-court.ts.net` | 9Router em `http://127.0.0.1:20128` |
| `tailscale-mausbot` | `tag:mausbot` | `https://mausbot-serve.mandrill-court.ts.net` | MausBot em `http://127.0.0.1:8799` |

Em casa, na LAN, o monitor abre:

| Serviço | URL |
|---------|-----|
| 9Router | `http://192.168.2.37:20128` |
| OmniRoute | `http://192.168.2.37:20129` |
| MausBot | sem URL de LAN; de fora da máquina o caminho é `https://mausbot-serve.mandrill-court.ts.net` |

O aplicativo Tailscale não é instalado no Windows. O NBPITANG-491 usa o NetExtender em túnel dividido; o cliente Tailscale nesse PC conflita com esse túnel. Os três `https://*.mandrill-court.ts.net` são rótulos para um aparelho que já está nesta tailnet (a conferência no celular continua a tarefa 05 do servidor). Neste notebook o monitor não tenta resolver esses nomes como se o app estivesse instalado.

A tag do card antigo, `tag:9router`, e a porta 8443 não descrevem o servidor. A tag do nó do 9Router é `tag:ninerouter`. O OmniRoute na tailnet é o hostname `zlab`, não um segundo listener 8443.

---

## 8. Ligar pela rede

O botão Liga repete o pacote mágico de `scripts/wake-zserver.ps1` (`../../../z-server-01/scripts/wake-zserver.ps1`). Não usa senha e não usa SSH.

| Campo | Valor |
|-------|--------|
| MAC | `FC:AA:14:F9:80:D4` (`enp2s0`) |
| Transporte | UDP, porta 9 |
| Destino | broadcast `192.168.2.255` |
| Pacote | 6 bytes `FF`, mais o MAC repetido 16 vezes (102 bytes) |
| Onde nasce | no próprio processo (runspace PowerShell 5, ou o mesmo datagrama em C#). Sem caixa de comando |

O script de referência, no PC, espera o SSH por até 2 minutos, com pausa de 5 segundos entre tentativas, e sonda com a chave (`BatchMode`). O monitor espera o mesmo prazo e a mesma pausa, mas a sonda é a porta 22 aceitando conexão. Quando a porta responde, aí sim o diálogo pede usuário e senha. A chave não conclui o login.

O pacote só acorda a máquina se a placa já estiver armada (`Wake-on: g`, `wakeonlan: true` no netplan) e se a BIOS deixar. Essa conferência da BIOS (AC Back, ErP, ordem de boot) é a tarefa 08 do servidor e ainda está aberta. Sem ela, o botão envia o datagrama e o prazo de 2 minutos estoura.

---

## 9. Desligar ou reiniciar

Dois botões. Cada um pede confirmação na tela, com o nome da ação e o hostname, antes de enviar qualquer coisa.

| Botão | Texto da confirmação | Comando, depois do sim |
|-------|----------------------|------------------------|
| Desligar | Desligar o z-server-01 agora? O SSH cai e os containers param com o sistema. | `sudo shutdown -h now` |
| Reiniciar | Reiniciar o z-server-01 agora? O SSH cai. No boot o Docker sobe e os containers voltam por `restart: unless-stopped`. | `sudo reboot` |

Cancelar não envia comando. O perfil da seção 3 libera só esses dois de energia, além da observação e do Compose. Não libera shell de root. Não há terceiro botão (`halt`, `poweroff`, `systemctl reboot`, `shutdown -r`).

Com a máquina desligada, os botões de Compose, de leitura e de energia ficam inertes. O que permanece é o Liga da seção 8.

---

## 10. O que sai do WSL

Estes serviços passam a ser operados só no z-server-01:

- Não criar de novo 9Router, OmniRoute, MausBot nem sidecar Tailscale no Docker do WSL.
- Não usar portproxy para o IP do WSL nesses serviços. As portas 20128 e 20129 estão publicadas no próprio servidor.
- O card antigo do catálogo (um Tailscale, `tag:9router`, nota da porta 8443) não descreve o servidor.
- O MausBot que ainda aparecer em `docker ps` no WSL fica de fora do monitor. O pareamento que vale é o volume `mausbot-data` do servidor.

Postgres, Redis e o resto do catálogo com `enabled: false` continuam desativados. Não entram nesta versão. O loop do operador no WSL (Iniciar / Parar / poll / portproxy / Tunnel do card) permanece o comportamento da V1 até alguém implementar este plano e, se o comportamento da V1 mudar, atualizar a SPEC junto.

Depois da limpeza, o Docker do WSL fica com um único projeto, fora desta versão: um container Tailscale. O aplicativo Tailscale não entra no Windows, porque o NetExtender em túnel dividido conflita com ele. Esse container é o acesso da tailnet a partir do Windows. 9Router, OmniRoute e MausBot não voltam para o WSL. O jeito de entregar o tráfego no Windows (proxy em localhost ou portproxy de portas escolhidas, sem rota que tome o lugar do NetExtender) ainda não está fechado.

---

## 11. O que este plano não faz

- Não implementa o C# 2.0, não cria formulário, não troca `DockerCli` e não publica exe.
- Não edita `services.default.json` e não grava senha, usuário ou `TS_AUTHKEY` em JSON.
- Não desliga o container que ainda estiver no WSL e não apaga volume nenhum, nem no WSL nem no servidor.
- Não instala o aplicativo Tailscale no Windows.
- Não aplica, sozinho, o arquivo do sudoers: a lista da seção 3 é o contrato; quem for fechar o perfil no servidor tira o sudo genérico e o grupo `docker` com `visudo`, num passo separado, com a sessão SSH já aberta por outro caminho para não se trancar.
- Não marca a tarefa 08 da BIOS como feita. O botão Liga depende dela.

O aceite deste arquivo é o contrato estar escrito: usuário e senha em toda sessão, sudoers estreito, comandos prontos, leitura de uptime, carga, memória e disco, um serviço por vez do Compose em `/opt/zlab`, perfil `tailnet` nos três nós, URLs da LAN e os três nomes `mandrill-court.ts.net`, Wake-on-LAN no MAC e no broadcast já usados pelo script, desligar e reiniciar com confirmação, e o WSL fora do caminho desses serviços.
