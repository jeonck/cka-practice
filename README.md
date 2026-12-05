# CKA 연습장 — kind 멀티노드 클러스터

CKA(Certified Kubernetes Administrator) 실습용. kind 3노드(컨트롤 플레인 1 + 워커 2) 클러스터를
맥북에서 띄우고, 시험 범위별로 깨고 고치는 연습을 한다.

## 버전 (2026-12-05 확인)

- kind **v0.33.0** (2026-08-26 릴리스), 기본 노드 이미지 Kubernetes **v1.37.0**
- 노드 이미지는 digest로 고정 (`kindest/node:v1.37.0@sha256:a1ed56cf…580ae5`) — kind 릴리스 노트 권고
- macOS Apple Silicon 바이너리: `kind-darwin-arm64`

## 준비물

- Docker Desktop (Settings → Resources에서 메모리 6GB 이상 할당 — 클러스터 유휴 시 2~3GB 사용)
- kind + kubectl

```bash
brew install kind kubectl
kind version        # kind v0.33.0 ... 기대
kubectl version     # Client Version: v1.37.x 기대
```

## 클러스터 만들기 / 지우기

```bash
# 만들기 (이미지 다운로드 포함 2~5분)
kind create cluster --config kind-cka-cluster.yaml --wait 5m

# 확인
kubectl get nodes -o wide
kubectl cluster-info

# 지우기 (연습 끝나면, 깨끗이 다시 시작할 때)
kind delete cluster --name cka-lab
```

클러스터 이름은 `cka-lab`, kubeconfig 컨텍스트는 `kind-cka-lab`이다.

## 시험 범위와 비중 (CKA 현행)

| 영역 | 비중 | 이 연습장에서 |
| --- | --- | --- |
| Cluster Architecture, Installation & Configuration | 25% | 부분 — etcd 백업/복원은 됨, kubeadm 업그레이드는 제한적 |
| Workloads & Scheduling | 15% | 전부 가능 |
| Services & Networking | 20% | 전부 가능 (NetworkPolicy는 Calico 설치 필요) |
| Storage | 10% | 전부 가능 |
| Troubleshooting | 30% | 전부 가능 |

## 선택 설치 (연습 전에 한 번)

```bash
# metrics-server: kubectl top / HPA 연습에 필요 (kind 기본 미포함)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deployment metrics-server \
  --type=json -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# ingress-nginx: Ingress 연습용
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller --timeout=120s

# Calico: NetworkPolicy 연습용 (kind 기본 CNI인 kindnet은 NetworkPolicy를 강제하지 않음)
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.30.0/manifests/calico.yaml
```

> 주의: Calico를 설치하면 기존 kindnet과 충돌할 수 있다. NetworkPolicy 연습을 할 때는
> 클러스터를 Calico용으로 따로 만드는 게 깔끔하다. (설치 후 노드가 Ready가 될 때까지 1~2분 대기)

## 연습 과제

### A. 클러스터 설치·구성 (25%) — etcd 백업/복원

```bash
# 1. etcd 스냅샷 저장 (컨트롤 플레인 컨테이너 안에서 실행)
docker exec cka-lab-control-plane sh -c \
  'ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key snapshot save /tmp/etcd-backup.db'

# 2. 스냅샷 상태 확인
docker exec cka-lab-control-plane sh -c \
  'ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key snapshot status /tmp/etcd-backup.db'

# 3. 복원 연습: 스냅샷으로 새 데이터 디렉터리에 복원한 뒤 etcd static pod 경로를 바꿔 재시작
#    (연습용 클러스터라 망가뜨려도 된다 — 안 되면 kind delete 후 다시 만들면 됨)
```

kubeadm 업그레이드는 kind에서 정석대로 안 된다. 컨트롤 플레인 컨테이너 안에서
`kubeadm upgrade plan / apply`를 직접 돌리는 방법이 있긴 하지만, 시험 직전엔
killer.sh(시험 구매 시 포함)나 별도 VM에서 kubeadm 클러스터를 세워 연습하는 게 정확하다.

### B. 워크로드·스케줄링 (15%)

```bash
# Deployment 롤아웃/롤백
kubectl create deployment web --image=nginx:1.27 --replicas=3
kubectl set image deployment/web nginx=nginx:1.28 --record
kubectl rollout status deployment/web
kubectl rollout undo deployment/web

# taint / toleration / nodeSelector / affinity
kubectl taint nodes cka-lab-worker dedicated=cka:NoSchedule
kubectl run tainted --image=nginx --dry-run=client -o yaml | kubectl apply -f -   # Pending 확인
kubectl taint nodes cka-lab-worker dedicated=cka:NoSchedule-

# static pod: 컨트롤 플레인 컨테이너의 /etc/kubernetes/manifests 에 파일 쓰면 자동 생성
docker exec cka-lab-control-plane sh -c \
  'cat > /etc/kubernetes/manifests/static-web.yaml <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: static-web
spec:
  containers:
  - name: nginx
    image: nginx:1.27
EOF'
kubectl get pods -n kube-system | grep static-web

# Job / CronJob
kubectl create job pi --image=perl -- perl -Mbignum=bpi -wle 'print bpi(2000)'
kubectl create cronjob tick --image=busybox --schedule="*/1 * * * *" -- date
```

### C. 서비스·네트워킹 (20%)

```bash
# ClusterIP / NodePort (30080 포트가 호스트에 열려 있음)
kubectl expose deployment web --port=80 --type=NodePort --name=web-np
kubectl get svc web-np   # 30080 근처 포트 확인 후 curl http://localhost:30080
curl -s http://localhost:30080 | head -5

# Ingress (ingress-nginx 설치 후)
kubectl create ingress web-ing --rule="web.lab.local/*=web:80" --class=nginx
curl -s -H 'Host: web.lab.local' http://localhost/ | head -5

# NetworkPolicy (Calico 설치 후)
# 기본 deny-all을 걸고, 라벨이 맞는 파드만 허용하는 정책을 만들어 curl로 차단/허용을 확인한다.
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: default
spec:
  podSelector: {}
  policyTypes: [Ingress]
EOF
```

### D. 스토리지 (10%)

```bash
# kind 기본 StorageClass(standard) + PVC 동적 프로비저닝
kubectl get storageclass
kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
EOF
kubectl get pvc   # Bound 확인
```

### E. 트러블슈팅 (30%) — 부수고 고치기

```bash
# 1. CrashLoopBackOff 진단: 잘못된 이미지로 파드 띄우기
kubectl run broken --image=nginx:9.9.9
kubectl describe pod broken        # Events + ImagePullBackOff 확인
kubectl logs broken --previous     # 이전 컨테이너 로그

# 2. 노드 죽이기: 워커 컨테이너를 멈추고 파드 이동 확인
docker stop cka-lab-worker
kubectl get nodes                  # NotReady 확인
kubectl get pods -o wide           # 파드가 다른 노드로 이동하는지 확인
docker start cka-lab-worker

# 3. kubelet 로그: 노드 컨테이너 안에서 확인
docker exec cka-lab-worker journalctl -u kubelet --no-pager -n 50

# 4. 컨트롤 플레인 컴포넌트 확인
docker exec cka-lab-control-plane crictl ps | grep -E 'kube-apiserver|etcd'
kubectl -n kube-system get pods
```

## 시험 팁

- `kubectl` 단축 습관: `alias k=kubectl`, `export do='--dry-run=client -o yaml'`을 손에 익혀라.
- YAML은 외워서 쓰지 말고 `--dry-run=client -o yaml`로 뼈대를 뽑고 고쳐라.
- 시간 관리가 전부다. 모르는 문제는 표시하고 넘어가라.
- killer.sh(시험 구매 시 포함되는 모의고사)는 실제 시험보다 어렵다. 본시험 전 최소 1~2회는 풀어봐라.
- 시험 환경은 원격 클러스터 여러 개 + 브라우저 터미널이다. 내 클러스터를 가져가는 게 아니다.

## 이 연습장의 한계 (솔직히)

- kubeadm 클러스터 "직접 세우기" 연습은 안 된다. kind가 kubeadm init/join을 대신 해준다.
  시험의 설치·업그레이드 파트는 killer.sh나 별도 VM에서 따로 연습해야 한다.
- Istio, Vault, Keycloak 같은 무거운 스택은 없다. CKA 범위 밖이라 일부러 안 넣었다.
- 컨트롤 플레인이 1대라 HA 연습은 안 된다. (시험 범위에 HA 클러스터 구축은 없다.)
