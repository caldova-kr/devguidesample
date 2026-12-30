---
title: Azure Daily Update — 2026-12-29
description: Application Gateway WAF의 IPv6 보호 GA와 SSMS의 Azure SQL Database Hyperscale 이전 Public Preview
report_date: 2026-12-29
generated_at: 2026-12-30T09:00:16.062+09:00
---

# Azure 일일 업데이트 브리핑 — 2026-12-29

**Application Gateway WAF**의 IPv6 트래픽 보호가 GA로 전환됐습니다.
**SQL Server Management Studio(SSMS)**에는 SQL Server 데이터베이스를
Azure SQL Database Hyperscale로 평가하고 이전하는 Public Preview가 추가됐습니다.

**이번 보고서의 업데이트**

- **Infra:** [Application Gateway WAF — IPv6 보호 GA](#waf-ipv6)
- **Database:** [SSMS — Hyperscale 이전 Public Preview](#ssms-hyperscale)

## 주요 업데이트

### Application Gateway WAF — IPv6 보호 GA { #waf-ipv6 }

IPv4와 IPv6를 함께 받는 웹 서비스에는 두 주소 체계에 적용할 수 있는
보호 정책이 필요합니다. Application Gateway WAF는 HTTP 요청을 검사하고
managed rule set과 custom rule에 따라 정책을 적용합니다.

이번 GA로 dual-stack Application Gateway v2의 IPv6 요청도 IPv4와 같은
WAF 정책으로 검사하고 로그에서 확인할 수 있습니다. 지난
[10월 6일 브리핑의 Public Preview 소개](../2026-10-06/index.md#waf-ipv6)에 이어
같은 기능이 GA로 전환됐습니다.

[![IPv4와 IPv6 요청이 dual-stack Application Gateway의 WAF 정책을 거쳐 IPv4 backend로 전달되는 흐름](images/waf-ipv6.svg)](images/waf-ipv6.svg)

*공식 문서 기반 재구성:
[WAF IPv6 지원](https://learn.microsoft.com/azure/web-application-firewall/ag/application-gateway-waf-faq#does-the-waf-support-ipv6) ·
[Application Gateway dual-stack 구성](https://learn.microsoft.com/azure/application-gateway/ipv6-application-gateway-portal).
그림을 선택하면 확대할 수 있습니다.*

- **요청 검사:** dual-stack frontend로 들어온 IPv4·IPv6 요청에 같은 WAF policy를 적용합니다.
- **규칙과 관측:** IPv6에 managed rule set과 주소·범위 기반 custom rule을 적용하며,
  WAF 로그와 모니터링에서도 트래픽을 확인할 수 있습니다.
- **Geo-based rule:** IPv6 국가·지역 필터링에는 subscription의
  `Microsoft.Network/AllowAppGwWafIpv6Geo` 등록이 필요합니다.

기존 IPv4-only gateway를 dual-stack으로 변환할 수 없고, IPv6 backend도 지원하지
않습니다. 기반 IPv6 Application Gateway는 v2를 지원하는 모든 public cloud 리전과
Azure Government, Microsoft Azure operated by 21Vianet에서 사용할 수 있습니다.
이는 gateway의 가용 범위이며, sovereign cloud에서는 geo-filtering custom rule을
지원하지 않습니다.

**공식 자료:** [GA 발표](https://azure.microsoft.com/updates?id=573861) ·
[IPv6 geo-based custom rule](https://learn.microsoft.com/azure/web-application-firewall/ag/custom-rules-geo-based-ipv6) ·
[가용성과 제한](https://learn.microsoft.com/azure/application-gateway/ipv6-application-gateway-portal)

### SSMS — Hyperscale 이전 Public Preview { #ssms-hyperscale }

SQL Server 데이터베이스를 Azure SQL Database Hyperscale로 옮기려면
호환성 평가, 대상 구성, 데이터 이전과 검증을 함께 계획해야 합니다.
기존에는 이 단계를 여러 도구와 분리된 workflow를 오가며 진행할 수 있었습니다.

이번 Public Preview는 SSMS의 **Upgrade to Hyperscale**에서 평가부터 대상 pool
구성과 이전까지 안내합니다. SQL Server의 선택한 데이터베이스를 BACPAC 파일로
내보내 Hyperscale pool에 가져오고, 이전 결과를 확인하는 흐름입니다.

[![SSMS가 SQL Server의 이전 준비도를 평가하고 BACPAC 파일을 거쳐 Hyperscale pool로 가져오는 흐름](images/ssms-hyperscale.svg)](images/ssms-hyperscale.svg)

*공식 문서 기반 재구성:
[Upgrade to Hyperscale의 평가·이전 단계](https://learn.microsoft.com/ssms/migrate/upgrade-to-azure-sql-hyperscale).
그림을 선택하면 확대할 수 있습니다.*

1. **평가:** 원본 SQL Server에 연결해 데이터베이스별 이전 준비도와 호환성 문제를 확인합니다.
2. **대상 구성:** 평가 결과를 검토하고 기존 Hyperscale pool을 선택하거나 새로 만듭니다.
3. **이전:** 데이터베이스마다 로컬 BACPAC을 만들고 대상 pool에 import한 뒤 결과를 검증합니다.

SSMS 22 이상에서 **Hybrid and Migration** workload와 해당 preview 기능을 켜야
합니다. BACPAC export 중 원본 쓰기 중단을 계획해야 하며, BACPAC은 암호화되지
않으므로 파일 접근을 보호해야 합니다. 공식 문서는 **200GB보다 큰 데이터베이스**에는
Azure Database Migration Service를 사용하도록 안내합니다.

**공식 자료:** [Public Preview 발표](https://azure.microsoft.com/updates?id=583246) ·
[이전 절차와 제한](https://learn.microsoft.com/ssms/migrate/upgrade-to-azure-sql-hyperscale)
