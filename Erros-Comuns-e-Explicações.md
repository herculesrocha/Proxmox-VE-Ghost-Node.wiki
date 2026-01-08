❌ pvecm status retorna erro
```text
corosync.conf does not exist
```
✔ Esperado em nó único. \
Esse comando só é válido em ambientes com cluster configurado.

❌ mv retorna "Directory not empty" \
✔ Indica que o destino já contém dados válidos. \
Nunca forçar merge de diretórios em /etc/pve.

❌ hostname -f falha - Name or service not known \
✔ Inconsistência em /etc/hosts.