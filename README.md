# mimic — a Claude Code / agent skill for MediaPipe Unity interactions

**mimic** is a portable [agent skill](https://docs.claude.com/en/docs/claude-code/skills) that
teaches a coding agent (Claude Code or any other) how to turn the
[**MediaPipe Unity Plugin**](https://github.com/homuler/MediaPipeUnityPlugin) sample project into a
custom, real-time, webcam-driven interactive experience — body pose, hands, gestures, face, object,
or segmentation tracking — for entertainment, advertising, art, fitness, installations, or games.

Drop it into a clean MediaPipe Unity project and a designer can just say *"make a mascot that copies
the player"* or *"count my jumping jacks"*; the agent runs a short intake, picks the right sample
scene, and hooks in a small interaction component using the project's safe threading pattern.

## What's inside

```
.claude/skills/mimic/SKILL.md
```

A single, self-contained markdown skill. It covers:

- a designer intake (tracking type · 2D or 3D · purpose · output);
- a scene-picker table mapping each tracking type to its sample scene, runner, and result type;
- the safe integration pattern (the LIVE_STREAM callback runs off the main thread — snapshot in the
  callback, apply in `Update()`), plus the Unity asmdef gotcha to avoid;
- a landmark reference (pose/hand/face indices, coordinate conventions) with angle/direction recipes;
- 2D vs 3D mapping notes and scene/build essentials.

## Requirements

- The [MediaPipe Unity Plugin](https://github.com/homuler/MediaPipeUnityPlugin) (this skill targets
  its sample scenes).
- Unity **2022.3 or newer** (verified on Unity 6 / 6000.3.x).
- A coding agent that supports skills (e.g. [Claude Code](https://claude.com/claude-code)) — or any
  agent/human that can read the markdown.

## Install

From the root of your MediaPipe Unity project, copy the skill folder in:

**macOS / Linux**
```bash
mkdir -p .claude/skills
cp -r /path/to/mimic-mediapipe-unity/.claude/skills/mimic .claude/skills/mimic
```

**Windows (PowerShell)**
```powershell
New-Item -ItemType Directory -Force .claude\skills | Out-Null
Copy-Item -Recurse path\to\mimic-mediapipe-unity\.claude\skills\mimic .claude\skills\mimic
```

Or just download `SKILL.md` and place it at `.claude/skills/mimic/SKILL.md` in your project.

## Use

- **In Claude Code:** invoke `/mimic` (you may need to start a new session so the skill registers),
  then describe the interaction you want.
- **Any other agent:** point it at `.claude/skills/mimic/SKILL.md` and ask it to build an interaction.

## License

MIT — see [LICENSE](LICENSE).
