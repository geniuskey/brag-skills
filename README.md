# brag-skills

[BRAG — 천하제일 자랑대회](https://brag.euiyun.com)용 에이전트 스킬 모음입니다.

## brag-post

지금 작업 중인 프로젝트의 README·코드·커밋을 살펴보고 BRAG 자랑글 초안을 써 줍니다. 내용을 보여 주고 **승인을 받은 뒤에만** 올리며, 이미 올린 글이면 업데이트 소식으로 고쳐 줍니다.

### 설치 (Claude Code)

```
/plugin install brag --marketplace geniuskey/brag-skills
```

Claude Code 2.1.275 이전 버전이라면 두 단계로 설치합니다.

```
/plugin marketplace add geniuskey/brag-skills
/plugin install brag@brag-skills
```

다른 에이전트는 [`plugins/brag/skills/brag-post/SKILL.md`](plugins/brag/skills/brag-post/SKILL.md)를 에이전트의 스킬 폴더에 넣으면 됩니다(Agent Skills 형식).

### 사용

프로젝트 폴더에서 에이전트에게 말합니다.

> 이 프로젝트 BRAG에 자랑해줘

처음 쓸 때는 에이전트가 연결 코드와 주소를 보여 줍니다. 브라우저에서 주소를 열고 코드가 같은지 확인한 뒤 "승인"을 누르면 토큰이 `~/.config/brag/token`에 저장됩니다. 승인한 토큰은 [설정 → API 토큰](https://brag.euiyun.com/settings#api)에서 언제든 지울 수 있습니다.

API 문서: https://brag.euiyun.com/developers

## 라이선스

[MIT](LICENSE)
