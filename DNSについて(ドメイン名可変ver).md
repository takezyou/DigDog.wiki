# podにアクセスする際に，ドメイン名にてアクセスできるようにする


基本的に以下URLの内容をよしなに変えてデモをする
https://kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/

## serviceの立ち上げから

`kubectl run web --image=gcr.io/google-samples/hello-app:1.0 --port=8080`  
`kubectl expose deployment web --target-port=8080 --type=NodePort`

`kubectl run web2 --image=gcr.io/google-samples/hello-app:2.0 --port=8080`
`kubectl expose deployment web2 --target-port=8080 --type=NodePort`

##
途中ですが一旦ここまで