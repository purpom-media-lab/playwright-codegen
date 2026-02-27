---
name: playwright-codegen
description: Playwright のテストコードを生成するスキル。E2Eテスト、APIテスト、認証、モック、Page Object Model などのパターンに対応。
argument-hint: <テスト対象の説明 または URL>
allowed-tools: [Read, Write, Edit, Glob, Grep, Bash(npx *), Bash(cd *), Bash(ls *), Bash(cat *), Bash(mkdir *), Bash(git *)]
---

# Playwright テストコード生成スキル

ユーザーの要望に基づいて、Playwright のテストコードを生成する。

## 使い方

```
/playwright-codegen ログインフローのE2Eテスト
/playwright-codegen https://example.com のスモークテスト
/playwright-codegen API /api/users の CRUD テスト
/playwright-codegen 認証付きテストのセットアップ
```

## 全体フロー

```
1. 要件の確認（テスト対象・テスト種別の特定）
2. プロジェクト構成の確認（既存の playwright.config.ts 等）
3. コード生成（テスト種別に応じたパターン適用）
4. ユーザーに提示・調整
```

---

## Step 1. 要件の確認

`$ARGUMENTS` からテスト対象を特定する。以下を明確にする:

- **テスト対象**: URL、画面、API エンドポイント
- **テスト種別**: E2E / API / Visual / Authentication
- **テスト環境**: ローカル / staging / production
- **認証**: 必要か、どの方式か（フォームログイン / API / Cookie）

不明な場合はユーザーに確認する。

---

## Step 2. プロジェクト構成の確認

既存プロジェクトがあるか確認:

```
Glob: **/playwright.config.{ts,js}
Glob: **/tests/**/*.spec.{ts,js}
Glob: **/e2e/**/*.spec.{ts,js}
```

既存の設定・パターンがあれば、それに合わせてコードを生成する。

---

## Step 3. コード生成

### テスト種別に応じたパターンを適用する。

---

### パターン A: E2E テスト（基本）

```typescript
import { test, expect } from '@playwright/test';

test.describe('機能名', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/対象ページ');
  });

  test('正常系: ○○できること', async ({ page }) => {
    // Arrange: 前提条件のセットアップ

    // Act: ユーザー操作
    await page.getByRole('button', { name: '送信' }).click();

    // Assert: 期待結果の検証
    await expect(page.getByText('成功')).toBeVisible();
  });

  test('異常系: ○○の場合エラーが表示されること', async ({ page }) => {
    // ...
  });
});
```

---

### パターン B: 認証付きテスト

#### セットアップファイル（auth.setup.ts）

```typescript
import { test as setup, expect } from '@playwright/test';
import path from 'path';

const authFile = path.join(__dirname, '../playwright/.auth/user.json');

setup('authenticate', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('メールアドレス').fill('test@example.com');
  await page.getByLabel('パスワード').fill('password123');
  await page.getByRole('button', { name: 'ログイン' }).click();

  // ログイン後のページ遷移を待つ
  await page.waitForURL('/dashboard');

  // 認証状態を保存
  await page.context().storageState({ path: authFile });
});
```

#### playwright.config.ts への追加

```typescript
projects: [
  { name: 'setup', testMatch: /.*\.setup\.ts/ },
  {
    name: 'chromium',
    use: {
      ...devices['Desktop Chrome'],
      storageState: 'playwright/.auth/user.json',
    },
    dependencies: ['setup'],
  },
],
```

#### 複数ロールの認証

```typescript
// admin と user で別々の storageState を保存
const adminFile = 'playwright/.auth/admin.json';
const userFile = 'playwright/.auth/user.json';

// テストでロールを指定
test.describe('管理者テスト', () => {
  test.use({ storageState: 'playwright/.auth/admin.json' });
  test('管理画面にアクセスできる', async ({ page }) => { /* ... */ });
});

test.describe('一般ユーザーテスト', () => {
  test.use({ storageState: 'playwright/.auth/user.json' });
  test('ダッシュボードが表示される', async ({ page }) => { /* ... */ });
});
```

#### 未認証テスト

```typescript
test.use({ storageState: { cookies: [], origins: [] } });
test('未ログインでログイン画面にリダイレクトされる', async ({ page }) => {
  await page.goto('/dashboard');
  await expect(page).toHaveURL(/\/login/);
});
```

---

### パターン C: API テスト

```typescript
import { test, expect } from '@playwright/test';

test.describe('API: /api/users', () => {
  test('GET: ユーザー一覧を取得できる', async ({ request }) => {
    const response = await request.get('/api/users');
    expect(response.ok()).toBeTruthy();
    expect(response.status()).toBe(200);

    const body = await response.json();
    expect(body).toEqual(
      expect.arrayContaining([
        expect.objectContaining({
          id: expect.any(Number),
          name: expect.any(String),
        }),
      ])
    );
  });

  test('POST: ユーザーを作成できる', async ({ request }) => {
    const response = await request.post('/api/users', {
      data: {
        name: 'テストユーザー',
        email: 'test@example.com',
      },
    });
    expect(response.ok()).toBeTruthy();
    expect(response.status()).toBe(201);

    const created = await response.json();
    expect(created.name).toBe('テストユーザー');
  });

  test('DELETE: ユーザーを削除できる', async ({ request }) => {
    // 事前にユーザーを作成
    const createRes = await request.post('/api/users', {
      data: { name: 'Temp', email: 'temp@example.com' },
    });
    const { id } = await createRes.json();

    const response = await request.delete(`/api/users/${id}`);
    expect(response.ok()).toBeTruthy();
  });
});
```

---

### パターン D: Page Object Model

#### ページオブジェクトクラス

```typescript
// pages/login.page.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel('メールアドレス');
    this.passwordInput = page.getByLabel('パスワード');
    this.submitButton = page.getByRole('button', { name: 'ログイン' });
    this.errorMessage = page.getByRole('alert');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }

  async expectError(message: string) {
    await expect(this.errorMessage).toContainText(message);
  }
}
```

#### POM を使ったテスト

```typescript
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/login.page';

test.describe('ログイン', () => {
  let loginPage: LoginPage;

  test.beforeEach(async ({ page }) => {
    loginPage = new LoginPage(page);
    await loginPage.goto();
  });

  test('正しい認証情報でログインできる', async ({ page }) => {
    await loginPage.login('user@example.com', 'password');
    await expect(page).toHaveURL('/dashboard');
  });

  test('間違ったパスワードでエラーが表示される', async () => {
    await loginPage.login('user@example.com', 'wrong');
    await loginPage.expectError('認証に失敗しました');
  });
});
```

---

### パターン E: API モック

```typescript
import { test, expect } from '@playwright/test';

test('APIレスポンスをモックしてUIを検証する', async ({ page }) => {
  // APIリクエストをインターセプト
  await page.route('**/api/users', async (route) => {
    await route.fulfill({
      status: 200,
      contentType: 'application/json',
      json: [
        { id: 1, name: 'ユーザーA' },
        { id: 2, name: 'ユーザーB' },
      ],
    });
  });

  await page.goto('/users');
  await expect(page.getByText('ユーザーA')).toBeVisible();
  await expect(page.getByText('ユーザーB')).toBeVisible();
});

test('APIレスポンスを修正してテストする', async ({ page }) => {
  await page.route('**/api/users', async (route) => {
    const response = await route.fetch();
    const json = await response.json();
    json.push({ id: 999, name: 'テスト追加ユーザー' });
    await route.fulfill({ response, json });
  });

  await page.goto('/users');
  await expect(page.getByText('テスト追加ユーザー')).toBeVisible();
});

test('APIエラーをシミュレートする', async ({ page }) => {
  await page.route('**/api/users', (route) =>
    route.fulfill({ status: 500, body: 'Internal Server Error' })
  );

  await page.goto('/users');
  await expect(page.getByText('エラーが発生しました')).toBeVisible();
});

test('画像リクエストをブロックしてパフォーマンステスト', async ({ page }) => {
  await page.route('**/*.{png,jpg,jpeg,gif}', (route) => route.abort());
  await page.goto('/');
});
```

---

### パターン F: フォーム入力テスト

```typescript
import { test, expect } from '@playwright/test';

test.describe('ユーザー登録フォーム', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/register');
  });

  test('全項目を入力して送信できる', async ({ page }) => {
    // テキスト入力
    await page.getByLabel('名前').fill('山田太郎');
    await page.getByLabel('メールアドレス').fill('yamada@example.com');
    await page.getByLabel('パスワード').fill('SecurePass123!');

    // セレクトボックス
    await page.getByLabel('都道府県').selectOption('東京都');

    // ラジオボタン
    await page.getByLabel('男性').check();

    // チェックボックス
    await page.getByLabel('利用規約に同意する').check();

    // ファイルアップロード
    await page.getByLabel('プロフィール画像').setInputFiles('test-files/avatar.png');

    // 送信
    await page.getByRole('button', { name: '登録' }).click();

    // 成功の確認
    await expect(page).toHaveURL('/welcome');
    await expect(page.getByText('登録が完了しました')).toBeVisible();
  });

  test('必須項目が未入力の場合バリデーションエラーが表示される', async ({ page }) => {
    await page.getByRole('button', { name: '登録' }).click();

    await expect(page.getByText('名前は必須です')).toBeVisible();
    await expect(page.getByText('メールアドレスは必須です')).toBeVisible();
  });
});
```

---

### パターン G: ダイアログ処理

```typescript
import { test, expect } from '@playwright/test';

test('確認ダイアログを承認する', async ({ page }) => {
  page.on('dialog', (dialog) => dialog.accept());

  await page.goto('/settings');
  await page.getByRole('button', { name: 'アカウント削除' }).click();
  await expect(page.getByText('削除されました')).toBeVisible();
});

test('確認ダイアログをキャンセルする', async ({ page }) => {
  page.on('dialog', (dialog) => dialog.dismiss());

  await page.goto('/settings');
  await page.getByRole('button', { name: 'アカウント削除' }).click();
  // 削除されていないことを確認
  await expect(page.getByRole('button', { name: 'アカウント削除' })).toBeVisible();
});

test('プロンプトダイアログに入力する', async ({ page }) => {
  page.on('dialog', (dialog) => dialog.accept('新しい名前'));

  await page.getByRole('button', { name: '名前変更' }).click();
  await expect(page.getByText('新しい名前')).toBeVisible();
});
```

---

### パターン H: iframe 操作

```typescript
import { test, expect } from '@playwright/test';

test('iframe 内の要素を操作する', async ({ page }) => {
  await page.goto('/embedded');

  // frameLocator で iframe 内の要素にアクセス
  const frame = page.frameLocator('#payment-iframe');
  await frame.getByLabel('カード番号').fill('4242424242424242');
  await frame.getByLabel('有効期限').fill('12/30');
  await frame.getByLabel('CVC').fill('123');
  await frame.getByRole('button', { name: '支払う' }).click();

  // 親ページ側で結果を確認
  await expect(page.getByText('支払いが完了しました')).toBeVisible();
});
```

---

### パターン I: カスタム Fixture

```typescript
// fixtures.ts
import { test as base, type Page } from '@playwright/test';
import { LoginPage } from './pages/login.page';
import { DashboardPage } from './pages/dashboard.page';

type MyFixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
  authenticatedPage: Page;
};

export const test = base.extend<MyFixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },

  dashboardPage: async ({ page }, use) => {
    await use(new DashboardPage(page));
  },

  authenticatedPage: async ({ browser }, use) => {
    const context = await browser.newContext({
      storageState: 'playwright/.auth/user.json',
    });
    const page = await context.newPage();
    await use(page);
    await context.close();
  },
});

export { expect } from '@playwright/test';
```

---

### パターン J: ネットワーク待機

```typescript
import { test, expect } from '@playwright/test';

test('APIレスポンスを待ってから検証する', async ({ page }) => {
  await page.goto('/search');

  // APIレスポンスを待つ
  const responsePromise = page.waitForResponse('**/api/search*');
  await page.getByPlaceholder('検索').fill('Playwright');
  await page.getByRole('button', { name: '検索' }).click();
  const response = await responsePromise;

  expect(response.status()).toBe(200);
  await expect(page.getByTestId('search-results')).not.toBeEmpty();
});

test('ネットワークリクエストを監視する', async ({ page }) => {
  const requests: string[] = [];
  page.on('request', (req) => requests.push(req.url()));

  await page.goto('/');
  await page.getByRole('button', { name: '読み込み' }).click();

  // 特定のAPIが呼ばれたことを確認
  expect(requests.some((url) => url.includes('/api/data'))).toBeTruthy();
});
```

---

## playwright.config.ts テンプレート

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  timeout: 30_000,

  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },

  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
      dependencies: ['setup'],
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
      dependencies: ['setup'],
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
      dependencies: ['setup'],
    },
    {
      name: 'mobile-chrome',
      use: { ...devices['Pixel 5'] },
      dependencies: ['setup'],
    },
  ],

  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

---

## ロケーター選択の優先順位（ベストプラクティス）

以下の順で優先的に使用する:

1. **`getByRole`** — アクセシビリティロールで特定（最も推奨）
2. **`getByLabel`** — フォーム要素をラベルで特定
3. **`getByPlaceholder`** — プレースホルダーで特定
4. **`getByText`** — 表示テキストで特定
5. **`getByAltText`** — 画像の alt で特定
6. **`getByTitle`** — title 属性で特定
7. **`getByTestId`** — data-testid で特定（上記で不可能な場合）
8. **`page.locator(css)`** — CSS セレクター（最後の手段）

**避けるべき:**
- 長い CSS セレクターチェーン（DOM 変更に弱い）
- XPath（可読性が低い）
- `page.locator('.btn-primary.submit-form')` のような実装依存のセレクター

---

## アサーションの使い方

### Web-First アサーション（推奨・自動リトライ）

```typescript
// 良い例: 自動的に待機・リトライする
await expect(page.getByText('成功')).toBeVisible();
await expect(page).toHaveURL('/dashboard');
await expect(page).toHaveTitle(/ダッシュボード/);
await expect(page.getByRole('listitem')).toHaveCount(3);
await expect(page.getByLabel('名前')).toHaveValue('山田');
```

### 避けるべきパターン

```typescript
// 悪い例: 手動の待機、リトライなし
expect(await page.getByText('成功').isVisible()).toBe(true);  // NG
const text = await page.textContent('.status');                 // NG
expect(text).toBe('成功');                                      // NG
```

### ソフトアサーション（テスト続行）

```typescript
await expect.soft(page.getByTestId('status')).toHaveText('成功');
await expect.soft(page.getByTestId('count')).toHaveText('10');
// 両方チェックしてから失敗させる
```

### ポーリング

```typescript
await expect.poll(async () => {
  const response = await page.request.get('/api/status');
  return response.status();
}, { timeout: 10_000 }).toBe(200);
```

---

## Step 4. ユーザーに提示・調整

生成したコードをユーザーに提示し、以下を確認:

1. **テスト対象** — 正しいページ / API を対象にしているか
2. **ロケーター** — 実際の UI 要素と一致しているか
3. **テストケース** — 不足しているシナリオはないか
4. **設定** — playwright.config.ts の調整が必要か

ユーザーのフィードバックに基づいてコードを調整する。

---

## 注意事項

- テストは互いに独立（isolated）であること。テスト間で状態を共有しない
- `test.only` を CI では使わない（`forbidOnly: !!process.env.CI`）
- 外部サービスへのリクエストはモックする
- 認証状態ファイル（`playwright/.auth/`）は `.gitignore` に追加する
- `await` の付け忘れに注意（ESLint の `@typescript-eslint/no-floating-promises` を推奨）
- ロケーターは実装の詳細ではなく、ユーザーに見える属性を使う
- 一時ファイルは `./tmp/` に保存する
