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

Supabase를 처음 보면 "DB 서비스인가, 백엔드 서비스인가?"부터 헷갈린다. 답은 둘 다다. 이 글은 Supabase가 무엇을 대신해 주는지, 그 대가로 무엇에 묶이게 되는지를 정리한다.

## 결론: Supabase는 Postgres 위에 얹은 백엔드 플랫폼이다

Supabase의 중심에는 PostgreSQL이 있다. 그 위에 인증(Auth), 파일 저장(Storage), 실시간 구독(Realtime), 테이블을 REST·GraphQL API로 자동 노출하는 기능, 서버 로직(Edge Functions)을 붙여 놓았다.

즉 "DB를 빌려 쓰는 것"보다는 **"DB와 백엔드 기본 기능을 한 번에 빌려 쓰는 것"**에 가깝다. 빠르게 시작하기에는 강력하지만, 어디까지를 Supabase에 맡길지는 따로 정해야 한다.

## 이유: 무엇을 대신해 주나

Supabase가 대신해 주는 일을 나눠 보면 다음과 같다.

- **DB**: 관리형 PostgreSQL
- **자동 API**: PostgREST로 테이블을 REST API로 바로 노출, pg_graphql로 GraphQL 지원
- **인증**: 이메일, 소셜 로그인, MFA
- **실시간**: 테이블 변경을 구독하는 Realtime
- **스토리지**: 파일 업로드와 접근 권한
- **보안 모델**: Row Level Security(RLS)로 행 단위 접근을 DB 안에서 제어
- **서버 로직**: Edge Functions

여기서 중요한 점은 Supabase가 **표준 Postgres를 쓴다**는 것이다. 특수한 DB 엔진을 쓰지 않으니, 나중에 떠나더라도 데이터는 일반 Postgres 덤프로 옮길 수 있다. 묶이는 것은 DB가 아니라 그 위에 얹은 Auth, Storage, Edge Functions 쪽이다.

Postgres를 쓴다는 것은 곧 MySQL이나 MongoDB가 아니라는 뜻이기도 하다. 관계형 데이터와 조인이 많고 정합성이 중요하면 잘 맞는다. JSONB로 문서형 데이터도 어느 정도 담을 수 있다. 반대로 처음부터 대규모 샤딩이 필요하거나 데이터를 문서 단위로만 다룬다면, MongoDB 계열 서비스가 더 편할 수 있다.

## 예시 1: 비슷한 서비스와 비교

Supabase와 자주 비교되는 서비스를 놓고 보면, 차이는 **무엇을 직접 만들어야 하느냐**에서 갈린다.

| 서비스 | 엔진 | 특징 | 주의할 점 |
|---|---|---|---|
| Supabase | Postgres | Auth, Storage, Realtime, 자동 API까지 통합 | 백엔드 기능을 많이 쓸수록 Supabase 종속이 커짐 |
| AWS RDS / Aurora | Postgres, MySQL 등 | 세밀한 제어, AWS 생태계 연동 | 인증이나 API는 직접 구현해야 함 |
| Neon | Postgres | 서버리스, 브랜칭, 유휴 시 scale-to-zero, 인증(Neon Auth)과 파일 스토리지도 제공 | 백엔드 기능은 최근에 붙은 것이라 범위를 공식 문서로 확인해야 함 |
| PlanetScale | MySQL(Vitess), Postgres | 대규모 MySQL 샤딩에 강하고 Postgres도 지원 | 무료 플랜이 없음(가장 싼 단일 노드 Postgres가 월 $5부터) |
| Firebase | Firestore(NoSQL), SQL Connect(Postgres) | 모바일·실시간 앱에 강함 | Firestore는 관계형 쿼리에 제약이 많음. Postgres는 SQL Connect(Cloud SQL)로 따로 붙여야 하고 벤더 종속이 강함 |
| MongoDB Atlas | MongoDB | 관리형 MongoDB | DB 기능에 집중되어 있고 백엔드 기능은 없음 |

RDS는 DB만 주고 나머지는 직접 짓게 한다. 대신 설정과 운영에 대한 통제권이 더 많다. Firebase와는 방향이 조금 다르다. 관계형 데이터와 SQL이 중심이면 Supabase가 맞고, 모바일 SDK 중심의 실시간 앱이라면 Firebase가 더 편할 수 있다.

## 예시 2: Supabase의 장단점

| 장점 | 단점 |
|---|---|
| 표준 Postgres라 이식성이 좋음 | Auth, Edge Functions를 많이 쓸수록 Supabase 종속이 생김 |
| 인증, 스토리지, 실시간을 한 번에 제공 | RLS 설정이 틀리면 데이터가 노출될 수 있음 |
| 오픈소스이고 셀프호스팅도 가능 | 트래픽이 커지면 비용 예측이 어려워질 수 있음 |
| 자동 API로 초기 개발 속도가 빠름 | 커넥션 풀링과 쿼리 튜닝은 여전히 직접 해야 함 |
| 무료 플랜으로 시작 가능(활성 프로젝트 2개, DB 500MB, 월 활성 사용자 5만 명) | 무료 프로젝트는 1주일 동안 활동이 없으면 일시정지됨 |

무료 플랜을 넘어서면 Pro 플랜이 월 $25부터 시작한다. 사이드 프로젝트라면 무료로 충분히 써 볼 수 있지만, 일시정지 조건 때문에 오래 켜 둘 데모나 서비스에는 맞지 않는다.

## 정리: Supabase에 무엇을 맡길지 먼저 정한다

Supabase를 쓸지 고민할 때는 "좋은 서비스인가"보다 "어디까지 맡길 것인가"를 먼저 정하는 편이 낫다.

- **DB만 맡긴다** → 표준 Postgres라 언제든 옮길 수 있다. 종속은 거의 없다.
- **Auth, Storage까지 맡긴다** → 개발 속도가 크게 빨라진다. 대신 나중에 옮길 때 이 부분을 다시 만들어야 한다.
- **Edge Functions까지 맡긴다** → 백엔드 대부분이 Supabase 안에 들어간다. 빠르게 출시하는 데는 좋지만 종속이 가장 크다.

결국 Supabase를 고르는 이유는 "가장 좋은 DB라서"가 아니라, **필요한 백엔드 기능을 가장 적은 비용으로 얻을 수 있어서**여야 한다. 맡길 범위를 먼저 정해 두면, 나중에 떠나야 할 때도 무엇을 다시 만들어야 하는지 분명해진다.

> 요금과 무료 한도는 2026년 12월 공식 문서 기준이다. 자주 바뀌니 쓰기 전에 최신 값을 한 번 더 확인하자.

## 참고

- [Supabase 공식 문서](https://supabase.com/docs) — 기능별 구성과 가이드
- [Supabase 요금](https://supabase.com/pricing) — 무료 플랜 한도와 일시정지 조건
- [PostgreSQL 공식 문서](https://www.postgresql.org/docs/) — Postgres 기능과 JSONB 등 세부 동작
- [Row Level Security — Supabase 문서](https://supabase.com/docs/guides/database/postgres/row-level-security) — RLS 설정과 주의점
- [MongoDB 공식 문서](https://www.mongodb.com/docs/) — 문서 모델과 샤딩 구조
