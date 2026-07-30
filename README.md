# eis-circuit-diagnosis

Physics-first **EIS equivalent-circuit diagnosis** skill for AI agents (Grok / Codex / Claude, etc.).

## What it does

1. Asks required scientific questions first (material, cell, electrolyte, bias, spectrum)
2. Clarifies vague answers before judging
3. Maps Nyquist/Bode features → physical processes
4. Recommends circuit **elements** and **topology** (where to place them)
5. Only then suggests numerical fitting workflow

**Not** a pure χ² fitter — use `impedance.py` / ZView / `eisfit` after the model is fixed.

## Install

Copy this folder into your agent skills directory, e.g.:

```text
~/.grok/skills/eis-circuit-diagnosis/
~/.codex/skills/eis-circuit-diagnosis/
~/.agents/skills/eis-circuit-diagnosis/
```

Or:

```powershell
git clone https://github.com/Bocchi-Labs/eis-circuit-diagnosis.git
Copy-Item -Recurse .\eis-circuit-diagnosis "$env:USERPROFILE\.grok\skills\eis-circuit-diagnosis"
```

## Layout

```text
eis-circuit-diagnosis/
  SKILL.md
  references/
    question-protocol.md
    process-element-map.md
    topology-rules.md
```

## Triggers

`/eis-circuit`, `/eis-diagnosis`, or natural language about equivalent circuit selection, Nyquist interpretation, CPE/Warburg placement, 等效电路, 选电路, etc.

## License

MIT
