---
title: "Supabase 정리: 무엇을 대신해 주고, 무엇에 묶이게 하나"
date: 2026-12-16
excerpt: "Supabase가 대신해 주는 것과 묶이게 되는 것을 Postgres·MySQL·MongoDB, 다른 호스팅 서비스와 비교하며 정리한다"
categories:
  - Database
tags:
  - supabase
  - postgresql
  - mysql
  - mongodb
  - BaaS
  - 데이터베이스
---

새 서비스를 만들 때 가장 먼저 막히는 곳은 보통 화면이 아니라 뒤쪽이다. 회원가입, 로그인, 파일 업로드, 실시간 알림까지 붙이려면 손이 꽤 많이 간다. 그래서 요즘은 이 부분을 통째로 맡길 수 있는 서비스를 많이 찾는다. Supabase도 그중 하나다.

그런데 Supabase를 처음 보면 헷갈리는 지점이 있다. "DB 서비스인가, 백엔드 서비스인가?" 답부터 말하면 둘 다다. 다만 그 둘을 한 덩어리로 보면 선택을 그르치기 쉽다. 이 글은 그 구분부터 시작한다.

## 결론: Supabase는 Postgres 위에 얹은 백엔드 플랫폼이다

Supabase의 중심에는 PostgreSQL이 있다. 그 위에 인증(Auth), 파일 저장(Storage), 실시간 구독(Realtime), 테이블을 REST·GraphQL API로 자동 노출하는 기능, 서버 로직(Edge Functions)을 붙여 놓았다.

즉 "DB를 빌려 쓰는 것"보다는 **"DB와 백엔드 기본 기능을 한 번에 빌려 쓰는 것"**에 가깝다. 빠르게 시작하기에는 강력하지만, 어디까지를 Supabase에 맡길지는 따로 판단해야 한다.

## 이유: 무엇이 한 덩어리로 들어 있나

Supabase를 구성하는 요소를 나눠 보면 다음과 같다.

- **DB**: 관리형 PostgreSQL
- **자동 API**: PostgREST로 테이블을 REST API로 바로 노출, pg_graphql로 GraphQL 지원
- **인증**: 이메일, 소셜 로그인, MFA
- **실시간**: 테이블 변경을 구독하는 Realtime
- **스토리지**: 파일 업로드와 접근 권한
- **보안 모델**: Row Level Security(RLS)로 행 단위 접근을 DB 안에서 제어
- **서버 로직**: Edge Functions

여기서 중요한 점은 Supabase가 **표준 Postgres를 쓴다**는 것이다. 특수한 DB 엔진을 쓰지 않으니, 나중에 떠나더라도 데이터는 일반 Postgres 덤프로 옮길 수 있다. 이식성이 있다는 뜻이다.

## 예시 1: DB 엔진 비교

Supabase를 고르기 전에, 애초에 어떤 DB가 맞는지부터 봐야 한다.

| 항목 | PostgreSQL | MySQL | MongoDB |
|---|---|---|---|
| 데이터 모델 | 관계형 + JSONB 혼용 | 관계형 | 문서(BSON) |
| 스키마 | 엄격하지만 필요하면 유연하게 | 엄격함 | 기본적으로 유연함 |
| 트랜잭션·정합성 | ACID, 복잡한 조인에 강함 | ACID(InnoDB), 단순 읽기 워크로드에 강함 | 다중 문서 트랜잭션 지원, 조인 설계는 약함 |
| 확장 기능 | PostGIS, pgvector 등 풍부함 | 상대적으로 제한적 | 검색·집계 파이프라인 중심 |
| 수평 확장 | 샤딩은 Citus 등 별도 구성 | Vitess 등 외부 도구 | 샤딩이 내장됨 |
| 라이선스 | PostgreSQL License(자유로움) | GPL 계열 듀얼 라이선스(Oracle 소유) | SSPL(오픈소스 인정 논쟁이 있음) |
| 어울리는 경우 | 범용, 복잡한 쿼리, 정합성이 중요한 서비스 | 웹 서비스, 기존 LAMP 자산 | 스키마 변화가 잦은 데이터, 로그성 데이터 |

요약하면, 데이터 사이에 관계가 많고 정합성이 중요하면 Postgres나 MySQL이 맞다. 스키마가 자주 바뀌고 문서 단위로 다루는 데이터가 많으면 MongoDB가 편하다. Postgres는 이 둘 사이에서 JSONB로 문서형 데이터도 어느 정도 담을 수 있어서, 처음부터 하나만 고르라면 범용성이 높은 편이다.

## 예시 2: 호스팅 서비스 비교

같은 Postgres라도 어디에 올리느냐에 따라 얻는 것이 다르다.

| 서비스 | 엔진 | 특징 | 주의할 점 |
|---|---|---|---|
| Supabase | Postgres | Auth, Storage, Realtime, 자동 API까지 통합 | 백엔드 기능을 많이 쓸수록 Supabase 종속이 커짐 |
| AWS RDS / Aurora | Postgres, MySQL 등 | 세밀한 제어, AWS 생태계 연동 | 인증이나 API는 직접 구현해야 함 |
| Neon | Postgres | 서버리스, 브랜칭, 유휴 시 scale-to-zero, 인증(Neon Auth)과 파일 스토리지도 제공 | 백엔드 기능은 최근에 붙은 것이라 범위를 공식 문서로 확인해야 함 |
| PlanetScale | MySQL(Vitess), Postgres | 대규모 MySQL 샤딩에 강하고 Postgres도 지원 | 무료 플랜이 없음(가장 싼 단일 노드 Postgres가 월 $5부터) |
| Firebase | Firestore(NoSQL), SQL Connect(Postgres) | 모바일·실시간 앱에 강함 | Firestore는 관계형 쿼리에 제약이 많음. Postgres는 SQL Connect(Cloud SQL)로 따로 붙여야 하고 벤더 종속이 강함 |
| MongoDB Atlas | MongoDB | 관리형 MongoDB | DB 기능에 집중되어 있고 백엔드 기능은 없음 |

Supabase와 RDS를 비교하면 핵심 차이는 **무엇을 직접 만들어야 하느냐**다. Supabase는 인증과 API를 기본으로 주고, RDS는 DB만 주고 나머지는 직접 짓게 한다. 반대로 말하면 RDS는 설정과 운영에 대한 통제권이 더 많다.

## 예시 3: Supabase의 장단점

| 장점 | 단점 |
|---|---|
| 표준 Postgres라 이식성이 좋음 | Auth, Edge Functions를 많이 쓸수록 Supabase 종속이 생김 |
| 인증, 스토리지, 실시간을 한 번에 제공 | RLS 설정이 틀리면 데이터가 노출될 수 있음 |
| 오픈소스이고 셀프호스팅도 가능 | 트래픽이 커지면 비용 예측이 어려워질 수 있음 |
| 자동 API로 초기 개발 속도가 빠름 | 커넥션 풀링과 쿼리 튜닝은 여전히 직접 해야 함 |
| 무료 플랜으로 시작 가능(활성 프로젝트 2개, DB 500MB, 월 활성 사용자 5만 명) | 무료 프로젝트는 1주일 동안 활동이 없으면 일시정지됨 |

Firebase와 비교하면 방향이 조금 다르다. 관계형 데이터와 SQL이 필요하면 Supabase가 맞고, 모바일 SDK 중심의 실시간 앱이라면 Firebase가 더 편할 수 있다.

## 정리: DB 선택과 호스팅 선택은 따로 본다

Supabase를 고민할 때 가장 많이 하는 실수는 "Supabase냐 MongoDB냐"로 묻는 것이다. 이 질문은 두 층이 섞여 있다. DB 엔진을 고르는 질문이 있고, 그 DB를 어디서 어떤 기능과 함께 쓸지 고르는 질문이 있다.

그래서 판단은 이렇게 나누면 편하다.

- **데이터 정합성과 복잡한 쿼리가 핵심이다** → Postgres 계열을 고른다. 이 중에서 빨리 가고 싶으면 Supabase, 직접 제어하고 싶으면 RDS다.
- **대규모 샤딩이 처음부터 필요하다** → MongoDB나 샤딩에 특화된 MySQL 계열을 검토한다.
- **백엔드 기본 기능을 직접 만들 시간이 없다** → Supabase처럼 통합 플랫폼을 쓴다. 단, 종속 범위는 미리 정해 둔다.

결국 Supabase를 고르는 이유는 "가장 좋은 DB라서"가 아니라, **필요한 기능을 가장 적은 비용으로 얻을 수 있어서**여야 한다. 그 기준이 서면 나머지 선택은 자연스럽게 따라온다.

> 요금과 무료 한도는 2026년 12월 공식 문서 기준이다. 자주 바뀌니 쓰기 전에 최신 값을 한 번 더 확인하자.

## 참고

- [Supabase 공식 문서](https://supabase.com/docs) — 기능별 구성과 가이드
- [Supabase 요금](https://supabase.com/pricing) — 무료 플랜 한도와 일시정지 조건
- [PostgreSQL 공식 문서](https://www.postgresql.org/docs/) — Postgres 기능과 JSONB 등 세부 동작
- [Row Level Security — Supabase 문서](https://supabase.com/docs/guides/database/postgres/row-level-security) — RLS 설정과 주의점
- [MongoDB 공식 문서](https://www.mongodb.com/docs/) — 문서 모델과 샤딩 구조
