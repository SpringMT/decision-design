# decision-design

「何を決めるか」ではなく、**「決め方を決める」** ためのスキル。

議論が進まないとき、多くの場合は選択肢ではなく決め方（誰が・何を基準に・いつまでに・どの方式で決めるか）が合意されていない。
このスキルは Claude が会話や議論ログから停滞を検知し、議論のレイヤーを一段上げることを短く提案する。

> A Claude skill for deciding *how to decide*. When a discussion stalls, the cause is usually not the options themselves but an unspoken disagreement about who decides, by which criteria, by when, and by what method. This skill detects stalled discussions in a conversation or a pasted thread and nudges the participants to agree on the decision process first.

## できること（v0.1）

- 停滞の検知: 同じ論点の往復、推奨の繰り返しの保留、評価軸のすれ違い、決定者や期限の不在など
- 決め方を決めることの提案: 決定者・判断基準・期限・決定方式・可逆性のうち、欠けているものを問う
- 決定方式のカタログ: 一任、同意、合意、データで決める、小さく試す など（`skills/decision-design/references/methods.md`）

## インストール

### Claude Code（plugin marketplace）

```
/plugin marketplace add SpringMT/decision-design
/plugin install decision-design@decision-design
```

### 手動

```sh
git clone https://github.com/SpringMT/decision-design.git
cp -r decision-design/skills/decision-design ~/.claude/skills/
```

## 構成

```
.claude-plugin/
  marketplace.json   # marketplace 定義
  plugin.json        # plugin 定義
skills/
  decision-design/
    SKILL.md         # 検知と促し
    references/
      methods.md     # 決定方式のカタログ
```

## License

MIT
