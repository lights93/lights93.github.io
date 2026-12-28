---
title: "내가 써야 남의 편지가 열린다: Supabase RLS 적용기"
date: 2026-12-29
excerpt: "내가 편지를 써야 남의 편지가 열리는 규칙을 Supabase DB 안에 두면서 RLS가 해 준 일과 해 주지 못한 일을 정리한다"
categories:
  - Database
tags:
  - supabase
  - postgresql
  - RLS
  - 보안
---

[지난 글](/posts/supabase-db-비교/)에서 Supabase의 단점으로 "RLS 설정이 틀리면 데이터가 노출될 수 있음"이라고 한 줄 적었다. 이번에는 작은 앱에 직접 적용하면서 그 한 줄을 풀어 본다.

앱은 가까운 사람끼리 우체통을 하나 만들어 매일 감사 편지를 넣는 서비스다. 규칙은 하나다. **오늘 내 편지를 써야 남이 오늘 쓴 편지가 열린다.** 끝내 안 썼다면 다음 날 아침 7시에 열린다.

남이 뭐라고 썼는지 궁금하면 나도 쓰게 된다. 그 궁금증을 노리고 넣은 규칙이다.

## 먼저 개념부터: RLS는 함수가 아니다

이 글에는 헷갈리기 쉬운 말이 네 개 나온다.

- **RLS(Row Level Security):** 테이블에 켜는 기능이다. 켜 두면 사용자가 테이블을 읽을 때 DB가 한 행씩 "이 사람이 봐도 되나?"를 따지고, 안 되는 행은 빼고 준다.
- **정책(policy):** 그때 쓰는 판단 기준이다. "내가 이 우체통의 멤버일 때만"처럼 조건을 적어 테이블에 붙인다. RLS만 켜고 정책을 붙이지 않으면 아무 행도 보이지 않는다.
- **DB 함수:** DB 안에 저장해 두고 이름으로 부르는 코드다. 테이블에 붙는 규칙이 아니라, 누군가 불러야 실행된다. Supabase에서는 화면에서도 부를 수 있다.
- **`security definer` 함수:** 부른 사람이 아니라 함수 주인의 권한으로 실행되는 DB 함수다.

건물에 빗대면 쉽다. RLS는 방문마다 달린 자물쇠이고, 정책은 누구에게 열어 줄지 적은 규칙이다.

- **보통 함수**는 손님의 심부름꾼이다. 손님이 못 여는 방은 심부름꾼도 못 연다. RLS가 그대로 걸린다.
- **`security definer` 함수**는 마스터키를 든 직원이다. 모든 방이 열린다. RLS를 건너뛴다.

그래서 직원이 "이 손님에게 보여 줘도 되나?"를 확인하지 않고 꺼내 주면, 자물쇠가 멀쩡해도 소용이 없다.

둘을 같이 쓰기도 한다. 정책의 조건 안에서 함수를 불러 "봐도 되나?"의 답을 받을 수 있다. 이 글의 예시도 그렇게 한다. 이때도 RLS는 테이블에 붙은 정책 쪽이고, 함수는 답만 돌려준다.

## 결론: 규칙은 DB에 두고, RLS는 두 번째 잠금으로 쓴다

- 편지를 열지 말지는 화면이 아니라 DB가 정한다.
- "열렸는가"를 판단하는 코드는 DB 함수 하나에만 적는다. RLS 정책도, 편지를 내려주는 함수도 그것을 같이 부른다.
- RLS는 누가 테이블을 직접 읽으려 할 때를 막는 두 번째 잠금이다. 이것만으로 다 되지는 않았다.

마지막 줄이 이 글의 핵심이다. RLS만 켜면 끝날 것 같지만, 이 앱의 화면은 편지를 읽을 때도 쓸 때도 RLS가 적용되지 않는 함수를 지나간다.

## 이유: 화면에서 가리면 가린 것이 아니다

Supabase에서는 브라우저가 DB API를 직접 부른다. 이때 쓰는 publishable 키는 브라우저에 그대로 들어가는 공개 값이다. 로그인한 사용자라면 화면을 거치지 않고도 같은 API에 요청을 보낼 수 있다.

그래서 서버가 편지를 모두 내려주고 화면에서 흐리게만 처리하면, 개발자 도구의 네트워크 탭에서 내용이 다 보인다. 잠긴 편지는 **아예 내려보내지 않아야** 한다.

중간에 API 서버를 하나 두고 거기서 걸러도 된다. 이 앱은 그 자리를 DB에 맡겼다. 규칙이 한곳에 있으면 나중에 웹 말고 앱이 하나 더 생겨도 같은 규칙을 그대로 쓴다.

## 예시 1: "열렸는가"를 함수 하나로 적는다

먼저 "이 편지가 나에게 열렸나?"에 예, 아니요로 답하는 함수를 만든다. 아직 RLS는 아니다. 아래 코드는 모두 설명을 위해 줄인 것이고, 시간대는 서울로 고정했다.

```sql
create function letter_unlocked(p_mailbox uuid, p_day date)
returns boolean
language sql stable
security definer set search_path = ''
as $$
  -- 그날 내가 이 우체통에 편지를 썼거나
  select exists (
    select 1 from public.letters
    where mailbox_id = p_mailbox
      and day = p_day
      and author_id = (select auth.uid())
  )
  -- 다음 날 아침 7시가 지났거나
  or now() >= ((p_day + 1) + time '07:00') at time zone 'Asia/Seoul';
$$;
```

`auth.uid()`는 요청을 보낸 사용자의 ID를 돌려주는 Supabase 함수다. 화면이 "나는 누구다"라고 알려 주는 값이 아니라 로그인 토큰에서 꺼낸 값이다.

이제 편지 테이블에 RLS를 켜고, 방금 만든 함수를 부르는 정책을 붙인다. 여기부터가 RLS다. `is_member`는 내가 이 우체통의 멤버인지 확인하는 비슷한 함수다.

```sql
alter table letters enable row level security;

create policy letters_read on letters
for select to authenticated
using (
  is_member(mailbox_id)
  and (
    author_id = (select auth.uid())
    or letter_unlocked(mailbox_id, day)
  )
);
```

Supabase 문서는 정책을 "모든 쿼리에 `WHERE`가 하나 더 붙는 것"으로 생각하라고 설명한다. `select * from letters`를 그대로 보내도 열린 편지만 돌아온다. 잠긴 편지는 오류가 나는 것이 아니라 처음부터 없는 행처럼 보인다.

## 예시 2: 쓰기는 테이블을 닫고 함수만 연다

권한은 두 겹이다. `GRANT`는 테이블에 손댈 수 있는지를 정하고, RLS는 그중 어느 행인지를 정한다. 이 앱은 로그인한 사용자에게 편지 테이블의 **읽기만** 남기고 나머지 권한을 모두 거뒀다. 쓰기는 함수로만 한다.

```sql
revoke all on letters from anon, authenticated;
grant select on letters to authenticated;

create function save_letter(p_mailbox uuid, p_body text)
returns void
language plpgsql
security definer set search_path = ''
as $$
declare
  v_me  uuid := (select auth.uid());
  -- 날짜는 서버 시계로 정한다. 서울 기준 밤 12시에 바뀐다
  v_day date := (now() at time zone 'Asia/Seoul')::date;
begin
  if v_me is null or not public.is_member(p_mailbox) then
    raise exception 'not_member';
  end if;

  insert into public.letters (mailbox_id, author_id, day, body)
  values (p_mailbox, v_me, v_day, p_body)
  on conflict (mailbox_id, author_id, day)
  do update set body = excluded.body;
end;
$$;
```

눈여겨볼 곳은 인자다. **작성자와 날짜를 받지 않는다.** 이 앱에서 날짜는 단순한 기록이 아니라 열쇠다. 날짜를 화면에서 받으면 지난 날짜로 편지를 넣어 그날 편지를 열 수 있다. 그래서 둘 다 서버가 정한다.

빈 편지로 여는 것도 막아야 한다. 이 앱은 편지 테이블에 본문이 한 글자 이상이어야 한다는 `CHECK` 제약을 걸어 두었다. 위 코드에서는 생략했다.

INSERT 정책의 `with check`로도 비슷하게 막을 수는 있다. 다만 그때는 화면이 날짜를 보내고 DB는 맞는지만 검사한다. 함수는 날짜를 **서버 시계로 직접 정하니** 화면이 날짜를 보낼 일이 없다.

## 예시 3: RLS가 해 주지 못한 일

여기서 문제가 하나 생긴다. 이 앱은 잠긴 편지를 아예 숨기지 않고, "한 통 왔는데 아직 잠겨 있다"까지는 보여 준다.

RLS는 행을 통째로 보여 주거나 통째로 뺀다. "이 행은 보여 주되 본문만 빼 달라"는 조건은 정책에 쓸 수 없다. 그래서 화면은 편지 테이블을 직접 읽지 않고 함수를 부른다. 이 함수는 잠긴 편지라면 본문을 빼고 누가, 어느 날 썼는지만 돌려준다. 편지를 뜯지 않고 봉투 겉면만 보여 주는 셈이다.

```sql
create function mailbox_letters(p_mailbox uuid)
returns jsonb
language plpgsql stable
security definer set search_path = ''
as $$
begin
  if not public.is_member(p_mailbox) then
    raise exception 'not_member';
  end if;

  return (
    select coalesce(jsonb_agg(
      case
        when l.author_id = (select auth.uid())
          or public.letter_unlocked(p_mailbox, l.day)
        then jsonb_build_object('day', l.day, 'author', l.author_id, 'body', l.body)
        else jsonb_build_object('day', l.day, 'author', l.author_id, 'sealed', true)
      end), '[]')
    from public.letters l
    where l.mailbox_id = p_mailbox
  );
end;
$$;
```

이 함수에는 `security definer`가 붙어 있다. 앞에서 말한 마스터키를 든 직원이다. Supabase에서 마이그레이션으로 만든 함수의 주인은 `postgres`이고, 이 계정은 RLS를 적용받지 않는다. 그래서 예시 1에서 만든 `letters_read` 정책은 이 함수 안에서 아무 일도 하지 않는다.

정책이 해 주던 확인을 이제 함수가 직접 해야 한다. 위 코드에서는 두 곳이다.

- **`is_member`:** 이 우체통의 멤버가 아니면 오류를 내고 끝낸다.
- **`letter_unlocked`:** 아직 안 열린 편지면 본문 대신 잠겼다는 표시(`sealed`)만 돌려준다.

둘 중 하나라도 빠뜨리면 RLS를 켜 두었어도 편지가 그대로 나간다. "RLS를 켰으니 안전하다"가 깨지는 지점이다.

그래서 판단을 `letter_unlocked` 함수 하나로 모은 것이 여기서 값을 한다. 정책도, 편지를 내려주는 함수도, 편지에 답장을 다는 함수도 같은 함수를 부른다. 여는 시각을 바꿔도 DB에서 고칠 곳은 하나다.

본문을 다른 테이블로 떼어 내고 테이블마다 정책을 다르게 거는 방법도 있다. 그러면 RLS만으로도 봉투와 본문을 나눌 수 있다. 이 앱은 함수 하나가 멤버, 편지, 답장을 한 번에 내려주는 쪽이다.

## 헷갈렸던 것: 셋은 막는 것이 다르다

가장 헷갈렸던 것은 RLS, 권한, 함수가 각각 무엇을 막는지였다. 정리하면 이렇다.

- **DB 권한(`GRANT`):** 허락하지 않은 행동을 막는다. 사용자가 함수를 새로 만들거나 테이블에 직접 쓰는 일이 여기서 막힌다.
- **RLS:** 읽기를 허락한 테이블에서 보면 안 되는 행을 뺀다.
- **함수 안의 확인:** RLS를 건너뛰는 함수에서 보면 안 되는 편지를 거른다.

## 함수로 열었다면 함께 챙길 것

**실행 권한부터 닫는다.** Postgres는 새 함수의 실행 권한을 기본으로 모두에게 준다. 누가 함수를 부를 수 있는지는 RLS가 막아 주지 않으니, 전부 거둔 뒤 필요한 것만 다시 연다.

```sql
revoke execute on all functions in schema public
from public, anon, authenticated;

grant execute on function
  is_member, letter_unlocked, save_letter, mailbox_letters
to authenticated;
```

이 명령은 이미 만들어 둔 함수에만 걸린다. 나중에 만든 함수는 다시 모두에게 열린 채로 생기니, 함수를 추가할 때마다 권한도 같이 거둬야 한다.

**`search_path`를 고정한다.** 고정하지 않으면 부른 사람이 같은 이름의 가짜 테이블을 끼워 넣어, 함수가 주인 권한으로 그것을 읽게 만들 수 있다. 예시처럼 비워 두고 `public.letters`처럼 스키마까지 적는 것이 Supabase 문서의 권장이다.

**보조 함수는 노출되지 않는 스키마에 둔다.** Supabase 문서는 `security definer` 함수를 API로 노출되는 스키마에 만들지 말라고 한다. 화면이 직접 부르는 함수는 어쩔 수 없이 노출되지만, `is_member` 같은 보조 함수는 `private` 같은 별도 스키마로 옮길 수 있다. 이 앱은 지금 모두 `public`에 두고 실행 권한으로 막고 있다. 문서의 권장대로라면 보조 함수는 옮기는 편이 맞다.

**권한을 바꿔 가며 테스트한다.** 이 앱의 테스트는 실제 마이그레이션 SQL을 메모리에서 도는 Postgres(PGlite)에 올리고, 사용자를 바꿔 가며 확인한다. 현재 시각도 함수 하나로 빼 두어서 시계를 돌려 볼 수 있다.

- 쓰기 전: 봉투만 오고 본문은 응답에 없다.
- 쓰기 전에 테이블을 직접 읽기: 0건이다.
- 내가 쓴 직후: 상대 편지가 열린다.
- 안 쓰고 다음 날 6시 59분: 아직 잠겨 있다. 7시 정각: 열린다.
- 테이블에 지난 날짜로 직접 넣기: 권한 오류가 난다.

두 번째와 다섯 번째가 중요하다. 화면이 쓰지 않는 길까지 두드려 봐야 두 번째 잠금이 걸려 있는지 알 수 있다.

## 언제 이 방식이 맞나

| 잘 맞는 경우 | 다시 생각할 경우 |
|---|---|
| 브라우저나 앱이 DB API를 직접 부른다 | 이미 모든 요청이 지나가는 API 서버가 있다 |
| 규칙이 "누가 어떤 행을 보나"로 정리된다 | 규칙에 외부 API 호출이나 긴 처리가 들어간다 |
| 웹과 앱이 같은 규칙을 써야 한다 | SQL을 읽고 리뷰할 사람이 팀에 없다 |

성능도 봐야 한다. 정책은 후보 행마다 평가된다. `(select auth.uid())`처럼 감싸면 쿼리당 한 번만 계산되지만, `letter_unlocked(mailbox_id, day)`처럼 행의 값을 받는 함수는 그렇게 줄일 수 없다. 편지가 아주 많아지면 여기부터 확인해야 한다.

## 정리: RLS는 마지막 문이지, 유일한 문이 아니다

처음 질문으로 돌아가면, "RLS 설정이 틀리면 노출된다"는 절반만 맞는 말이었다. **RLS가 맞아도, RLS를 건너뛰는 함수가 틀리면 노출된다.**

그래서 순서를 이렇게 잡는 편이 낫다.

1. "봐도 되나?"에 답하는 함수를 하나만 만든다.
2. 모든 테이블에 RLS를 켜고 권한을 거둔다. 직접 읽어야 하는 테이블에만 읽기 권한과 정책을 주고, 정책은 1번 함수를 부른다.
3. `security definer` 함수마다 "누가 불렀나, 볼 수 있나"를 직접 확인한다.
4. 화면이 쓰지 않는 길로도 직접 읽고 써 본다.

이 앱과 글은 AI와 함께 만들었다.

> 예시 SQL은 Postgres 16에서 실행해 확인했다. Supabase 관련 내용은 2026년 12월 공식 문서 기준이다.

## 참고

- [Row Level Security — Supabase 문서](https://supabase.com/docs/guides/database/postgres/row-level-security) — 정책과 권한의 관계, `security definer` 함수, `(select auth.uid())`로 감싸는 이유
- [Securing your API — Supabase 문서](https://supabase.com/docs/guides/api/securing-your-api) — GRANT와 RLS의 역할, 함수 실행은 RLS가 막아 주지 않는다는 점
- [Database Functions — Supabase 문서](https://supabase.com/docs/guides/database/functions) — `security definer`와 `invoker`, 함수 실행 권한
- [Row Security Policies — PostgreSQL 문서](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) — 정책이 없을 때의 기본 거부, 테이블 주인과 `BYPASSRLS`
- [CREATE FUNCTION — PostgreSQL 문서](https://www.postgresql.org/docs/current/sql-createfunction.html) — `SECURITY DEFINER` 함수를 안전하게 쓰는 법
