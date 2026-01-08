# Diagnóstico Inicial — Proxmox VE

## 1️⃣ Verificar hostname
```bash
hostname
hostname -f
```
Falha no hostname -f indica erro em /etc/hosts

2️⃣ Verificar resolução local
```bash
cat /etc/hosts
```
Formato esperado:
```text
IP_DO_HOST fqdn_do_node nome_do_node
```