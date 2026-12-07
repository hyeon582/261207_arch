# 쇼핑몰 주문 웹 서비스 — 단계별 AWS 설계 초안

- 리전: 서울 (ap-northeast-2)
- 서비스: 상품 조회, 장바구니, 주문 생성 및 주문 내역 조회
- 기술 가정: Java / Spring Boot, Amazon RDS for MySQL, HTTPS
- 규모 가정: 사용자 1명은 초기 기능 검증, 1,000명은 확장 검토 단계이다. 사용자 수만으로 동시접속 수나 초당 요청 수(RPS)를 확정할 수 없으므로 실제 인스턴스 사양과 수량은 부하 테스트로 결정한다.
- 설계 범위: 이번 문서는 요청에 따라 EC2 기반 두 단계를 다룬다. 기존 EKS 참조 문서(architecture.md)는 변경하지 않는다.

## 1. 사용자 1명 단계 — 최소 구성

### 1) 병목과 장애 범위

- EC2 1대에서 웹/API 및 Spring Boot를 실행한다. CPU, 메모리, JVM 스레드, 디스크 I/O가 집중되며 EC2 또는 애플리케이션 장애 시 전체 웹 서비스가 중단된다.
- RDS Single-AZ 인스턴스 1대가 주문과 상품 데이터를 처리한다. DB 연결 풀, 쿼리, 잠금, 스토리지가 병목이 될 수 있으며 DB 장애 시 주문·조회 기능이 중단된다.
- 실제 워크로드가 AZ A에 집중되어 해당 AZ 장애에 취약하다. AZ B의 DB 서브넷은 DB 서브넷 그룹을 위한 공간이며 대기 DB가 있는 것은 아니다.

### 2) AWS 구성

- Route 53으로 도메인을 EC2의 고정 퍼블릭 주소(Elastic IP)에 연결한다.
- VPC 및 인터넷 게이트웨이, AZ A의 퍼블릭 서브넷에 EC2 1대를 배치한다. EC2에서 HTTPS를 종료한다(서버 인증서 발급·갱신 필요).
- AZ A·B에 프라이빗 DB 서브넷을 구성하고 RDS DB subnet group에 포함한다. RDS for MySQL Single-AZ 인스턴스는 AZ A에 배치하고 퍼블릭 접근을 차단한다.
- 보안 그룹: EC2는 HTTPS(443)만 외부에 공개하고, DB는 EC2 보안 그룹으로부터 MySQL(3306) 연결만 허용한다. 관리자 접속은 Systems Manager 등으로 제한한다.
- RDS 자동 백업, CloudWatch 기본 지표와 애플리케이션 오류 로그, 예산 알림을 구성한다. 상품 이미지와 정적 파일은 초기에는 EC2에서 제공하되 추후 S3로 이전할 수 있다.

### 3) 좋아지는 기둥과 비용·운영 부담

| Well-Architected 기둥 | 개선점 및 한계 |
| --- | --- |
| 운영 우수성 | 구성 요소가 적어 배포·문제 추적이 단순하나 EC2 OS 패치, 인증서, 앱 운영은 직접 담당 |
| 보안 | HTTPS, DB 비공개, 최소 권한으로 보호; 인터넷에 노출된 EC2는 지속적인 관리 필요 |
| 안정성(신뢰성) | RDS 백업으로 복원 가능하나 EC2·DB·AZ의 단일 장애점은 남음 |
| 성능 효율성 | 초기 부하에는 단순하고 적합하나 수직 확장에 의존 |
| 비용 최적화 | ALB 및 추가 EC2 없이 고정비를 줄임 |
| 지속 가능성 | 필요한 자원만 사용하며 과대 사양을 지양 |

비용 항목: EC2, EBS, 퍼블릭 IPv4, RDS 인스턴스·스토리지·백업, Route 53, 로그 및 데이터 전송. 관리형 RDS로 DB 인프라 운영 부담을 줄이지만 SQL·스키마·접근 권한·백업 복원 확인은 고객 책임이다.

### 4) Mermaid 도식

```mermaid
flowchart LR
    U["사용자 1명"]
    DNS["Route 53"]
    subgraph REG["서울 리전 ap-northeast-2"]
        subgraph VPC["VPC"]
            IGW["Internet Gateway"]
            subgraph AZA["가용영역 A"]
                subgraph PUBA["퍼블릭 서브넷 A"]
                    WEB["EC2 웹 서버 / Spring Boot"]
                end
                subgraph DBA["프라이빗 DB 서브넷 A"]
                    DB[("RDS MySQL Single-AZ")]
                end
            end
            subgraph AZB["가용영역 B"]
                subgraph DBB["프라이빗 DB 서브넷 B"]
                    EMPTY["DB 서브넷 그룹용 / DB 인스턴스 없음"]
                end
            end
        end
    end
    U -->|DNS 조회| DNS
    U -->|HTTPS 요청| IGW
    IGW -->|HTTPS 전달| WEB
    WEB -->|읽기·쓰기 / TLS| DB
```

### 5) draw.io 고도화 시 포함할 경계와 구성 요소

AWS 클라우드 > 서울 리전 > VPC > AZ A·B > 퍼블릭 웹 서브넷 A 및 프라이빗 DB 서브넷 A·B; 사용자, 리전 밖 Route 53, Internet Gateway, EC2, RDS Single-AZ, 보안 그룹, DB 서브넷 그룹.

---

## 2. 사용자 1,000명 단계 — 다중 AZ 고가용성 구성

### 1) 병목과 장애 범위

- 단일 EC2로 처리하던 요청을 두 웹 서버로 분산한다. 서버 또는 AZ 하나가 장애를 겪으면 ALB가 정상 대상을 선택한다. 남은 서버의 용량이 충분해야 서비스 지속이 가능하다.
- 주 DB의 CPU, IOPS, 쿼리, 연결 풀 및 재고 갱신 시 잠금 경쟁은 계속 병목이 될 수 있다. RDS Multi-AZ의 대기 DB는 읽기 분산용이 아니다.
- 주 DB 장애 시 RDS가 대기 DB를 승격하고 DB 엔드포인트를 갱신한다. 전환 중 일시적인 연결 오류가 발생할 수 있으므로 재연결 및 재시도 처리가 필요하다.
- 리전 전체 장애, 공통 애플리케이션 버그, 잘못된 배포·스키마 변경, 공통 의존성 장애는 두 AZ 구성으로 해결되지 않는다.

### 2) 바꿀 AWS 구성

| 항목 | 1명 단계 | 1,000명 단계 |
| --- | --- | --- |
| DNS | Route 53 → EC2 주소 | Route 53 → ALB 별칭 레코드 |
| 진입점 | EC2 직접 HTTPS | 인터넷 연결 ALB 1개, 두 AZ의 퍼블릭 서브넷에 연결; ACM 인증서, 헬스 체크 |
| 웹/API | EC2 1대 | AZ A·B의 프라이빗 웹 서브넷에 EC2 각 1대; Auto Scaling Group 최소 2대로 관리 권장 |
| 데이터 | RDS Single-AZ | RDS Multi-AZ DB 인스턴스 배포: 주 DB(A), 동기 대기 DB(B) |
| 정적 파일 | EC2에서 제공 | S3 비공개 버킷 + CloudFront(OAC)로 분리 |
| 운영 | 기본 로그·백업 | CloudWatch 경보, ALB 대상 상태, DB 지표, 복구·장애 전환 테스트 |

- ALB에서 TLS를 종료하고 내부 EC2로 HTTP를 전달하는 설계로 가정한다. 내부 HTTPS가 필요한 경우 별도 인증서를 적용한다.
- EC2는 ALB 보안 그룹의 애플리케이션 포트만 허용하고, DB는 웹 서버 보안 그룹의 MySQL 포트만 허용한다. EC2와 RDS의 퍼블릭 IP/퍼블릭 접근은 사용하지 않는다.
- 웹 서버는 무상태(stateless)로 구성한다. 로그인 세션은 공유 저장소 또는 검증 가능한 토큰으로 처리하고 파일은 S3에 저장한다. 주문 생성은 DB 트랜잭션, 멱등 키와 재고 동시성 제어로 중복 주문·초과 판매를 방지한다.
- 프라이빗 EC2의 패치 및 외부 연결에는 NAT Gateway 또는 필요한 VPC 엔드포인트를 검토한다. IAM 역할, 비밀 관리, 로그 수집을 적용한다.

### 3) 좋아지는 기둥과 늘어나는 비용·운영 부담

| Well-Architected 기둥 | 개선점 | 비용·운영 부담 및 한계 |
| --- | --- | --- |
| 운영 우수성 | 헬스 체크·경보·자동 교체 | 배포 일관성, 로그 집계, 장애 전환 테스트 필요 |
| 보안 | ALB 뒤 프라이빗 EC2, 비공개 DB·S3 | 보안 그룹, IAM, 인증서, 비밀 관리 복잡도 증가 |
| 안정성(신뢰성) | 웹·DB 계층의 단일 인스턴스 장애점 완화 | 전환 중 오류와 단일 리전 장애는 여전히 존재 |
| 성능 효율성 | 웹 요청 분산, 정적 파일 캐싱 | DB 쓰기·읽기 처리량은 자동으로 두 배가 되지 않음 |
| 비용 최적화 | 캐시와 수요 기반 확장으로 자원 활용 개선 가능 | 최소 두 EC2, ALB, Multi-AZ RDS로 절대 고정비 증가 |
| 지속 가능성 | 캐싱 및 적정 사양·확장 정책으로 낭비 감소 가능 | 대기 자원도 사용하므로 실제 효율 측정 필요 |

추가 비용: EC2 및 EBS 추가분, ALB 시간·LCU, Multi-AZ RDS 인스턴스·스토리지, CloudFront·S3 요청 및 전송량, AZ 간 애플리케이션-DB 트래픽(해당 시), NAT/엔드포인트, 로그·모니터링. 실제 금액은 리전, 사양, 사용 시간, 트래픽을 확정한 뒤 AWS Pricing Calculator로 추정한다.

### 4) Mermaid 도식

```mermaid
flowchart LR
    U["사용자 1,000명 단계"]
    DNS["Route 53"]
    CF["CloudFront"]
    subgraph REG["서울 리전 ap-northeast-2"]
        S3[("S3 비공개 버킷")]
        subgraph VPC["VPC"]
            IGW["Internet Gateway"]
            ALB["인터넷 연결 ALB 1개 / 두 퍼블릭 서브넷 연결"]
            subgraph AZA["가용영역 A"]
                subgraph PUBA["퍼블릭 서브넷 A"]
                    LBA["ALB 노드 A"]
                end
                subgraph WEBA["프라이빗 웹 서브넷 A"]
                    ECA["EC2 웹 서버 A / Spring Boot"]
                end
                subgraph DBA["프라이빗 DB 서브넷 A"]
                    PRIMARY[("RDS 주 DB")]
                end
            end
            subgraph AZB["가용영역 B"]
                subgraph PUBB["퍼블릭 서브넷 B"]
                    LBB["ALB 노드 B"]
                end
                subgraph WEBB["프라이빗 웹 서브넷 B"]
                    ECB["EC2 웹 서버 B / Spring Boot"]
                end
                subgraph DBB["프라이빗 DB 서브넷 B"]
                    STANDBY[("RDS 대기 DB")]
                end
            end
        end
    end
    U -->|DNS 조회| DNS
    U -->|HTTPS 정적 파일 요청| CF
    CF -->|HTTPS 원본 요청 / OAC| S3
    U -->|HTTPS API 요청| IGW
    IGW -->|HTTPS 전달| ALB
    ALB -->|AZ A 요청 처리| LBA
    ALB -->|AZ B 요청 처리| LBB
    LBA -->|트래픽 분산 / HTTP| ECA
    LBA -->|교차 AZ 트래픽 분산 / HTTP| ECB
    LBB -->|트래픽 분산 / HTTP| ECB
    LBB -->|교차 AZ 트래픽 분산 / HTTP| ECA
    ECA -->|읽기·쓰기 / TLS| PRIMARY
    ECB -->|읽기·쓰기 / TLS| PRIMARY
    PRIMARY -. 동기 복제 .-> STANDBY
```

ALB 및 ALB 노드 A·B 표시는 하나의 관리형 로드 밸런서를 논리적으로 표현한 것이며 별도 ALB 세 개가 아니다. 평상시 대기 DB에 애플리케이션 요청을 보내지 않는다. 주·대기 AZ 배치는 예시이며 장애 전환 후 역할이 바뀔 수 있다.

### 5) draw.io 고도화 시 포함할 경계와 구성 요소

AWS 클라우드 > 서울 리전 > VPC > AZ A·B > 각각 퍼블릭·프라이빗 웹·프라이빗 DB 서브넷; 사용자, 리전 밖 Route 53·CloudFront, 리전 내 VPC 밖 S3, Internet Gateway, 두 퍼블릭 서브넷에 연결된 ALB 1개, EC2 A·B, RDS 주·대기 DB, 보안 그룹 및 Auto Scaling Group 경계.

---

## 검증 및 다음 단계

- 1,000명이 등록 사용자인지 동시 사용자 수인지 구분하고 예상 요청 비율, 주문 TPS, 피크 트래픽, 허용 응답시간, RTO/RPO를 정의한다.
- 부하 테스트에서 p95 응답시간, 오류율, EC2 CPU·메모리, ALB 정상 대상 수, RDS CPU·연결 수·IOPS·잠금 대기를 측정한다.
- EC2 한 대 종료 및 RDS 장애 전환을 테스트하고 주문 중복·유실 여부, 재연결, 백업 복구를 검증한다.
- 요구 용량이 확인된 뒤 EC2 Auto Scaling, DB 튜닝·수직 확장 및 필요한 경우 읽기 복제본을 검토한다. 읽기 복제본은 Multi-AZ 대기 DB와 다른 구성이다.

## 참고 자료

- [AWS Well-Architected Framework — 여러 위치에 워크로드 배포](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel10-bp01.html)
- [Amazon RDS Multi-AZ DB 인스턴스 배포](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)
- [Amazon RDS DB 인스턴스 생성 및 서브넷 요구사항](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.html)
- [AWS Pricing Calculator](https://calculator.aws/)
