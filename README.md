# UX Design Principles Skill

> 토스급 사용성 · 애플 HIG 철학 · UX 심리학을 하나로 묶은 실무 UX 가이드 스킬.
> A practical UX playbook fusing Toss-grade usability, Apple HIG philosophy, and
> behavioral-design laws — packaged so any AI agent can read it and apply it immediately.

**"유저를 고민하게 만들지 않는다 (Don't Make Users Think)"**
**"디자인은 어떻게 생겼는지가 아니라, 어떻게 작동하는가 (Design Is How It Works)"**

---

## 🤖 For AI agents

**Read [`AGENTS.md`](./AGENTS.md) first.** It tells your agent how to load and apply
the skill. The skill itself lives in [`skill/SKILL.md`](./skill/SKILL.md) — load it in
full, then run one of the modes (review / checklist / writing / accessibility / handoff /
flow / psychology). No API key, dependency, or build step required.

## 👤 For humans

This repo is one self-contained skill file plus docs. Use it three ways:

| 사용 방식 | 방법 |
|----------|------|
| **Claude Code 스킬로 설치** | 아래 Install 참고 — 트리거 문구에 자동 활성화 |
| **다른 AI 에이전트 (Cursor 등)** | 에이전트에게 `AGENTS.md` → `skill/SKILL.md` 읽으라고 지시 |
| **사람이 직접 참고** | `skill/SKILL.md`를 문서로 읽기 |

## What's inside (`skill/SKILL.md`)

6개 파트, 9가지 핵심 원칙 + 심리학 7대 원리 + 접근성 + 핸드오프.

- **Part A — 인지 부하 최소화 (Toss):** 1화면 1메시지+힉스 법칙 · 점진적 정보 제공 ·
  UX 라이팅 · 대기시간/스켈레톤 UI
- **Part B — 직관적 자연스러움 (Apple HIG):** 명확성+게슈탈트 · 콘텐츠 순응 ·
  깊이감(Z축) · 직접조작+피츠 법칙 · 유저 통제권
- **Part C — UX 심리학:** 본 레스토프 · 피크엔드 · 사회적 증거 · 성취감 피드백
- **Part D — 접근성 & 반응형:** WCAG 대비비 · 터치타겟 · 키보드 · 스크린리더 · 브레이크포인트
- **Part E — 디자인-개발 협업:** 핸드오프 체크리스트 · 상태 디자인 · 디자인 토큰 1:1 매핑
- **Part F — 적용 도구:** UX 리뷰 매트릭스(/120) · 플로우 병목 진단 · 빠른 체크리스트

모든 원칙은 **Before → After 예시 + ASCII 와이어프레임 + 판단 임계값**으로 제시됩니다.

## Install as a Claude Code skill

```bash
git clone https://github.com/baessu/ux-design-principles.git
mkdir -p ~/.claude/skills/ux-design-principles
cp ux-design-principles/skill/SKILL.md ~/.claude/skills/ux-design-principles/SKILL.md
```

설치 후 "UX 리뷰", "사용성", "접근성 감사", "핸드오프" 등 문구에 자동 활성화되며,
직접 호출도 가능합니다:

```
/ux-design-principles --review --flow=onboarding
/ux-design-principles --accessibility
/ux-design-principles --checklist
```

## License

[MIT](./LICENSE) — 자유롭게 사용·수정·재배포 가능.
