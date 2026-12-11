---
title: Azure Daily Update — 2026-12-10
description: PostgreSQL 19에서 azure_ai·pgvector·DiskANN·Apache AGE를 사용하는 AI 확장 stack의 Public Preview
report_date: 2026-12-10
generated_at: 2026-12-11T09:00:16+09:00
---

# Azure 일일 업데이트 브리핑 — 2026-12-10

**Azure Database for PostgreSQL의 AI 확장 stack이 PostgreSQL 19를 지원합니다.**
`azure_ai`로 모델을 호출하고, `pgvector`·`pg_diskann`으로 임베딩을 저장·검색하며,
Apache AGE로 관계 그래프를 질의하는 구성을 새 engine 버전에서도 평가할 수 있습니다.
이번 발표의 상태는 **Public Preview**입니다.

**이번 보고서의 업데이트**

- **Database:** [Azure Database for PostgreSQL — PostgreSQL 19 AI 확장 stack Public Preview](#postgresql-19-ai-stack)

## 주요 업데이트

### Azure Database for PostgreSQL — PostgreSQL 19 AI 확장 stack Public Preview { #postgresql-19-ai-stack }

AI 애플리케이션에는 문서의 의미를 숫자 벡터로 표현하는 임베딩, 비슷한 내용을 찾는
벡터 검색, 사람·상품·문서 사이의 관계를 따라가는 그래프 질의가 쓰입니다.
Azure Database for PostgreSQL은 이 기능을 확장으로 제공하므로 관계형 데이터
가까이에서 AI 처리와 검색을 조합할 수 있습니다.
다만 새 PostgreSQL major version을 선택할 때는 engine 지원과 별개로
필요한 확장의 호환성을 확인해야 합니다.

이번 발표는 기존 AI 기능을 처음 도입하는 것이 아니라 **`azure_ai`·`pg_diskann`·
Apache AGE·`pgvector`의 PostgreSQL 19 지원**을 알리는 프리뷰입니다.
새 engine을 검토하면서 모델 호출부터 벡터 검색·관계 탐색까지 같은 PostgreSQL
환경에서 평가할 수 있다는 점이 핵심입니다.
[발표](https://azure.microsoft.com/updates?id=582477) ·
[PostgreSQL 19 확장 지원 목록](https://learn.microsoft.com/azure/postgresql/extensions/concepts-extensions-by-engine?pivots=postgresql-19)

<div role="region" aria-label="PostgreSQL 19 AI 확장 구조 — 가로로 스크롤 가능" tabindex="0" style="overflow-x: auto;">
  <a href="images/postgresql-19-ai-stack.svg">
    <img src="images/postgresql-19-ai-stack.svg" alt="DB 안의 azure_ai가 외부 Azure OpenAI에 임베딩을 요청하고 반환된 벡터를 저장하는 흐름. vector와 pg_diskann은 벡터 저장·검색을, Apache AGE는 별도의 그래프 질의를 담당한다." style="width: 100%; min-width: 640px; max-width: none;">
  </a>
</div>

*공식 문서 기반 재구성:
[모델 호출과 임베딩 저장](https://learn.microsoft.com/azure/postgresql/azure-ai/generative-ai-azure-openai) ·
[DiskANN 검색](https://learn.microsoft.com/azure/postgresql/extensions/how-to-use-pgdiskann) ·
[AGE 그래프](https://learn.microsoft.com/azure/postgresql/azure-ai/generative-ai-age-overview).
그림을 선택하면 원본 크기로 볼 수 있습니다.*

**각 확장의 역할과 데이터 흐름**

- **`azure_ai` — SQL에서 모델 호출:** Azure OpenAI 등 외부 AI 서비스의 endpoint와
  인증을 설정한 뒤 SQL 함수로 호출합니다. 임베딩 생성 함수는 입력 텍스트를
  모델에 보내 숫자 배열을 돌려받습니다. **모델 자체가 PostgreSQL 안에서 실행되는 것은 아닙니다.**
  [AI 서비스 통합](https://learn.microsoft.com/azure/postgresql/azure-ai/generative-ai-azure-overview)
- **`pgvector` — 임베딩 저장과 거리 계산:** 확장의 실제 이름은 `vector`입니다.
  반환된 임베딩을 테이블의 `vector` 열에 저장하고, 질의 벡터와의 거리를 기준으로
  가까운 행을 찾습니다.
  [벡터 저장·질의](https://learn.microsoft.com/azure/postgresql/extensions/how-to-use-pgvector)
- **`pg_diskann` — 벡터 검색 index:** `vector`에 의존하며 벡터 열에
  DiskANN index를 만듭니다. 모든 벡터를 비교하는 대신 근사 최근접 이웃 검색을
  사용할 수 있습니다. 실제 index 사용 여부는 PostgreSQL query planner가 결정합니다.
  [DiskANN 동작](https://learn.microsoft.com/azure/postgresql/extensions/how-to-use-pgdiskann)
- **Apache AGE — 관계 탐색:** Node와 edge로 관계를 저장하고 openCypher를
  SQL의 `cypher()` 함수 안에서 실행합니다. 벡터로 찾은 항목의 연결 관계를
  추가 탐색하는 식으로 애플리케이션에서 두 질의를 조합할 수 있습니다.
  네 확장을 설치하면 자동으로 하나의 RAG pipeline이 만들어지는 것은 아닙니다.
  [그래프 기능·질의](https://learn.microsoft.com/azure/postgresql/azure-ai/generative-ai-age-overview)

**도입 판단에 필요한 지원 범위**

공식 PostgreSQL 19 목록의 버전은 `azure_ai` **2.5.6**, `pg_diskann` **0.6.6**,
`age` **1.8.1**, `vector` **0.8.7**입니다.
확장은 서버의 allowlist에 추가하고 사용할 database마다 설치합니다.
AGE에는 `shared_preload_libraries` 설정과 서버 재시작도 필요합니다.
다른 PostgreSQL 버전이나 HorizonDB의 확장 버전·설정을 그대로 적용하지 말고
대상 engine의 목록을 기준으로 확인해야 합니다.
[버전별 목록](https://learn.microsoft.com/azure/postgresql/extensions/concepts-extensions-by-engine?pivots=postgresql-19) ·
[AGE 활성화](https://learn.microsoft.com/azure/postgresql/azure-ai/generative-ai-age-overview#azure-customers-can-enable-the-age-extension)

**가용성:** 현재 PostgreSQL 19 프리뷰 서버의 생성·업그레이드 지원 범위는 다음과 같습니다.

- **미주:** Canada Central, East US, East US 2, West Central US.
- **아시아:** East Asia.

**Korea Central·Korea South는 PostgreSQL 19 프리뷰 지원 목록에 없습니다.**
이는 PostgreSQL 서버의 가용성이며 연결할 AI 모델의 배포 리전·가용성을 뜻하지 않습니다.
DB에서 외부 모델로 입력이 전달되므로 모델 endpoint의 위치와 데이터 전송 경로도
함께 검토해야 합니다.
[PostgreSQL 19 지원 범위](https://learn.microsoft.com/azure/postgresql/configure-maintain/concepts-supported-versions#postgresql-version-19-preview)

**공식 자료:**
[Public Preview 발표](https://azure.microsoft.com/updates?id=582477) ·
[PostgreSQL 19 확장 목록](https://learn.microsoft.com/azure/postgresql/extensions/concepts-extensions-by-engine?pivots=postgresql-19) ·
[임베딩 생성·저장 예제](https://learn.microsoft.com/azure/postgresql/azure-ai/generative-ai-azure-openai)
