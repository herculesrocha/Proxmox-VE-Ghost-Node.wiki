1️⃣ Ajustar hostname
```bash
hostnamectl set-hostname NOME_CORRETO_DO_NODE
```

2️⃣ Ajustar <mark>/etc/hosts</mark>

Remover qualquer referência a nomes antigos ou inválidos.

3️⃣ Inspecionar o node fantasma e Remover node fantasma
```bash
ls -l /etc/pve/nodes/NODE_FANTASMA
```
Caso comum

Diretório contém apenas:
```pgsql
qemu-server/   (vazio)
```
Remoção segura:
```bash
rmdir /etc/pve/nodes/NODE_FANTASMA/qemu-server
rmdir /etc/pve/nodes/NODE_FANTASMA
```