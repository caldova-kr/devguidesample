---
title: Azure Daily Update — 2026-12-03
description: Virtual Network routing appliance의 Shared capacity Public Preview로 같은 리전의 여러 appliance가 200 Gbps 용량을 공유합니다.
report_date: 2026-12-03
generated_at: 2026-12-04T09:02:38+09:00
---

# Azure 일일 업데이트 브리핑 — 2026-12-03

**Virtual Network routing appliance의 Shared capacity가 Public Preview로 공개됐습니다.**
여러 VNet의 appliance가 대역폭을 개별 예약하는 대신 같은 리전의 용량을 공유합니다.
트래픽 전달 경로는 각 appliance에 유지하며, 용량 공유가 네트워크 연결을 자동으로
만들거나 consumer별 처리량을 보장하지는 않습니다.

**이번 보고서의 업데이트**

- **Infra:** [Virtual Network routing appliance — Shared capacity Public Preview](#routing-appliance-shared-capacity)

## 주요 업데이트

### Virtual Network routing appliance — Shared capacity Public Preview { #routing-appliance-shared-capacity }

Azure Virtual Network routing appliance는 VNet 안에서 패킷을 전달하는
Azure 관리형 네트워크 리소스입니다. 전용 네트워크 하드웨어를 사용하는
forwarding layer이며, 사용자가 직접 VM을 운영해 전달 계층을 구성할 필요가 없습니다.
기존 dedicated capacity 모델에서는 appliance마다 대역폭을 따로 예약하므로,
서로 다른 VNet의 부하가 다른 시간에 몰려도 용량은 각각 확보해야 했습니다.

이번 Shared capacity는 **같은 Azure 리전의 여러 appliance가 하나의 capacity
provider에서 대역폭을 공유**하도록 바꿉니다. 각 consumer는 독립적으로 트래픽을
전달하고, provider와의 연결은 전달 경로가 아니라 용량을 얻는 관계입니다.
따라서 여러 VNet의 합산 수요를 기준으로 용량을 계획하면서 appliance별
불필요한 예약을 줄일 수 있습니다.
[공유 용량 개요](https://learn.microsoft.com/azure/virtual-network/virtual-network-routing-appliance-overview#routing-appliance-shared-capacity)

[![왼쪽은 여섯 routing appliance의 개별 대역폭 예약, 오른쪽은 하나의 200 Gbps provider 용량을 여섯 consumer가 공유하는 공식 비교도](images/routing-appliance-capacity-comparison.png)](images/routing-appliance-capacity-comparison.png)

*출처: Microsoft Learn,
[Routing appliance shared capacity](https://learn.microsoft.com/azure/virtual-network/virtual-network-routing-appliance-overview#routing-appliance-shared-capacity).
공식 원본이며, 점선은 트래픽 경로가 아닌 용량 연결입니다.
그림을 선택하면 원본 크기로 볼 수 있습니다.*

**Provider와 consumer의 동작**

1. **Capacity provider:** 200 Gbps의 용량을 가진 routing appliance를 만듭니다.
   현재 Shared capacity가 지원하는 provider tier는 200 Gbps입니다.
2. **Consumer:** 각 VNet의 `VirtualNetworkApplianceSubnet`에 appliance를 만들고,
   provider의 전체 Azure resource ID를 참조합니다. Consumer의 bandwidth `0`은
   공유 용량 선택을 뜻하며, 패킷 전달을 끄는 설정이 아닙니다.
3. **트래픽 전달:** UDR, peering, route table 연결과 보안 규칙은 별도로 구성합니다.
   용량 연결이 이를 생성하거나 provider를 추가 routing hop으로 삽입하지 않습니다.
4. **용량 사용:** consumer를 늘려도 전체 공유 용량은 200 Gbps입니다.
   Consumer마다 200 Gbps를 확보하거나 합산 용량이 자동 증가하는 방식이 아닙니다.

**개별 예약에서 합산 수요 기반 설계로**

여러 VNet의 트래픽 peak가 서로 다를 때 개별 appliance에 묶여 있던 여유 용량을
함께 활용할 수 있다는 점이 핵심입니다. 다만 **consumer별 처리량, 균등 배분,
bursting 또는 자동 확장은 보장되지 않습니다.** 동시에 발생하는 peak와 증가 여유를
고려하고, 합산 부하에서 연결·처리량·장애 시 동작을 검증해야 합니다.
[구성·검증 가이드](https://learn.microsoft.com/azure/virtual-network/how-to-create-virtual-network-routing-appliance#configure-routing-appliance-shared-capacity)

**Preview 지원 조건과 가용성**

- **연결 범위:** provider와 consumer는 같은 리전에 있어야 합니다.
  Provider당 최대 31개 consumer를 연결하며, consumer 하나는 provider 하나만
  참조합니다. Provider 한도는 구독·리전당 2개입니다.
- **기능 등록:** `Microsoft.Network/AllowVirtualNetworkApplianceCapacityProvider`와
  `Microsoft.Network` resource provider 등록이 필요합니다.
- **리전·구독:** Shared capacity는 배포할 구독과 리전의 지원 여부를 별도로
  확인해야 합니다. Standalone routing appliance의 GA 리전 목록을 이 Preview의
  지원 범위로 간주하면 안 됩니다. 공식 가이드는 Shared capacity 전용 리전 목록을
  제시하지 않으므로 한국 리전 지원도 확정할 수 없습니다.

이번 발표는 **Shared capacity의 Public Preview**이며, 이미 GA인 standalone
routing appliance 전체의 상태 변경이 아닙니다.

**공식 자료:**
[Preview 발표](https://azure.microsoft.com/updates?id=582395) ·
[구조·동작·제한](https://learn.microsoft.com/azure/virtual-network/virtual-network-routing-appliance-overview) ·
[지원 조건·구성·검증](https://learn.microsoft.com/azure/virtual-network/how-to-create-virtual-network-routing-appliance)
