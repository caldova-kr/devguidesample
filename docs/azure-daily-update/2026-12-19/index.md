---
title: Azure Daily Update — 2026-12-19
description: Azure Databricks Private network gateway GA로 serverless compute에서 고객 네트워크와 방화벽을 경유하는 연결
report_date: 2026-12-19
generated_at: 2026-12-20T09:04:43+09:00
---

# Azure 일일 업데이트 브리핑 — 2026-12-19

**Azure Databricks Private network gateway**가 GA로 전환됐습니다.
Serverless compute에서 고객 VNet과 연결된 네트워크의 여러 리소스에 접근하고,
고객 방화벽을 거치는 outbound 경로를 구성할 수 있습니다.

**이번 보고서의 업데이트**

- **AI & Apps:** [Databricks — Private network gateway GA](#databricks-private-network-gateway)

## 주요 업데이트

### Azure Databricks — Private network gateway GA { #databricks-private-network-gateway }

Azure Databricks serverless compute는 Databricks가 관리하는 실행 환경에서
워크로드를 처리합니다. 이 환경에서 고객 VNet의 여러 private resource나
연결된 온프레미스 시스템에 접근하려면 해당 네트워크로 향하는 경로가 필요합니다.
Private Link의 private endpoint rule이 개별 cloud resource에 직접 연결하는 반면,
Private network gateway는 하나의 managed gateway를 통해 고객 네트워크로 연결합니다.

고객은 이 경로로 여러 리소스에 접근하거나 자체 방화벽과 식별 가능한 source IP를
사용하도록 serverless egress를 구성할 수 있습니다. 지난
[10월 17일 브리핑의 Public Preview 소개](../2026-10-17/index.md#databricks-private-network-gateway)에
이어, 이번에는 동일 기능이 GA로 전환됐습니다.

[![Databricks serverless에서 고객 VNet의 gateway subnet을 거쳐 데이터베이스, 방화벽과 온프레미스에 연결하고 Storage에는 별도 Private Link를 사용하는 구조](images/private-network-gateway-azure.png)](images/private-network-gateway-azure.png)

*출처: Microsoft Learn, [Private network gateway](https://learn.microsoft.com/azure/databricks/security/network/serverless-network-security/private-network-gateway).
공식 원본이며, 그림을 선택하면 원본 크기로 볼 수 있습니다.*

**연결과 경로 선택**

- 고객이 VNet subnet을 `Microsoft.Databricks/workspaces`에 위임하면
  Databricks가 gateway를 배치합니다. Gateway를 지나는 트래픽은 VNet의
  routing에 따라 ExpressRoute·VPN으로 연결된 네트워크에도 도달할 수 있습니다.
- Gateway는 계정 수준의 Network connectivity configuration(NCC) 안에 만들고,
  NCC를 연결한 workspace의 serverless 제품에서 사용합니다.
- `SPECIFIC_DESTINATIONS`는 지정한 DNS 목적지만 gateway로 보냅니다.
  `ALL_TRAFFIC`는 우선순위가 더 높은 경로에 해당하지 않는 나머지 egress를 보냅니다.
- Private endpoint rule과 Azure service endpoint가 gateway보다 우선합니다.
  따라서 `ALL_TRAFFIC`도 모든 트래픽을 고객 방화벽으로 보내지는 않습니다.

여러 private resource마다 별도의 연결 인프라를 구축하는 대신 기존 고객 네트워크의
경로와 보안 장비를 활용할 수 있습니다. 다만 Azure Storage의 Blob·ADLS 트래픽은
gateway로 service endpoint 경로를 덮어쓸 수 없으므로, private 연결이 필요하면
해당 sub-resource의 Private Link rule을 따로 구성합니다.

**지원 조건과 리전:** Premium plan이 필요하며 gateway 과금이 적용됩니다.
Gateway와 위임 subnet은 NCC와 같은 리전에 있어야 합니다.
[지원 리전 목록](https://learn.microsoft.com/azure/databricks/resources/feature-region-support#security-features-availability)에는
미주의 East US·West US 2, 유럽의 West Europe·UK South, 아시아·태평양의
Korea Central·Japan East·Southeast Asia·Australia East 등이 포함됩니다.
리전별 가용성과 개별 워크로드의 multi-region 실행은 별도로 검토해야 합니다.

**공식 자료:**
[GA 발표](https://azure.microsoft.com/updates?id=583590) ·
[구조·경로·제한](https://learn.microsoft.com/azure/databricks/security/network/serverless-network-security/private-network-gateway) ·
[지원 리전](https://learn.microsoft.com/azure/databricks/resources/feature-region-support#security-features-availability)
