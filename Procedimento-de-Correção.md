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
Caso ocorrido

Diretório contém apenas:
```pgsql
qemu-server/   (vazio)
```
Remoção segura:
- Se contiver apenas qemu-server vazio:
```bash
rmdir /etc/pve/nodes/NODE_FANTASMA/qemu-server
rmdir /etc/pve/nodes/NODE_FANTASMA
```
4️⃣ Reiniciar serviços
```bash
systemctl restart pve-cluster
systemctl restart pvedaemon
systemctl restart pveproxy

```

✅ Validação

```bash
ls /etc/pve/nodes
hostname
hostname -f
pvesh get /cluster/resources
```
Resultado esperado: \
Apenas um node \
Status online \
Interface web sem ❓ \
VMs e storages corretamente associados \