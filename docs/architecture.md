# 참조 아키텍처 도식

```mermaid
flowchart LR
    User["사용자"]
    DNS["Amazon Route 53"]
    CF["Amazon CloudFront"]
    S3["Amazon S3 버킷"]

    subgraph VPC["VPC"]
        subgraph PUB["퍼블릭 서브넷 (AZ A / AZ B)"]
            ALB["Application Load Balancer"]
        end

        subgraph WEB_A["프라이빗 웹 서브넷 (AZ A)"]
            EC2A["EC2 웹 서버 A"]
        end

        subgraph WEB_B["프라이빗 웹 서브넷 (AZ B)"]
            EC2B["EC2 웹 서버 B"]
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
    CF -->|정적 파일 원본 조회| S3

    User -->|HTTPS 요청| ALB
    ALB -->|HTTPS 요청 전달| EC2A
    ALB -->|HTTPS 요청 전달| EC2B

    EC2A -->|읽기·쓰기| Primary
    EC2B -->|읽기·쓰기| Primary
    Primary -. 동기 복제 .-> Standby
```
