- 7 instances after creating a cluster
![](https://github.com/jamongx/twitter-clone/blob/main/docs/images/ec2_7_instances.jpg)

- Check deployment to delete
```
[root@k8s-server ~]# kubectl get all
NAME                                        READY   STATUS    RESTARTS   AGE
pod/jamongx-user-service-544d74d6fb-89mj8   1/1     Running   0          20h
pod/jamongx-user-service-544d74d6fb-g6gr2   1/1     Running   0          20h
pod/jamongx-user-service-544d74d6fb-h6mkj   1/1     Running   0          20h

NAME                      TYPE           CLUSTER-IP      EXTERNAL-IP                                                               PORT(S)          AGE
service/jamongx-service   LoadBalancer   10.100.135.37   a7977bb55b0e34edaaad494218c4e4fb-1272622718.us-east-2.elb.amazonaws.com   8080:31119/TCP   4d21h
service/kubernetes        ClusterIP      10.100.0.1      <none>                                                                    443/TCP          5d11h

NAME                                   READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/jamongx-user-service   3/3     3            3           4d21h

NAME                                              DESIRED   CURRENT   READY   AGE
replicaset.apps/jamongx-user-service-544d74d6fb   3         3         3       3d12h
replicaset.apps/jamongx-user-service-78ddf66b46   0         0         0       4d21h
replicaset.apps/jamongx-user-service-84fdbbf8d    0         0         0       4d12h
replicaset.apps/jamongx-user-service-855c78db76   0         0         0       4d21h
```
- Delete deployment
```
[root@k8s-server ~]# kubectl delete deployment.apps/jamongx-user-service
deployment.apps "jamongx-user-service" deleted

[root@k8s-server ~]# kubectl get all
NAME                      TYPE           CLUSTER-IP      EXTERNAL-IP                                                               PORT(S)          AGE
service/jamongx-service   LoadBalancer   10.100.135.37   a7977bb55b0e34edaaad494218c4e4fb-1272622718.us-east-2.elb.amazonaws.com   8080:31119/TCP   4d21h
service/kubernetes        ClusterIP      10.100.0.1      <none>
```

- Delete Service
```
[root@k8s-server ~]# kubectl delete service/jamongx-service
service "jamongx-service" deleted

[root@k8s-server ~]# kubectl get all
NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.100.0.1   <none>        443/TCP   5d11h
```

- Delete Cluster
```
[root@k8s-server ~]# kubectl get nodes
NAME                                           STATUS   ROLES    AGE   VERSION
ip-192-168-1-80.us-east-2.compute.internal     Ready    <none>   20h   v1.25.13-eks-43840fb
ip-192-168-84-237.us-east-2.compute.internal   Ready    <none>   20h   v1.25.13-eks-43840fb

[root@k8s-server ~]# eksctl delete cluster jamongx --region us-east-2
```

- 2 instances after deleting the cluster
![](https://github.com/jamongx/twitter-clone/blob/main/docs/images/ec2-cluster-nodes-terminated.jpg)