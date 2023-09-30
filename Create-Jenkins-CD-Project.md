1. Dashboard -> New Item -> Name: `Twitter_Clone_User_Service_CD_Job` -> Freestyle project

2. Description -> `Deploy on Kubernetes`

3. Source Code Management -> None

4. Post-build Actions -> Send build artifacts over SSH

5. SSH Publisher -> SSH Sever Name -> `ansible-server`

6. Exec command: `ansible-playbook -i /opt/docker/hosts /opt/docker/kube_deploy.yml;`