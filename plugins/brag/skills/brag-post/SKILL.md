---
name: brag-post
description: 지금 작업 중인 프로젝트를 살펴보고 BRAG(천하제일 자랑대회, brag.euiyun.com)에 올릴 자랑글을 대신 써서, 사용자의 확인을 받은 뒤 BRAG API로 등록하거나 수정한다. "BRAG에 자랑해줘", "자랑글 써줘", "자랑대회에 올려줘", "brag.euiyun.com에 올려줘", 이미 올린 자랑글을 업데이트해 달라는 요청에 사용한다.
---

# BRAG 자랑글 대신 쓰기

BRAG(https://brag.euiyun.com)는 직접 만든 서비스·앱·게임·도구를 자랑하는 커뮤니티다. 이 스킬은 현재 프로젝트를 근거로 자랑글 초안을 쓰고, **사용자가 승인한 경우에만** BRAG API로 올린다.

## 원칙

- **사용자 승인 없이는 절대 올리지 않는다.** 등록·수정 요청을 보내기 전에 최종 내용을 전부 보여 주고 "올려도 될까요?"에 명시적인 동의를 받는다. 수정 요청이 오면 반영해서 다시 보여 준다.
- **사실만 쓴다.** 코드·README·커밋에서 확인한 내용만 쓴다. 사용자 수, 매출, 성능 수치처럼 확인할 수 없는 내용은 지어내지 말고 사용자에게 묻거나 뺀다.
- **민감한 정보는 넣지 않는다.** API 키·토큰·비밀번호, 내부망 주소, 회사 기밀, 다른 사람의 개인정보, 공개되지 않은 저장소 경로는 넣지 않는다. 비공개 저장소라면 GitHub 링크를 넣기 전에 사용자에게 확인한다.
- **토큰을 출력하지 않는다.** API 토큰 값을 화면, 파일, 커밋, 초안에 쓰지 않는다.

## 0. 준비: API 토큰

토큰은 환경 변수 `BRAG_TOKEN`이나 `~/.config/brag/token` 파일에서 읽는다.

```bash
BRAG_API="https://brag.euiyun.com/api/v1"
BRAG_TOKEN="${BRAG_TOKEN:-$(cat ~/.config/brag/token 2>/dev/null)}"
[ -n "$BRAG_TOKEN" ] && curl -sS -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $BRAG_TOKEN" "$BRAG_API/me" || echo "token: missing"
```

`200`이면 다음 단계로 간다. 토큰이 없거나 `401`이면 아래 **브라우저 승인**으로 토큰을 받는다. 사용자가 토큰을 복사할 필요가 없다.

### 브라우저 승인으로 토큰 받기

1. 연결 코드를 요청한다.

   ```bash
   curl -sS -X POST "$BRAG_API/device/code" -H "Content-Type: application/json" -d '{"client_name":"Claude Code"}'
   ```

   `client_name`에는 지금 쓰는 에이전트 이름을 넣는다(토큰 이름이 된다). 응답의 `user_code`, `verification_uri_complete`, `device_code`를 기억한다.

2. 사용자에게 안내한다. 가능하면 브라우저도 열어 준다(macOS `open`, Linux `xdg-open`). 열지 못해도 주소만 보여 주면 된다.

   > 브라우저에서 아래 주소를 열고, 화면의 코드가 **`<user_code>`**와 같은지 확인한 뒤 "승인"을 눌러 주세요. (10분 안에)
   > `<verification_uri_complete>`

3. 바로 이어서 승인을 기다린다. 이 명령은 최대 9분 걸리므로 **명령 시간 제한을 10분(600000ms)으로 늘려서** 실행한다. 토큰은 화면에 찍지 않고 파일에만 저장한다.

   ```bash
   DEVICE_CODE="<device_code>"
   for i in $(seq 1 108); do
     sleep 5
     R=$(curl -sS -X POST "$BRAG_API/device/token" -H "Content-Type: application/json" -d "{\"device_code\":\"$DEVICE_CODE\"}")
     case "$R" in
       *'"status":"approved"'*)
         mkdir -p ~/.config/brag && (umask 077; printf '%s' "$R" | sed -E 's/.*"token":"(brag_[A-Za-z0-9_-]+)".*/\1/' > ~/.config/brag/token)
         echo "saved: $(printf '%s' "$R" | sed -E 's/.*"username":"?([^",}]*)"?.*/\1/')"; break ;;
       *'"status":"pending"'*|*'"status":"slow_down"'*) ;;
       *) echo "$R" | sed -E 's/"token":"[^"]*"/"token":"***"/'; break ;;
     esac
   done
   ```

   - `saved: <닉네임>`이 나오면 `BRAG_TOKEN="$(cat ~/.config/brag/token)"`으로 다시 읽고 계속한다.
   - `denied`(거절), `expired`(10분 초과), `invalid`가 나오면 이유를 전하고, 원하면 1번부터 다시 한다.
   - 끝까지 아무것도 안 나오면 시간이 다 된 것이다. 사용자에게 승인했는지 묻고 다시 시작한다.

브라우저 승인을 쓸 수 없는 환경이면 수동으로 안내한다.

> https://brag.euiyun.com/settings#api 에서 "토큰 만들기"를 누르고, 터미널에서 직접 저장해 주세요:
> `mkdir -p ~/.config/brag && pbpaste > ~/.config/brag/token && chmod 600 ~/.config/brag/token`
> (macOS가 아니면 `cat > ~/.config/brag/token` 후 붙여넣고 Ctrl-D)

`/me` 응답에 `"username": null`이 오거나 `403`이면 BRAG 웹사이트에서 닉네임을 먼저 정해야 한다고 알려 준다.

## 1. 자랑대회와 입력 항목 확인

```bash
curl -sS -H "Authorization: Bearer $BRAG_TOKEN" "$BRAG_API/categories"
```

각 자랑대회(`slug`)에 대해 `url_required`(대표 URL 필수 여부), `fields`(추가 항목), 그리고 허용되는 `topics`(카테고리)·`platforms`·`ai_tools` 값이 나온다. 열려 있는 대회가 여러 개면 프로젝트에 맞는 대회를 골라 사용자에게 확인한다. 글자 수 제한도 `limits`에서 확인한다(제목 100자, 본문 20,000자, 태그 5개).

## 2. 프로젝트 파악

읽기 전용으로 근거를 모은다. 필요한 만큼만 본다.

- `README*`, `package.json`/`pyproject.toml`/`Cargo.toml`/`go.mod` 같은 매니페스트, 앱 진입점, 스크린샷이나 `docs/`
- `git log --oneline -30`, `git log --reverse --format='%ad %s' --date=short | head -5`(시작 시점), 커밋 수
- `git remote get-url origin`(공개 GitHub 저장소면 `github_url` 후보)
- 배포 주소: README, `package.json`의 `homepage`, `wrangler.*`/`vercel.json`/`netlify.toml`/`fly.toml`/CNAME 등. 찾지 못하면 사용자에게 묻는다. `url_required`인 대회는 공개된 http(s) 주소가 꼭 있어야 한다(localhost·사설 IP는 안 됨).
- AI 도구 흔적. 확실하지 않으면 사용자에게 묻는다.
  - `CLAUDE.md`, `.claude/` → `claude-code`
  - `AGENTS.md`, `.codex/` → `codex`
  - `.cursor/`, `.cursorrules` → `cursor`
  - `GEMINI.md`, `.gemini/` → `gemini-cli`
  - `.github/copilot-instructions.md` → `copilot`
  - `.windsurfrules` → `windsurf`
  - `.agent/` (rules·workflows) → `antigravity`
  - `.kiro/` → `kiro`
  - `.clinerules` → `cline`
  - 바이브 코딩 앱 빌더(Lovable, Bolt, v0, Replit, Google AI Studio, Manus 등)나 챗봇으로 만든 흔적은 코드에 잘 남지 않으니 사용자에게 묻는다. 값은 `/categories`의 `ai_tools` 목록에서 고른다.
- 카테고리(`topic`, 하나만): 무엇을 만들었는지로 고른다. 게임이면 `game`, 개발자용 도구면 `devtool`, 할 일·메모·일정 같은 도구면 `productivity`, 반복 업무를 대신하면 `automation`, 챗봇·AI 서비스면 `ai` 등. 값은 `/categories`의 `topics` 목록에서 고르고, 애매하면 사용자에게 묻는다.
- 플랫폼(어디서 돌아가는지): 웹 서비스면 `web`, 모바일이면 `android`/`ios`, 데스크톱 앱이면 `desktop`, 명령줄 도구면 `cli`, 게임이면 `game`

이미 같은 프로젝트를 올린 적이 있는지 확인한다.

```bash
curl -sS -H "Authorization: Bearer $BRAG_TOKEN" "$BRAG_API/me/posts"
```

같은 작품(같은 사이트, 같은 GitHub 저장소, 같은 스토어 앱)의 글이 있으면 새 글 대신 **수정(PATCH)**으로 업데이트 소식을 반영하자고 제안한다. 한 작품은 한 번만 올릴 수 있다(숨김·삭제된 글 포함).

### 요청 납품

BRAG의 "만들어 주세요" 게시판(`/board/request`)에는 회원들이 만들어 달라고 올린 요청이 있다. 사용자가 요청을 보고 만들었다고 하면(예: "요청 #123 보고 만든 거야", `https://brag.euiyun.com/board/123` 링크) 그 요청을 확인한다.

```bash
curl -sS -H "Authorization: Bearer $BRAG_TOKEN" "$BRAG_API/requests/123"
```

요청의 제목과 내용을 초안과 함께 보여 주고, 등록할 때 `"request_id": 123`을 넣는다. 그러면 자랑글에 "주문 제작" 표시가 붙고 요청자와 기다리던 회원들에게 알림이 간다. 사용자가 말하지 않았는데 비슷해 보이는 요청을 골라 연결하지 않는다. 사용자가 뭘 만들지 고민 중이면 `GET $BRAG_API/requests`(기본 정렬 `open`: 아직 아무도 안 만든 요청, 기다리는 사람이 많은 순)로 수요가 있는 요청을 보여 줄 수 있다.

## 3. 초안 쓰기

한국어로, 만든 사람이 직접 쓴 것처럼 1인칭으로 쓴다. 과장된 광고 문구나 이모지 남발은 피하고, 읽는 사람이 "써 보고 싶다"고 느끼게 구체적으로 쓴다.

- **제목**(2~100자): 무엇인지 한눈에 보이게. 예: `회의록을 3줄로 줄여 주는 슬랙 봇, 요약이`
- **본문**(Markdown, 보통 600~1,500자). 아래 구성을 기본으로 하되 프로젝트에 맞게 조정한다.
  - 한 줄 소개
  - `## 왜 만들었나`: 계기, 풀고 싶었던 불편
  - `## 무엇을 할 수 있나`: 핵심 기능 3~5개(목록)
  - `## 어떻게 만들었나`: 기술 스택, AI와 협업한 방식(어떤 도구로 어떤 부분을 했는지, 막혔던 지점과 해결), 걸린 기간
  - `## 써 보기`: 접속 방법, 무료 여부, 로그인 필요 여부
  - `## 다음 계획`(선택)
  - 마지막에 피드백 요청 한 줄
- **태그**: 최대 5개, 짧은 소문자 단어. 예: `["slack", "요약", "생산성"]`
- 대회의 `fields`에 있는 항목만 채운다: `topic`(카테고리, 웹에서는 필수라 꼭 채운다), `platform`, `ai_tools`(배열), `github_url`(`https://github.com/소유자/저장소` 형식, 공개 저장소일 때만)

본문에 Raw HTML이나 이미지는 넣지 않는다. 이미지 문법은 링크로 바뀐다. 링크는 http/https만 허용된다.

## 4. 사용자 확인

등록할 내용을 그대로 보여 준다: 대회, 제목, 대표 URL, 카테고리, 플랫폼, AI 도구, GitHub, 태그, 연결할 요청(있으면), 본문 전체. 확인할 수 없어서 비워 두거나 추측한 부분은 따로 짚어 준다. 사용자가 명시적으로 승인하기 전에는 다음 단계로 넘어가지 않는다.

## 5. 등록

JSON은 셸 문자열로 이어 붙이지 말고 임시 파일에 써서 보낸다(따옴표·줄바꿈이 깨지지 않게). 파일은 작업 디렉터리 밖의 임시 위치에 만들고 끝나면 지운다.

```bash
PAYLOAD="$(mktemp -t brag-post.XXXXXX)"
# 파일 쓰기 도구로 PAYLOAD 경로에 아래 형식의 JSON을 쓴다:
# {
#   "category": "vibe-coding",
#   "title": "...",
#   "url": "https://...",
#   "body": "...markdown...",
#   "tags": ["...", "..."],
#   "topic": "productivity",
#   "platform": "web",
#   "ai_tools": ["claude-code"],
#   "github_url": "https://github.com/owner/repo",
#   "request_id": 123            (요청을 보고 만들었을 때만)
# }
curl -sS -X POST "$BRAG_API/posts" \
  -H "Authorization: Bearer $BRAG_TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @"$PAYLOAD"
rm -f "$PAYLOAD"
```

성공하면 `201`과 함께 `{"id": …, "url": "https://brag.euiyun.com/p/…"}`가 온다. 그 주소를 사용자에게 알려 준다.

### 수정

```bash
curl -sS -X PATCH "$BRAG_API/posts/<id>" \
  -H "Authorization: Bearer $BRAG_TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @"$PAYLOAD"
```

보낸 필드만 바뀐다. 예를 들어 `{"body": "..."}`만 보내면 본문만 바뀐다. 내 글만 수정할 수 있다.

## 오류 처리

| 상태 | 의미 | 할 일 |
|---|---|---|
| 400 | 입력 오류. `errors` 배열에 이유가 있다 | 고쳐서 사용자에게 다시 보여 준 뒤 재시도 |
| 401 | 토큰 없음/잘못됨/삭제됨 | 0단계의 브라우저 승인으로 새 토큰 받기 |
| 403 | 닉네임 미설정, 이용 정지, 남의 글 수정 | 이유를 그대로 전달 |
| 409 `duplicate` | 내가 이미 올린 작품. `duplicates`에 기존 글이 있다 | 기존 글 수정(PATCH) 제안 |
| 409 `possible_duplicate` | 다른 회원이 이미 올린 작품. `duplicates`에 그 글들이 있다 | 사용자에게 보여 주고, 직접 만든 작품이 맞다고 확인하면 같은 요청에 `"confirm_duplicate": true`를 넣어 다시 보낸다(운영자가 검토) |
| 400 요청 연결 | `request_id`의 요청이 없거나 삭제·숨김됨, 또는 요청자가 이 글을 그 요청에서 해제함 | 이유를 전달하고 `request_id` 없이 올릴지 사용자에게 묻는다 |
| 409 (그 밖) | 대회에서 입상한 글의 URL 변경 등 | 이유를 그대로 전달 |
| 429 | 분당 10회 API 한도 또는 하루 작성 한도(5개, 가입 직후 2개) 초과 | 분당 한도면 60초 뒤 한 번만 재시도, 하루 한도면 내일 다시 하자고 안내 |
| 503 | 사이트가 일시적으로 읽기 전용 | 나중에 다시 시도하자고 안내 |

API는 사용자당 **분당 10회**로 제한된다. 조회 요청도 횟수에 포함되니 필요한 호출만 한다.
