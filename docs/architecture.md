# 참조 아키텍처 도식

## Amazon EKS 기반 Kubernetes 아키텍처

```mermaid
flowchart LR
    User["사용자"]
    DNS["Amazon Route 53"]
    CF["Amazon CloudFront"]
    S3[("Amazon S3 버킷")]
    EKS["Amazon EKS Control Plane<br/>AWS 관리 VPC"]

    subgraph VPC["애플리케이션 VPC"]
        subgraph PUB["퍼블릭 서브넷 2개 (AZ A / AZ B)"]
            ALB["Application Load Balancer"]
        end

        subgraph DATA["EKS 데이터 플레인"]
            subgraph WEB_A["프라이빗 웹 서브넷 (AZ A)"]
                subgraph NODE_A["EC2 Worker Node A"]
                    PodA["Spring Boot Pod A"]
                end
            end
            subgraph WEB_B["프라이빗 웹 서브넷 (AZ B)"]
                subgraph NODE_B["EC2 Worker Node B"]
                    PodB["Spring Boot Pod B"]
                end
            end
            subgraph K8S["Kubernetes 논리 리소스"]
                Ingress["Ingress"]
                LBC["AWS Load Balancer Controller"]
                SVC["Service (ClusterIP)"]
                DEP["Deployment (replicas: 2)"]
            end
        end

        subgraph DB_A["프라이빗 DB 서브넷 (AZ A)"]
            Primary[("RDS 주 DB")]
        end
        subgraph DB_B["프라이빗 DB 서브넷 (AZ B)"]
            Standby[("RDS 대기 DB")]
        end
    end

    User -->|DNS 조회| DNS
    User -->|HTTPS 정적 파일 요청| CF
    CF -->|HTTPS 원본 조회| S3
    User -->|HTTPS API 요청| ALB
    ALB -->|HTTP 요청 전달 - Pod IP| PodA
    ALB -->|HTTP 요청 전달 - Pod IP| PodB
    PodA -->|DB 읽기·쓰기 - TLS| Primary
    PodB -->|DB 읽기·쓰기 - TLS| Primary
    Primary -. 동기 복제 .-> Standby

    Ingress -. 백엔드 지정 .-> SVC
    LBC -. Ingress 감시 .-> Ingress
    LBC -. ALB 및 대상 그룹 구성 .-> ALB
    SVC -. 셀렉터로 대상 지정 .-> PodA
    SVC -. 셀렉터로 대상 지정 .-> PodB
    DEP -. ReplicaSet을 통한 복제본 관리 .-> PodA
    DEP -. ReplicaSet을 통한 복제본 관리 .-> PodB
    EKS <-->|Kubernetes API 및 노드 관리| NODE_A
    EKS <-->|Kubernetes API 및 노드 관리| NODE_B
```

## 요청 흐름

- 정적 파일: 사용자 → CloudFront → S3 (비공개 버킷, OAC 적용).
- 동적 API: 사용자 → ALB → Spring Boot Pod → RDS 주 DB.
- Route 53은 정적 파일 및 API 도메인의 DNS 조회를 처리한다.
- RDS는 Multi-AZ DB 인스턴스 구성으로 주 DB에서 대기 DB로 동기 복제한다. 대기 DB는 일반 읽기 요청 대상이 아니다.

## Kubernetes 구성 및 설계 가정

- Amazon EKS의 AWS 관리형 Control Plane은 애플리케이션 VPC 외부의 AWS 관리 VPC에 위치한다.
- EC2 관리형 노드 그룹을 사용하며, 프라이빗 서브넷의 서로 다른 AZ에 워커 노드를 배치한다. Deployment의 복제본 2개는 topology spread constraints 등을 사용해 AZ 간 분산한다.
- AWS Load Balancer Controller는 워커 노드에서 실행되며 Ingress 설정에 따라 인터넷 연결 ALB와 대상 그룹을 구성한다. Ingress에 `alb.ingress.kubernetes.io/target-type: ip`를 적용하여 ALB가 Pod IP로 직접 트래픽을 전달한다. Service는 백엔드 Pod 선택에 사용되며 이 모드의 실제 외부 요청 경로에 별도 중계 홉으로 들어가지 않는다.
- 외부 HTTPS는 ALB에서 TLS 종료하고, 내부 ALB-to-Pod 연결은 HTTP로 가정한다. DB 연결은 TLS를 사용한다.
- 실선은 요청 또는 관리 통신, 점선은 복제 또는 논리적 구성 관계를 나타낸다. Kubernetes 논리 리소스 그룹은 실제 별도 서브넷이 아니다.
- 학습용 참조 설계로 NAT Gateway/VPC 엔드포인트, ECR, IAM, 보안 그룹, 모니터링 등 세부 운영 구성은 생략했다.

## 참고 문서

- [AWS - EKS ALB Ingress](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html)
- [AWS - EKS Control Plane](https://docs.aws.amazon.com/eks/latest/best-practices/control-plane.html)
