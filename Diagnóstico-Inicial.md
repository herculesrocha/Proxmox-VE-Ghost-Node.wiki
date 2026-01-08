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
Exemplo:
```text
127.0.0.1 localhost
192.168.126.48 proxmox.exemplo.com proxmox
```

3️⃣ Verificar nodes conhecidos
```bash
ls /etc/pve/nodes
```
Mais de um diretório indica ghost node

4️⃣ Verificar recursos
```bash
pvesh get /cluster/resources
```
Procure por:
status: unknown
VMs e storages em nodes diferentes
unknown indica inconsistência estrutural

```yaml
## 📄 Página 3 — Procedimento de Correção

**Arquivo:** `Procedimento-de-Correcao.md`

```md
# Procedimento de Correção — Ghost Node

⚠️ Não reinicie o host durante o procedimento.

---

## 🎯 Estratégia

Manter como node oficial aquele onde **já estão as VMs**.

---

## 1️⃣ Ajustar hostname
```bash
hostnamectl set-hostname NOME_CORRETO_DO_NODE

```

---
