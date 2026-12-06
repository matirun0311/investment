# 週刊・はじめての株式投資

株式投資の初学者向けに記事を配信する静的サイトです（Jekyll + GitHub Pages）。2つのシリーズがあります。

**編集方針：個別株で資産を築くことを重点とする。** 世間で言われる「分散投資が基本」に対し、大きな資産を築いた人の多くは少数の会社に集中している、という立場で全シリーズを統一しています。投資信託・インデックス投資は「平均点をめざす道具」として事実に基づいて紹介し、主役にはしません。集中投資のリスク（余裕資金で行う・確信の根拠を見直す）は必ず併記します。

**扱う範囲：** 具体的な会社分析（決算書・株価指標・銘柄選び）は講義で行うため、週刊シリーズでは扱いません。初学者が会社分析をして投資をスタートする前までの「今さら聞けない基礎の基礎」を配信します（`curriculum.md`）。

| シリーズ | 置き場所 | 配信 | 内容 |
|---|---|---|---|
| 週刊・はじめての株式投資 | `_posts/` | 毎週月曜の朝 | 52週のカリキュラム（`curriculum.md`） |
| 90日でわかる はじめての株 | `_basics/` | 毎朝（2026/11/23〜2027/2/20） | 全90回。専門用語を日常のたとえに翻訳する「基礎の基礎」（`basics.md`） |

## しくみ

- 記事は `_posts/`（週刊）や `_basics/`（90日シリーズ）に、公開したい日付をファイル名につけて置いておきます。
- `_config.yml` の `future: false` により、公開日前の記事はサイトに出ません。
- GitHub Actions（`.github/workflows/pages.yml`）が **1日5回（JST 3:17 / 6:17 / 9:17 / 12:17 / 15:17）** サイトを再ビルドし、その日付になった記事（公開時刻は 0:00）が自動で公開されます。
  - GitHub の定期実行は数時間遅れたり、まれに取りこぼされたりするため、何回か走らせています。
  - メールは **その日最初に成功した回だけ** が送ります。送ったら「email-sent-日付」という印（アーティファクト）を残し、2回目以降の回はそれを見てスキップします。
- 同じタイミングで、その日の記事が **自分の Gmail 宛てにメールで届きます**（`scripts/send_email.py`）。同じ日に両シリーズの記事があれば、1本ずつ別のメールで届きます。
- RSS フィード（`/feed.xml`）でも購読できます。

つまり、記事を何週分か先まで書き溜めて push しておけば、あとは自動で週1回配信されます。

## 初期設定（1回だけ）

1. このブランチを `main` にマージする
2. GitHub のリポジトリ設定 → **Settings → Pages → Build and deployment → Source** を「**GitHub Actions**」にする
3. Actions タブから「Build and publish weekly articles」を手動実行（Run workflow）して公開を確認する

### メール配信の設定

1. Google アカウントで **2段階認証** を有効にし、[アプリパスワード](https://myaccount.google.com/apppasswords) を作成する（16文字）
2. GitHub の **Settings → Secrets and variables → Actions → New repository secret** で次の2つを登録する
   - `GMAIL_ADDRESS`：自分の Gmail アドレス（送信元・宛先の両方に使われます）
   - `GMAIL_APP_PASSWORD`：1 で作ったアプリパスワード
3. Actions タブで「Run workflow」→ **send_latest にチェック** して実行すると、公開済みの最新記事が届きます（送信テスト）

Secret が未設定の間は、メール送信だけがスキップされます（サイトの公開は通常どおり行われます）。

## 記事の追加

```sh
python3 scripts/new_article.py three-ways-to-profit
```

最新記事の翌週月曜の日付で、カリキュラム（`curriculum.md`）の次の週のテーマが入った下書きが `_posts/` に作られます。本文を書いて push してください。書き方の型は `templates/article-template.md` を参照。

## ローカルでの確認

```sh
bundle install
bundle exec jekyll serve --future   # 未来日付の記事も含めて表示
```

## 構成

| パス | 内容 |
|---|---|
| `_posts/` | 記事（第1〜4週は作成済み：2026/10/5〜10/26 公開） |
| `curriculum.md` | 52週分のカリキュラム |
| `_basics/` | 「90日でわかる はじめての株」全90回（2026/11/23〜2027/2/20 毎日公開） |
| `basics.md` | 90日シリーズの目次・公開済み一覧 |
| `about.md` | サイトの目的と免責事項 |
| `templates/article-template.md` | 記事テンプレート |
| `scripts/new_article.py` | 次の週の記事の下書きを作るスクリプト |
| `scripts/send_email.py` | 公開日を迎えた記事を Gmail で送るスクリプト |
| `.github/workflows/pages.yml` | 毎日のビルド・公開・メール送信のワークフロー |
