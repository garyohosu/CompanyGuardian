# インシデント: AozoraDailyTranslations

- 発生日: 2026-12-09
- 対象会社: AozoraDailyTranslations
- 対象ID: aozora-daily-translations
- 異常コード: STALE_CONTENT

## 現象
最新翻訳が 2026-09-27 で停止

## 影響範囲
公開サイトは到達可能だが、業務継続または品質に重大な異常あり

## 原因分類
WORKFLOW_NOT_RUNNING

## 原因要約
latest_run=completed/success/2026-09-26T18:17:14Z / latest_success=2026-09-26T18:17:14Z / latest_commit=2026-09-26T18:16:40Z / site_latest=2026-09-27

## 推奨修正
workflow_dispatch で 1 回再実行

## 実施した修正
aozora-daily-translations workflow_dispatch を 1 回実行 (auth=gh_cli)

## 修正結果
aozora-daily-translations 再確認後も未解決: 最新翻訳が 2026-09-27 で停止

## 次アクション
workflow_dispatch で 1 回再実行

## 原因
latest_run=completed/success/2026-09-26T18:17:14Z / latest_success=2026-09-26T18:17:14Z / latest_commit=2026-09-26T18:16:40Z / site_latest=2026-09-27

## 関連 countermeasure

