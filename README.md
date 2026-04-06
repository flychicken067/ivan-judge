**English** | [中文](README.zh-CN.md)

# ivan-judge

Five-lens business judgment — run any opportunity through Munger, Sun Tzu, Thiel, Musk, and Aristotle simultaneously. The disagreements between the lenses tell you where the real risk lives.

**Philosophy:** No single framework is right. Run five at once. Where they disagree is where you need to pay attention.

## What You Get

For any business opportunity or strategic choice:

- **Munger inversion checklist** — reasons NOT to do it, before reasons to do it
- **Sun Tzu terrain map** — timing, positioning, advantage, team, execution system
- **Thiel contrarian test** — what important truth do you believe that most people disagree with?
- **Musk 5-step algorithm** — is the requirement itself real? What steps can be deleted?
- **Aristotle virtue filter** — what character does this decision require to execute well?
- **Divergence analysis** — where do the five lenses contradict each other? That's the risk.
- **Single verdict** — Do / Don't / Wait for condition X. No "it depends."

See [`examples/sample-judgment.md`](examples/sample-judgment.md) for a complete real output.

## The Five Lenses

| Lens | Source | Core Question |
|------|--------|--------------|
| 🔴 Inversion checklist | Munger, *Poor Charlie's Almanack* | What are the reasons NOT to do this? |
| 🟡 Terrain analysis | *The Art of War* | What's my timing / position / advantage? |
| 🔵 Contrarian test | Thiel, *Zero to One* | What do I know that most people disagree with? |
| 🟢 Five-step algorithm | Musk, *The Book of Elon* | Is the requirement itself real? |
| ⚫ Virtue filter | Aristotle + Confucius | What character does this require? |

## Quick Start

```bash
git clone https://github.com/flychicken067/ivan-judge.git ~/.claude/skills/ivan-judge
```

In Claude Code:
```
/ivan-judge

Opportunity: [paste your business decision or opportunity]
```

## Recommended Pipeline

```
ivan-concept → ivan-antifragile → ivan-judge
   概念手术        脆弱性测试         五镜头判断
```

Best used after ivan-concept (clarify the concept) and ivan-antifragile (stress test). ivan-judge is the final verdict layer.

## Difference from 女娲.skill

| | 女娲.skill (Munger) | ivan-judge |
|--|-------------------|-----------|
| What you get | Munger's likely response | Munger + 4 other lenses simultaneously |
| Output | Persona simulation | Multi-lens decision memo |
| Risk detection | Single framework | Divergence between frameworks |
| Verdict | No explicit verdict | Explicit Do/Don't/Wait + next action |

Part of the **ivan-\*** skill family. See also: [ivan-article](https://github.com/flychicken067/ivan-article), [ivan-enterprise](https://github.com/flychicken067/ivan-enterprise), [ivan-finance](https://github.com/flychicken067/ivan-finance), [ivan-concept](https://github.com/flychicken067/ivan-concept), [ivan-antifragile](https://github.com/flychicken067/ivan-antifragile)

## License

MIT
