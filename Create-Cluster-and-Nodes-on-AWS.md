# Create eksctl_role including the below 4 policy and save
- AdministratorAccess
- AmazonEC2FullAccess
- AWSCloudFormationFullAccess
- AMFullAccess
- AWS -> IAM Dashboard -> Access management -> Role
![](https://github.com/jamongx/twitter-clone/blob/main/docs/images/eksctl_role.jpg)

# Apply the created eksctl_role
- EC2 -> K8s instance -> Action -> Security -> Modify IAM role
![](https://github.com/jamongx/twitter-clone/blob/main/docs/images/modify_IAM_role.jpg)

# Create cluster and nodes
```
sample:
eksctl create cluster --name cluster-name  \
--region region-name \
--node-type instance-type \
--nodes-min 2 \
--nodes-max 2 \ 
--zones <AZ-1>,<AZ-2>


execute:
eksctl create cluster --name jamongx  \
--region us-east-2 \
--node-type t2.small \
```

# cat /root/.kube/config
```
[root@ip-172-31-11-7 ~]# cat /root/.kube/config
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: 
    server: https://58C05B8C70E2059FBDDC91367EB8A22A.gr7.us-east-2.eks.amazonaws.com
  name: jamongx.us-east-2.eksctl.io
contexts:
- context:
    cluster: jamongx.us-east-2.eksctl.io
    user: i-064e5706461b4a331@jamongx.us-east-2.eksctl.io
  name: i-064e5706461b4a331@jamongx.us-east-2.eksctl.io
current-context: i-064e5706461b4a331@jamongx.us-east-2.eksctl.io
kind: Config
preferences: {}
users:
- name: i-064e5706461b4a331@jamongx.us-east-2.eksctl.io
  user:
    exec:
      apiVersion: client.authentication.k8s.io/v1beta1
      args:
      - eks
      - get-token
      - --output
      - json
      - --cluster-name
      - jamongx
      - --region
      - us-east-2
      command: aws
      env:
      - name: AWS_STS_REGIONAL_ENDPOINTS
        value: regional
      provideClusterInfo: false
[root@ip-172-31-11-7 ~]# 
```


# Check the created cluster including eksctl_role from Stacks
- AWS -> CloudFormation
![](https://github.com/jamongx/twitter-clone/blob/main/docs/images/cloudformation_stacks.jpg)
- The created cluster (work nodes)
![](https://github.com/jamongx/twitter-clone/blob/main/docs/images/clusters_in_aws_ec2.jpg)