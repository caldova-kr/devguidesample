---
title: Azure Daily Update — 2026-12-08
description: App Service·Functions의 post-quantum TLS 자동 협상과 HorizonDB의 AzureRM Terraform 지원 GA, Databricks workspace 지원 요청 프리뷰
report_date: 2026-12-08
generated_at: 2026-12-09T09:00:13+09:00
---

# Azure 일일 업데이트 브리핑 — 2026-12-08

**App Service·Azure Functions의 post-quantum TLS key exchange**가 GA로
발표됐습니다. 호환 client와 플랫폼 front end가 hybrid key exchange를 자동
협상하며, 애플리케이션이나 인증서를 바꿀 필요는 없습니다.
**HorizonDB는 AzureRM provider의 Terraform 지원**을 GA로 제공해
데이터베이스 인프라를 선언적 배포·변경 검토 흐름에 포함합니다.

**이번 보고서의 업데이트**

- **AI & Apps:** [App Service·Functions — post-quantum TLS GA](#post-quantum-tls) ·
  [Databricks — workspace에서 지원 요청 Public Preview](#databricks-support)
- **Database:** [HorizonDB — Terraform 지원 GA](#horizondb-terraform)

## 주요 업데이트

### App Service·Azure Functions — Post-quantum TLS key exchange GA { #post-quantum-tls }

**기존 TLS 연결의 호환성을 유지하면서 장기 기밀성 보호를 보강하는 hybrid key exchange**

TLS는 client와 서버가 암호화 통신에 사용할 key를 합의하고 인증서로 상대를
인증하는 프로토콜입니다. 현재의 암호화 트래픽을 수집해 두었다가 미래의 양자
컴퓨터로 해독하려는 *harvest-now, decrypt-later* 위험에 대비하려면,
인증서 관리와 별개로 key exchange도 보강해야 합니다.

이번 기능은 기존 **X25519와 post-quantum ML-KEM-768을 결합한
`X25519MLKEM768`**을 App Service front end에서 협상하도록 합니다.
기존 classical key exchange만 사용하던 inbound 연결에서도, 양쪽이 지원하면
두 방식의 key material을 함께 사용합니다. 앱을 다시 배포하거나 별도
post-quantum 인증서를 발급받지 않고 적용하는 플랫폼 기능입니다.
([동작과 적용 범위](https://learn.microsoft.com/azure/app-service/overview-tls#post-quantum-hybrid-key-exchange))

[![Client와 App Service front end 사이에서는 TLS 1.3 hybrid key exchange를 협상하고, front end와 앱 worker 사이는 독립된 연결로 처리하는 구조](images/post-quantum-tls.svg)](images/post-quantum-tls.svg)

*공식 문서 기반 재구성:
[App Service TLS](https://learn.microsoft.com/azure/app-service/overview-tls#post-quantum-hybrid-key-exchange)와
[공식 상세 글](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html).
그림을 선택하면 확대할 수 있습니다.*

**연결에서 달라지는 부분**

- **자동 협상:** TLS 1.3 client와 해당 front end가 모두 hybrid group을
  지원하면 handshake에서 사용합니다. 지원하지 않는 client는 기존 classical
  key exchange로 연결합니다.
- **구간별 보호:** 대상은 client → App Service front end입니다.
  End-to-end TLS를 켠 front end → worker 연결은 별도로 협상하며,
  이번 hybrid 지원 범위에 포함되지 않습니다.
- **인증과 key exchange 분리:** 기존 인증서·binding 요건은 유지됩니다.
  Custom domain과 mTLS 연결도 포함되지만, 인증서 서명 자체를 post-quantum으로
  바꾸는 기능은 아닙니다.
- **강제 설정 없음:** `X25519MLKEM768`은 cipher suite가 아니라 TLS
  supported group입니다. Cipher-suite 설정으로 켜거나 강제하지 않으며,
  최소 TLS 버전을 1.3으로 설정해도 classical group을 사용하는 TLS 1.3
  client가 차단되는 것은 아닙니다.

**가용성:** Public Azure의 App Service Web Apps와 App Service 인프라에서
실행하는 Windows·Linux Functions가 대상입니다. **Azure Container Apps에서
실행하는 Functions는 제외**됩니다. GA 공지에도 단계적 rollout이 명시돼 있어
리전과 연결을 처리하는 front end에 따라 협상 가능 여부가 다를 수 있습니다.
이는 모든 리전의 모든 연결에 적용이 완료됐다는 뜻은 아닙니다.

**공식 자료:**
[GA 발표](https://azure.microsoft.com/updates?id=582748) ·
[Hybrid key exchange·보호 구간](https://learn.microsoft.com/azure/app-service/overview-tls#post-quantum-hybrid-key-exchange) ·
[Rollout·호환성과 확인 방법](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html)

### Azure HorizonDB — Terraform 지원 GA { #horizondb-terraform }

**지원 리소스를 HCL로 정의하고 변경 계획·state로 관리하는 AzureRM 통합**

Azure HorizonDB는 compute와 storage를 분리한 PostgreSQL 기반 관리형
데이터베이스입니다. 데이터베이스를 반복 배포하려면 SQL schema뿐 아니라
Azure 리소스의 생성·설정 변경도 재현할 수 있어야 합니다.
Terraform은 원하는 인프라 상태를 HCL로 선언하고, provider를 통해 실제
리소스에 반영하는 Infrastructure as Code 도구입니다.

이번 발표는 **Azure Provider for Terraform(`azurerm`)의 HorizonDB native
지원 GA**입니다. HorizonDB에 Terraform을 쓰는 것이 처음 가능해졌다는
뜻이 아니라, 지원 리소스·속성을 AzureRM의 리소스 모델로 관리하는 경로가
추가된 것입니다. Azure Resource Manager API를 직접 사용하는 AzAPI와는
구분됩니다.
([발표](https://azure.microsoft.com/updates?id=578291) ·
[AzureRM·AzAPI의 역할](https://learn.microsoft.com/azure/developer/terraform/overview) ·
[기존 AzAPI 리소스 정의](https://learn.microsoft.com/azure/templates/microsoft.horizondb/2026-01-20-preview/clusters?tabs=terraform))

[![HCL 구성과 Terraform state를 바탕으로 변경 계획을 검토한 뒤 AzureRM provider를 통해 지원되는 HorizonDB 리소스에 반영하는 관리 흐름](images/horizondb-terraform.svg)](images/horizondb-terraform.svg)

*공식 문서 기반 재구성:
[HorizonDB Terraform 발표](https://azure.microsoft.com/updates?id=578291)와
[Terraform on Azure 개요](https://learn.microsoft.com/azure/developer/terraform/overview).
데이터 query 경로가 아닌 인프라 관리 흐름이며, 그림을 선택하면 확대할 수 있습니다.*

**배포·변경 관리 흐름**

1. **선언:** 지원되는 HorizonDB 리소스와 설정을 HCL로 작성합니다.
2. **검토:** Terraform의 변경 계획으로 배포 전에 변경 내용을 확인합니다.
3. **반영:** AzureRM provider를 통해 지원 리소스를 생성·조회·수정·삭제하고
   Terraform state로 구성을 관리합니다.
4. **기존 환경 연결:** 지원되는 기존 리소스를 state에 import해 이후 관리에
   포함할 수 있습니다. 재사용 module과 CI/CD pipeline에도 결합할 수 있습니다.

핵심 변화는 HorizonDB 인프라를 다른 Azure 리소스와 함께 선언하고,
변경을 적용하기 전에 검토하는 흐름을 native provider로 구성할 수 있다는
점입니다. **모든 HorizonDB 기능·속성의 Terraform 지원을 뜻하지는 않으므로**
사용할 provider 버전의 리소스별 지원 범위를 확인해야 합니다.
이번 발표는 Terraform 지원에 관한 것으로, 데이터베이스 기능 전체의 새로운
GA 전환이나 리전 확대 발표가 아닙니다.

HorizonDB의 데이터 모델과 활용 예는
[벡터 검색·그래프 소개](../../services/azure-horizondb/movielog-graph-vector/index.md)에서
이어 볼 수 있습니다.

**공식 자료:**
[Terraform 지원 GA 발표](https://azure.microsoft.com/updates?id=578291) ·
[AzureRM provider 문서](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs) ·
[Terraform의 선언·변경 검토 개념](https://learn.microsoft.com/azure/developer/terraform/overview) ·
[HorizonDB 개요](https://learn.microsoft.com/azure/horizondb/overview)

## 기타 업데이트

<a id="databricks-support"></a>

- **Azure Databricks — Workspace에서 Databricks 지원 요청 — Public Preview:**
  `Get support` 양식이 workspace·문제 정보를 채우고 cluster·job run·SQL
  warehouse 등의 진단 파일을 첨부해 지원 요청을 제출합니다.
  Databricks와 직접 맺은 지원 계약과 등록된 authorized support contact가
  필요하며, Azure 지원 플랜 이용자는 Microsoft에 요청하는 별도 경로를
  사용합니다. Global Azure public region 대상이며 Government·China
  workspace는 제외됩니다.
  [발표](https://azure.microsoft.com/updates?id=582502) ·
  [계약 요건·진단 수집·제출 흐름](https://learn.microsoft.com/azure/databricks/resources/submit-support-case-in-product)
