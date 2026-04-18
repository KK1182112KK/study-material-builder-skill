# study-material-builder-skill

Codex 用の `study-material-builder` スキル配布 repo です。

このスキルは、論文 PDF、講義 PDF、PPT スライド、スクリーンショット、貼り付けノートなどから、Obsidian 向けの Reader ノートと Study Guide ノートを組み立てるためのものです。

## Contents

- `study-material-builder/SKILL.md`
- `study-material-builder/references/`
- `study-material-builder/agents/openai.yaml`

## Install

Codex の skill installer から GitHub repo を指定して入れる場合:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo KK1182112KK/study-material-builder-skill \
  --path study-material-builder
```

または、この repo の `study-material-builder/` ディレクトリをそのまま `~/.codex/skills/` 配下へコピーしてください。

インストール後は Codex を再起動すると認識されます。

## Trigger Examples

- "Deep read this paper PDF and build an Obsidian Reader with the pages embedded plus a full Study Guide."
- "Turn these lecture slides into a page-by-page Reader and a highly readable Study Guide."
- "Build linked Obsidian notes from this paper so I can read the original PDF on one side and explanations on the other."

## License

MIT
