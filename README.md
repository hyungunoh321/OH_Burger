# OH Burger

국내 햄버거 프랜차이즈 7곳의 버거 160종을 한곳에 모아 같은 기준으로 줄 세우고, 꿀조합과 꿀팁은 버거별로 모아 보는 웹 서비스다.

![버거를 S, A, B 티어로 나눠 보여 주는 메인 화면](docs/images/home.png)

| 항목 | 내용 |
|---|---|
| 기간 | 2026.11.14 ~ 2026.12.02 |
| 형태 | 개인 프로젝트 (대학 "웹 응용 서비스 개발" 과목) |
| 한 일 | 기획, DB · 화면 설계, 구현, 메뉴 데이터 수집 |
| 기술 | Java 21, Servlet 4.0, JSP, MySQL 8.4, Tomcat 9, JavaScript |

과목 조건이 서블릿 · JSP · MySQL 이라 스프링 없이 만들었다.
스프링을 썼다면 프레임워크가 맡았을 로그인 검사, CSRF 방어, 트랜잭션, JSON 응답을 필터와 서블릿, DAO 에서 직접 처리했다.

## 만든 이유

메뉴와 영양 정보는 브랜드 사이트 일곱 곳에 나뉘어 있다.
단백질이 많은 버거나 값에 비해 알찬 버거를 찾으려면 사이트를 하나씩 열어 숫자를 견주어 봐야 한다.
OH Burger 는 이 정보를 DB 하나에 모으고, 기준을 고르면 브랜드를 섞어 S ~ D 다섯 티어로 나눠 보여 준다.

## 화면

| 버거 상세 | 룰렛 |
|---|---|
| ![버거 상세 화면](docs/images/burger.png) | ![룰렛 화면](docs/images/roulette.png) |
| 영양 정보, 기준별 티어, 이 버거를 태그한 글 | 브랜드 · 패티 · 가격 · 열량 조건에 맞는 버거 하나 뽑기 |

| 버거 도감 | 게시판 |
|---|---|
| ![버거 도감 화면](docs/images/burgers.png) | ![게시판 화면](docs/images/posts.png) |
| 이름 검색, 브랜드 · 패티 필터, 정렬 | 꿀조합 · 꿀팁 · 자유 글, 버거 태그, 추천, 댓글 |

티어 색은 버거 재료에서 가져왔다. S 는 토마토, A 는 구운 번, B 는 치즈, C 는 상추, D 는 패티다.
화면에 나오는 회원과 글, 추천은 시연용으로 만든 가상의 데이터다.

## 기능

| 분류 | 내용 |
|---|---|
| 버거 티어표 | 인기 · 단백질 · 열량 · 포화지방 · 가성비 다섯 기준의 S ~ D 티어, 브랜드 필터, 순서 뒤집기 |
| 사이드 티어표 | 사이드 · 치킨 · 디저트 146종. 종류를 고르면 그 안에서 순위를 다시 매긴다 |
| 버거 도감 · 상세 | 검색 · 필터 · 정렬, 영양 정보와 기준별 티어, 추천, 태그된 글 |
| 게시판 | 글 쓰기 · 수정 · 삭제, 버거 태그(최대 3개), 검색, 추천, 댓글 |
| 룰렛 | 조건에 맞는 버거 중 하나를 무작위로 뽑기 |
| 회원 | 회원가입, 로그인, 마이페이지(내 글, 추천한 버거) |
| 관리자 | 버거 등록 · 수정 · 삭제 |

기능별 입력과 처리, 예외는 [기능명세서](docs/기능명세서.md)에 있다.

## 구조

```mermaid
flowchart LR
    browser["브라우저"]
    subgraph tomcat["Tomcat 9"]
        filter["필터 5개<br/>인코딩, CSRF 검사,<br/>로그인 정보 갱신,<br/>로그인 검사, 관리자 검사"]
        servlet["서블릿<br/>ohburger.web"]
        dao["DAO<br/>ohburger.dao"]
        jsp["JSP<br/>WEB-INF/views"]
    end
    db[("MySQL 8.4")]

    browser -->|요청| filter --> servlet
    servlet --> dao --> db
    servlet -->|forward| jsp
    jsp -->|HTML| browser
    servlet -->|"JSON (추천, 룰렛)"| browser
```

서블릿이 요청을 받고, DAO 가 SQL 을 실행하고, JSP 는 화면만 그린다.
JSP 는 `WEB-INF` 안에 두어 주소로 바로 열 수 없게 했다.

| 기술 | 쓴 곳 |
|---|---|
| Java 21, Servlet 4.0 | 서블릿 23개, 필터 5개 |
| JSP, JSTL 1.2, EL | 화면. 스크립틀릿 없이 그린다 |
| MySQL 8.4 | 윈도 함수로 티어 계산, 복합 기본키와 외래키로 중복 · 고아 데이터 방지 |
| Tomcat 9, tomcat-jdbc | 서버와 DB 연결 풀. 풀은 Tomcat 에 들어 있는 것을 써서 jar 를 더하지 않았다 |
| HTML, CSS, JavaScript | 프레임워크 없이 작성. 룰렛은 canvas, 추천은 fetch |

테이블은 9개다. 열까지 적은 ERD 와 설계 이유는 [DB설계](docs/DB설계.md)에 있다.

```mermaid
erDiagram
    member ||--o{ post : "작성"
    member ||--o{ post_comment : "작성"
    member ||--o{ burger_like : "추천"
    member ||--o{ post_like : "추천"
    brand ||--o{ burger : "보유"
    brand ||--o{ side_menu : "보유"
    burger ||--o{ burger_like : "추천받음"
    burger ||--o{ post_burger : "태그됨"
    post ||--o{ post_burger : "태그"
    post ||--o{ post_like : "추천받음"
    post ||--o{ post_comment : "포함"
```

사이드 메뉴는 버거와 열이 거의 같지만 테이블을 따로 두었다.
한 테이블에 넣으면 티어표 · 도감 · 룰렛 쿼리마다 버거만 고르는 조건이 필요하고, 하나라도 빠지면 감자튀김이 버거 순위에 섞인다.

## 구현하면서 신경 쓴 부분

### 티어는 저장하지 않고 조회할 때 계산한다

누가 추천을 누르거나 관리자가 가격을 고치면 순위가 바뀐다.
티어를 열로 저장해 두면 그때마다 다른 버거의 티어까지 다시 써야 해서, 볼 때마다 윈도 함수로 계산하게 했다.
순위를 전체 개수로 나눠 상위 10% 는 S, 30% 까지 A, 70% 까지 B, 90% 까지 C, 나머지는 D 다.

```sql
WITH ranked AS (
  SELECT name, brand_id, protein_g,
         (RANK() OVER (ORDER BY protein_g DESC) - 1) / COUNT(*) OVER () AS p
  FROM burger
  WHERE protein_g IS NOT NULL
)
SELECT name, protein_g,
       CASE WHEN p < 0.10 THEN 'S'
            WHEN p < 0.30 THEN 'A'
            WHEN p < 0.70 THEN 'B'
            WHEN p < 0.90 THEN 'C'
            ELSE 'D' END AS tier
FROM ranked
WHERE brand_id = ?   -- 브랜드는 순위를 다 매긴 뒤에 거른다
ORDER BY p, name;
```

브랜드 조건을 안쪽에 넣으면 그 브랜드끼리 순위를 매기게 된다.
바깥 `WHERE` 에서 걸러야 한 브랜드만 골라 봐도 전체 160종 기준의 티어가 그대로 남는다.

기준 다섯 개는 [`Metric`](src/main/java/ohburger/model/Metric.java#L12-L26) enum 에 SQL 식으로 들어 있다.
나중에 가성비(1,000원당 단백질)를 넣을 때도 여기에 항목 하나를 더하니 티어표 탭과 상세 화면 배지에 함께 붙었고, 더 손댄 것은 칸 수를 맞추는 CSS 뿐이었다.
사이드 티어표는 테이블 이름만 바꿔 같은 쿼리를 쓴다.
볼 때마다 계산해도 버거 160종에서 기준마다 1ms 안팎이다(로컬 MySQL 8.4, `EXPLAIN ANALYZE`).

코드: [TierDao.java](src/main/java/ohburger/dao/TierDao.java#L33-L48)

### 글을 쓰다 로그인이 풀려도 내용이 남는다

세션은 30분 동안 요청이 없으면 끊긴다.
처음에는 그 뒤에 등록을 누르면 로그인 화면으로 넘어가면서 쓰던 글이 사라졌다.
지금은 로그인 필터가 화면을 넘기기 전에 입력값을 세션에 맡겨 두고, 다시 로그인하면 쓰던 화면에 그대로 채워 준다.

![다시 로그인한 뒤 쓰던 제목, 태그, 내용이 채워진 글쓰기 화면](docs/images/restore.png)

맡아 두는 쪽에도 조건을 걸었다.
비회원 요청으로 세션이 커지지 않게 2만 자가 넘으면 맡지 않고, 한 번 꺼내면 지우고, 수정 화면은 글 번호까지 같아야 채운다.
로그인할 때는 세션 고정 공격을 막으려고 세션 번호를 바꾸는데, `changeSessionId()` 는 번호만 바꾸고 안에 든 값은 남겨 두므로 맡긴 글도 사라지지 않는다.
게시글과 댓글, 관리자의 버거 등록 · 수정이 이 장치를 같이 쓴다.

코드: [LoginFilter.java](src/main/java/ohburger/common/LoginFilter.java#L32-L51), [PendingForm.java](src/main/java/ohburger/common/PendingForm.java#L33-L65)

### 로그인과 권한은 필터에서 검사한다

같은 검사를 서블릿마다 되풀이하지 않게 필터 다섯 개로 나눴다.
앞 필터의 결과를 뒤에서 쓰기 때문에 순서가 중요한데, `@WebFilter` 로는 순서를 정할 수 없어 [`web.xml`](src/main/webapp/WEB-INF/web.xml#L16-L66) 에 차례대로 적었다.

| 순서 | 필터 | 하는 일 |
|---|---|---|
| 1 | 인코딩 | 입력값을 읽기 전에 UTF-8 로 맞춘다 |
| 2 | CSRF | 다른 사이트에서 보낸 POST 를 `Origin` · `Referer` 헤더로 가려 403 으로 거절한다 |
| 3 | 로그인 정보 갱신 | 회원의 닉네임과 권한을 요청마다 DB 에서 다시 읽는다. css · js 요청은 건너뛴다 |
| 4 | 로그인 검사 | 글쓰기, 댓글, 마이페이지, 관리자 주소를 지킨다 |
| 5 | 관리자 검사 | `/admin/*` 에 관리자가 아닌 회원이 오면 403 으로 거절한다 |

세션에 복사해 둔 권한을 믿지 않고 DB 에서 다시 읽으므로, 관리자 권한을 거두면 그 회원의 다음 요청부터 막힌다.
글과 댓글의 작성자 확인은 대상마다 달라서 서블릿이 한다.
SQL 은 모두 `PreparedStatement` 로 실행하고, 사용자가 쓴 글은 `<c:out>` 으로 이스케이프해 출력한다.

### 추천을 연달아 눌러도 한 번만 들어간다

추천은 `fetch` 로 보내 새로고침 없이 숫자만 바꾼다.
서버는 `DELETE` 를 먼저 해 보고, 지워진 행이 없으면 `INSERT` 한다.
같은 요청 두 개가 거의 동시에 들어오면 둘 다 `INSERT` 로 갈 수 있는데, 이때는 (회원, 버거) 복합 기본키가 두 번째를 막는다.
그 예외는 오류로 내보내지 않고 이미 추천한 상태로 처리한다.

코드: [LikeDao.java](src/main/java/ohburger/dao/LikeDao.java#L36-L56)

### 룰렛은 당첨을 먼저 정하고 돌린다

당첨 버거를 먼저 뽑고, 그 칸의 가운데가 화살표에 멈추는 각도를 계산해 다섯 바퀴 이상 돌린다.
조건을 빠르게 바꾸면 먼저 보낸 요청의 응답이 더 늦게 올 수 있어서, 요청마다 번호를 붙이고 마지막 요청이 아닌 응답은 버린다.

코드: [roulette.js](src/main/webapp/js/roulette.js#L134-L201)

## 만들면서 고친 문제

### 되살린 입력값이 다른 버거의 수정 화면에 나타났다

로그아웃된 상태에서 25번 버거의 수정을 보내고, 로그인한 뒤 26번 수정 화면을 열면 25번에 넣었던 값이 채워져 있었다.
그대로 저장하면 엉뚱한 버거를 덮어쓴다.
맡긴 값을 꺼낼 때 주소만 비교한 것이 원인이라, 버거 번호까지 같을 때만 채우도록 고쳤다. ([PR #28](https://github.com/hyungunoh321/OH_Burger/pull/28))

### 이름이 겹치는 버거를 태그할 수 없었다

버거 태그 칸은 글자를 칠 때마다 목록과 비교했다.
그래서 "롯데리아 리아 불고기"까지 치는 순간 그 버거가 태그되고 칸이 비워져, 이름이 더 긴 "롯데리아 리아 불고기 더블(빅불)"은 끝까지 칠 수가 없었다.
목록에서 고르거나 Enter 를 누르거나 칸을 벗어날 때만 추가하도록 바꿨다. ([PR #21](https://github.com/hyungunoh321/OH_Burger/pull/21))

### 500자가 안 되는데 길다고 거절됐다

줄바꿈이 든 버거 설명을 저장하면 500자 안쪽인데도 서버가 거절했다.
브라우저는 줄바꿈을 한 글자로 세지만 보낼 때는 `\r\n` 두 글자로 바꾸기 때문이다.
서버에서 `\n` 으로 맞춘 뒤 글자 수를 세게 했다. ([PR #28](https://github.com/hyungunoh321/OH_Burger/pull/28))

## 작업 방식

기능명세서와 DB 설계, HTML 프로토타입을 먼저 만들고 구현했다.
할 일은 이슈로 만들고 기능마다 브랜치를 나눠 PR 로 `main` 에 넣었다.
PR 에는 바꾼 내용과 함께 브라우저에서 눌러 확인한 항목을 적었고, [PR 목록](https://github.com/hyungunoh321/OH_Burger/pulls?q=is%3Apr+is%3Amerged)에 그대로 남아 있다.
필수 기능을 마친 뒤에는 코드 전체를 다시 검토해 고칠 곳 10건을 찾아 정리했다([PR #21](https://github.com/hyungunoh321/OH_Burger/pull/21)).

## 아쉬운 점

- 비밀번호는 회원마다 다른 솔트를 붙여 SHA-256 으로 한 번 해시한다. 계산이 빨라 무차별 대입에 약하므로, 실제로 운영한다면 BCrypt 나 Argon2 로 바꿔야 한다.
- 자동화된 테스트가 없다. 티어 경계값과 입력 검사부터 JUnit 으로 옮기는 것이 먼저다.
- 버거 상세는 티어 배지 다섯 개를 쿼리 다섯 번으로 구한다. 쿼리 하나로 합칠 수 있다.
- 메뉴 정보는 조회한 날에 멈춰 있다. 브랜드가 메뉴나 가격을 바꾸면 직접 고쳐야 한다.
- 배포하지 않아서 로컬에서 실행해야 볼 수 있다.

## 실행 방법

준비물: JDK 21, Tomcat 9, MySQL 8, Eclipse (Enterprise Java and Web Developers)

### 1. DB 만들기

저장소 루트에서 차례대로 실행한다. `schema.sql` 은 `oh_burger` DB 의 테이블을 지우고 다시 만든다.

```bash
mysql -u root -p --default-character-set=utf8mb4 -e "source db/schema.sql"
mysql -u root -p --default-character-set=utf8mb4 -e "source db/data_burger.sql"
mysql -u root -p --default-character-set=utf8mb4 -e "source db/data_side.sql"
mysql -u root -p --default-character-set=utf8mb4 -e "source db/data_demo.sql"
```

마지막 `data_demo.sql` 은 시연용 회원 · 글 · 댓글 · 추천이라 빼도 앱은 동작한다.
시연용 계정(관리자 포함)의 아이디와 비밀번호는 파일 머리말에 있다.

웹 앱은 root 가 아니라 조회 · 추가 · 수정 · 삭제 권한만 가진 전용 계정으로 접속한다.

```sql
CREATE USER 'ohburger'@'localhost' IDENTIFIED BY '비밀번호';
GRANT SELECT, INSERT, UPDATE, DELETE ON oh_burger.* TO 'ohburger'@'localhost';
```

### 2. 접속 정보 넣기

`src/main/java/db.properties.example` 을 같은 폴더에 `db.properties` 로 복사하고 위에서 정한 비밀번호를 적는다.
`db.properties` 는 Git 에 올라가지 않는다.

### 3. 이클립스에서 실행

1. `Window > Preferences > Server > Runtime Environments` 에서 Tomcat 9 를 **`Apache Tomcat v9.0`** 이라는 이름으로 등록한다.
2. `File > Import > General > Existing Projects into Workspace` 로 이 폴더를 불러온다.
3. 프로젝트를 우클릭해 `Run As > Run on Server` 를 누른다.
4. 브라우저에서 `http://localhost:8080/OH_Burger/` 를 연다.

자세한 설치 방법은 [개발환경](docs/개발환경.md)에 있다.

직접 가입한 회원을 관리자로 만들려면 root 로 권한을 바꾼다.

```sql
UPDATE member SET role = 'ADMIN' WHERE login_id = '아이디';
```

## 설계 문서

| 문서 | 내용 |
|---|---|
| [기능명세서](docs/기능명세서.md) | 기능 목록, 입력 · 처리 · 예외, 티어 산출 규칙 |
| [DB설계](docs/DB설계.md) | ERD, 테이블 9개, 설계 결정, 티어 계산 SQL |
| [화면설계](docs/화면설계.md) | 화면 구성, 화면 흐름, 디자인 기준 |
| [개발환경](docs/개발환경.md) | 설치 경로, 이클립스에서 여는 법 |
| [프로토타입](docs/wireframe/) | 구현 전에 만든 HTML 화면 |

## 데이터 출처

- 이름과 영양 정보, 사진 주소는 각 브랜드 공식 홈페이지에서 조회했다(버거 160종 2026-11-14, 사이드 146종 2026-11-21). 이미지로 올라온 영양 정보 표는 값을 옮겨 적었고, 버거 72종은 표와 다시 대조했다.
- 공식 홈페이지에서 영양 정보를 찾지 못한 몇 가지 메뉴(롯데리아 한우불고기버거, 버거킹 프렌치프라이 등)는 2026-11-30 에 칼로리 사이트의 값으로 채웠다.
- 가격은 단품 기준이다. 롯데리아 · KFC 는 공식 사이트 값이고, 맥도날드 · 버거킹 · 맘스터치 · 노브랜드버거 · 프랭크버거는 나무위키 · 기사 · 매장 메뉴판에서 옮긴 매장 가격이라 매장과 시기에 따라 다를 수 있다. 브랜드별 출처는 `db/data_burger.sql` 과 `db/data_side.sql` 의 주석에 있다.
- 앱은 제품 사진을 파일로 저장하지 않고 공식 사이트의 주소를 불러온다. 사진을 불러오지 못하면 CSS 로 그린 버거 표시가 대신 나온다.
- 상표와 제품 사진(위 화면 캡처에 나온 것 포함)의 권리는 각 브랜드에 있다. 이 프로젝트는 학습용이며 상업적으로 쓰지 않는다.
