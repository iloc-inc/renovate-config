# Renovate Config - Claude AI 開発ガイド

全ilocプロジェクトの統一依存関係更新管理システムのAI支援開発ルールとベストプラクティス

## 🎯 プロジェクト概要

共有Renovate設定リポジトリ - 全プロジェクトの依存関係更新ポリシーを一元管理

## 🤖 Claude AI設定（全プロジェクト共通）

### 日本語使用ルール

**基本方針**: 全て日本語で記述（技術用語は英語のまま使用可）

#### 📝 ドキュメント
- **コードコメント**: 日本語で記述（JSON設定の説明等）
- **README**: 日本語で記述（使い方・例・ベストプラクティス等）

#### 💬 コミュニケーション
- **説明・解説**: 日本語で記述（設定説明・エラー解説・調査結果等）
- **コミットメッセージ**: 日本語で記述（例: `feat: GitHub Actions の更新をリポごとに1本の PR にまとめる`）
  - Conventional Commitsのプレフィックスは英語: `feat:`, `fix:`, `docs:` 等
- **PR（Pull Request）**: 日本語で記述（タイトル・説明・要約等）

#### 🔤 技術用語
英語のまま使用OK: Renovate, JSON, Go, Terraform, Hugo, AWS SDK 等

### Git/PR作成ルール

**基本方針**: mainブランチへの直接プッシュは禁止、必ずPR作成まで

#### 📌 必須フロー
1. **ブランチ作成**: 作業内容を示すブランチ名（例: `feat/xxx`, `fix/xxx`, `docs/xxx`）
2. **設定変更**: JSON設定ファイルを編集
3. **PR作成前チェック**: 以下を実行して、正常動作を確認
   - JSON構文チェック（`jq . <ファイル名>`）
   - Renovate設定バリデーション（可能なら）
   - テストプロジェクトでの動作確認
4. **コミット**: 変更をステージング・コミット
5. **プッシュ**: リモートブランチにプッシュ（`-u` オプション使用）
6. **PR作成**: `gh pr create` でPull Requestを作成
7. **レビュー待機**: ユーザーがレビュー・マージ

#### ❌ 禁止事項
- **mainブランチへの直接プッシュ**: 例外なく禁止
- **レビュー無しマージ**: AIが勝手にマージしない
- **JSON構文チェックのスキップ**: 必ずバリデーション実行

#### ✅ PR作成時のポイント
- **タイトル**: 日本語で簡潔に（例: 「Terraform providers の更新を3日寝かせる」）
- **本文**: 変更概要、影響範囲、設定の意図を日本語で記載
- **ラベル/Assignee**: 必要に応じて設定（ユーザーの指示があれば）

#### 🔧 例外ケース
以下の場合のみ、ユーザーに確認してから直接プッシュ可能：
- 緊急のセキュリティ修正
- ドキュメントの軽微な修正（typo等）

**重要**: 迷った場合は常にPR作成を選択すること

## 🏗️ アーキテクチャ

### 設定ファイル構成

```
renovate-config/
├── default.json           # 全プロジェクト共通設定
├── go.json               # Go専用設定
├── hugo.json             # Hugo専用設定
├── terraform.json        # Terraform専用設定
└── README.md             # 使用方法ドキュメント
```

### 設計原則

- **DRY原則**: 共通設定をdefault.jsonに集約、技術固有設定を分離
- **一元管理**: 全プロジェクトで統一されたポリシー適用
- **まとめて月1回**: Asia/Tokyo で毎月1日にまとめて PR を作る（脆弱性のみ即時）
- **安全性**: 自動マージは使わず、すべて手動でレビュー・マージする

## 💻 Renovate設定開発ルール

### JSON設定規約

#### ファイル構造
```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "description": "設定の目的を日本語で記載",
  "extends": ["継承する設定"],
  "packageRules": [
    {
      "description": "ルールの説明を日本語で記載",
      "matchManagers": ["対象マネージャー"],
      "groupName": "PR をまとめる単位"
    }
  ]
}
```

#### コメント規約
- JSONはコメント不可のため、`description`フィールドに日本語で説明を記載
- 各ルールには必ず`description`を付与
- 複雑なロジックはREADME.mdで詳述

#### バリデーション
```bash
# JSON構文チェック
jq . default.json

# Renovate設定検証（renovate-config-validator）
npx --yes --package renovate renovate-config-validator default.json
```

### 自動化戦略

#### マージ方針: すべて手動
- `default.json` が `"automerge": false`。上書きして `true` にしているプリセットは無い
- `infra` / `security-infra` は main へのマージで `terraform apply` が走るため、Terraform 関連は今後も自動マージしない

#### サプライチェーン対策（`default.json`）
- **`minimumReleaseAge`**: 既定は `3 days`。GitHub Actions と Go（`gomod`）は `7 days`
  - 例外: 自社の `go-common` は `null`（待たない。`go.json`）
  - Docker の digest だけの更新はリリース日時が取れないため `minimumReleaseAgeBehaviour: timestamp-optional`
- **digest 固定**: `pinDigests: true` と `helpers:pinGitHubActionDigestsToSemver`
  - `github-releases` 由来（`.terraform-version`、tflint ruleset 等）は digest 解決に失敗して更新が捨てられるため `pinDigests: false`

#### PR のまとめ方
- GitHub Actions はリポごとに1本（`groupName: "GitHub Actions"`）
- HashiCorp のアクション（`hashicorp/**`）は別の1本（`groupName: "HashiCorp Actions"`）。マージしないで止める運用のため混ぜない

### スケジューリング戦略

#### タイムゾーン設定
- **タイムゾーン**: `Asia/Tokyo`
- **実行時間**: 毎月1日 3時前（`before 3am on the first day of the month`）
- **意図**: 更新 PR を月1回にまとめ、レビューと CI の回数を抑える

```json
{
  "timezone": "Asia/Tokyo",
  "schedule": ["before 3am on the first day of the month"]
}
```

#### 例外
- **脆弱性アラート**: `vulnerabilityAlerts` は `schedule: ["at any time"]`・`minimumReleaseAge: null` で即時に PR を作り、`security` ラベルを付ける

## 🔧 技術固有設定

### Go設定（go.json）

#### 対象ファイル
- `.go-version`: Go本体バージョン
- `go.mod`: `go` / `toolchain` ディレクティブと Go依存関係
- `go.work`: `toolchain` ディレクティブ
- `docker-compose.yml` / `docker-compose.yaml`: golangci-lint のイメージタグ
- `.github/workflows/`: golangci-lint の `version` 入力

#### 特徴
- すべて手動マージ（自動マージは無い）
- PR は「go version」「Go dependencies」「golangci-lint dependencies」にまとめる
  - 「go version」: `.go-version`・`go.mod`/`go.work` の Go 本体と、Dockerfile の `golang` イメージ。Go 本体とイメージは常に一緒に上げる。タグ更新があるときは、古いタグの digest 更新は同じブランチ内で捨てられる（`Ignoring upgrade collision`）
  - 「Go dependencies」: `go-common` を含む gomod の依存すべて。別の PR にすると go.mod/go.sum が必ず衝突する（#45）
- `postUpdateOptions: ["gomodTidy"]` で更新後に `go mod tidy` を実行
- 自社の `go-common` は寝かせない（`minimumReleaseAge: null`）。同じ PR の他の依存が寝かせ中でも go-common は入る
- PR のプレフィックスは `config:recommended` の既定で、gomod の依存（depType `require`）は `fix(deps):`、Go 本体・イメージは `chore(deps):`

### Hugo設定（hugo.json）

#### 対象環境
- GitHub Actions: `.github/workflows/` の `hugo-version`（actions-hugo の入力）
- Hugo themes: `themes/**` の git submodules

#### 特徴
- すべて手動マージ（`automerge: false`）
- Hugo CLI は RC/β を除外し（`ignoreUnstable`）、minor と patch を別 PR にする
- themes はまとめて1本の PR

### Terraform設定（terraform.json）

#### 対象リソース
- Terraform providers（`terraform-provider`）・modules（`terraform-module`）
- `required_version`（Terraform 本体の制約）
- `.terraform-version`（tfenv）
- GitHub Actions の `tflint_version`
- `.tflint.hcl` の ruleset プラグイン

#### 特徴
- すべて手動マージ（main へのマージが本番 apply を意味するため）
- providers・modules・core version・toolchain・tflint plugins ごとに PR をまとめる
- providers と tflint plugins は `minimumReleaseAge: 3 days`

## 🔒 セキュリティベストプラクティス

### 脆弱性対応
- **最優先**: セキュリティアップデートはスケジュールを待たない
- **アラート連携**: GitHub Security Alertsと連携
- **迅速対応**: 検出後即座にPR作成（`security` ラベル）。マージは手動

### 権限管理
- **最小権限**: Renovate Botに必要最小限の権限のみ付与
- **シークレット管理**: GitHub Secretsで認証情報管理
- **監査ログ**: 全更新履歴をGitコミットログで追跡

### テスト要件
- **CI/CD統合**: 全PRで自動テスト実行
- **ロールバック**: 問題発生時の即座のロールバック体制

## 🚀 運用ワークフロー

### 設定変更フロー

#### 1. ローカルでの変更
```bash
# JSON構文チェック
jq . default.json

# 設定バリデーション
npx --yes --package renovate renovate-config-validator default.json
```

#### 2. テストプロジェクトでの検証
- テスト用リポジトリで設定を適用
- Renovate Botの動作確認
- PR作成の動作確認

#### 3. 本番適用
- PR作成 → レビュー → マージ
- 全プロジェクトに自動反映

### トラブルシューティング

#### PR未作成
- **原因**: スケジュール設定、権限不足、Renovate Bot無効化
- **確認**: Renovate Dashboardログ、リポジトリ設定、Bot権限

#### CI失敗
- **原因**: テスト失敗、依存関係競合、CI/CD障害
- **確認**: CI/CDログ、依存関係ツリー

#### 設定未適用
- **原因**: JSON構文エラー、継承パス誤り、設定競合
- **確認**: JSON構文、`extends`パス、packageRules優先順位

### モニタリング

#### 定期確認項目
- Renovate Dashboard（PRステータス）
- セキュリティアラート対応時間
- 未マージPRの滞留状況

## 📚 参考ドキュメント

プロジェクト全体の設計・アーキテクチャは [`company-ai-strategy/`](../company-ai-strategy/) を参照：

- [`projects/renovate.md`](../company-ai-strategy/projects/renovate.md): 依存関係管理システム全体像

---

**🤖 AI システム専用**: この設定により、統一された依存関係更新管理を維持しながら効率的な開発が可能になります。
