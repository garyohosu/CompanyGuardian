# インシデント: AI-Broker

- 発生日: 2026-12-21
- 対象会社: AI-Broker
- 対象ID: ai-broker
- 異常コード: DAILY_POST_MISSING

## 現象
前日の日次レポートが 2026-12-20 分で欠落

## 影響範囲
公開サイトは到達可能だが、業務継続または品質に重大な異常あり

## 原因分類
WORKFLOW_NOT_RUNNING

## 原因要約
latest_run=completed/success/2026-12-19T21:31:31Z / latest_success=2026-12-19T21:31:31Z / latest_commit=2026-12-19T12:00:04Z / site_latest=2026-12-18 / repo_content_exists=False

## 推奨修正
workflow_dispatch で 1 回再実行

## 実施した修正
ai-broker は GitHub 認証手段なし (auth=none) のため自動修正スキップ

## 修正結果
ai-broker は GitHub 認証手段なし (auth=none) のため自動修正スキップ

## 次アクション
workflow_dispatch で 1 回再実行

## 原因
latest_run=completed/success/2026-12-19T21:31:31Z / latest_success=2026-12-19T21:31:31Z / latest_commit=2026-12-19T12:00:04Z / site_latest=2026-12-18 / repo_content_exists=False

## 関連 countermeasure

