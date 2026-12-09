# インシデント: Auto AI Blog

- 発生日: 2026-12-09
- 対象会社: Auto AI Blog
- 対象ID: auto-ai-blog
- 異常コード: STALE_CONTENT

## 現象
最新記事が 2026-08-31 で停止

## 影響範囲
公開サイトは到達可能だが、業務継続または品質に重大な異常あり

## 原因分類
WORKFLOW_NOT_RUNNING

## 原因要約
latest_run=completed/success/2026-11-22T12:01:38Z / latest_success=2026-11-22T12:01:38Z / latest_commit=2026-09-01T02:19:04Z / site_latest=2026-08-31

## 推奨修正
workflow_dispatch で 1 回再実行

## 実施した修正
auto-ai-blog workflow_dispatch を 1 回実行 (auth=gh_cli)

## 修正結果
auto-ai-blog 再確認後も未解決: 最新記事が 2026-08-31 で停止

## 次アクション
workflow_dispatch で 1 回再実行

## 原因
latest_run=completed/success/2026-11-22T12:01:38Z / latest_success=2026-11-22T12:01:38Z / latest_commit=2026-09-01T02:19:04Z / site_latest=2026-08-31

## 関連 countermeasure

