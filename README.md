





para ejecutar ansible desde el coordinador, pasando la ip objetivo como parametro:
<code>
ansible-playbook -i inventory.ini deploy_tpot.yml -e "target_ip=192.168.1.50"
</code>
