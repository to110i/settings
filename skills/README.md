# skills

Claude Code / Codex などで使うエージェント用スキル（`SKILL.md` 形式）。

| スキル | 内容 |
| --- | --- |
| [paper-review](paper-review/SKILL.md) | 論文を調査し、CoSense 記法の日本語要約を作る |

## 使い方

スキルのディレクトリを、各ツールのスキル置き場にシンボリックリンクする。

```sh
# Claude Code
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/paper-review" ~/.claude/skills/paper-review

# Codex
mkdir -p ~/.codex/skills
ln -s "$PWD/skills/paper-review" ~/.codex/skills/paper-review
```

プロジェクト固有の調査目的（何を重視して読むか）は、各プロジェクトの AGENTS.md / CLAUDE.md から参照する資料に書く。スキルはそれを「調査目的」として読み込む。
