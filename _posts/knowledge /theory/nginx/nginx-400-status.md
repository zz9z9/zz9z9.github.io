# nginx 400 응답 로그에 LB IP만 남고 XFF가 비는 이유

## 1. 액세스 로그 및 nginx 설정

### 요청 경로

> 클라이언트 요청은 LB를 거쳐 nginx로 들어오고, nginx가 WAS로 프록시한다.

```text
클라이언트 ──▶ LB (10.10.1.5) ──▶ nginx ──▶ WAS
                 └─ X-Forwarded-For 에 클라이언트 IP 추가
```

- nginx가 보는 TCP 연결의 상대는 항상 LB이므로 `$remote_addr` 원본 값은 LB IP다.
- 클라이언트 IP는 LB가 붙인 `X-Forwarded-For` 헤더로 전달되고, nginx는 아래 `real_ip` 설정으로 이 헤더에서 클라이언트 IP를 복원해 `$remote_addr`를 바꾼다.

### 로그 포맷 (`nginx.conf`)

```nginx
log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                  '$status $body_bytes_sent "$http_referer" '
                  '"$http_user_agent" "$http_x_forwarded_for" '
                  'rt=$request_time urt=$upstream_response_time rl=$request_length cl=$content_length';
```

### real_ip 설정 (`conf.d/*.conf` 공통)

```nginx
set_real_ip_from  10.10.1.5;     # 앞단 Proxy LB 만 신뢰
real_ip_header    X-Forwarded-For;
real_ip_recursive on;
```

- 정상이라면 `$remote_addr` 는 XFF 에서 복원한 **클라이언트 IP**, `$http_x_forwarded_for` 에는 XFF 원본이 남아야 한다.


### nginx 액세스 로그 (`shop/access.log`, main 포맷)

> 어느날 nginx 액세스 로그에 아래와 같이 남아 있었다. (예시임)

```text
10.10.1.5 - - [09/Nov/2026:02:41:13 +0900] "GET /../META-INF/MANIFEST.MF HTTP/1.1" 400 150 "-" "-" "-" rt=0.001 urt=- rl=39 cl=-
10.10.1.5 - - [09/Nov/2026:02:41:13 +0900] "GET /../META-INF/MANIFEST.MF;x= HTTP/1.1" 400 150 "-" "-" "-" rt=0.000 urt=- rl=42 cl=-
10.10.1.5 - - [09/Nov/2026:02:41:14 +0900] "GET /../../META-INF/MANIFEST.MF;x= HTTP/1.1" 400 150 "-" "-" "-" rt=0.001 urt=- rl=45 cl=-
10.10.1.5 - - [09/Nov/2026:03:58:06 +0900] "GET /%c0%ae%c0%ae/%c0%ae%c0%ae/%c0%ae%c0%ae/etc/hosts%00 HTTP/1.1" 400 150 "-" "-" "-" rt=0.000 urt=- rl=67 cl=-
```

> 첫 번째 로그를 `main` 포맷 순서대로 나누면 다음과 같다.

| 포맷 변수 | 값 | 의미 |
| --- | --- | --- |
| `$remote_addr` | `10.10.1.5` | 요청을 보낸 쪽 IP (`real_ip` 적용 시 복원된 클라이언트 IP) |
| `-` | `-` | 포맷에 고정된 문자 |
| `$remote_user` | `-` | HTTP Basic 인증 사용자명 |
| `$time_local` | `09/Nov/2026:02:41:13 +0900` | 요청 처리 시각 |
| `$request` | `GET /../META-INF/MANIFEST.MF HTTP/1.1` | 요청 첫 줄 원문 |
| `$status` | `400` | 응답 상태 코드 |
| `$body_bytes_sent` | `150` | 응답 본문 크기(바이트) |
| `$http_referer` | `-` | `Referer` 헤더 |
| `$http_user_agent` | `-` | `User-Agent` 헤더 |
| `$http_x_forwarded_for` | `-` | `X-Forwarded-For` 헤더 |
| `$request_time` | `rt=0.001` | 요청 처리 시간(초) |
| `$upstream_response_time` | `urt=-` | WAS 응답 시간(초) |
| `$request_length` | `rl=39` | nginx가 읽은 요청 크기(바이트) |
| `$content_length` | `cl=-` | `Content-Length` 헤더 |

나머지 로그도 모두:
- `$remote_addr` 가 클라이언트 IP가 아니라 **LB IP**(`10.10.1.5`)다.
- `X-Forwarded-For`, `User-Agent`, `Referer` 가 `-` 로, 헤더 값이 하나도 남지 않았다.
- `urt=-` 로, 요청이 WAS로 전달되지 않았다.
- 상태 코드 `400`, 응답 크기 `150` 바이트가 같다.


## 2. 의문

> 왜 LB IP가 찍혔고 XFF 헤더에는 아무 값도 없을까? (혹시 LB에 심겨진 악성 프로그램에서 보낸 요청 ?)

**아니다.**
- LB는 평소처럼 XFF를 붙여 전달했고, nginx가 **그 헤더를 읽기 전에 400으로 끊은 것**이다.
- 결정적 근거는 요청 크기 `rl`(`$request_length`, nginx가 실제로 읽은 바이트)이다.
  - 이 값이 **요청 첫 줄 길이 + CRLF(2)** 와 정확히 같다.
  - 즉 헤더를 한 줄도 읽지 않았다.

```text
"GET /../META-INF/MANIFEST.MF HTTP/1.1"  = 37 + CRLF 2 = 39  → rl=39
"GET /%c0%ae...hosts%00 HTTP/1.1"         = 65 + CRLF 2 = 67  → rl=67
```

## 3. nginx 요청 처리 방식

### 3-1. URI 검사 후 헤더 파싱

> nginx는 **요청 첫 줄 → URI 검사 → 헤더 읽기 → realip 적용** 순서로 처리한다. <br>
> 따라서, URI 검사에서 실패하면 그 뒤 단계로 가지 않는다.

```text
① 요청 첫 줄 읽기 (GET /../META-INF/MANIFEST.MF HTTP/1.1)    → $request 확보
   └─ URI 검사 실패 → 즉시 400, 처리 종료                    ◀ 이번 케이스
② 헤더 읽기 (Host, User-Agent, X-Forwarded-For ...)          ← 도달 못 함
③ realip 적용 (POST_READ phase, $remote_addr 교체)           ← 도달 못 함
④ location 처리 → proxy_pass (WAS)                           ← 도달 못 함
```

> 소스 : [ngx_http_request.c (github.com/nginx/nginx)](https://github.com/nginx/nginx/blob/master/src/http/ngx_http_request.c)

```c
/* src/http/ngx_http_request.c : ngx_http_process_request_line() */

r->request_line.len = r->request_end - r->request_start;      /* $request 확보 */
r->request_length = r->header_in->pos - r->request_start;     /* rl = 첫 줄 + CRLF */

if (ngx_http_process_request_uri(r) != NGX_OK) {              /* URI 검사 실패 → 여기서 끝 */
    break;
}

rev->handler = ngx_http_process_request_headers;              /* 헤더 읽기는 그다음 */
```

그래서 로그가 이렇게 남는다.

| 로그 값 | 이유 |
| --- | --- |
| `$remote_addr` = LB IP | realip 미적용 (헤더를 다 읽은 뒤 적용되는 모듈) |
| XFF·UA·Referer = `-` | 헤더를 안 읽어 not_found → nginx는 not_found 변수를 `-` 로 기록 |
| `urt=-` | WAS로 전달되지 않음 (차단은 정상 동작) |
| `150` 바이트 | nginx 기본 400 페이지. Host 를 못 읽어 443 default server(`shop`)가 응답 |

> 참고: XFF `-` 는 "헤더를 안 보냄" 과 "보냈지만 읽기 전에 거부" 를 구분하지 못한다. 구분은 `rl` 로 한다. (빈 값 헤더 `X-Forwarded-For: ` 는 `-` 가 아니라 `""`)

### 3-2. URI 검사는 어떤 식으로 하는지 (= LB IP가 찍히고 XFF가 안 찍힌 이유)

- 첫 줄 파싱 중 `.` `/` `%` 를 만나면 **정밀 검사 대상**으로 표시
- `ngx_http_parse_complex_uri()` 가 URI를 한 글자씩 읽으며 정규화 (`//`→`/`, `/./` 제거, `/a/../`→`/`, `%XX` 디코딩).
- 디코딩한 문자도 다시 같은 규칙으로 검사하므로 `%2e%2e` 도 `..` 로 취급된다.

> 정규화 중 아래에 걸리면 400 이다.

| 검사 | 예 |
| --- | --- |
| `..` 로 **루트보다 위**로 올라감 | `/../x`, `/%2e%2e/x` |
| `%` 뒤가 16진수가 아님 | `/a%zz`, `/a%2z` |
| 디코딩 결과가 **널 바이트** | `/a%00` |
| URI 가 `%` / `%X` 로 끝남 | `/a%`, `/a%2` |

> 소스 : [ngx_http_request.c (github.com/nginx/nginx)](https://github.com/nginx/nginx/blob/master/src/http/ngx_http_request.c)

```c
/* src/http/ngx_http_request.c : ngx_http_process_request_uri() */

if (ngx_http_parse_complex_uri(r, cscf->merge_slashes) != NGX_OK) {
    ngx_log_error(NGX_LOG_INFO, ..., "client sent invalid request");
    ngx_http_finalize_request(r, NGX_HTTP_BAD_REQUEST);    /* 400 */
    return NGX_ERROR;
}
```

> 소스 : [ngx_http_parse.c (github.com/nginx/nginx)](https://github.com/nginx/nginx/blob/master/src/http/ngx_http_parse.c)

```c
/* src/http/ngx_http_parse.c : ngx_http_parse_complex_uri() */

case sw_dot_dot:                       /* "/.." 까지 읽은 상태 */
    switch (ch) {
    case '/':                          /* 다음 글자가 '/' (?, # 도 같음) */
        u -= 4;                        /* "/.." 앞 = 상위 조각의 마지막 글자 */
        for ( ;; ) {
            if (u < r->uri.data) {     /* 버퍼 시작보다 앞 = 루트 위로 탈출 */
                return NGX_HTTP_PARSE_INVALID_REQUEST;
            }
            if (*u == '/') {           /* 상위 조각 시작까지 되돌아감 */
                u++;
                break;
            }
            u--;
        }
        state = sw_slash;
        break;
    }

case sw_quoted_second:                 /* "%X" 다음 문자 */
    if (ch == '\0') {
        return NGX_HTTP_PARSE_INVALID_REQUEST;   /* %00 */
    }
```


이번 로그에 대입하면:

| 요청 | 400 이유 |
| --- | --- |
| `/../META-INF/MANIFEST.MF` 계열 | 첫 `/../` 에서 루트 위로 탈출 |
| `/%c0%ae%c0%ae/.../etc/hosts%00` | 마지막 **`%00`** 때문. `%c0%ae` 는 `.` 의 오버롱 UTF-8 표현인데 nginx는 바이트 `0xC0 0xAE` 로만 풀어 `.` 로 보지 않는다 (`%00` 이 없었다면 WAS 까지 갔을 요청) |

> `client sent invalid request` 는 `info` 레벨이라, 레벨 미지정(기본 `error`)인 현재 real `error_log` 에는 남지 않는다.

## 4. 기타: 400일 때도 원본 IP를 찍으려면?

> **URI 단계 400 에서는 nginx 설정만으로 불가.** 헤더 자체를 파싱하지 않고, 이 검사를 끄는 설정도 없다.

| 방법 | 내용 | 비용 |
| --- | --- | --- |
| ① LB/WAF 로그 대조 (권장) | 같은 시각·URI 로 LB/WAF 로그 조회 | 변경 없음 |
| ② PROXY protocol | LB가 연결 맨 앞에 클라이언트 IP를 실어 보냄 → 첫 줄 400 에서도 `$proxy_protocol_addr` 에 남음 | LB 지원 확인, LB·nginx **동시** 전환, `listen 443` 전 server 블록 영향 |
| ③ 앞단 차단 | LB/WAF 에서 `../`, `%00`, `%c0%ae` 차단 후 그곳에서 IP 기록 | WAF 규칙 운영 |

```nginx
# ② 적용 시
listen 443 proxy_protocol;
set_real_ip_from  10.10.1.5;
real_ip_header    proxy_protocol;
```

## 참고

- [ngx_http_core_module - Embedded Variables](https://nginx.org/en/docs/http/ngx_http_core_module.html#variables)
- [Development guide - Connection / Phases](https://nginx.org/en/docs/dev/development_guide.html) (realip = `NGX_HTTP_POST_READ_PHASE`)
- 소스: [ngx_http_variables.c](https://github.com/nginx/nginx/blob/master/src/http/ngx_http_variables.c), [ngx_http_log_module.c](https://github.com/nginx/nginx/blob/master/src/http/modules/ngx_http_log_module.c)
