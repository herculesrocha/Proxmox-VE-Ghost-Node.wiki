# Ghost Node — Rename Incorreto de Node no Proxmox VE

## 📌 Descrição

O Proxmox VE **não suporta renomeação de node em produção** apenas alterando o hostname do sistema.  
Quando isso é feito parcialmente, ocorre uma inconsistência entre:

- Hostname do sistema
- Resolução local
- Metadados do Proxmox (`/etc/pve`)
- pmxcfs

O resultado é a criação de um **node fantasma (ghost node)**.

---

## 🔍 Sintomas Comuns

- Ícones ❓ cinza na interface web
- Node com status `unknown`
- Storages em um node
- VMs em outro
- VMs ainda acessíveis via SSH
- VMs inacessíveis via navegador
- Node “novo” que não existia antes

---

## ⚠️ Impacto

- Gerenciamento inconsistente
- Risco operacional
- Impossibilidade de migração
- Falhas em comandos administrativos
