✅ Validação

```bash
ls /etc/pve/nodes
hostname
hostname -f
pvesh get /cluster/resources
```
Resultado esperado:
- Apenas um node
- Status online
- Interface web sem ❓
- VMs e storages corretamente associados

🧹 Pós-correção = Backup da configuração (Recomendado)
```bash
tar czvf backup-etc-pve-$(date +%F).tar.gz /etc/pve
```