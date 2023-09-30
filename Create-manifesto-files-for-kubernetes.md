# Location of the manifesto files
```
[root@k8s-server ~]# pwd
/root
```

# user-service-deployment.yml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jamongx-user-service
  labels:
     app: user-service

spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service

  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
      - name: user-service
        image: jamongx/twitter-clone-user-service
        imagePullPolicy: Always
        ports:
        - containerPort: 8080
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
```

# user-service-service.yml
```
apiVersion: v1
kind: Service
metadata:
  name: jamongx-service
  labels:
    app: user-service
spec:
  selector:
    app: user-service

  ports:
    - port: 8080
      targetPort: 8080

  type: LoadBalancer
```