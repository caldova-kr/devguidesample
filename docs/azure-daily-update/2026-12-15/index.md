---
title: Azure Daily Update — 2026-12-15
description: PostgreSQL Premium SSD v2 storage autogrow GA로 자동 확장의 증가율과 최대 용량을 지정할 수 있습니다.
report_date: 2026-12-15
generated_at: 2026-12-16T09:04:04+09:00
---

# Azure 일일 업데이트 브리핑 — 2026-12-15

**Azure Database for PostgreSQL의 Premium SSD v2 storage autogrow가 GA로
발표됐습니다.** 자동 확장 때마다 현재 할당 용량의 몇 %를 추가할지, 자동으로
늘릴 최대 용량은 얼마로 제한할지 설정할 수 있습니다. 기존 Premium SSD의
용량 두 배 증가 방식보다 확장 단위를 세밀하게 제어하는 변화입니다.

**이번 보고서의 업데이트**

- **Database:** [PostgreSQL — Premium SSD v2 storage autogrow GA](#postgresql-ssdv2-autogrow)

## 주요 업데이트

### Azure Database for PostgreSQL — Premium SSD v2 storage autogrow GA { #postgresql-ssdv2-autogrow }

**용량 부족에 따른 자동 확장에 증가율과 최대 크기 지정**

Storage autogrow는 데이터베이스의 여유 저장 공간이 부족해질 때 할당 용량을
자동으로 늘리는 기능입니다. 데이터 증가를 예상해 운영자가 매번 수동으로
용량을 변경하는 부담을 줄입니다. 기존 Premium SSD에서는 자동 확장 때 다음
disk 크기로 이동하면서 용량이 두 배로 늘어나므로, 필요한 공간보다 큰 폭으로
증설될 수 있었습니다.

이번 발표는 이 자동 확장 기능의 **Premium SSD v2 지원을 GA로 알리는
공지**입니다. Premium SSD v2에서는 매번 **현재 할당 용량에 더할 비율**을
정하고, **자동 확장의 최대 총용량**도 별도로 지정합니다. 예를 들어 증가율을
20%, 최대 용량을 4 TiB로 설정해 확장 단위와 전체 증가 범위를 함께 제한할 수
있습니다. 용량 부족 대응을 자동화하면서도 한 번의 증설로 불필요하게 큰 공간을
할당하는 일을 줄이는 데 의미가 있습니다.
[GA 발표와 설정 예](https://azure.microsoft.com/updates?id=580100)

<div role="region" aria-label="Premium SSD v2 자동 확장 흐름 — 가로로 스크롤 가능" tabindex="0" style="overflow-x: auto;">
  <a href="images/postgresql-ssdv2-autogrow.svg">
    <img src="images/postgresql-ssdv2-autogrow.svg" alt="여유 공간 감소로 autogrow 조건이 충족되면 PostgreSQL storage를 온라인으로 확장한다. 증가 정책은 현재 할당 용량 대비 추가 비율과 자동 확장 최대 용량을 각각 지정한다." style="width: 100%; min-width: 640px; max-width: none;">
  </a>
</div>

*공식 문서 기반 재구성:
[GA 공지의 증가율·최대 용량](https://azure.microsoft.com/updates?id=580100)과
[Learn의 autogrow 동작·설정 의미](https://learn.microsoft.com/azure/postgresql/scale/how-to-auto-grow-storage).
20%·4 TiB는 공지의 설정 예이며 기본값이 아닙니다. 그림을 선택하면 원본 크기로 볼 수 있습니다.*

**자동 확장의 동작과 제어 범위**

- **공간 부족 감지:** 여유 공간에 따른 autogrow 조건이 충족되면 storage를
  온라인으로 확장합니다. 증가율을 20%로 설정하는 것은 **사용률이 20%일 때
  확장한다는 뜻이 아닙니다.**
- **증가량 지정:** `autoGrowIncrementPercent`는 현재 할당 용량의 몇 %를
  추가할지 나타냅니다. 사용 중인 데이터 크기가 아니라 **할당한 storage
  용량**을 기준으로 합니다.
- **최대 용량 지정:** `autoGrowMaxThresholdMb`는 자동으로 확장할 수 있는
  최대 storage 크기입니다. 현재 또는 요청한 storage 용량 이상이어야 합니다.
  이는 자동 용량 증가의 상한이지 database 전체 요금의 상한은 아닙니다.
- **확장 후 유지:** 자동 축소는 지원하지 않습니다. 데이터를 삭제해 사용량이
  줄어도 이미 늘어난 할당 용량이 자동으로 작아지지 않습니다.

[설정 필드의 의미·온라인 확장·축소 제한](https://learn.microsoft.com/azure/postgresql/scale/how-to-auto-grow-storage#steps-to-enable-storage-autogrow-during-server-provisioning)

**도입 시 확인할 조건**

Premium SSD v2는 **General Purpose·Memory Optimized** compute tier에서
제공됩니다. 이 발표를 기존 Premium SSD 서버의 storage type까지 자동으로
바꾸는 기능으로 해석해서는 안 됩니다. 두 storage type 사이의 online migration은
지원하지 않으며, 전환은 새 Premium SSD v2 서버로의 복원 또는 migration용
read replica 경로를 확인해야 합니다.
[Premium SSD v2 지원 조건과 전환 제약](https://learn.microsoft.com/azure/postgresql/compute-storage/concepts-storage-premium-ssd-v2#limitations-and-considerations)

최대 용량 설정은 공간 모니터링을 대체하지 않습니다. 특히 Learn은 **높은
WAL 사용량에서는 autogrow가 동작하지 않는다**고 설명하므로, transaction log
증가까지 자동으로 해결된다고 가정하지 않아야 합니다.
[Autogrow 제한·FAQ](https://learn.microsoft.com/azure/postgresql/scale/how-to-auto-grow-storage#frequently-asked-questions-faq)

!!! note "GA 발표와 구성 문서의 Preview 표기"
    Azure Updates의 이번 발표 상태는 GA입니다. 다만 Learn의 구성·storage
    문서에는 아직 Public Preview 표기가 남아 있고, 증가율·상한 설정 예제도
    preview REST API를 사용합니다. 기능의 GA 발표와 구성 API의 버전 상태는
    구분해서 확인해야 합니다.

**공식 자료:**
[GA 발표](https://azure.microsoft.com/updates?id=580100) ·
[Autogrow 동작·설정](https://learn.microsoft.com/azure/postgresql/scale/how-to-auto-grow-storage) ·
[Premium SSD v2 개요·지원 조건](https://learn.microsoft.com/azure/postgresql/compute-storage/concepts-storage-premium-ssd-v2)
