https://randomkeygen.com/



sudo chown - R  1000:1000 n8n-data

sudo chmod 600 n8n-data/config

# WARNING Memory overcommit must be enabled! Without it, a background save or replication may fail under low memory condition. Being disabled, it can also cause failures without low memory condition, see https://github.com/jemalloc/jemalloc/issues/1328. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.

```
sudo sysctl vm.overcommit_memory=1

o abrir el siguiente archivo:
sudo /etc/sysctl.conf

y agregar al final:

vm.overcommit_memory = 1

```
