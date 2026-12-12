---
id: z-lab
title: "z-lab: mapa da documentação"
summary: "Raiz da documentação do z-lab: requisitos, tecnologias, UI/UX, specs dos módulos do app de bandeja e plano de backup. Comece aqui."
kind: index
tags: [mapa, z-lab]
status: stable
updated: 2026-12-12
---

# z-lab: mapa da documentação

## Contexto

Documentação do z-lab, o app de bandeja que opera o ambiente Docker e o WSL. Os requisitos e as specs dos módulos estão aqui; as decisões de tecnologia e de interface apoiam a implementação. Consulte com `python3 zk find --q "termo"`, `python3 zk show ID --toc` e `python3 zk show ID --section ANCORA`; sem o comando no PATH, use `python3 zk`.

| Documento | O que é |
| --- | --- |
| [Plano: anti-flicker + backup diário + status na tray](plans/flicker-and-daily-backup.md) | Status: aguardando confirmação para implementar… |
| [Roteiro de decisão: pilha 2026 vs Z-Lab](plans/stack-2026-decision.md) | Status: registro de decisão (sem implementação)… |
| [Z-Lab 2.0: monitor do z-server-01](plans/zlab-no-z-server-01.md) | Status: plano do monitor (sem implementação) Exe:… |
| [Requirements: Z-Lab 2.0](requirements.md) | Status: Alinhado ao monitor do z-server-01 Authority:… |
| [Spec: backup-data](specs/backup-data.spec.md) | Slug: backup-data Title: Retired from the exe —… |
| [Spec: catalog-store](specs/catalog-store.spec.md) | Slug: catalog-store Title: Closed service list in code;… |
| [Spec: docker-ops](specs/docker-ops.spec.md) | Slug: docker-ops Title: Closed Compose commands on… |
| [Spec: exit-shutdown](specs/exit-shutdown.spec.md) | Slug: exit-shutdown Title: Leave the server running;… |
| [Spec: lan-expose](specs/lan-expose.spec.md) | Slug: lan-expose Title: LAN URLs on the server; no… |
| [Spec: status-notify](specs/status-notify.spec.md) | Slug: status-notify Title: Poll plus transition… |
| [Spec: tray-panel-ui](specs/tray-panel-ui.spec.md) | Slug: tray-panel-ui Title: Tray, six cards, host strip,… |
| [Z-Lab — Débito e dúvidas](tech-debt.md) | A suíte dotnet test ZLab.sln -c Release no SDK do WSL… |
| [Technologies: Z-Lab 2.0](technologies.md) | Authority: docs/SPEC-ZLAB.md Product: ZLab.exe —… |
| [Z-Lab 2.0 — Todo](todo.md) | Authority: docs/SPEC-ZLAB.md Debt and open questions: |
| [UI / UX — Z-Lab 2.0](ui-ux.md) | Authority: docs/SPEC-ZLAB.md UI stack: .NET 8 WinForms… |
