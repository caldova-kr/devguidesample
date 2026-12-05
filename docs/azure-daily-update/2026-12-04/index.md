---
title: Azure Daily Update — 2026-12-04
description: Azure Monitor pipeline의 관리형 OTLP 로그·메트릭·트레이스 수집과 Application Gateway 응답 식별 정보 제어
report_date: 2026-12-04
generated_at: 2026-12-05T09:00:16.235+09:00
---

# Azure 일일 업데이트 브리핑 — 2026-12-04

**Azure Monitor pipeline의 OpenTelemetry 수집이 Public Preview로 발표됐습니다.**
애플리케이션의 표준 OTLP 데이터를 한곳에서 받아 Azure Monitor로 보내고,
로그를 클라우드 전송 전에 가공하거나 통신 단절 동안 로컬에 보관할 수 있습니다.
**Application Gateway에는 응답의 gateway 식별 정보 노출을 끄는 GA 설정**이 추가됐습니다.

**이번 보고서의 업데이트**

- **Infra:**
  [Azure Monitor pipeline — 관리형 OpenTelemetry 수집](#monitor-pipeline-otel) ·
  [Application Gateway — 응답 식별 정보 제어](#appgw-server-information)

## 주요 업데이트

### Azure Monitor pipeline — 관리형 OpenTelemetry 수집 Public Preview { #monitor-pipeline-otel }

OpenTelemetry는 애플리케이션의 로그·메트릭·트레이스를 공통 방식으로 기록하고
전송하는 계측 체계입니다. 여러 애플리케이션의 데이터를 로컬에서 모아 가공하려면
계측 SDK뿐 아니라 중간 수집 계층도 필요하며, 기존에는 OpenTelemetry Collector
등의 수신·가공·전송 설정을 직접 운영해야 했습니다.

이번 프리뷰는 **Azure Monitor pipeline이 표준 OTLP 로그·메트릭·트레이스를
받아 Azure Monitor로 전달하는 관리형 수집 경로**를 제공합니다. 데이터 발생지
가까이에서 실행하고, Azure의 Data collection rule(DCR)로 수신 endpoint와
가공·목적지를 관리합니다. 애플리케이션이나 기존 agent·sidecar Collector가
OTLP를 보낼 수 있어, 각 송신자의 계측과 중앙 수집 계층을 분리할 수 있습니다.
[기능 발표와 수집 구조](https://techcommunity.microsoft.com/blog/azureobservabilityblog/looking-for-a-managed-opentelemetry-collector-azure-monitor-pipeline-now-does-th/4576014)

[![온프레미스와 다른 클라우드의 애플리케이션·서버가 OTLP 또는 Syslog를 가까운 Arc-enabled Kubernetes의 Azure Monitor pipeline으로 보내고, pipeline이 Azure workspace로 전달하는 공식 아키텍처](images/pipeline-architecture.png)](images/pipeline-architecture.png)

*출처: Microsoft Learn,
[What is Azure Monitor pipeline?](https://learn.microsoft.com/azure/azure-monitor/data-collection/pipeline-overview).
그림을 선택하면 원본 크기로 볼 수 있습니다. 그림은 여러 위치의 수집 계층과
Log Analytics 전달 흐름을 보여 주며, **OTel 메트릭의 목적지는 별도의 Azure Monitor workspace**입니다.*

**수집·처리·전송 흐름**

1. **수신:** 여러 애플리케이션이나 Collector가 하나의 **OTLP/gRPC listener**로
   로그·메트릭·트레이스를 보냅니다. 기본 포트는 TCP 4317이며,
   TLS 또는 mTLS로 송신 구간을 보호할 수 있습니다.
2. **구성:** Kubernetes 배포에서는 Arc extension이 pipeline을 실행합니다.
   Settings DCR은 listener·TLS 같은 실행 설정을, dataflow DCR은 수집할
   신호·변환·목적지를 정의합니다. DCR association으로 해당 extension에
   구성을 전달하며, 구성 전달과 실제 telemetry 전달은 별도 경로입니다.
3. **로컬 처리:** OTel 로그에 KQL filtering·schematization·aggregation을
   적용해 전송 전에 불필요한 레코드를 줄이거나 필드를 정리합니다.
   **이 변환은 로그에만 적용되며, 메트릭·트레이스에는 적용되지 않습니다.**
4. **전송:** 로그는 Log Analytics의 `OTelLogs` 또는 호환 custom table로,
   트레이스는 `OTelSpans`·`OTelEvents`·`OTelResources`로 전달합니다.
   메트릭은 Azure Monitor workspace에 저장합니다.
5. **단절 대응:** Persistent storage를 설정하면 수신한 데이터를 로컬에
   보관하고, 연결 복구 후 자동으로 다시 전송합니다. 프로세스 재시작에도
   보관 데이터를 읽어 전송을 재개하지만, 용량·보존 기간 한도에 도달하면
   오래된 레코드를 버립니다. 수신 전에 유실된 데이터까지 복구하는 기능은 아닙니다.

[DCR 구성과 동작](https://learn.microsoft.com/azure/azure-monitor/data-collection/pipeline-overview#pipeline-configuration) ·
[로그 변환 범위](https://learn.microsoft.com/azure/azure-monitor/data-collection/pipeline-transformations) ·
[버퍼 동작·한도](https://learn.microsoft.com/azure/azure-monitor/data-collection/pipeline-persistent-storage)

**변화의 의미와 도입 경계**

여러 송신자가 사용하는 중앙 수집 계층의 listener·routing을 Azure에서 관리하면서,
데이터가 환경 밖으로 나가기 전에 로그 가공과 버퍼링을 적용할 수 있습니다.
로그 양을 줄이면 전송량과 ingestion volume을 줄일 수 있지만,
**pipeline 실행 인프라와 데이터 ingestion 비용은 별도**입니다.
Pipeline 자체에 대한 추가 요금이 없다는 것이 전체 수집 비용이 없다는 뜻은 아닙니다.

관리형인 것은 pipeline의 구성·Azure Monitor 통합입니다.
**고객은 pipeline이 실행되는 Kubernetes·VM·서버 환경을 계속 운영해야 합니다.**
또한 목적지는 현재 Azure Monitor로 한정되므로, 외부 TSDB로 보내는 Collector를
그대로 대체하는 기능은 아닙니다.
[관리 책임](https://learn.microsoft.com/azure/azure-monitor/data-collection/pipeline-faq#is-azure-monitor-pipeline-fully-managed-by-azure) ·
[목적지 제한](https://learn.microsoft.com/azure/azure-monitor/data-collection/pipeline-destinations)

**가용성**

- **호스팅:** Arc-enabled Kubernetes의 DCR 기반 배포, Azure의 Linux VM,
  Arc-enabled Linux server 배포가 Preview입니다. Kubernetes 공식 지원 목록은
  TKGm 1.28.11, K3s 1.33.3+k3s1, AKS Arc 1.32.7,
  OpenShift(Strato 1.6.1부터)이며, 일반 Azure AKS를 같은 지원 대상으로
  간주해서는 안 됩니다.
- **리전:** DCR 기반 Kubernetes extension은 미주(East US·Canada Central·Brazil South 등),
  유럽(West Europe·Germany West Central·Sweden Central 등),
  아시아·태평양(**Korea Central·Korea South**, Japan East·Southeast Asia·Australia East 등),
  중동·아프리카(UAE North·Qatar Central·South Africa North 등)에서 제공합니다.
  전체 목록은 [공식 지원 리전](https://learn.microsoft.com/azure/azure-monitor/data-collection/pipeline-support#supported-regions-for-dcr-based-kubernetes-deployments)을
  확인하며, 프리뷰에서는 DCR과 목적지 workspace를 같은 리전에 둡니다.
  이 목록은 VM extension의 리전 범위를 대신하지 않습니다.
- **설정:** 새 Kubernetes 배포는 Azure CLI·ARM template의 DCR 모델을 사용합니다.
  Portal은 기존 PipelineGroup 관리용입니다. Syslog·CEF 수집의 GA와
  이번 **OTLP 수집의 Public Preview**는 구분해야 합니다.

**공식 자료:**
[Azure Updates 발표](https://azure.microsoft.com/updates?id=582683) ·
[기능 설명](https://techcommunity.microsoft.com/blog/azureobservabilityblog/looking-for-a-managed-opentelemetry-collector-azure-monitor-pipeline-now-does-th/4576014) ·
[개요·아키텍처](https://learn.microsoft.com/azure/azure-monitor/data-collection/pipeline-overview) ·
[입력 신호·프로토콜](https://learn.microsoft.com/azure/azure-monitor/data-collection/pipeline-sources) ·
[지원 범위](https://learn.microsoft.com/azure/azure-monitor/data-collection/pipeline-support)

## 기타 업데이트

### Application Gateway — 응답 식별 정보 제어 GA { #appgw-server-information }

`Server` 응답 헤더와 기본 오류 페이지의 gateway 식별 정보를
Portal·Azure PowerShell·REST API 설정으로 끌 수 있습니다.
[발표](https://azure.microsoft.com/updates?id=582734) ·
[Server information 설정](https://learn.microsoft.com/azure/application-gateway/global-configuration#server-information)
