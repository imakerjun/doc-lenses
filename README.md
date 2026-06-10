> [!IMPORTANT]
> 이 저장소는 [learning-templates](https://github.com/imakerjun/learning-templates) 모노레포로 이전되었습니다.
> 최신 버전: `learning-templates/doc-lenses/`

# 🔍 doc-lenses

문서 하나를 **여러 렌즈**로 변형해 공부하는 노션 스타일 단일 페이지.

이름의 어원에서 가설을 세우고, 해리포터 세계관·포켓몬 도감으로 옮겨 보고,
미니 게임으로 권장 패턴을 직접 골라 보고, 셀프 퀴즈로 확인한 뒤, 원문으로 검증한다.
같은 문서라도 형식을 바꾸면 읽기 전략이 통째로 달라진다.

> 인프런 AI 챌린지 실습용. 채팅으로 읽는 대신, 보고 싶은 UI로 문서·뉴스레터를 학습한다.

---

## 🤖 에이전트로 만들기 (권장 흐름)

디스코드 헤르메스 에이전트(또는 Claude Code)에게 이렇게 요청한다:

> **"이 페이지(URL)를 imakerjun/doc-lenses 템플릿으로 공부하기 좋게 만들어서, 배포하고 스크린샷 보여줘"**

에이전트는 [AGENT.md](AGENT.md)의 절차를 따른다:

```
1. git clone https://github.com/imakerjun/doc-lenses.git && cd doc-lenses
2. 대상 문서(URL/텍스트)를 읽는다
3. 여러 렌즈로 변형해 data/doc.json 생성 + 원문은 data/original.md로 저장
4. python3 -m http.server 8080          # 정적 서버
5. cloudflared tunnel --url http://localhost:8080   # 공유 URL
6. 스크린샷 캡쳐 → URL과 함께 전달
```

참여자는 **공유 URL로 직접 탭을 눌러보고**(퀴즈·미니게임 포함), 스크린샷으로 결과를 확인한다.

---

## 빠른 실행 (직접)

```bash
git clone https://github.com/imakerjun/doc-lenses.git
cd doc-lenses
./serve.sh            # = python3 -m http.server 8080
# 브라우저에서 http://localhost:8080
```

기본은 `data/sample.json`(Claude Fable 5 프롬프팅 가이드 데모)으로 렌더된다.
다른 문서로 보려면 `data/doc.json`을 만들면 그쪽을 먼저 읽는다.

---

## 렌즈 (kind)

| kind | 렌즈 | 비고 |
|---|---|---|
| `etym` | 이름의 어원 — 단어 하나에서 가설(가추)로 시작 | 첫 탭 권장 |
| `prose` | 한 줄 요약 · 세계관 비유(해리포터) · 비개발자 설명 | `sections`로 소제목 단락 |
| `game` | 게임 캐릭터 — 포켓몬 도감 스타일 + **미니 게임**(트레이너 시뮬레이터) | 게임 스크린 UI 자동 |
| `character` | 소설 주인공 — detail은 1페이지 단편 | |
| `faq` | 자주 묻는 질문 | |
| `quiz` | 셀프 퀴즈 (답 고르고 → 정답 확인) | 필수 권장 |
| `markdown` | **원문 읽기** — 마크다운 그대로 가독성 좋게 | `file` 참조(`data/original.md`) |

- 모든 렌즈는 **요약/자세히 두 벌**(`brief`/`detail`), 우상단 토글로 전환 (원문 탭은 모드 무관)
- `data/sample.json`이 곧 스펙. 자세한 계약은 [AGENT.md](AGENT.md)

---

## 설계 철학

1. **트랜스폼으로 이해를 연다** — 한 형식에서 막히면 다른 형식이 뚫는다.
2. **원문에 근거** — 비유로 각색하되 사실은 그대로. 마지막 탭에서 원문으로 검증한다.
3. **떠먹여주기 금지** — 셀프 퀴즈·미니게임으로 사용자가 머리를 쓰게 한다.

---

## 라이선스
자유롭게 fork·수정·재사용.
