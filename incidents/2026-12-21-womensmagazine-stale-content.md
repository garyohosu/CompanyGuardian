# インシデント: WomensMagazine

- 発生日: 2026-12-21
- 対象会社: WomensMagazine
- 対象ID: womens-magazine
- 異常コード: SITE_DOWN, STALE_CONTENT, DAILY_POST_MISSING, ADSENSE_PAGE_MISSING

## 現象
最新公開日の取得に失敗

## 影響範囲
公開サイトは到達可能だが、業務継続または品質に重大な異常あり

## 原因分類
WORKFLOW_NOT_RUNNING

## 原因要約
latest_run=none / latest_success=none / latest_commit=none / site_latest=unknown / repo_content_exists=False

## 推奨修正
workflow_dispatch で 1 回再実行

## 実施した修正
womens-magazine は GitHub 認証手段なし (auth=none) のため自動修正スキップ

## 修正結果
womens-magazine は GitHub 認証手段なし (auth=none) のため自動修正スキップ

## 次アクション
workflow_dispatch で 1 回再実行

## 原因
latest_run=none / latest_success=none / latest_commit=none / site_latest=unknown / repo_content_exists=False

## 関連 countermeasure

