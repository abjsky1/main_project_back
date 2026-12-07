<a id="readme-top"></a>

<div align="center">

<img src="docs/images/hero.jpg" width="100%" alt="MACROSS 메인 화면 대표 이미지, 화주의 창고와 운송사의 컨테이너선" />

# MACROSS

### 화주와 운송사를 조건으로 잇는 B2B 물류 매칭 플랫폼

화주의 운송 요청과 물류기업의 조건을 대조해 알맞은 운송사를 자동으로 추천합니다.

[![Backend](https://img.shields.io/badge/Backend-이_저장소-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](#readme-top)
[![Frontend](https://img.shields.io/badge/Frontend-main__project__front-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://github.com/abjsky1/main_project_front)

![기간](https://img.shields.io/badge/기간-2026.09.15_~_10.16-0F172A?style=flat-square)
![팀](https://img.shields.io/badge/팀-4명-2563EB?style=flat-square)
![역할](https://img.shields.io/badge/역할-팀장,_백엔드-7C3AED?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/abjsky1/main_project_back?style=flat-square&label=마지막%20커밋)
![Top language](https://img.shields.io/github/languages/top/abjsky1/main_project_back?style=flat-square)
![Repo size](https://img.shields.io/github/repo-size/abjsky1/main_project_back?style=flat-square&label=용량)

<br />

<img src="https://skillicons.dev/icons?i=java,spring,mysql,redis,react,ts,vite,tailwind,figma,git&perline=10" alt="기술 아이콘" />

</div>

<br />

> [!NOTE]
> 이 저장소는 **백엔드(Spring Boot)** 입니다. 화면은 [main_project_front](https://github.com/abjsky1/main_project_front)에 있습니다.

<details open>
<summary><b>📌 목차</b></summary>
<br />

1. [한눈에 보기](#-한눈에-보기)
2. [화면](#-화면)
3. [주요 기능](#-주요-기능)
4. [시스템 구조](#-시스템-구조)
5. [자동 매칭은 이렇게 동작합니다](#-자동-매칭은-이렇게-동작합니다)
6. [내가 맡은 부분 1, 고객센터 실시간 채팅](#-내가-맡은-부분-1-고객센터-실시간-채팅)
7. [내가 맡은 부분 2, 감사 로그](#-내가-맡은-부분-2-감사-로그)
8. [트러블슈팅](#-트러블슈팅)
9. [데이터베이스](#-데이터베이스)
10. [기술 스택](#-기술-스택)
11. [실행 방법](#%EF%B8%8F-실행-방법)
12. [폴더 구조와 API](#-폴더-구조와-api)
13. [협업 방식](#-협업-방식)
14. [팀](#-팀)
15. [한계와 다음 단계](#-한계와-다음-단계)
16. [회고](#-회고)

</details>

<br />

## 👀 한눈에 보기

<table>
<tr>
<td align="center" width="33%"><h3>4개 → 0개</h3>채팅 메시지 하나를 보낼 때<br />도는 SQL 수</td>
<td align="center" width="33%"><h3>API 24개</h3>코드 수정 없이 등록표 한 줄로<br />감사 로그를 단 API</td>
<td align="center" width="33%"><h3>100점</h3>필수 조건으로 거른 뒤<br />5개 항목으로 매기는 추천 점수</td>
</tr>
</table>

| 항목 | 내용 |
|---|---|
| 사용자 | **화주**(짐을 보내는 기업), **운송사**(물류기업), **관리자** |
| 해결하려는 문제 | 화주가 경로, 품목, 물량, 날짜, 특수 화물 조건에 맞는 운송사를 일일이 찾고 비교해야 함 |
| 해결 방법 | 조건을 올리면 맞는 운송사를 걸러 점수로 추천하고, 양쪽이 수락하면 매칭 완료 |
| 내가 맡은 일 | **팀장**, 백엔드의 **고객센터 실시간 채팅**과 **시스템 관리(감사 로그, 회원 권한)**, 프론트 구조와 화면 연결 |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 📸 화면

> 실제로 동작하는 화면입니다. 그림을 누르면 크게 볼 수 있습니다.

<table>
<tr>
<td width="50%" valign="top" align="center">
<img src="docs/images/screen-matching.png" width="100%" alt="관리자 매칭 관리 화면" />
<br /><b>매칭 관리</b> (관리자)<br />
<sub>상태별 건수를 <code>SUM(CASE)</code> 한 번으로 묶고 50개씩 나눠 보기 (관리자 매칭 조회를 함께 맡음)</sub>
</td>
<td width="50%" valign="top" align="center">
<img src="docs/images/screen-chat.png" width="100%" alt="고객센터 상담 채팅 화면" />
<br /><b>고객센터 상담 채팅</b> (내가 맡은 부분)<br />
<sub>WebSocket(STOMP)으로 실시간 상담, 메시지 하나에 도는 SQL 4개를 0개로</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top" align="center">
<img src="docs/images/screen-audit.png" width="100%" alt="관리자 감사 로그 화면" />
<br /><b>감사 로그</b> (내가 맡은 부분)<br />
<sub>등록표 한 줄로 API 24개의 호출을 자동 기록</sub>
</td>
<td width="50%" valign="top" align="center">
<img src="docs/images/screen-trade.png" width="100%" alt="무역 데이터 분석 화면" />
<br /><b>무역 데이터 분석</b><br />
<sub>4개 통화 실시간 환율(SSE)과 수출입, 환율 추이 차트</sub>
</td>
</tr>
</table>

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## ✨ 주요 기능

```mermaid
mindmap
  root((MACROSS))
    매칭
      조건 등록
      자동 추천 100점
      수락과 거절
      AI 재평가
    무역 데이터
      수출입 통계 검색
      월별 환율
      실시간 환율 SSE
      맞춤 AI 인사이트
    고객 지원
      실시간 채팅
      안 읽은 수
    시스템 관리
      회원 권한과 상태
      감사 로그
      개인정보 암호화
```

| 기능 | 설명 |
|---|---|
| 🤝 자동 매칭 | 필수 조건 13가지와 회원 활성 확인으로 먼저 거르고, 100점 만점 점수로 운송사를 추천 |
| ✅ 수락과 거절 | 화주가 한 운송사를 수락하면 나머지 추천은 자동 거절, 운송사가 거절하면 다른 추천을 되살려 다시 매칭 |
| 🧠 AI 재평가 | Gemini가 같은 기준과 근거 자료(R1 ~ R14)로 점수를 다시 매기고 추천 이유를 설명. 응답 점수가 규칙에 맞는지 서버에서 검증 |
| 📈 무역 통계와 환율 | 품목별, 국가별 수출입 통계, 2000 ~ 2026년 월별 환율, 10분마다 새로 받는 실시간 환율(SSE) |
| 💡 맞춤 인사이트 | 화주와 운송사에 맞춘 질문으로 Gemini 분석을 만들고 기록으로 보관 |
| 💬 고객센터 채팅 | 회원과 상담원이 실시간으로 대화 (WebSocket, STOMP) |
| 🛡 시스템 관리 | 회원 권한과 상태 관리, 누가 언제 무엇을 했는지 남기는 감사 로그 |
| 🔐 개인정보 보호 | 이메일, 담당자 이름, 사업자 번호, 전화번호를 AES-256-GCM으로 암호화하고, 찾기용 HMAC 해시 칸을 따로 둠 |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🧱 시스템 구조

```mermaid
flowchart LR
    subgraph Client[브라우저]
        FE[React 19 + Vite<br/>화주, 운송사, 관리자 화면]
    end
    subgraph Server[Spring Boot 4.1]
        API[REST API<br/>쿠키 JWT]
        WS[STOMP<br/>/ws/chat]
        SSE[SSE<br/>매칭 알림, 실시간 환율]
        AOP[감사 로그 AOP]
        SCH[스케줄러<br/>채팅 일괄 저장 3초<br/>환율 갱신 10분]
    end
    DB[(MySQL<br/>표 16개)]
    RD[(Redis<br/>Refresh Token<br/>채팅 캐시, Stream)]
    GM[Gemini API]
    FX[CurrencyBeacon<br/>환율 API]

    FE -->|HTTP| API
    FE <-->|WebSocket| WS
    SSE -->|이벤트| FE
    API --- AOP
    API --> DB
    API --> RD
    WS --> RD
    SCH --> DB
    SCH --> RD
    API --> GM
    SCH --> FX
```

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🤝 자동 매칭은 이렇게 동작합니다

> [!TIP]
> 자동 매칭 알고리즘과 AI 재평가는 팀원(구현승)이 맡았습니다. 저는 관리자 매칭 조회(조회 4번을 `SUM(CASE)` 한 번으로 묶고 50개씩 나눠 보기)와 매칭 관리 화면 연결을 함께 했습니다.

**1단계, 거르기.** 양쪽의 매칭 동의, 국가, 수출입 구분, 출발지, 도착지, 운송 수단이 같고, 운송사의 가능 물량이 요청 물량 이상이며, 화주가 필요한 특수 화물(일반 컨테이너, 냉장, 위험물, 중량물, 특수 화물)을 운송사가 받을 수 있어야 합니다. 필수 조건 13가지에 양쪽 회원의 활성 여부까지 확인합니다.

**2단계, 점수 매기기.** 거르기를 통과한 운송사만 100점 만점으로 점수를 매깁니다.

$$
S = S_{\text{경로}} + S_{\text{물량}} + S_{\text{품목}} + S_{\text{일정}} + S_{\text{경험}} \le 100
$$

```mermaid
pie showData
    title 추천 점수 배점 (100점)
    "경로 (정기, 직항)" : 30
    "물량 (가능 물량 / 요청 물량)" : 25
    "품목 (HS 코드 앞자리 일치)" : 20
    "일정 (희망일과의 차이)" : 15
    "경험 (운송 경험 횟수)" : 10
```

<details>
<summary><b>항목별 점수 기준 펼쳐 보기</b></summary>
<br />

| 항목 | 기준 | 점수 |
|---|---|---|
| 경로 | 정기 + 직항 / 정기만 / 직항만 / 둘 다 아님 | 30 / 25 / 22 / 18 |
| 물량 | 가능 물량 ÷ 요청 물량 x 100이 150 이상 / 120 이상 / 105 이상 / 100 이상 | 25 / 23 / 20 / 15 |
| 품목 | HS 코드 앞 10자리 / 8 / 6 / 4 / 2자리 일치 / 없음 | 20 / 17 / 14 / 12 / 8 / 0 |
| 일정 | 날짜 차이 0일 / 3일 이내 / 7일 이내 / 14일 이내 / 같은 달 / 그 밖 | 15 / 13 / 10 / 7 / 5 / 0 |
| 경험 | 경험 횟수 800 이상 / 600 / 400 / 200 / 1 이상 / 0 | 10 / 8 / 6 / 4 / 2 / 0 |

</details>

**3단계, 수락과 거절.** 같은 추천을 두 사람이 동시에 누르는 경우를 막으려고 비관적 락(`PESSIMISTIC_WRITE`)을 씁니다.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> 대기: 점수로 추천
    대기 --> 화주수락: 화주가 수락
    대기 --> 자동거절: 화주가 다른 운송사를 수락
    대기 --> 거절: 화주가 거절
    화주수락 --> 완료: 운송사가 수락
    화주수락 --> 실패: 운송사가 거절
    자동거절 --> 대기: 운송사가 거절하면 되살려 다시 매칭
    완료 --> [*]
    실패 --> [*]
```

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 💬 내가 맡은 부분 1, 고객센터 실시간 채팅

처음에는 메시지 하나를 보낼 때마다 **SQL 4개**가 돌았습니다. 대화가 몰리면 DB가 먼저 버거워질 구조라서, 자주 읽는 값은 Redis로 옮기고 저장은 모아서 한 번에 하도록 세 단계에 걸쳐 바꿨습니다.

| 단계 | 날짜 | 바꾼 것 | 메시지당 SQL |
|:---:|---|---|:---:|
| 1 | 10-14 | 회원과 방을 Redis 캐시(60초)로, 방 UPDATE는 바뀐 2칸만, 보내기 제한, 하트비트, 재연결 간격 늘리기 | 4 → **2** |
| 2 | 10-15 | 메시지를 Redis Stream에 쌓고 3초마다 INSERT 1번 | 2 → **0** |
| 3 | 10-15 | 안 읽은 수와 마지막 메시지도 Redis로, 저장 작업을 웹소켓 스레드에서 전용 스레드로 | 0 유지 |

단계 3에서 관리자 상담방 목록도 방마다 2번씩 돌던 SQL이 사라져, 방 100개 기준 **202번 → 2번**이 됐습니다.

```diff
  메시지 하나를 보낼 때
- SELECT * FROM member WHERE member_id = ?        회원 확인 (활성 회원인지, 관리자인지)
- SELECT * FROM room WHERE room_id = ?            방 확인 (방 주인, 상담 중인지)
- INSERT INTO message (...) VALUES (...)          메시지 저장
- UPDATE room SET member_read_at = ?              보낸 사람의 읽은 시각
+ HGETALL chat:member:{id}, chat:room:{id}        Redis 캐시 (60초)
+ INCR chat:rate:{id}, chat:msg:seq               초당 보내기 제한, 메시지 번호
+ INCR chat:unread:..., HSET chat:last:{room}     안 읽은 수, 마지막 메시지
+ XADD chat:stream * ...                          Stream에 쌓고 바로 전달
+ (3초마다) INSERT IGNORE INTO message VALUES (...), (...), ...   모아서 한 번에
```

| 메시지 하나를 보낼 때 | 바꾸기 전 | 바꾼 뒤 |
|---|:---:|:---:|
| 회원 확인 | SQL | Redis 캐시 |
| 방 확인 | SQL | Redis 캐시 |
| 메시지 저장 | SQL | Redis Stream, 3초마다 INSERT 1번 |
| 읽은 시각, 안 읽은 수 | SQL | Redis 카운터, 저장할 때 함께 반영 |
| **메시지당 SQL** | **4개** | **0개** |

```mermaid
sequenceDiagram
    autonumber
    participant C as 회원 또는 상담원
    participant S as Spring 서버
    participant R as Redis
    participant DB as MySQL
    C->>S: STOMP SEND /pub/chat/message
    S->>R: 회원과 방 확인 (캐시)
    S->>R: 보내기 제한, 메시지 번호, 안 읽은 수
    S->>R: XADD chat:stream
    S-->>C: /sub/chat/room/{roomId}, /sub/chat/admin 으로 바로 전달
    loop 3초마다 (전용 스레드)
        S->>R: XREADGROUP 최대 500개
        S->>DB: 여러 줄 INSERT 한 번
        S->>R: 커밋 뒤에 XACK, XDEL
    end
```

<details>
<summary><b>일괄 저장 코드 보기 (ChatService.flushMessages)</b></summary>
<br />

```java
@Scheduled(fixedDelay = 3000)
public void flushMessages() {
    // 1. 지난번에 받아 갔지만 확인(XACK)받지 못한 것부터, 없으면 새로 들어온 것 (최대 500개)
    List<MapRecord<String, Object, Object>> records = stringRedisTemplate.opsForStream()
        .read(consumer, readOptions, StreamOffset.create(STREAM_KEY, ReadOffset.from("0")));
    if (records == null || records.isEmpty()) {
        records = stringRedisTemplate.opsForStream()
            .read(consumer, readOptions, StreamOffset.create(STREAM_KEY, ReadOffset.lastConsumed()));
    }
    if (records == null || records.isEmpty()) { return; }   // 옮길 것이 없으면 DB에 가지 않음

    // 2. 메시지 전부를 INSERT 1번으로 (이미 들어간 번호는 IGNORE로 건너뜀)
    String rows = String.join(", ", Collections.nCopies(messageDtos.size(), "(?, ?, ?, ?, ?, ?)"));
    jdbcTemplate.update(
        "INSERT IGNORE INTO message (message_id, room_id, sender_type, sender_name, content, created_at) VALUES " + rows,
        values.toArray());

    // 3. DB 저장이 확정된 뒤에만 확인 도장과 삭제 (취소되면 다음 번에 다시 읽음)
    TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
        @Override
        public void afterCommit() {
            stringRedisTemplate.opsForStream().acknowledge(STREAM_KEY, FLUSH_GROUP, recordIds);
            stringRedisTemplate.opsForStream().delete(STREAM_KEY, recordIds);
        }
    });
}
```

</details>

> [!IMPORTANT]
> **메시지를 잃지 않게** 저장이 확정된 뒤에만 확인 도장(XACK)을 찍습니다. 저장 도중 서버가 꺼지거나 DB 오류가 나도, 다음 번에 확인받지 못한 메시지부터 다시 읽어 저장합니다.

<details>
<summary><b>왜 이렇게 만들었나</b></summary>
<br />

| 고민 | 고른 것 | 이유 |
|---|---|---|
| 언제 저장할까 | 상담이 끝날 때 한 번에 X, **3초마다** O | 끝날 때 저장하면 서버가 죽을 때 대화 전체를 잃고, 탭만 닫고 나간 회원은 저장 시점이 오지 않음 |
| 어디에 모아 둘까 | 자바 메모리 X, **Redis** O | 서버를 다시 켜도 남아 있고, 나중에 서버가 늘어도 함께 쓸 수 있음 |
| Redis의 어떤 자료구조 | List, Hash X, **Stream** O | 순서가 보장되고, 소비자 그룹으로 처리하지 못한 것을 다시 처리할 수 있음 |
| 어떻게 넣을까 | JPA `saveAll` X, **JdbcTemplate 여러 줄 INSERT** O | 번호를 미리 정한 엔티티는 `save` 전에 SELECT가 붙어 9개면 18번, 여러 줄 INSERT는 1번 |
| 양방향과 단방향 | 채팅은 **WebSocket**, 알림과 환율은 **SSE** | 주고받는 채팅만 양방향이 필요하고, 나머지는 서버가 보내기만 하면 됨 |

메시지 번호는 Redis `INCR`로 매기고(서버가 켜질 때 DB의 가장 큰 번호에서 이어 감), 화면은 이 번호로 순서를 맞춥니다.

</details>

**아무나 듣지 못하게, 도배하지 못하게**

| 지점 | 검사 |
|---|---|
| 연결 (핸드셰이크) | 쿠키의 Access Token으로 회원 확인, 허용한 프론트 주소에서만 연결 |
| 구독 (SUBSCRIBE) | 자기 방 또는 관리자만. 전체 방 채널 `/sub/chat/admin`은 관리자만 |
| 보내기 (SEND) | `/pub/` 주소만, 회원마다 **초당 5개**까지 (Redis `INCR`, 1초 만료) |
| 연결 유지 | 메시지 8KB 제한, 하트비트 10초 |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🛡 내가 맡은 부분 2, 감사 로그

관리자가 "누가, 언제, 어떤 IP에서, 무엇을 했고, 성공했는지"를 볼 수 있어야 했습니다. API마다 기록 코드를 넣으면 빠뜨리기 쉬워서, **AOP 하나로 모든 컨트롤러 요청을 감싸고, 기록할 API는 등록표 한 곳에서 관리**하도록 만들었습니다.

```mermaid
flowchart LR
    A[컨트롤러 요청] --> B{등록표 AuditTargets에<br/>있는 API인가}
    B -- 아니오 --> C[그대로 실행]
    B -- 예 --> D[요청 실행]
    D --> E[성공 실패 판단<br/>예외, 4xx, 5xx, false]
    E --> F[회원, IP, 작업 유형,<br/>대상 문구 저장]
    F -. 저장 실패 .-> G[경고 로그만 남기고<br/>요청은 그대로 성공]
```

- [x] 컨트롤러 11개의 **API 24개**를 등록표로 관리 (새 API는 한 줄만 더하면 기록)
- [x] 로그인 전 사용자는 `GUEST`, 탈퇴한 회원은 `WITHDRAWN`으로 기록
- [x] 프록시를 거쳐도 실제 IP가 남도록 `X-Forwarded-For`의 첫 값 사용
- [x] 로그 저장이 실패해도 사용자의 요청은 성공
- [x] 30초마다 자동으로 다시 부르는 알림 조회처럼 의미 없는 요청은 제외
- [x] 서버가 켜질 때 등록표의 작업 유형이 DB에 모두 있는지 검사
- [x] 관리자 화면에서 회원 유형, 작업 유형, IP, 결과, 기간(오늘 ~ 1년)으로 거르고 50개씩 보기

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🔥 트러블슈팅

| 날짜 | 문제 | 원인 | 해결 |
|---|---|---|---|
| 10-06 | 감사 로그의 모든 사용자가 갑자기 "비회원"으로 기록됨 | 로그인 쿠키 이름이 `login_member`에서 `AccessToken`으로 바뀌었는데 AOP는 옛 이름을 읽음 | 새 쿠키에서 회원을 읽도록 고치고, 시나리오 15가지로 같은 결과인지 확인 (10-07) |
| 10-08 | 일부 API의 감사 로그가 조용히 빠짐 | 등록표의 주소가 실제 주소와 달라(`/api/exchange/month`) 매칭되지 않음 | 등록표 주소를 고치고, 서버가 켜질 때 등록표를 검사하는 기능을 더함 |
| 10-14 | 매칭 알림 때문에 감사 로그가 탭 하나당 시간마다 약 120줄씩 쌓임 | 헤더의 SSE가 30초마다 다시 연결하며 내 매칭 조회를 부름 | 자동으로 반복되는 조회를 등록표에서 뺌 |
| 10-14 | 개인정보를 암호화한 뒤 관리자의 이름, 이메일 검색이 안 됨 | 암호문에는 `LIKE` 검색이 먹지 않음 | 복호화한 뒤 자바에서 거르도록 바꿈 |
| 10-15 | 채팅 메시지마다 SQL 4개 | 회원, 방 확인과 저장, 갱신을 메시지마다 DB에서 | Redis 캐시와 Stream 일괄 저장으로 0개 ([위 내용](#-내가-맡은-부분-1-고객센터-실시간-채팅)) |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🗄 데이터베이스

MySQL 표 16개입니다. 화주 조건(`cscore1 ~ 3`)과 운송사 조건(`lscore1 ~ 3`)을 경로, 물량, 특수 화물로 나눠 두고, 매칭은 두 조건을 잇습니다.

```mermaid
erDiagram
    role ||--o{ member : "권한"
    signup ||--o{ member : "가입 유형"
    member ||--o{ cscore1 : "화주 조건"
    member ||--o{ lscore1 : "운송사 조건"
    cscore1 ||--|| cscore2 : "물량, 희망일"
    cscore1 ||--|| cscore3 : "특수 화물"
    lscore1 ||--|| lscore2 : "가능 물량, 가능일"
    lscore1 ||--|| lscore3 : "특수 화물"
    cscore1 ||--o{ matching : "추천"
    lscore1 ||--o{ matching : "추천"
    member |o--o| room : "상담방"
    room ||--o{ message : "메시지"
    member ||--o{ audit : "기록"
    action ||--o{ audit : "작업 유형"
    member ||--o{ search_history : "검색 기록"
    member ||--o{ insight_history : "인사이트"

    member {
        varchar member_id PK
        varchar user_email "AES 암호화"
        varchar user_email_hash "HMAC, 찾기용"
        varchar business_reg_no "AES 암호화"
        varchar company_name
        int role_id FK
    }
    room {
        int room_id PK
        varchar member_id FK "회원마다 하나"
        datetime member_read_at
        datetime admin_read_at
    }
    message {
        int message_id PK "Redis INCR 번호"
        int room_id FK
        varchar sender_type "MEMBER, ADMIN"
        varchar content
    }
    audit {
        int audit_id PK
        varchar member_id FK
        int action_id FK
        varchar action_detail "300자까지"
        varchar fip_address
        boolean action_result
    }
```

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🧰 기술 스택

| 분야 | 사용 기술 |
|---|---|
| 백엔드 | ![Java](https://img.shields.io/badge/Java_17-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![JPA](https://img.shields.io/badge/Spring_Data_JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) ![AOP](https://img.shields.io/badge/Spring_AOP-6DB33F?style=flat-square&logo=spring&logoColor=white) ![WebSocket](https://img.shields.io/badge/WebSocket_STOMP-4B5563?style=flat-square) ![WebFlux](https://img.shields.io/badge/WebClient-6DB33F?style=flat-square&logo=spring&logoColor=white) |
| 인증과 보안 | ![JWT](https://img.shields.io/badge/JWT_쿠키-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![BCrypt](https://img.shields.io/badge/BCrypt-4B5563?style=flat-square) ![AES](https://img.shields.io/badge/AES--256--GCM-4B5563?style=flat-square) ![HMAC](https://img.shields.io/badge/HmacSHA256-4B5563?style=flat-square) |
| 데이터 | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![OpenCSV](https://img.shields.io/badge/OpenCSV-4B5563?style=flat-square) |
| 외부 API | ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![CurrencyBeacon](https://img.shields.io/badge/CurrencyBeacon-4B5563?style=flat-square) |
| 프론트엔드 | ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![STOMP.js](https://img.shields.io/badge/STOMP.js-4B5563?style=flat-square) ![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=flat-square) |
| 협업 | ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white) |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## ▶️ 실행 방법

> [!WARNING]
> 무역 통계 CSV 파일은 저장소에 없습니다. `C:/mpdata` 폴더에 두어야 서버가 켜집니다.

**준비물**: JDK 17, MySQL, Redis

**1. DB 만들기**

```sql
CREATE DATABASE main_project_db;
```

서버가 켜질 때 표를 만들고 샘플 데이터(`src/main/resources/sql/MainDBSampleData.sql`, 회원 약 200명, 매칭 700건)를 넣습니다.

**2. 설정 파일**

`src/main/resources/application.properties`는 저장소에 올리지 않습니다. 아래 키를 채워 직접 만듭니다.

<details>
<summary><b>application.properties 키 목록</b></summary>
<br />

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/main_project_db
spring.datasource.username=
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=create-drop
spring.sql.init.mode=always
spring.sql.init.data-locations=classpath:/sql/MainDBSampleData.sql
spring.jpa.defer-datasource-initialization=true

spring.data.redis.host=localhost
spring.data.redis.port=6379

jwt.secret=                      # 32바이트 이상
api.gemini-key=                  # 비워 두면 AI 기능만 동작하지 않음
api.public-data.service-key=     # 환율 API 키

crypto.aes-key=${MEMBER_AES_KEY}
crypto.hmac-key=${MEMBER_HMAC_KEY}
```

</details>

**3. 개인정보 암호화 키를 넣고 실행**

```bash
export MEMBER_AES_KEY=$(openssl rand -base64 32)    # 32바이트 AES 키
export MEMBER_HMAC_KEY=$(openssl rand -base64 32)   # AES 키와 달라야 함
./gradlew bootRun                                    # http://localhost:8080
```

**4. 프론트엔드**

```bash
git clone https://github.com/abjsky1/main_project_front.git
cd main_project_front
npm install
npm run dev     # http://localhost:8443 (/api와 /ws/chat은 8080으로 넘김)
```

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 📁 폴더 구조와 API

기능(도메인)마다 패키지를 나누고, 그 안에 controller, service, repository, entity, dto를 둡니다.

```
src/main/java/main_project/
├─ auth/         로그인, 로그아웃, 토큰 재발급, 회원가입 (Refresh Token은 Redis)
├─ member/       회원, 권한, 마이페이지
├─ admin/        관리자의 회원 목록, 권한과 상태 변경
├─ audit/        감사 로그 AOP와 조회
├─ chat/         고객센터 채팅 (STOMP 설정, 구독 권한, Redis 캐시, Stream 저장)
├─ condition/    화주와 운송사의 매칭 조건 등록
├─ matching/     자동 매칭, 수락과 거절, AI 재평가, SSE 알림
├─ trade/        무역 통계 검색
├─ exchange/     월별 환율, 실시간 환율 SSE
├─ insight/      맞춤 AI 인사이트
└─ global/       JWT, AES, HMAC, 스케줄러 설정
src/main/resources/
├─ Llm/          매칭 AI 프롬프트와 근거 자료
├─ sql/          샘플 데이터
└─ static/       국가, 통화, 환율, HS 코드, 경로 CSV
```

<details>
<summary><b>REST API 51개와 WebSocket 펼쳐 보기</b></summary>
<br />

| 영역 | 주소 |
|---|---|
| 인증 | `POST /api/auth/login`, `POST /api/auth/logout`, `POST /api/auth/reissue`, `POST /api/auth/signup`, `GET /api/auth/me` |
| 매칭 조건 | `/api/conditions/shipper`, `/api/conditions/logistics` (등록, 목록, 상세, 삭제) |
| 매칭 | `GET /api/members/me/matchings`, `POST /api/matchings/{id}/shipper/accept`, `.../reject`, `POST /api/matchings/{id}/logistics/accept`, `.../reject`, `POST /api/matchings/{id}/ai/compare`, `GET /api/matchings/stream` (SSE) |
| 마이페이지 | `PUT /api/members/me`, `PUT /api/members/me/password`, `POST /api/members/me/withdraw` |
| 관리자 | `GET /api/admin/members`, `PUT /api/admin/members/{memberId}/role`, `PUT /api/admin/members/{memberId}/status`, `GET /api/admin/audits`, `GET /api/admin/actions`, `GET /api/admin/matchings` |
| 채팅 | `GET /api/chat/rooms/me`, `POST /api/chat/rooms/me/open`, `PUT /api/chat/rooms/{roomId}/close`, `GET /api/chat/rooms/{roomId}/messages`, `PUT /api/chat/rooms/{roomId}/read`, `GET /api/admin/chat/rooms` |
| 무역과 환율 | `GET /api/trade/search`, `GET /api/trade/cumulative`, `GET /api/trade/monthly`, `GET /api/exchange/monthly`, `GET /api/exchange/latest`, `GET /api/exchange/stream` (SSE) |
| 인사이트 | `/api/insights` (선택지, 품목 검색, 만들기, 기록 목록, 기록 상세, 기록 삭제) |

**WebSocket (STOMP)**

| 구분 | 주소 |
|---|---|
| 연결 | `/ws/chat` |
| 보내기 | `/pub/chat/message` `{roomId, content}` |
| 받기 (회원) | `/sub/chat/room/{roomId}` |
| 받기 (상담원) | `/sub/chat/admin` |

</details>

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🌿 협업 방식

**매일 스크럼 → Jira 작업 → 각자 브랜치 → 매일 `main`으로 합치기** 순서로 2주짜리 스프린트를 두 번 돌렸습니다.

```mermaid
gantt
    title MACROSS 일정 (Jira 에픽)
    dateFormat YYYY-MM-DD
    axisFormat %m/%d
    section 기획
    기획 발표 준비             :done, 2026-09-15, 2026-09-22
    기획 발표                  :milestone, 2026-09-22, 0d
    section 개발
    1차 스프린트, 작업 29개     :done, 2026-09-22, 2026-10-05
    API 명세서 작성             :done, 2026-09-29, 2026-10-14
    중간 점검 시연              :milestone, 2026-10-06, 0d
    2차 스프린트, 작업 38개     :done, 2026-10-06, 2026-10-15
    section 발표
    최종 발표 자료 준비          :done, 2026-10-14, 2026-10-16
    최종 발표                  :milestone, 2026-10-16, 0d
```

브랜치는 사람마다 하나씩 두었습니다. (아래 그림은 흐름을 간단히 줄여 그린 것입니다)

```mermaid
gitGraph
    commit id: "first commit"
    branch JUN
    branch SEUNG
    branch EUN
    branch SEOK
    checkout JUN
    commit id: "감사 로그 AOP"
    checkout SEUNG
    commit id: "자동 매칭"
    checkout EUN
    commit id: "무역 통계"
    checkout SEOK
    commit id: "로그인 JWT"
    checkout main
    merge SEOK
    merge SEUNG
    merge EUN
    merge JUN
    checkout JUN
    commit id: "고객센터 채팅"
    commit id: "Redis Stream 일괄 저장"
    checkout main
    merge JUN
```

| 커밋 머리말 | 쓰임 |
|---|---|
| `feat` | 새 기능 |
| `fix` | 버그 수정, 기존 기능 손보기 |
| `delete` | 파일이나 코드 지우기 |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 👥 팀

| 이름 | 브랜치 | 1차 스프린트 (9/22 ~ 10/5) | 2차 스프린트 (10/6 ~ 10/15) |
|---|:---:|---|---|
| [안병준](https://github.com/abjsky1) (팀장) | `JUN` | 개발 환경, 프론트 기초 구조, 사용자 권한 관리, 감사 로그 자동 기록 | 마이페이지, 실시간 채팅(Redis), 감사 로그 필터, API와 도메인 패키지 구조 통일 |
| 안훈석 | `SEOK` | 회원가입, 로그인, 비밀번호 암호화, JWT 발급 | 로그아웃, 토큰 재발급, 개인정보 암호화 |
| 구현승 | `SEUNG` | DB 재설계, 매칭 조건 등록, 점수 계산, 수락과 거절 | 자동 추천, 실시간 매칭 알림, AI 점수 비교 |
| 남서은 | `EUN` | 데이터 전처리, 월 평균과 실시간 환율, 총 수출입과 무역수지 | 조건 검색과 기록, 환율 SSE, 맞춤 인사이트 |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🚧 한계와 다음 단계

> [!WARNING]
> 발표 뒤 부하 시험과 회고에서 찾았지만 아직 고치지 못한 것들입니다.

- [ ] 회원마다 초당 5개를 넘는 메시지는 지금 버립니다. 버리지 않고 줄 세워 보내는 방식으로 바꿀 계획입니다.
- [ ] Redis 자체가 꺼지면 아직 DB로 옮기지 않은 최대 3초분의 메시지를 잃을 수 있습니다 (AOF 꺼짐).
- [ ] 관리자 매칭 화면은 한 번 열 때 SQL이 193번 돕니다 (N+1).
- [ ] 배포 전이라 쿠키 `secure` 옵션과 웹소켓 허용 주소가 로컬 기준입니다.

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🔁 회고

| Keep (계속할 것) | Problem (아쉬운 것) | Try (다음에 할 것) |
|---|---|---|
| 스크럼 → Jira → 브랜치로 이어지는 흐름 | 합치는 과정에서 코드가 사라진 적이 있음 | PR에 한 명 이상 승인을 받고 합치기 |
| 측정하고 고치고 다시 재는 개선 | PK 형식과 보안 방식을 프로젝트 중간에 바꿈 | 공통 규칙은 첫 주에 정하기 |
| | 검증이 마지막 날에 몰림 | 스프린트마다 테스트와 부하 시험 |

## 💬 후기

팀장으로서 처음 2주는 기능을 나누고 브랜치를 합치는 일에 시간을 많이 썼고, 제 몫인 채팅은 먼저 돌아가게 만드는 데 집중했습니다.
그런데 다 만들고 메시지 하나가 지나가는 길을 따라가 보니 메시지마다 DB를 네 번 다녀오고 있었습니다. 기능이 돌아가는 것과 사람이 몰려도 버티는 것은 다른 문제라는 것을 그때 알았고, Redis 캐시와 Stream으로 SQL을 0개로 줄이면서 "자주 읽는 값은 가까이, 쓰기는 모아서"라는 원칙을 익혔습니다.
감사 로그는 API마다 코드를 넣는 대신 AOP와 등록표로 한 곳에서 관리해, 새 API가 생겨도 한 줄만 더하면 되도록 만든 것이 가장 뿌듯했습니다.

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>
