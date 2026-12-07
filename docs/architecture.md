# Kubernetes 적용 참조 아키텍처 도식

기존 EC2 웹 서버 구성을 Amazon EKS 기반 Kubernetes 워크로드로 변경한 참조 아키텍처입니다. ALB는 퍼블릭 서브넷에 배치하고, EKS 워커 노드와 애플리케이션 Pod 및 RDS는 프라이빗 서브넷에 배치합니다.

## 아키텍처 다이어그램

```mermaid
flowchart LR
    User[사용자]
    Route53[Route 53]
    CloudFront[CloudFront]
    S3[(S3 버킷)]

    User -->|DNS 조회| Route53
    User -->|정적 파일 요청| CloudFront
    CloudFront -->|정적 파일 제공| S3
    Route53 -->|애플리케이션 도메인 라우팅| ALB

    subgraph VPC[VPC]
        direction LR

        subgraph PublicSubnet[퍼블릭 서브넷]
            ALB[Application Load Balancer]
        end

        subgraph PrivateAppSubnet[프라이빗 애플리케이션 서브넷]
            subgraph EKS[Amazon EKS 클러스터]
                direction TB
                Ingress[Kubernetes Ingress]
                Service[Kubernetes Service]
                subgraph NodeGroup[EKS 워커 노드 그룹]
                    direction LR
                    PodA[웹 애플리케이션 Pod A]
                    PodB[웹 애플리케이션 Pod B]
                end
                HPA[Horizontal Pod Autoscaler]
                Ingress -->|라우팅 규칙| Service
                Service -->|Pod 트래픽 분산| PodA
                Service -->|Pod 트래픽 분산| PodB
                HPA -.->|Pod 수 자동 조정| PodA
                HPA -.->|Pod 수 자동 조정| PodB
            end
            LBC[AWS Load Balancer Controller]
            LBC -.->|Ingress 감시 및 ALB 구성| ALB
        end

        subgraph PrivateDBSubnet[프라이빗 데이터베이스 서브넷]
            Primary[(RDS 주 DB)]
            Standby[(RDS 대기 DB)]
        end

        PodA -->|읽기·쓰기| Primary
        PodB -->|읽기·쓰기| Primary
        Primary -.->|동기 복제| Standby
    end

    User -->|HTTPS 요청| ALB
    ALB -->|HTTPS 요청 전달| Ingress
```

## 주요 구성 요소

- **Amazon EKS**: Kubernetes 컨트롤 플레인 관리형 서비스입니다.
- **EKS 워커 노드 그룹**: 프라이빗 서브넷에서 애플리케이션 Pod를 실행합니다.
- **Ingress / AWS Load Balancer Controller**: Ingress 규칙을 바탕으로 ALB를 구성하고 외부 요청을 클러스터 내부로 전달합니다.
- **Kubernetes Service**: 여러 애플리케이션 Pod로 트래픽을 분산합니다.
- **Horizontal Pod Autoscaler(HPA)**: 메트릭에 따라 애플리케이션 Pod 수를 자동 조정합니다.
- **RDS**: 애플리케이션의 읽기·쓰기 요청을 주 DB가 처리하고 대기 DB로 동기 복제합니다.
- **CloudFront / S3**: 정적 콘텐츠를 배포합니다.

> 참고: 실제 운영 환경에서는 EKS API 엔드포인트 접근 정책, 노드 및 Pod의 네트워크 구성, ALB 대상 유형(IP 또는 Instance), RDS 보안 그룹 및 자격 증명 관리 등을 별도로 설계해야 합니다.
