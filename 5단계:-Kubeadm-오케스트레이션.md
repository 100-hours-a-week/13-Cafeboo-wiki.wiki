
## 1. Kubeadm 도입 필요성

### 1.1 도입 배경

2차 배포까지는 WebSocket 기반 채팅 기능이 백엔드 내부 모듈로 통합되어 운영되었기 때문에, 별도의 서버 관리가 필요하지 않았습니다.  
그러나 3차 배포를 기점으로 서비스 고도화를 위해 다음과 같은 변화가 있었습니다.

- **채팅 기능 분리:**  
  WebSocket 기반 채팅 기능을 별도의 채팅 서버로 분리하여, 트래픽 분산 및 장애 격리성을 강화하고, 향후 기능 확장에 유연하게 대응할 수 있도록 구조를 개선했습니다.

- **인프라 확장:**  
  채팅 서버의 세션 관리 및 메시지 브로커 기능을 지원하기 위해 **Redis**를 추가 도입하였습니다.  
  이를 통해 실시간 메시징 성능과 확장성을 강화하였습니다.

이로 인해 단일 백엔드 서버만 관리하던 구조에서,  
백엔드 서버, AI 서버, 채팅 서버, Redis 등 다양한 서버와 미들웨어를 통합적으로 관리할 필요성이 생겼습니다.

| 구분 | 2차 배포 전 | 3차 배포 후 |
|:---|:---|:---|
| 웹 서버 (백엔드) | O | O |
| AI 서버 | O | O |
| 채팅 서버 | X | O |
| Redis 서버 | X | O |

**서버 수 증가**와 **서비스 간 의존성 확대**로 인해,  
기존 수작업 운영 방식은 다음과 같은 문제를 야기할 수 있었습니다:
- 서버별 개별 관리로 인한 운영 복잡도 증가
- 신규 서비스 추가 및 확장 시 높은 인적 비용
- 장애 대응 및 롤링 업데이트 시 수작업으로 인한 오류 가능성

### 1.2 기대효과

- **서버 통합 관리:**  
  Kubernetes를 도입하여 다수의 서버와 미들웨어를 하나의 클러스터 단위로 통합 관리할 수 있습니다.

- **배포 및 확장 자동화:**  
  서비스별로 손쉽게 배포하고, 롤링 업데이트 및 스케일링(수평 확장)이 가능하여,  
  지속적인 기능 추가 및 트래픽 증가에 유연하게 대응할 수 있습니다.

- **운영 안정성 향상:**  
  서버 수 증가에 따른 운영 부담을 줄이고, 장애 발생 시 자동 복구(ReplicaSet, Pod 재스케줄링 등)를 통해 서비스 연속성을 보장할 수 있습니다.

- **유연한 제어:**  
  GKE, EKS와 같은 매니지드 Kubernetes 서비스 대신 **kubeadm**을 선택함으로써,  
  - 네트워크 플러그인(CNI) 종류
  - 클러스터 구성 방식
  - 리소스 할당 정책  
  등을 직접 세밀하게 제어할 수 있습니다.

- **확장성 확보:**  
  현재는 Control Plane 1대, Worker Node 2대 구성으로 시작했지만,  
  향후 트래픽 증가나 서비스 확장에 따라 노드 추가, 고가용성(HA) 구성을 유연하게 적용할 수 있는 기반을 마련했습니다.

## 2. 클러스터 설계

### 2.1 노드 구성
<img width="519" alt="image" src="https://github.com/user-attachments/assets/be00f22c-8ae9-4888-a98e-a18db94f194f" />

#### 🔹 Control Plane

Control Plane은 클러스터의 상태를 관리하고, 워커 노드에 대한 스케줄링 및 조율을 수행하는 핵심 컴포넌트들로 구성됩니다.

| 구성 요소           | 역할 |
|--------------------|------|
| `etcd`             | 클러스터 상태 저장 (key-value store) |
| `kube-apiserver`   | 클러스터의 중앙 API 인터페이스 |
| `scheduler`        | 새로운 Pod의 적절한 노드를 선택 |
| `controller-manager` | ReplicaSet, Node 상태 등 다양한 컨트롤러 실행 |

모든 Control Plane 컴포넌트는 서로 통신하며, `kube-apiserver`를 중심으로 API 요청이 처리됩니다.

#### 🔹 Worker Node

Worker Node는 애플리케이션(Pod)이 실제로 배포되고 실행되는 실행 단위이며,  
다음과 같은 핵심 컴포넌트를 통해 운영됩니다.

| 구성 요소    | 역할 |
|-------------|------|
| `kubelet`   | Control Plane과 통신하며, 해당 노드의 컨테이너 상태를 관리 |
| `kube-proxy`| 서비스 트래픽을 클러스터 내 적절한 Pod로 전달 (IPVS 또는 iptables 기반) |
| `Pod`       | 사용자 서비스(Chat, Web, AI 등)가 실행되는 컨테이너 집합 |


#### 🔹 Cluster Autoscaler

- 워커 노드는 **GCP의 Managed Instance Group(MIG)** 에 구성되어 있으며,  
  **Cluster Autoscaler**와 연동되어 **CPU/메모리 부하 또는 HPA 확장에 따라 자동으로 스케일링**됩니다.
- AI, Web, Chat 서비스의 부하에 따라 노드 수가 유동적으로 증가/감소하며,  
  운영 비용을 절감하면서도 안정적인 서비스 가용성을 유지할 수 있습니다.


### 2.2 네트워크 구성
| 항목                        | 설명 |
|-----------------------------|------|
| **Control Plane ↔ Worker Node** | `kube-apiserver`와 `kubelet` 간 제어 통신<br>(TLS 기반 gRPC) |
| **Pod ↔ Pod (노드 간)**         | **Calico CNI** 기반 Overlay 네트워크 구성.<br>각 Pod는 `/16` 대역에서 고유 IP를 할당받아<br>**Node 간 VXLAN 기반 통신** 수행 |
| **Service Discovery**          | **CoreDNS**가 각 서비스의 이름(DNS)을 IP로 매핑하여<br>**서비스 간 접근을 도메인 이름 기반으로 수행** |
| **로드밸런싱**                 | GCP HTTPS Load Balancer → Ingress → 서비스별 ClusterIP로 전달<br>Node 내부에서는 `kube-proxy`가 **IPVS 기반**으로 트래픽 분산 처리 |

## 3. 오케스트레이션 설계
### 3.1 오케스트레이션 다이어그램
<img width="735" alt="image" src="https://github.com/user-attachments/assets/cecb50ca-291b-46f4-abc7-70cb1e67c171" />

- 외부 요청은 HTTPS Load Balancer → Ingress → Chat/Web로 전달
- 내부 통신은 ClusterIP 기반 서비스 간 도메인 이름으로 연결 (CoreDNS + kube-proxy)
- ArgoCD는 GitOps 방식으로 배포 선언을 감지하고 클러스터 상태를 동기화함
- Redis는 StatefulSet으로 구성되어 안정적인 상태 유지가 가능하며, Chat 서버와 연동

### 3.2 서비스 배포 단위

| 서비스        | 배포 리소스                        | 외부 접근 | 내부 호출 대상 또는 주체         | 확장 전략       |
|---------------|------------------------------------|------------|----------------------------------|------------------|
| **Chat**      | Deployment + Service + Ingress + HPA | O          | Redis, Kafka                     | CPU 기반 HPA     |
| **BE**        | Deployment + Service + Ingress + HPA | O          | AI                               | CPU 기반 HPA     |
| **AI**        | Deployment + Service + HPA          | X          | X        | CPU 기반 HPA     |
| **Redis**     | StatefulSet + Service               | X          | Chat에서 Pub/Sub, 캐시로 사용   | 수동 스케일, 고정 replica |



### 3.3 롤링 업데이트 전략

- 각 서비스는 `Deployment`의 `strategy: RollingUpdate`를 설정하여 무중단 배포를 지원합니다.
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 25%
    maxSurge: 25%
```

### 3.4 장애 대응 정책

- **Deployment 기반 서비스(Chat, BE, AI)** 는 `restartPolicy: Always`로 설정되어 있으며,  
  Pod가 `CrashLoopBackOff` 상태가 되더라도 `kubelet`에 의해 자동으로 재시작됩니다.
- **HPA(Horizontal Pod Autoscaler)** 가 연동되어 있어, 트래픽 부하에 따라 자동으로 Replica 수를 조절하며,  
  최소 2개 이상의 Pod로 구성하여 단일 Pod 장애 시에도 서비스가 유지됩니다.
- **StatefulSet 기반 서비스(Redis, Kafka, Zookeeper)** 는 각 Pod가 고유 이름과 PVC를 가지므로,  
  재시작 시에도 동일한 네트워크 ID 및 저장소를 유지하며 상태 복구가 가능합니다.

## 4. CD 파이프라인

본 프로젝트는 **ArgoCD 기반 GitOps 방식** 과 **GitHub Actions CI 연동**,  
그리고 **Helm Chart 기반의 선언형 배포**로 구성된 CI/CD 파이프라인을 사용합니다.

백엔드 및 AI 서버는 Kubernetes 환경에서 동작하며,  
프론트엔드는 정적 파일로 빌드되어 Cloud Storage 및 CDN을 통해 서비스됩니다.

| 대상          | 방식                         | 배포 경로                            |
|---------------|------------------------------|--------------------------------------|
| **Backend / AI** | Docker + Helm + ArgoCD       | GAR → K8s (Pod로 실행)               |
| **Frontend**     | 정적 빌드 + GitHub Actions   | Cloud Storage → CDN 배포             |

<img width="454" alt="image" src="https://github.com/user-attachments/assets/56f57403-6485-4547-8d66-9840b6d0e75e" />


#### ✅ 환경 분리
- `dev`: GitHub Actions에서 Compute Engine에 직접 배포 (실험적 환경)
- `stage`, `prod`: GitOps 기반 Helm Chart + ArgoCD 자동 배포 (공식 환경)

#### ✅ BE/AI CD 파이프라인 흐름

```text
Git (stage / prod 브랜치)
      ↓
GitHub Actions
  - Docker build
  - Helm Chart values.yaml 수정 (image.tag)
      ↓
GAR (Google Artifact Registry) → 이미지 푸시
      ↓
ArgoCD가 Git 변경 감지
      ↓
Kubernetes 클러스터에 배포 (helm install/upgrade)
      ↓
Pod 생성 및 롤링 업데이트 수행
```
#### ✅ FE CD 파이프라인 흐름

```text
Git (dev / stage / prod 브랜치)
      ↓
GitHub Actions
  - React/Vite 빌드 (npm run build)
  - 빌드 결과물을 GCS에 업로드
      ↓
Cloud Storage (정적 파일 호스팅)
      ↓
Cloud CDN을 통해 전 세계에 캐시 및 전송
```

## 5. 클라우드 아키텍처 다이어그램
<img width="679" alt="image" src="https://github.com/user-attachments/assets/176c9049-b451-4a15-9a71-270185755a6c" />

### 5.1 모니터링 아키텍처 다이어그램
<img width="593" alt="image" src="https://github.com/user-attachments/assets/0242e76e-8e52-4c2c-a889-771f85d17fb6" />


## 6. 설정 명세

### 6.1 Control Plane
```bash
#!/bin/bash
# Control Plane 공통 초기 설정

# 1. 패키지 설치
apt-get update
apt-get install -y apt-transport-https ca-certificates curl

# 2. Docker 설치
apt-get install -y docker.io
systemctl enable docker
systemctl start docker

# 3. Kubernetes 저장소 추가
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF

apt-get update
apt-get install -y kubelet kubeadm kubectl
apt-mark hold kubelet kubeadm kubectl

# 4. Swap 비활성화
swapoff -a
sed -i '/ swap / s/^/#/' /etc/fstab
```
```bash
# Control Plane kubeadm 초기화
kubeadm init --pod-network-cidr=192.168.0.0/16 --control-plane-endpoint "<LoadBalancer-DNS>"

# kubeconfig 설정
mkdir -p $HOME/.kube
cp /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config

# Calico CNI 설치
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```

### 6.2 Worker Node
```bash
#!/bin/bash
# Worker Node 초기 설정

# 1. 패키지 설치
apt-get update
apt-get install -y apt-transport-https ca-certificates curl docker.io

systemctl enable docker
systemctl start docker

# 2. Kubernetes 설치
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF

apt-get update
apt-get install -y kubelet kubeadm kubectl
apt-mark hold kubelet kubeadm kubectl

# 3. Swap 비활성화
swapoff -a
sed -i '/ swap / s/^/#/' /etc/fstab
```
```bash
# Worker Node 조인
kubeadm join <LoadBalancer-DNS>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
```
### 6.3 BE
#### 6.3.1 Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-server
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 25%
      maxSurge: 25%
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: my-registry/backend-server:latest
        ports:
        - containerPort: 8080
        readinessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 15
          periodSeconds: 20
      restartPolicy: Always
```
#### 6.3.2 Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
  type: ClusterIP
```

#### 6.4 Chat

#### 6.4.1 Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chat-server
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 25%
      maxSurge: 25%
  selector:
    matchLabels:
      app: chat
  template:
    metadata:
      labels:
        app: chat
    spec:
      containers:
      - name: chat
        image: my-registry/chat-server:latest
        ports:
        - containerPort: 8081
        readinessProbe:
          httpGet:
            path: /health
            port: 8081
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /health
            port: 8081
          initialDelaySeconds: 15
          periodSeconds: 20
      restartPolicy: Always
```
#### 6.4.2 Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ai-service
spec:
  selector:
    app: ai
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8000
  type: ClusterIP
```
#### 6.5 Redis

#### 6.5.1 StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
spec:
  serviceName: "redis"
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:6.2
        ports:
        - containerPort: 6379
```
#### 6.5.2 Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  selector:
    app: redis
  ports:
    - protocol: TCP
      port: 6379
  clusterIP: None  # Headless Service for StatefulSet
```

#### 6.6 AI

#### 6.6.1 Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-server
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 25%
      maxSurge: 25%
  selector:
    matchLabels:
      app: ai
  template:
    metadata:
      labels:
        app: ai
    spec:
      containers:
      - name: ai
        image: my-registry/ai-server:latest
        ports:
        - containerPort: 8000
        readinessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 15
          periodSeconds: 20
      restartPolicy: Always
```
#### 6.6.2 Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ai-service
spec:
  selector:
    app: ai
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8000
  type: ClusterIP
```

## 7 비용산정

| 환경      | 설명             | 머신 타입                   | 구성               | 용량       | 수량 | 비용 (월 기준) |
|-----------|------------------|-----------------------------|--------------------|------------|------|----------------|
| Shared    | OpenVPN          | e2-small                    | 0.5 vCPU / 2GB RAM | 10GB       | 1    | $8.43          |
| Shared    | Monitoring        | e2-medium                   | 1 vCPU / 4GB RAM   | 10GB       | 1    | $14.97         |
| Shared    | AI (GPU)          | n1-standard-4 + NVIDIA T4   | 4 vCPU / 15GB RAM  | 100GB      | 1    | $17.23         |
| Shared    | Cloud NAT         | -                           | Egress 30GB        | -          | 1    | ~$3.60         |
| Shared    | Static IP (VPN)   | -                           | -                  | -          | 1    | ~$3.00         |
| Dev       | Chat, AI, BE      | e2-medium                   | 1 vCPU / 4GB RAM   | 50GB       | 3    | $53.55         |
| Dev       | DB                | db-standard-1               | 1 vCPU / 3.75GB    | 100GB      | 1    | $35.43         |
| Dev       | Cloud NAT         | -                           | Egress 30GB        | -          | 1    | ~$3.60         |
| Dev       | HTTPS Load Balancer | -                         | 외부 노출 트래픽  | -          | 1    | ~$6.00         |
| Prod      | Control Plane     | e2-medium                   | 1 vCPU / 4GB RAM   | 100GB      | 1    | $26.76         |
| Prod      | Worker Node       | e2-standard-2               | 2 vCPU / 8GB RAM   | 100GB      | 3    | $106.78        |
| Prod      | DB                | db-standard-1               | 2 vCPU / 7.5GB     | 100GB      | 2    | $123.55        |
| Prod      | Cloud NAT         | -                           | Egress 50GB        | -          | 1    | ~$6.00         |
| Prod      | HTTPS Load Balancer | -                         | 외부 노출 트래픽  | -          | 1    | ~$6.00         |

**월 예상 비용: 약 $415.00**