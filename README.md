# my-claude-skills

個人用の Claude Code プラグイン（ローカルマーケットプレイス）。
Claude Code（CLI）にインストールすると、同じ `~/.claude` を参照するデスクトップアプリからも使える。

## 構成

```
.claude-plugin/
  marketplace.json   # マーケットプレイス定義（name: nosaka-personal）
  plugin.json        # プラグイン定義（name: my-claude-skills）
skills/
  <skill-name>/SKILL.md
```

スキルは `my-claude-skills:<skill-name>` として呼び出される。

## セットアップ

```bash
claude plugin marketplace add ~/my-claude-skills
claude plugin install my-claude-skills@nosaka-personal
```

## スキルの追加・更新

1. `skills/<skill-name>/SKILL.md` を作る
2. `.claude-plugin/plugin.json` と `marketplace.json` の `version` を上げる
3. `claude plugin marketplace update nosaka-personal && claude plugin update my-claude-skills@nosaka-personal`
4. Claude Code / デスクトップアプリのセッションを開き直す

一時的に試すだけなら `claude --plugin-dir ~/my-claude-skills`。
