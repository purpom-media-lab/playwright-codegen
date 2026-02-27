# playwright-codegen

Playwright のテストコードを生成する Claude Code プラグイン。

## インストール

```bash
# ローカルテスト
claude --plugin-dir ./plugins/playwright-codegen

# プロジェクトスコープでインストール
claude plugin install playwright-codegen --scope project
```

## 使い方

```bash
# E2E テストの生成
/playwright-codegen:codegen ログインフローのE2Eテスト

# API テストの生成
/playwright-codegen:codegen API /api/users の CRUD テスト

# 特定 URL のスモークテスト
/playwright-codegen:codegen https://example.com のスモークテスト

# 認証付きテストのセットアップ
/playwright-codegen:codegen 認証付きテストのセットアップ
```

## 対応パターン

| パターン           | 説明                                  |
| ------------------ | ------------------------------------- |
| E2E テスト（基本） | `test.describe` + Arrange/Act/Assert  |
| 認証付きテスト     | `storageState` + セットアップファイル |
| API テスト         | `request` fixture で REST API テスト  |
| Page Object Model  | ページクラス + フィクスチャ           |
| API モック         | `page.route` でインターセプト         |
| フォーム入力       | 各種入力要素の操作パターン            |
| ダイアログ処理     | `page.on('dialog')` パターン          |
| iframe 操作        | `frameLocator` パターン               |
| カスタム Fixture   | `test.extend` でフィクスチャ拡張      |
| ネットワーク待機   | `waitForResponse` / リクエスト監視    |

## ロケーター選択の優先順位

1. `getByRole` - アクセシビリティロール（最推奨）
2. `getByLabel` - フォーム要素のラベル
3. `getByPlaceholder` - プレースホルダー
4. `getByText` - 表示テキスト
5. `getByAltText` - 画像の alt
6. `getByTitle` - title 属性
7. `getByTestId` - data-testid
8. `page.locator(css)` - CSS セレクター（最終手段）

## プラグイン構成

```
plugins/playwright-codegen/
├── .claude-plugin/
│   └── plugin.json        # プラグインマニフェスト
├── skills/
│   └── codegen/
│       └── SKILL.md        # コード生成スキル定義
└── README.md
```
