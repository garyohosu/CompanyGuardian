# インシデント: Auto AI Blog

- 発生日: 2026-12-21
- 対象会社: Auto AI Blog
- 対象ID: auto-ai-blog
- 異常コード: SITE_DOWN, ARTIFACT_MISSING, STALE_CONTENT, ADSENSE_PAGE_MISSING

## 現象
最新公開日の取得に失敗

## 影響範囲
公開サイトは到達可能だが、業務継続または品質に重大な異常あり

## 原因分類
WORKFLOW_NOT_RUNNING

## 原因要約
latest_run=completed/success/2026-12-12T21:31:27Z / latest_success=2026-12-12T21:31:27Z / latest_commit=2026-12-20T03:01:31Z / site_latest=unknown

## 推奨修正
workflow_dispatch で 1 回再実行

## 実施した修正
auto-ai-blog は GitHub 認証手段なし (auth=none) のため自動修正スキップ

## 修正結果
auto-ai-blog は GitHub 認証手段なし (auth=none) のため自動修正スキップ

## 次アクション
workflow_dispatch で 1 回再実行

## 原因
latest_run=completed/success/2026-12-12T21:31:27Z / latest_success=2026-12-12T21:31:27Z / latest_commit=2026-12-20T03:01:31Z / site_latest=unknown

## 関連 countermeasure

