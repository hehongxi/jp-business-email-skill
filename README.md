# 日本ビジネスメール作成スキル (Japanese Business Email Skill)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

日本企業向けのビジネスメールをAIアシスタントで作成するためのスキルファイルです。

**日本ビジネスメール協会**の7段階構成（件名→宛名→挨拶→名乗り→本文→結び→署名）に準拠し、失礼のない自然なビジネスメールを効率的に作成できます。

## 特徴

- 🏢 **日本ビジネスメール協会の7段階構成に完全準拠**
- 📝 **9シーンのテンプレート**: 初回挨拶・依頼・お礼・質問・報告・謝罪・受領確認・日程調整・催促
- ✅ **18項目の送信前チェックリスト**
- 🔤 **プレーンテキスト出力**: 企業メールに最適な純粋テキスト形式
- ⚠️ **二重敬語・よくある間違いを自動検出**
- 🎯 **PREP法**: 結論先行で読みやすい本文構成
- 💬 **クッションフレーズ**: 依頼・お断り・催促時の適切な緩和表現

## 対応シーン

| シーン | 用途 |
|--------|------|
| 初回挨拶 | 新規取引先・引き継ぎの挨拶 |
| 依頼・お願い | 資料送付依頼・確認依頼 |
| お礼 | 打ち合わせ後・対応への感謝 |
| 質問・確認 | 仕様確認・期限確認 |
| 報告 | 進捗報告・結果報告 |
| 謝罪 | 不具合・納期遅延のお詫び |
| 受領確認 | 資料受領の返信 |
| 日程調整 | 打ち合わせ日程の調整 |
| 催促 | 進捗確認・リマインド |

## 使用方法

この `SKILL.md` は **Hermes Agent** などのAIアシスタントで直接読み込んで使用できます。

### Hermes Agent での使用

```bash
# スキルディレクトリに配置
cp SKILL.md ~/.hermes/skills/email/jp-business-email/

# 会話内で自動的に読み込まれます
```

### 他のAIアシスタントでの使用

このファイルはマークダウン形式のプロンプト/スキル定義です。お使いのAIアシスタントのシステムプロンプトやカスタムインストラクションとしてご利用ください。

## ファイル構成

```
jp-business-email-skill/
├── SKILL.md      # メインのスキル定義ファイル
├── README.md     # このファイル
└── LICENSE       # MIT License
```

## 参照元・参考文献

- [一般社団法人日本ビジネスメール協会](https://businessmail.or.jp/)
- [基本を習得！ビジネスメールの正しい書き方・文例 (cybozu.co.jp)](https://mailwise.cybozu.co.jp/column/109.html)
- [ビジネスメールの「基本の型」とは (business-mail.jp)](https://business-mail.jp/mail-writing/10587)
- [ビジネスメールの書き出し例文集 (blastmail.jp)](https://blastmail.jp/blog/mail/businessmail-openingsentence)
- [【例文】ビジネスメールの基本！ (mynavi-agent.jp)](https://mynavi-agent.jp/dainishinsotsu/canvas/2019/05/post-170.html)

## ライセンス

MIT License — 商用利用・改変・再配布自由です。詳細は [LICENSE](LICENSE) をご覧ください。

---

## English

A skill file for AI assistants to compose professional Japanese business emails.

Complying with the 7-part structure (Subject → Recipient → Greeting → Self-introduction → Body → Closing → Signature) established by the **Japan Business Email Association**.

### Features

- 9 scene-based templates
- 18-item pre-send checklist
- PREP method for clear structure
- Cushion phrases for polite requests/refusals
- Double-keigo error detection

### Quick Start

Place `SKILL.md` in your AI assistant's skill directory, or use it as a system prompt / custom instruction.
