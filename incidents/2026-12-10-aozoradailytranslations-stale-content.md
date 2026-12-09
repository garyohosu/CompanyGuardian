# インシデント: AozoraDailyTranslations

- 発生日: 2026-12-10
- 対象会社: AozoraDailyTranslations
- 対象ID: aozora-daily-translations
- 異常コード: STALE_CONTENT

## 現象
最新翻訳が 2026-09-27 で停止

## 影響範囲
公開サイトは到達可能だが、業務継続または品質に重大な異常あり

## 原因分類
SITE_CONFIG_MISMATCH

## 原因要約
latest_run=completed/success/2026-12-09T08:52:18Z / latest_success=2026-12-09T08:52:18Z / latest_commit=2026-12-09T09:54:00Z / site_latest=2026-09-27

## 推奨修正
CompanyGuardian の latest post 判定設定を見直す

## 実施した修正
aozora-daily-translations は高リスクまたは自動修正対象外のため原因解析のみ実施

## 修正結果
aozora-daily-translations は高リスクまたは自動修正対象外のため原因解析のみ実施

## 次アクション
CompanyGuardian の latest post 判定設定を見直す

## 原因
latest_run=completed/success/2026-12-09T08:52:18Z / latest_success=2026-12-09T08:52:18Z / latest_commit=2026-12-09T09:54:00Z / site_latest=2026-09-27

## 関連 countermeasure

