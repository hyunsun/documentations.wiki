---
layout: post
title:  "title"
date:   2018-07-12 11:00:00 +0900
author: "문현선"
---

<p>by 문현선(<a href="mailto:hyunsun.moon@sk.com">hyunsun.moon@sk.com</a>)</p>
이번 포스트에서는 TACO로 구축한 오픈스택을 외부에 서비스하는 방법에 대해 알아보겠습니다. TACO가 K8S를 이용해 오픈스택을 구축하고 운영하는 플랫폼이란 건 이제 다들 아시죠? 기본적으로 TACO는 오픈스택의 모든 구성 요소를 다양한 형태의 K8S 리소스로 구현하고 있는데요, 이렇게 K8S로 배포한 응용 서비스는 특별한 설정 없이는 K8S 클러스터 내에서만 접근이 가능하게 됩니다. 때문에 외부에서 접근이 필요한 오픈스택 서비스의 API endpoint들은 부가적으로 K8S가 제공하는 다음의 리소스들을 이용해 클러스터 밖에서도 접근이 가능하도록 노출시켜줘야 합니다.
* Node Port
* Ingress

지금부터 TACO의 관점에서 위 두 가지 방법에 대해 좀 더 자세히 살펴보고, 여러분의 환경에는 어떤 방법과 설정이 적합한지에 대해서도 한번 고민해 보겠습니다. 참고로, 아래 설명에 사용된 Kubernetes 버전은  v1.10.4이고 kube-proxy는 iptables 모드로 설정했습니다.
## Node Port
Node port는 클러스터를 구성하는 노드의 IP와 port를 통해 K8S로 배포한 응용에 접근할 수 있게 하는 서비스 리소스의 한 종류입니다. Keystone API를 통해 자세히 한번 살펴보겠습니다. 먼저, 아래처럼 K8S 클러스터에 OpenStack Helm을 이용해 Keystone을 배포 해 봅니다. Keystone을 배포하는데 필요한 rabbitmq, memcached, mariadb도 초간단 모드로 함께 배포하겠습니다.
```
$ helm install openstack-helm/rabbitmq \
  --namespace=openstack \
  --name=rabbitmq \
  --set volume.enabled=false \
  --set pod.replicas.server=1

$ helm install openstack-helm/memcached \
  --namespace=openstack \
  --name=memcached

$ helm install openstack-helm/mariadb \
  --namespace=openstack \
  --name=mariadb \
  --set volume.enabled=false

$ helm install openstack-helm/keystone \
  --namespace=openstack \
  --name=keystone \
  --set network.api.ingress.public=false \
  --set pod.replicas.api=3
  ```
배포를 모두 완료한 후 아래처럼 kubectl로 pod 목록을 조회해 보면 keystone-api pod가 3개 생성되었고 각각의 pod가 IP를 할당 받은 것을 확인할 수 있습니다. Pod IP는 클러스터 내에서는 어디서든 접근이 가능합니다. 
```
[centos@hyunsun-deployer ~]$ kubectl get po -n openstack -o wide
NAME                                           READY     STATUS    RESTARTS   AGE       IP               NODE
keystone-api-7d9759db58-jxwzs                  1/1       Running   0          1m        10.233.78.154    ctrl-2
keystone-api-7d9759db58-l6vvx                  1/1       Running   0          1m        10.233.108.235   ctrl-1
keystone-api-7d9759db58-xs6qh                  1/1       Running   0          1m        10.233.109.149   ctrl-3

[centos@ctrl-1 ~]$ curl -I http://10.233.78.154/v3
HTTP/1.1 200 OK
```
서비스 목록을 조회해 보면 keystone-api라는 이름을 가진 ClusterIP 타입의 서비스 역시 생성된 것을 확인할 수 있습니다. Cluster IP는 이름처럼 클러스터 내에서만 접근 가능한 서비스 타입으로, keystone-api deployment를 대표하는 IP라고 생각하면 됩니다. 즉, 클러스터에 포함된 한 노드에서 <cluster IP>:80 혹은 35357 포트로 요청을 보내면 3개의 keystone-api pod 중 하나로 보내집니다.
```
[centos@hyunsun-deployer ~]$ kubectl get svc -n openstack
NAME                          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                        AGE
keystone-api                  ClusterIP   10.233.36.178   <none>        80/TCP,35357/TCP               10m

[centos@ctrl-1 ~]$ curl -I http://10.233.11.46/v3
HTTP/1.1 200 OK
```
Cluster IP는 실제로는 아래처럼 NAT로 구현됩니다(관련 없는 체인 및 룰은 목록에서 제외시켰습니다). 클러스터의 한 노드에서 10.233.36.178:80 포트를 목적지로 패킷을 만들어 보내면 아래의 KUBE-SVC-BXJIHEYR7GKHDJOX 체인에서 확인할 수 있듯이 3개의 keystone-api pod 중 하나를 동일한 확률로 선택해 해당 pod의 IP:80 포트로 DNAT하게 됩니다. 이 체인은 node port에서도 사용되니 눈여겨 보시기 바랍니다.
```
[centos@ctrl-1 ~]$ sudo iptables -t nat -L OUTPUT
Chain OUTPUT (policy ACCEPT)
target         prot opt source               destination
KUBE-SERVICES  all  --  anywhere             anywhere     /* kubernetes service portals */

[centos@ctrl-1 ~]$ sudo iptables -t nat -L KUBE-SERVICES
Chain KUBE-SERVICES (2 references)
target                     prot opt source   destination
KUBE-SVC-BXJIHEYR7GKHDJOX  tcp  --  anywhere 10.233.36.178 /* openstack/keystone-api:ks-pub cluster IP */ tcp dpt:http
KUBE-SVC-AS5YV7NDYZAGVTDH  tcp  --  anywhere 10.233.36.178 /* openstack/keystone-api:ks-adm cluster IP */ tcp dpt:35357

[centos@ctrl-1 ~]$ sudo iptables -t nat -L KUBE-SVC-BXJIHEYR7GKHDJOX
Chain KUBE-SVC-BXJIHEYR7GKHDJOX (1 references)
target                     prot opt source   destination
KUBE-SEP-ZQRJ43QLNKNAZLRB  all  --  anywhere anywhere     /* openstack/keystone-api:ks-pub */ statistic mode random probability 0.33332999982
KUBE-SEP-KDJJX6BHT75K2QRU  all  --  anywhere anywhere     /* openstack/keystone-api:ks-pub */ statistic mode random probability 0.50000000000
KUBE-SEP-L7QHG36UK5BTPDQX  all  --  anywhere anywhere     /* openstack/keystone-api:ks-pub */

[centos@ctrl-1 ~]$ sudo iptables -t nat -L KUBE-SEP-ZQRJ43QLNKNAZLRB
Chain KUBE-SEP-ZQRJ43QLNKNAZLRB (1 references)
target                     prot opt source   destination
DNAT                       tcp  --  anywhere anywhere     /* openstack/keystone-api:ks-pub */ tcp to:10.233.108.235:80

[centos@ctrl-1 ~]$ sudo iptables -t nat -L KUBE-SEP-KDJJX6BHT75K2QRU
Chain KUBE-SEP-KDJJX6BHT75K2QRU (1 references)
target                     prot opt source   destination
DNAT                       tcp  --  anywhere anywhere    /* openstack/keystone-api:ks-pub */ tcp to:10.233.109.149:80

[centos@ctrl-1 ~]$ sudo iptables -t nat -L KUBE-SEP-L7QHG36UK5BTPDQX
Chain KUBE-SEP-L7QHG36UK5BTPDQX (1 references)
target                     prot opt source   destination
DNAT                       tcp  --  anywhere anywhere    /* openstack/keystone-api:ks-pub */ tcp to:10.233.78.154:80
```
참고로 노드에 이 모든 작업을 해 주는 것은 kube-proxy의 역할입니다. kube-proxy는 클러스터 내의 모든 노드에 실행되며 클러스터 내의 리소스, 특히 서비스 리소스 생성/업데이트/삭제 변화에 반응해 노드에 위에서 설명한 iptables 룰을 추가 혹은 삭제하는 역할을 합니다.
```
[centos@hyunsun-deployer ~]$ kubectl logs kube-proxy-ctrl-1 -n kube-system
(생략)
I0709 13:11:59.984818       7 service.go:310]  Adding new service port "openstack/keystone-api:ks-pub" at 10.233.36.178:80/TCP
I0709 13:11:59.984870       7 service.go:310]  Adding new service port "openstack/keystone-api:ks-adm" at 10.233.36.178:35357/TCP
I0710 02:16:38.699216       7 service.go:312]  Updating existing service port "openstack/keystone-api:ks-pub" at 10.233.36.178:80/TCP
I0710 02:16:38.699301       7 service.go:312]  Updating existing service port "openstack/keystone-api:ks-adm" at 10.233.36.178:35357/TCP
I0710 02:16:38.741055       7 proxier.go:1372] Opened local port "nodePort for openstack/keystone-api:ks-pub" (:30500/tcp)
I0710 02:16:38.741301       7 proxier.go:1372] Opened local port "nodePort for openstack/keystone-api:ks-adm" (:31302/tcp)
```
다시 본론으로 돌아와서, 어쨌든 cluster IP는 클러스터 밖에서는 접근할 방법이 없기 때문에 외부에 서비스 할 용도로는 사용이 불가능합니다. 그럼 이제 node port를 한번 사용해 볼까요? 아래처럼 keystone을 한 번 업그레이드 해 보겠습니다.
```
$ helm upgrade keystone openstack-helm/keystone \
  --namespace=openstack \
  --set network.api.ingress.public=false \
  --set pod.replicas.api=3 \
  --set network.api.node_port.enabled=true
```
업그레이드가 완료된 후 서비스 목록을 다시 조회해 보면 keystone-api 서비스의 타입이 NodePort로 바뀌고, “PORT(S)” 부분 또한 80 포트는 30500, 35357 포트는 31302 포트에 각각 매핑이 된 것을 확인할 수 있을 것입니다. 이제 K8S 클러스터 밖에서 <Node IP>:30500으로 kube-api 서비스의 80 포트에 접근이 가능해졌습니다.
```
[centos@hyunsun-deployer ~]$ kubectl get svc -n openstack
NAME                          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                        AGE
keystone-api                  NodePort    10.233.36.178   <none>        80:30500/TCP,35357:31302/TCP   13h

[centos@hyunsun-deployer ~]$ curl -I http://ctrl-1:30500/v3
HTTP/1.1 200 OK

[centos@hyunsun-deployer ~]$ curl -I http://ctrl-1:31302/v3
HTTP/1.1 200 OK
```
Node port 역시 NAT로 구현되어 있습니다. 관련 iptables 룰을 한번 살펴보겠습니다. 목적지를 <Node IP>:30500으로 패킷을 보내면 KUBE-SERVICES 체인의 마지막 룰에 해당하는 KUBE-NODEPORTS 체인을 타게 됩니다. 다시 KUBE-NODEPORTS 체인의 룰을 살펴보면, 목적지의 포트가 30500인 경우 앞서 cluster IP에서 보았던 KUBE-SVC-BXJIHEYR7GKHDJOX 체인으로 이어지는 것을 확인할 수 있습니다.  즉, 3개의 kube-api pod 중 하나로 목적지와 포트의 주소를 바꿔주는 것이죠.
```
[centos@ctrl-1 ~]$ sudo iptables -t nat -L PREROUTING
Chain PREROUTING (policy ACCEPT)
target                     prot opt source      destination
KUBE-SERVICES              all  --  anywhere    anywhere             /* kubernetes service portals */

[centos@ctrl-1 ~]$ sudo iptables -t nat -L KUBE-SERVICES
Chain KUBE-SERVICES (2 references)
target                     prot opt source      destination
KUBE-SVC-BXJIHEYR7GKHDJOX  tcp  --  anywhere    10.233.36.178        /* openstack/keystone-api:ks-pub cluster IP */ tcp dpt:http
KUBE-SVC-AS5YV7NDYZAGVTDH  tcp  --  anywhere    10.233.36.178        /* openstack/keystone-api:ks-adm cluster IP */ tcp dpt:3537
KUBE-NODEPORTS             all  --  anywhere    anywhere             /* kubernetes service nodeports; NOTE: this must be the last rule in this chain */ ADDRTYPE match dst-type LOCAL

[centos@ctrl-1 ~]$ sudo iptables -t nat -L KUBE-NODEPORTS
Chain KUBE-NODEPORTS (1 references)
target                     prot opt source      destination
KUBE-SVC-BXJIHEYR7GKHDJOX  tcp  --  anywhere    anywhere             /* openstack/keystone-api:ks-pub */ tcp dpt:30500
KUBE-SVC-AS5YV7NDYZAGVTDH  tcp  --  anywhere    anywhere             /* openstack/keystone-api:ks-adm */ tcp dpt:31302

[centos@ctrl-1 ~]$ sudo iptables -t nat -L KUBE-SVC-BXJIHEYR7GKHDJOX
Chain KUBE-SVC-BXJIHEYR7GKHDJOX (1 references)
target                     prot opt source     destination
KUBE-SEP-ZQRJ43QLNKNAZLRB  all  --  anywhere   anywhere             /* openstack/keystone-api:ks-pub */ statistic mode random probability 0.33332999982
KUBE-SEP-KDJJX6BHT75K2QRU  all  --  anywhere   anywhere             /* openstack/keystone-api:ks-pub */ statistic mode random probability 0.50000000000
KUBE-SEP-L7QHG36UK5BTPDQX  all  --  anywhere   anywhere             /* openstack/keystone-api:ks-pub */
```
그럼, node port로 TACO를 외부에 서비스 할 수 있을까요? 그러기 위해서는 몇 가지 고려사항이 있습니다. 만약 단순히 특정 노드의 IP와 node port로 외부에 서비스를 한다면, 그 노드에 장애가 발생하는 경우 서비스가 단절될 것입니다. 때문에 노드와 서비스의 상태를 모니터링해서 외부 사용자의 트래픽을 정상 노드로 포워딩 해 줄 “로드 발란서”가 앞 단에 필요합니다. 또한 로드 발란서가 제공하는 VIP를 이용하면 사용자에게 고정된 endpoint를 제공할 수 있게 됩니다.

[그림 추가, LB + NodePort]

한 가지 더 유의할 점은 로드 발란서가 트래픽 분산의 역할까지 해 주기 때문에 클러스터 노드에서 다시 3개의 keystone-api pod 중 하나로 포워딩하는 작업은 불필요하다는 점입니다. 예를 들어, 로드 발란서에 의해 ctrl-1:30500으로 포워딩 된 패킷은 위의 iptables 룰에 의해 다시 ctrl-2나 ctrl-3에 있는 keystone-api pod로 포워딩 될 수도 있습니다. 로컬에 keystone-api pod가 있는데도 불구하고 말입니다. 이와 같은 불필요한 홉을 제거하기 위해서 다음처럼 무조건 로컬에 실행 중인 pod로 패킷을 포워딩하는 옵션을 활성해 해 주는 것이 효과적입니다.
```
$ helm upgrade keystone openstack-helm/keystone \
  --namespace=openstack \
  --set network.api.ingress.public=false \
  --set pod.replicas.api=3 \
  --set network.api.node_port.enabled=true \
  --set network.api.external_policy_local=true
```
다시 업데이트 된 iptables를 한번 확인해 보겠습니다. KUBE-NODEPORTS 체인의 룰이 달라진 것에 주목해 주시기 바랍니다. 목적지 포트가 30500인 경우 기존처럼 3개의 keystone-api pod로 분산시키는 체인으로 보내는 것이 아니라 로컬에 존재하는 keystone-api pod로 DNAT하는 새로운 체인으로 보냅니다.
```
[centos@ctrl-1 ~]$ sudo iptables -t nat -L KUBE-NODEPORTS
Chain KUBE-NODEPORTS (1 references)
target                     prot opt source          destination
KUBE-XLB-BXJIHEYR7GKHDJOX  tcp  --  anywhere        anywhere             /* openstack/keystone-api:ks-pub */ tcp dpt:30500
KUBE-XLB-AS5YV7NDYZAGVTDH  tcp  --  anywhere        anywhere             /* openstack/keystone-api:ks-adm */ tcp dpt:31302

[centos@ctrl-1 ~]$ sudo iptables -t nat -L KUBE-XLB-BXJIHEYR7GKHDJOX
Chain KUBE-XLB-BXJIHEYR7GKHDJOX (1 references)
target                     prot opt source          destination
KUBE-SVC-BXJIHEYR7GKHDJOX  all  --  10.233.64.0/18  anywhere             /* Redirect pods trying to reach external loadbalancer VIP to clusterIP */
KUBE-SEP-ZQRJ43QLNKNAZLRB  all  --  anywhere        anywhere             /* Balancing rule 0 for openstack/keystone-api:ks-pub */

[centos@ctrl-1 ~]$ sudo iptables -t nat -L KUBE-SEP-ZQRJ43QLNKNAZLRB
Chain KUBE-SEP-ZQRJ43QLNKNAZLRB (2 references)
target                     prot opt source          destination    
DNAT                       tcp  --  anywhere        anywhere             /* openstack/keystone-api:ks-pub */ tcp to:10.233.108.235:80

[centos@ctrl-2 ~]$ sudo iptables -t nat -L KUBE-XLB-BXJIHEYR7GKHDJOX
Chain KUBE-XLB-BXJIHEYR7GKHDJOX (1 references)
target                     prot opt source          destination
KUBE-SVC-BXJIHEYR7GKHDJOX  all  --  10.233.64.0/18  anywhere             /* Redirect pods trying to reach external loadbalancer VIP to clusterIP */
KUBE-SEP-L7QHG36UK5BTPDQX  all  --  anywhere        anywhere             /* Balancing rule 0 for openstack/keystone-api:ks-pub */

[centos@ctrl-2 ~]$ sudo iptables -t nat -L KUBE-SEP-L7QHG36UK5BTPDQX
Chain KUBE-SEP-L7QHG36UK5BTPDQX (2 references)
target                     prot opt source          destination
DNAT                       tcp  --  anywhere        anywhere             /* openstack/keystone-api:ks-pub */ tcp to:10.233.78.154:80

[centos@ctrl-3 ~]$ sudo iptables -t nat -L KUBE-XLB-BXJIHEYR7GKHDJOX
Chain KUBE-XLB-BXJIHEYR7GKHDJOX (1 references)
target                     prot opt source          destination
KUBE-SVC-BXJIHEYR7GKHDJOX  all  --  10.233.64.0/18  anywhere             /* Redirect pods trying to reach external loadbalancer VIP to clusterIP */
KUBE-SEP-KDJJX6BHT75K2QRU  all  --  anywhere        anywhere             /* Balancing rule 0 for openstack/keystone-api:ks-pub */

[centos@ctrl-3 ~]$ sudo iptables -t nat -L KUBE-SEP-KDJJX6BHT75K2QRU
Chain KUBE-SEP-KDJJX6BHT75K2QRU (2 references)
target                     prot opt source          destination
KUBE-MARK-MASQ             all  --  10.233.109.149  anywhere             /* openstack/keystone-api:ks-pub */
DNAT                       tcp  --  anywhere        anywhere             /* openstack/keystone-api:ks-pub */ tcp to:10.233.109.149:80
```
단, 이 경우 keystone-api pod가 떠 있지 않은 노드를 통해서는 NodePort 접근이 불가합니다. 따라서 로드 발란서에서는 백엔드로 keystone-api pod가 떠 있는 컨트롤러 노드만을 지정해야 겠죠. 아래는 keystone-api가 떠 있지 않은 컴퓨트 노드의 IP를 iptables 룰입니다. 외부에서 NodePort로 유입된 패킷은 DROP 시켜 버립니다.
```
[centos@com-1 ~]$ sudo iptables -t nat -L KUBE-NODEPORTS
Chain KUBE-NODEPORTS (1 references)
target                     prot opt source               destination
KUBE-XLB-AS5YV7NDYZAGVTDH  tcp  --  anywhere             anywhere        /* openstack/keystone-api:ks-adm */ tcp dpt:31302
KUBE-XLB-BXJIHEYR7GKHDJOX  tcp  --  anywhere             anywhere        /* openstack/keystone-api:ks-pub */ tcp dpt:30500

[centos@com-1 ~]$ sudo iptables -t nat -L KUBE-XLB-BXJIHEYR7GKHDJOX
Chain KUBE-XLB-BXJIHEYR7GKHDJOX (1 references)
target                     prot opt source               destination
KUBE-SVC-BXJIHEYR7GKHDJOX  all  --  10.233.64.0/18       anywhere        /* Redirect pods trying to reach external loadbalancer VIP to clusterIP */
KUBE-MARK-DROP             all  --  anywhere             anywhere        /* openstack/keystone-api:ks-pub has no local endpoints */
```
지금까지 NodePort의 동작 원리를 살펴보고 NodePort를 이용해 외부에 TACO를 서비스 할 때 고려해야 할 점에 대해 살펴 봤습니다. NodePort는 간단하기는 하지만 외부 로드 발란서의 도움이 필요하다는 점과 노드에 오픈스택 API 네트워크 외에 클러스터 밖에서 접근이 필요한 네트워크가 하나 이상 존재하는 경우 호스트의 보안 설정을 낮춰야만 한다(rp_filter=2)는 점이 단점으로 꼽힙니다. 
## Ingress 
Ingress는 K8S 클러스터 내의 서비스에 로드 밸런싱, SSL, 네임 기반의 호스팅을 제공할 수 있는 K8S의 리소스 타입입니다. 쉽게 말해, 외부에서 클러스터로 유입되는 트래픽을 1차적으로 처리해서 적절한 endpoint로 포워딩 해 주는 프락시 역할을 합니다. Ingress를 사용하기 위해서는 우선 ingress 리소스에 대한 요청을 처리해 줄 컨트롤러가 필요합니다. 아래처럼 OpenStack Helm 차트를 이용해 배포해 보겠습니다. OpenStack Helm의 ingress 차트는 nginx 기반의 ingress 컨트롤러를 손쉽게 설정하고 배포할 수 있게 도와줍니다. 시험 환경에서는 모든 컨트롤러 노드에 ingress 컨트롤러가 배포될 수 있도록 리소스 타입을 DaemonSet으로 지정하고, 노드의 IP로 ingress에 접근할 수 있도록 hostNetwork를 참으로 설정했습니다.
```
$ helm install openstack-helm/ingress \
  --namespace=openstack \
  --name=ingress \
  --set monitoring.prometheus.enabled=false \
  --set network.host_namespace=true
```
배포가 끝난 후 pod 목록을 조회해 보면 아래처럼 ingress pod가 컨트롤러 노드에 생성된 것을 볼 수 있습니다. 컨트롤러 노드에 접속해서 docker top으로 ingress 컨테이너에서 실행된 프로세스 목록을 한 번 확인해 보겠습니다. ingress-controller와 nginx가 보이네요. (참고로 dumb-init은 sigterm을 차일드 프로세스들에 보내주는 역할을 하는 단순한 init process로, pod 삭제 시 좀비 프로세스가 남지 않게 하기 위해 실행하는 것입니다.) nginx-ingress-controller는 클러스터 내의 ingress 리소스 요청을 처리해 필요시 업데이트 된 설정으로 nginx를 리로드하는 역할을 하고, nginx worker들은 nginx-ingress-controller가 생성한 설정에 따라 외부에서 유입된 트래픽을 처리합니다. netstat으로 확인해 보면 nginx worker 프로세스가 실제로 전체 로컬 IP(0.0.0.0)에 대해 80 포트와 443 포트를 listen하고 있는 것을 확인할 수 있습니다. 이것은 hostNetwork를 참으로 설정했기 때문인데요, 이 설정에 대해서는 뒤 쪽에서 다른 ingress 사용 예를 설명하면서 다시 한번 짚고 넘어가겠습니다. 참고로 pod의 IP가 pod IP 대역이 아니라 노드의 매니지먼트 대역이 보여지는 것도 이 때문입니다. Ingress error page는 존재하지 않는 리소스 요청이 들어왔을 때 에러 메시지를 응답해 줄 default backend 서비스입니다. 
```
[centos@hyunsun-deployer ~]$ kubectl get po -n openstack -o wide
NAME                                           READY     STATUS    RESTARTS   AGE       IP               NODE
ingress-error-pages-7cb55fcbdd-ndv2h           1/1       Running   0          2m        10.233.78.182    ctrl-2
ingress-pqqmw                                  1/1       Running   0          2m        10.10.10.18      ctrl-1

[centos@ctrl-1 ~]$ sudo docker top [ingress-container-docker-id]
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                16116               16097               0                   Jul10               ?                   00:00:00            /usr/bin/dumb-init /nginx-ingress-controller --watch-namespace openstack --http-port=80 --https-port=443 --election-id=ingress --ingress-class=nginx --default-backend-service=openstack/ingress-error-pages --configmap=openstack/ingress-conf --tcp-services-configmap=openstack/ingress-services-tcp --udp-services-configmap=openstack/ingress-services-udp
root                16129               16116               0                   Jul10               ?                   00:02:17            /nginx-ingress-controller --watch-namespace openstack --http-port=80 --https-port=443 --election-id=ingress --ingress-class=nginx --default-backend-service=openstack/ingress-error-pages --configmap=openstack/ingress-conf --tcp-services-configmap=openstack/ingress-services-tcp --udp-services-configmap=openstack/ingress-services-udp
root                16156               16129               0                   Jul10               ?                   00:00:00            nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx.conf
nfsnobo+            8574                16156               0                   Jul10               ?                   00:00:01            nginx: worker process

[centos@ctrl-1 ~]$ sudo netstat -ntlp
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      8574/nginx: worker
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      8574/nginx: worker
```
이제 기존에 배포했던 keystone을 ingress를 사용하는 설정으로 다시 배포하겠습니다.
```
$ helm delete --purge keystone && helm install openstack-helm/keystone \
  --namespace=openstack \
  --name=keystone \
  --set network.api.ingress.public=true \
  --set pod.replicas.api=3
```
배포가 끝난 후 아래처럼 서비스 목록을 조회해 보면 이전에는 보지 못했던 “keystone”이란 이름의 ClusterIP 서비스가 추가된 것을 확인할 수 있습니다. Endpoint는 컨트롤러 노드의 80, 443 포트네요. 즉, 클러스터 내에서 10.233.46.120:80 혹은 10.233.46.120:443으로 요청을 보내면 ingress 컨트롤러가 띄운 nginx로 포워딩 될 수 있게 3대의 컨트롤러 노드 IP 중 하나로 DNAT 됩니다.
```
[centos@hyunsun-deployer ~]$ kubectl get svc -n openstack
keystone                      ClusterIP   10.233.46.120   <none>        80/TCP,443/TCP                 1m
keystone-api                  ClusterIP   10.233.17.27    <none>        80/TCP,35357/TCP               1m

[centos@hyunsun-deployer ~]$ kubectl describe svc -n openstack keystone
Name:              keystone
Namespace:         openstack
Labels:            <none>
Annotations:       <none>
Selector:          app=ingress-api
Type:              ClusterIP
IP:                10.233.46.120
Port:              http  80/TCP
TargetPort:        80/TCP
Endpoints:         ctrl-1:80,ctrl-2:80,ctrl-3:80
Port:              https  443/TCP
TargetPort:        443/TCP
Endpoints:         ctrl-1:443,ctrl-2:443,ctrl-3:443
Session Affinity:  None
Events:            <none>
```
Ingress 리소스 목록을 한번 조회 해 보겠습니다. Ingress 리소스는 ingress 컨트롤러가 서비스를 제공할 대상에 해당합니다. keystone 그리고 openstack-ingress라는 이름의 ingress가 생성되었네요. openstack-ingress에 대해서는 멀티 인그레스 컨트롤러 부분에서 자세히 설명하기로 하고, 먼저 keystone ingress를 한번 살펴보겠습니다. keystone의 경우 호스트 네임이 keystone, keystone.openstack, 혹은 keystone.openstack.svc.cluster.local로 들어오는 모든 요청을 keystone-api 서비스의 80 포트(ks-pub)로 보내라는 룰이 설정되어 있습니다. 참고로, Ingress 룰의 backends는 K8S 서비스 리소스여야 합니다. keystone-api 서비스는 앞서 살펴 봤던 ClusterIP 타입의 서비스입니다, 기억 나시죠? 이 룰들이 실제 nginx의 설정이 됩니다.
```
[centos@hyunsun-deployer openstack-helm]$ kubectl get ingress -n openstack
NAME                  HOSTS                                                                                               ADDRESS   PORTS     AGE
keystone              keystone,keystone.openstack,keystone.openstack.svc.cluster.local                                              80        30m
openstack-ingress     *.openstack.svc.cluster.local

[centos@hyunsun-deployer ~]$ kubectl describe ingress -n openstack keystone
Name:             keystone
Namespace:        openstack
Address:
Default backend:  default-http-backend:80 (<none>)
Rules:
  Host                                  Path  Backends
  ----                                  ----  --------
  keystone                              /     keystone-api:ks-pub (<none>)
  keystone.openstack                    /     keystone-api:ks-pub (<none>)
  keystone.openstack.svc.cluster.local  /     keystone-api:ks-pub (<none>)
Annotations:
Events:  <none>

[centos@hyunsun-deployer ~]$ kubectl get svc -n openstack
NAME                          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                        AGE
keystone-api                  ClusterIP   10.233.17.27    <none>        80/TCP,35357/TCP               18h

[centos@hyunsun-deployer ~]$ kubectl -n openstack exec ingress-8kvrd cat /etc/nginx/nginx.conf
(관심 부분만 발췌함)
    upstream openstack-keystone-api-ks-pub {
        # Load balance algorithm; empty for round robin, which is the default
        least_conn;
        keepalive 32;

        server 10.233.78.184:80 max_fails=0 fail_timeout=0;
        server 10.233.109.163:80 max_fails=0 fail_timeout=0;
        server 10.233.108.219:80 max_fails=0 fail_timeout=0;
    }

    ## start server keystone
    server {
        server_name keystone ;
        (생략)
    ## end server keystone

    ## start server keystone.openstack
    server {
        server_name keystone.openstack ;
        (생략)
    ## end server keystone.openstack

    ## start server keystone.openstack.svc.cluster.local
    server {
        server_name keystone.openstack.svc.cluster.local ;
        (생략)
    ## end server keystone.openstack.svc.cluster.local
```
추가로 horizon도 배포해 보겠습니다. horizon이라는 이름의 ingress 리소스가 생겼고, nginx 설정도 horizon 서비스를 포함해 업데이트 된 것을 확인할 수 있습니다.
```
$ helm install openstack-helm/horizon \
  --namespace=openstack \
  --name=horizon \
  --set network.dashboard.ingress.public=true

[centos@hyunsun-deployer openstack-helm]$ kubectl get ingress -n openstack
NAME                  HOSTS                                                                                               ADDRESS   PORTS     AGE
horizon               horizon,horizon.openstack,horizon.openstack.svc.cluster.local                                                 80        1m
keystone              keystone,keystone.openstack,keystone.openstack.svc.cluster.local                                              80        30m
openstack-ingress     *.openstack.svc.cluster.local

[centos@hyunsun-deployer ~]$ kubectl describe ingress -n openstack horizon
Name:             horizon
Namespace:        openstack
Address:
Default backend:  default-http-backend:80 (<none>)
Rules:
  Host                                 Path  Backends
  ----                                 ----  --------
  horizon                              /     horizon-int:web (<none>)
  horizon.openstack                    /     horizon-int:web (<none>)
  horizon.openstack.svc.cluster.local  /     horizon-int:web (<none>)
Annotations:
Events:  <none>

[centos@hyunsun-deployer ~]$ kubectl -n openstack exec ingress-8kvrd cat /etc/nginx/nginx.conf
(관심 부분만 발췌함)
    upstream openstack-horizon-int-web {
        # Load balance algorithm; empty for round robin, which is the default
        least_conn;
        keepalive 32;

        server 10.233.108.254:80 max_fails=0 fail_timeout=0;
    }
    ## start server horizon
    server {
        server_name horizon ;
    ## end server horizon

    ## start server horizon.openstack
    server {
        server_name horizon.openstack ;
    ## end server horizon.openstack

    ## start server horizon.openstack.svc.cluster.local
    server {
        server_name horizon.openstack.svc.cluster.local ;
    ## end server horizon.openstack.svc.cluster.local
```
이제 ingress가 잘 동작하는지 확인해 보겠습니다. 클러스터 밖에서 ingress pod가 실행 중인 컨트롤러 노드의 80 포트로 요청을 보내면 됩니다. 이 때, 헤더에 호스트 네임을 포함시켜 줘야 nginx에서 올바른 서버로 요청을 보낼 수 있습니다.
```
[centos@hyunsun-deployer ~]$ curl -I http://ctrl-1/v3 -H "Host: keystone"
HTTP/1.1 200 OK

[centos@hyunsun-deployer ~]$ curl -I http://ctrl-1/auth/login/?next=/ -H "Host: horizon"
HTTP/1.1 200 OK
```
그럼, ingress로 외부에 TACO 서비스가 가능할까요? 만약 ctrl-1에 장애가 발생해서 ingress pod ctrl-2로 옮겨간다면 외부의 사용자는 바뀐 노드의 IP로 접근을 해야하는 불상사가 발생 합니다. 이런 문제를 해결하기 위해 OpenStack Helm의 ingress 차트는 VIP 기능을 제공하고 있습니다. 한 번, 사용해 볼까요? 
```
$ helm upgrade ingress openstack-helm/ingress \
  --namespace=openstack \
  --set monitoring.prometheus.enabled=false \
  --set network.host_namespace=true \
  --set network.vip.manage=true \
  --set network.vip.interface=eth0 \
  --set network.vip.addr=10.10.10.254/32
```
업그레이드가 끝난 후, ingress pod가 생성된 노드에서 VIP interface로 지정한 인터페이스의 IP를 조회해 보면 VIP address가 할당된 것을 볼 수 있습니다. 더불어 클러스터 밖에서 VIP로 keystone 서비스에 접근하는 것도 가능합니다. nginx의 bind 주소 또한 기존에는 0.0.0.0이었는데 VIP 주소로 바뀌어 더욱 안전해 보입니다.
```
[centos@hyunsun-deployer ~]$ kubectl get po -n openstack -o wide
NAME                                           READY     STATUS    RESTARTS   AGE       IP               NODE
ingress-8585b5b86b-rmblg                       2/2       Running   0          2m        10.10.10.20      ctrl-3
ingress-error-pages-7cb55fcbdd-k8tbj           1/1       Running   0          2m        10.233.78.133    ctrl-2

[centos@ctrl-3 ~]$ sudo ip addr show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc pfifo_fast state UP qlen 1000
    link/ether fa:16:3e:d1:bb:22 brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.20/24 brd 10.10.10.255 scope global dynamic eth0
       valid_lft 56782sec preferred_lft 56782sec
    inet 10.10.10.254/32 scope global eth0
       valid_lft forever preferred_lft forever

[centos@ctrl-3 ~]$ sudo netstat -ntlp
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 10.10.10.254:80         0.0.0.0:*               LISTEN      32103/nginx: master
tcp        0      0 10.10.10.254:443        0.0.0.0:*               LISTEN      32103/nginx: master

[centos@hyunsun-deployer ~]$ curl -I http://10.10.10.254/v3 -H "Host: keystone"
HTTP/1.1 200 OK
```
Ingress pod를 강제로 한번 옮겨보겠습니다. ctrl-3에 있던 Ingress pod가 삭제되고 ctrl-1에 새로운 pod가 생성됐네요. VIP 역시 ctrl-3의 VIP 인터페이스에서 ctrl-1번의 VIP 인터페이스로 옮겨갔습니다. 지금까지는 잘 동작하는 것 같네요. 내부적으로 어떻게 구현 된 걸까요? Ingress pod를 보면 답을 알 수 있습니다. Ingress pod는 ingress-vip-init이라는 이름의 특별한 init 컨테이너를 정의해 두고 있는데요, ingress 컨트롤러 컨테이너가 생성 될 때 이 init 컨터이너가 먼저 VIP 인터페이스에 VIP를 할당하는 스크립트를 실행하게 됩니다. 그리고 잘 보면 ingress pod는 ingress와 ingress-vip라는 두 개의 컨테이너로 구성되어 있습니다. ingress-vip 컨테이너는 무한히 sleep하고 있다가 pod가 삭제 될 때 preStop 훅으로 VIP를 VIP 인터페이스에서 제거하는 스크립트를 실행합니다. 알고 보면 간단하죠?
```
[centos@hyunsun-deployer ~]$ kubectl delete po -n openstack ingress-8585b5b86b-rmblg
[centos@hyunsun-deployer ~]$ kubectl get po -n openstack -o wide
NAME                                           READY     STATUS        RESTARTS   AGE       IP               NODE
ingress-8585b5b86b-2282p                       2/2       Running       0          26s       10.10.10.18      ctrl-1
ingress-8585b5b86b-rmblg                       0/2       Terminating   0          11m       10.10.10.20      ctrl-3
ingress-error-pages-7cb55fcbdd-k8tbj           1/1       Running       0          12m       10.233.78.133    ctrl-2

[centos@ctrl-3 ~]$ sudo ip addr show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc pfifo_fast state UP qlen 1000
    link/ether fa:16:3e:d1:bb:22 brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.20/24 brd 10.10.10.255 scope global dynamic eth0
       valid_lft 56524sec preferred_lft 56524sec

[centos@ctrl-1 ~]$ sudo ip addr show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc pfifo_fast state UP group default qlen 1000
    link/ether fa:16:3e:6c:5f:9d brd ff:ff:ff:ff:ff:ff
    inet 10.10.10.18/24 brd 10.10.10.255 scope global dynamic eth0
       valid_lft 72636sec preferred_lft 72636sec
    inet 10.10.10.254/32 scope global eth0
       valid_lft forever preferred_lft forever

[centos@hyunsun-deployer ~]$ curl -I http://10.10.10.254/v3 -H "Host: keystone"
HTTP/1.1 200 OK
```
그런데 pod에 문제가 생긴 것이 아니라 노드에 장애가 생긴 경우에는 어떨까요? 이 경우에도 ingress pod가 다른 노드로 금방 옮겨 갈까요? 안타깝게도 그렇지 않습니다. K8S는 --node-monitor-grace-period 동안 상태 업데이트가 없는 경우에 노드가 다운됐다고 판단하고, 다시 --pod-eviction-timeout 동안 기다렸다가 장애가 난 노드에 존재하는 pod들을 정상적인 다른 노드로 이동시킵니다. 이 시간은 기본 설정으로 약 6분에 가깝기 때문에 서비스를 제공하는 입장에서는 매우 긴 시간이죠. 이 시간을 짧게 단축시키면 다른 부작용이 발생할 수 있습니다. 때문에 이 VIP 기능을 제대로 사용하는 방법은 ingress pod를 DaemonSet으로 여러개 띄운 다음 그림처럼 앞 단의 BGP 라우터에서 ECMP로 멀티 패스를 지원하는 것입니다.
```
$ helm upgrade ingress openstack-helm/ingress \
  --namespace=openstack \
  --set monitoring.prometheus.enabled=false \
  --set network.host_namespace=true \
  --set network.vip.manage=true \
  --set network.vip.interface=eth0 \
  --set network.vip.addr=10.10.10.254/32 \
  --set deployment.type=DaemonSet
```

[그림 추가, BGP VIP 사용 시나리오]

위와 같은 설정이 어려운 경우를 위해 keepalived 컨테이너를 ingress pod에 추가해 VRRP로 VIP를 관리하게 하는 패치가 리뷰 중이니 곧 사용 가능해 질 것으로 기대하고 있습니다.

[그림 추가, keepalived VIP 사용 시나리오]

마지막으로, 초반에 그냥 넘어갔던 openstack-ingress라는 이름의 ingress 리소스를 살펴볼 차례입니다. 우리가 띄운 ingress 컨트롤러의 실행 옵션을 자세히 보면, --watch-namespace openstack --ingress-class=nginx 설정이 있었습니다. 첫 번째 옵션은 openstack namespace에 생성되는 ingress 리소스만 서비스하라는 뜻이고, 두 번째 옵션은 ingress class가 nginx인 ingress 리소스만 서비스하라는 뜻입니다. 다시 말해, 우리가 띄운 ingress 컨트롤러는 openstack namespace에 생성된 ingress class가 nginx인 ingress 리소스에 대해서만 프록시 서비스를 제공하고 그 외의 ingress 리소스에 대해서는 무시합니다.
```
[centos@ctrl-1 ~]$ sudo docker top [ingress-container-docker-id]
UID                 PID                 PPID                C                   STIME               TTY                 TIME                CMD
root                16129               16116               0                   Jul10               ?                   00:02:17            /nginx-ingress-controller --watch-namespace openstack --http-port=80 --https-port=443 --election-id=ingress --ingress-class=nginx --default-backend-service=openstack/ingress-error-pages --configmap=openstack/ingress-conf --tcp-services-configmap=openstack/ingress-services-tcp --udp-services-configmap=openstack/ingress-services-udp
```
앞서 시험했던 keystone이나 horizon ingress는 확인해 보면 위 조건에 모두 충족하는 것을 알 수 있습니다.
```
[centos@hyunsun-deployer ~]$ kubectl get ing -o yaml keystone -n openstack
metadata:
  annotations:
    kubernetes.io/ingress.class: nginx
  namespace: openstack
(이하 생략)
```
그런데 openstack-ingress는 namespace는 openstack이긴 하지만 ingress class가 nginx가 아니라 nginx-cluster 군요. 때문에 우리가 띄운 ingress 컨트롤러는 이 ingress 리소스를 서비스하지 않습니다. 그럼 언제 사용하는 걸까요?
```
[centos@hyunsun-deployer ~]$ kubectl get ing -o yaml openstack-ingress -n openstack
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  annotations:
    kubernetes.io/ingress.class: nginx-cluster
  namespace: openstack
spec:
  rules:
  - host: '*.openstack.svc.cluster.local'
    http:
      paths:
      - backend:
          serviceName: ingress
          servicePort: 80
        path: /
(이하 생략)
```
openstack-ingress는 아래 그림처럼 ingress 컨트롤러를 계층적으로 구성하는 경우, 오픈스택 서비스로 들어오는 트래픽(호스트가 *.openstack.svc.cluster.local)을 openstack namespace 전용 ingress로 보내기 위해 만들어 둔 ingress 것입니다. 이 경우 외부의 트래픽을 1차적으로 수용하는 것은 가장 상위의 ingress 컨트롤러가 제어하는 nginx기 때문에 VIP는 여기에 붙여주는 것이 좋겠죠. 오픈스택을 포함한 namespace 전용 ingress 컨트롤러는 더 이상 외부에서 직접 노드 IP를 통해 접근할 필요가 없기 때문에 hostNetwork 설정 또한 비활성화 시켜줍니다. 이런 구성은 클러스터 내에 오픈스택 외에 다른 서비스도 존재 할 때 유용해 보입니다.

[그림 추가, 계층 구조의 ingress]

아래처럼 간단히 테스트가 가능합니다. 기존에 설치했던 ingress는 깔끔하게 삭제하고 아래처럼 ingress 컨트롤러를 두 개 띄우겠습니다. Cluster 모드의 ingress는 kube-system namespace에 띄우고, VIP에 대한 라우팅 설정이 불가능한 환경에서는 deployment.type=DaemonSet 부분을 빼고 시험하시기 바랍니다. 배포가 완료되면 아래처럼 클러스터 밖에서 VIP로 시험이 가능합니다. 단, 호스트 이름은 기존처럼 keystone만 써서는 안 되고 keystone.openstack.svc.cluster.local로 써 줘야 openstack-ingress 룰에 매칭이 되어 openstack namespace의 ingress로 요청이 전달 됩니다.
```
$ helm install openstack-helm/ingress \
  --namespace=kube-system \
  --name=ingress-cluster \
  --set monitoring.prometheus.enabled=false \
  --set network.host_namespace=true \
  --set network.vip.manage=true \
  --set network.vip.interface=eth0 \
  --set network.vip.addr=10.10.10.254/32 \
  --set deployment.type=DaemonSet \
  --set deployment.mode=cluster

$ helm install openstack-helm/ingress \
  --namespace=openstack \
  --name=ingress \
  --set monitoring.prometheus.enabled=false \
  --set network.host_namespace=false \
  --set deployment.mode=namespace

[centos@hyunsun-deployer ~]$ helm list
NAME               REVISION    UPDATED                     STATUS      CHART              NAMESPACE
ingress            1           Wed Jul 11 10:59:54 2018    DEPLOYED    ingress-0.1.0      openstack
ingress-cluster    1           Wed Jul 11 10:41:43 2018    DEPLOYED    ingress-0.1.0      kube-system

[centos@hyunsun-deployer ~]$ curl -I http://10.10.10.254/v3 -H "Host: keystone.openstack.svc.cluster.local"
HTTP/1.1 200 OK
```
지금까지 ingress를 활용해서 외부에 TACO를 서비스하는 방법을 살펴봤습니다. Ingress는 조금 복잡하게 느껴질 수 있지만 별도의 로드 발란서가 필요 없다는 점과 상용 서비스 시에 필요한 부가적인 기능들을 제공한다는 점에서 NodePort 보다는 좀 더 활용도가 높은 방법으로 여겨집니다. 또한 NAT를 사용하지 않기 때문에 노드에 오픈스택 API 네트워크를 포함해 클러스터 밖에서 접근이 필요한 네트워크가 하나 이상 존재하는 경우에도 rp_filter 관련 보안 설정을 낮출 필요 없이 라우팅 테이블을 따로 구성하고 소스 기반의 라우팅 정책을 추가하는 방식으로 해결이 가능하다는 장점이 있습니다.