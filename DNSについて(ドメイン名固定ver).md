# podにアクセスする際に，ドメイン名にてアクセスできるようにする


基本的に以下URLの内容をよしなに変えてデモをする．  
https://kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/  
なのでmacでminikubeを使用している前提で進める．

## serviceの立ち上げ編

これがpodの立ち上げ．  
`$ kubectl run web --image=gcr.io/google-samples/hello-app:1.0 --port=8080`  
`$ kubectl expose deployment web --target-port=8080 --type=NodePort`

こっちがpodの公開となる．  
`$ kubectl run web2 --image=gcr.io/google-samples/hello-app:2.0 --port=8080`  
`$ kubectl expose deployment web2 --target-port=8080 --type=NodePort`

上記2つでpodの立ち上げと公開までできている．`$ kubectl get pod`で確認できる．

## ingressの設定編
以下を適当な名前で保存しapplyで適応する．

```
apiVersion: networking.k8s.io/v1beta1 # for versions before 1.14 use extensions/v1beta1
kind: Ingress
metadata:
  name: example-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$1
spec:
 rules:
 - host: hello-world1.info
   http:
     paths:
     - path: /v1
       backend:
         serviceName: web
         servicePort: 8080
     - path: /v2
       backend:
         serviceName: web2
         servicePort: 8080
```

今回は`example-ingress.yaml`という名前で保存したので  
`$ kubectl apply -f example-ingress.yaml`  
これで設定が反映される．

## DNS設定編

これはDNSの設定を本当はするべきだが，今回は検証ということで`$ sudo vim /etc/hosts`で
```
192.168.99.103 hello-world1.info
```
を追記する．  
`192.168.99.103`の部分は`minikube ip`で出てきたものによしなに変更する．

実際にブラウザからURLで参照し，  
v1とv2に変更するとドメイン名でアクセスできていることがわかる．  
`curl hello-world1.info/v1`とかで確認できると思われる．  

---
こっちはDNSをそれぞれ指定しなくても良いので楽ではあるが，URLが長くなる傾向にある．