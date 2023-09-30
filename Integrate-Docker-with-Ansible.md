# On Docker Server
- Create ansadmin
- Add ansadmin to sudoers files
- Enable password based login
```
# sudo su -

[root@docker-server ~]# adduser ansadmin
[root@docker-server ~]# passwd ansadmin

[root@docker-server ~]# visudo
## Same thing without a password
# %wheel        ALL=(ALL)       NOPASSWD: ALL
ansadmin        ALL=(ALL)       NOPASSWD: ALL --> added

[root@docker-server ~]# grep Password /etc/ssh/sshd_config
PasswordAuthentication yes -> already enable
```

# On Ansible Server
- Add to hosts file
- Copy ssh keys
```
[root@ansible-server ~]# vim /etc/ansible/hosts
172.31.25.246 -> docker host internal ip address

[root@ansible-server ~]# sudo su - ansadmin

[ansadmin@ansible-server ~]$ ssh-copy-id 172.31.25.246 -> docker host internal ip address
yes
ansadmin password: 1234

[ansadmin@ansible-server ~]$ cd .ssh

[ansadmin@ansible-server ~]$ ls
id_rsa  id_rsa.pub  known_hosts

[ansadmin@ansible-server ~]$ pwd
/home/ansadmin/.ssh

[ansadmin@ansible-server ~]$ cat id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCulL70GF7c/setxkXrsuBt4PMxPFe2+aD9frkl3wM6oswuu+fV8nFCytIh0294Z+MHXU4UNHFJwah6bgDg70RblPLAsVmD863aA9x7GOu0FsiLScM1eOrTlKuWLBSTL2z+pfG5l+8a3+8c0vtRTuoGF9piNu8YBPb6yAGJJLQQJWfSBhDKlqcYacXGiYdK2/WAr36azv3d+fFLjnFA48aZ/CkVnck8E882GsOqIso0Qfj/pkpyBfkSjxl1wrl12Og+MlNde41+ub29HJlQsNLogTWrd6GY4pad0sgumDB6KfWLLXCHso9/NUwB9IJUJ04KBlemuwMXwLHQpXi1lyL9 ansadmin@ansible-server
```


# On Docker Server
- Check authorized_keys
```
[root@docker-server ~]# sudo su - ansadmin

[ansadmin@docker-server root]$ cd .ssh

[ansadmin@docker-server root]$ pwd
/home/ansadmin/.ssh

[ansadmin@docker-server root]$ ll
total 4
-rw------- 1 ansadmin ansadmin 405 Sep 22 18:41 authorized_keys

[ansadmin@docker-server root]$ cat authorized_keys
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCulL70GF7c/setxkXrsuBt4PMxPFe2+aD9frkl3wM6oswuu+fV8nFCytIh0294Z+MHXU4UNHFJwah6bgDg70RblPLAsVmD863aA9x7GOu0FsiLScM1eOrTlKuWLBSTL2z+pfG5l+8a3+8c0vtRTuoGF9piNu8YBPb6yAGJJLQQJWfSBhDKlqcYacXGiYdK2/WAr36azv3d+fFLjnFA48aZ/CkVnck8E882GsOqIso0Qfj/pkpyBfkSjxl1wrl12Og+MlNde41+ub29HJlQsNLogTWrd6GY4pad0sgumDB6KfWLLXCHso9/NUwB9IJUJ04KBlemuwMXwLHQpXi1lyL9 ansadmin@ansible-server
```

# On Ansible Server
- Test the connection
```
[ansadmin@ansible-server ~]$ ansible all -m ping

[WARNING]: Platform linux on host 172.31.25.246 is using the discovered Python interpreter at /usr/bin/python, but future
installation of another Python interpreter could change this. See
https://docs.ansible.com/ansible/2.9/reference_appendices/interpreter_discovery.html for more information.
172.31.25.246 | SUCCESS => {
   "ansible_facts": {
       "discovered_interpreter_python": "/usr/bin/python"
   },
   "changed": false,
   "ping": "pong"
}


[ansadmin@ansible-server ~]$ ansible all -m command -a uptime

[WARNING]: Platform linux on host 172.31.25.246 is using the discovered Python interpreter at /usr/bin/python, but future
installation of another Python interpreter could change this. See
https://docs.ansible.com/ansible/2.9/reference_appendices/interpreter_discovery.html for more information.
172.31.25.246 | CHANGED | rc=0 >>
18:47:45 up 17:55,  2 users,  load average: 0.00, 0.00, 0.00
```