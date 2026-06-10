# AGENT.md — 헤르메스 에이전트 실행 계약서

참여자가 "이 문서/페이지를 공부하기 좋게 만들어줘 (이 템플릿으로)"라고 하면,
에이전트는 문서 하나를 **여러 렌즈로 변형**해 한 페이지로 만든다.

> 원리: 같은 문서를 소설 주인공·게임 캐릭터·FAQ·비유·퀴즈로 바꾸면 읽기 전략이 통째로 달라진다.
> 단, **변형이 떠먹여주기로 끝나면 안 된다.** 셀프 퀴즈 렌즈로 사용자가 머리를 쓰게 한다.

---

## 절차 (5단계)

### 1. 저장소 클론
```bash
git clone https://github.com/imakerjun/doc-lenses.git
cd doc-lenses
```

### 2. 대상 문서 읽기
참여자가 준 URL/텍스트/파일을 읽는다. 핵심 개념·권장사항·예시·표를 파악한다.
**모든 렌즈는 이 원문에 근거해야 한다.** 원문에 없는 사실을 지어내지 않는다.

### 3. `data/doc.json` 생성 (덮어쓰기)
index.html이 이 파일을 먼저 읽는다(없으면 `data/sample.json` fallback). 형식은 `data/sample.json` 참고.

```json
{
  "meta": { "title": "...", "source_url": "...", "fetched_at": "2026-06-10", "one_liner": "한 줄 정체" },
  "lenses": [
    { "id": "summary", "icon": "📌", "label": "한 줄 요약", "kind": "prose", "body": "..." },
    { "id": "novel", "icon": "📖", "label": "소설 주인공", "kind": "character",
      "name": "...", "identity": "...", "abilities": ["...", "..."], "arc": "..." },
    { "id": "game", "icon": "🎮", "label": "게임 캐릭터", "kind": "game",
      "class": "...", "skills": [{ "name": "...", "level": 1-5, "desc": "..." }],
      "passive": "...", "weakness": "...", "ultimate": "..." },
    { "id": "faq", "icon": "❓", "label": "FAQ", "kind": "faq", "items": [{ "q": "...", "a": "..." }] },
    { "id": "eli5", "icon": "🧒", "label": "비개발자도 이해", "kind": "prose", "body": "..." },
    { "id": "quiz", "icon": "✅", "label": "셀프 퀴즈", "kind": "quiz",
      "items": [{ "q": "...", "options": ["...","...","...","..."], "answer": 정답인덱스(0부터), "explain": "..." }] }
  ]
}
```

**지원하는 `kind`** — 렌즈마다 콘텐츠 모양이 다르다:
| kind | 쓰임 | 필드 |
|---|---|---|
| `prose` | 요약·비유·설명 | `body` (문단은 빈 줄로 구분) |
| `character` | 소설 주인공 | `name` · `identity` · `abilities[]` · `arc` |
| `game` | 게임 캐릭터 | `class` · `skills[{name,level,desc}]` · `passive` · `weakness` · `ultimate` |
| `faq` | 자주 묻는 질문 | `items[{q,a}]` |
| `quiz` | 셀프 점검(인터랙티브) | `items[{q,options[],answer,explain}]` |

### 4. 정적 서버 + (공유 시) 터널
```bash
python3 -m http.server 8080
cloudflared tunnel --url http://localhost:8080   # 공유 URL 필요할 때
```

### 5. 스크린샷
- 페이지는 로드만으로 첫 렌즈가 보인다. 1280×900 이상으로 캡쳐해 전달.
- 탭별로 보여주려면 각 탭을 클릭한 화면을 따로 캡쳐.

---

## 렌즈 작성 규칙

1. **원문에 근거.** 비유·캐릭터로 각색하되 사실(권장사항·수치·조건)은 원문 그대로. 지어내지 않는다.
2. **렌즈마다 '읽는 각도'가 달라야 한다.** 소설은 서사로, 게임은 능력/약점으로, FAQ는 실무 질문으로, 비유는 일상으로. 같은 문장을 렌즈만 갈아 끼우면 의미 없다.
3. **셀프 퀴즈는 빼지 않는다.** 변형이 떠먹여주기로 끝나지 않게, 사용자가 답을 고르고 확인하는 단계를 둔다. 정답은 원문에서 검증 가능한 것으로.
4. **짧게.** 각 렌즈는 한눈에 들어오게. prose는 2~3문단, abilities·skills는 4~6개, FAQ·퀴즈는 3~6개.
5. 렌즈 개수는 4~7개. 문서 성격에 맞는 것만 골라 쓴다(코드 문서면 게임/FAQ, 개념 글이면 소설/비유가 잘 맞음).

## 설계 의도
- **트랜스폼으로 이해를 연다.** 한 형식으로 막히면 다른 형식이 뚫는다. 비개발자 설명·비유가 특히 진입장벽을 낮춘다.
- **단일 HTML · CDN 최소화.** clone→serve→screenshot 경로에서 실패 지점을 0에 가깝게.
