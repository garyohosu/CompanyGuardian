# インシデント: Auto AI Blog

- 発生日: 2027-01-02
- 対象会社: Auto AI Blog
- 対象ID: auto-ai-blog
- 異常コード: STALE_CONTENT

## 現象
最新記事が 2026-12-21 で停止

## 影響範囲
公開サイトは到達可能だが、業務継続または品質に重大な異常あり

## 原因分類
WORKFLOW_NOT_RUNNING

## 原因要約
latest_run=completed/success/2026-12-29T21:31:20Z / latest_success=2026-12-29T21:31:20Z / latest_commit=2026-12-21T03:01:22Z / site_latest=2026-12-21

## 推奨修正
workflow_dispatch で 1 回再実行

## 実施した修正
auto-ai-blog は GitHub 認証手段なし (auth=none) のため自動修正スキップ

## 修正結果
auto-ai-blog は GitHub 認証手段なし (auth=none) のため自動修正スキップ

## 次アクション
workflow_dispatch で 1 回再実行

## 原因
latest_run=completed/success/2026-12-29T21:31:20Z / latest_success=2026-12-29T21:31:20Z / latest_commit=2026-12-21T03:01:22Z / site_latest=2026-12-21

## 関連 countermeasure

