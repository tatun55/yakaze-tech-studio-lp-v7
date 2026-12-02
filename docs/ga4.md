# Google アナリティクス（GA4）の見方

yakaze.com の計測の置き場と、数の読み方。設定を変えた時はここを直す。

## 置き場
- プロパティ: https://analytics.google.com/analytics/web/#/a159238795p414527039
- 計測 ID は G-MK9CPVBVQ3、プロパティ ID は 414527039
- 管理するアカウントは aktk.biz。ai-pilot Chrome でログイン済み
- サービスアカウントには権限が無い。Data API でなく画面を読む

## 計測しているイベント
- video_open: 動画を開いた回数。入口は「動画の入口」（video_source）
- video_source の値は hero（ページ上部）と contact（お問い合わせ欄）
- booking_open: 「無料相談を予約する」ボタンを押した回数

## 人の訪問の目安（保存した比較）
- 訪問の約半分は海外からの機械の巡回と見られる（2026-12-02 の調べ）
- 比較「日本からの訪問（人の訪問の目安）」を保存した（条件は国＝Japan）
- 開き方: レポートの上の「比較を追加」→ 一覧から選んで「適用」
- 滞在の有無では絞れない。「エンゲージのあったセッション数」の列で見る

## 画面を機械で読む方法
- aipilot.mjs の withRawPage で背景のタブを開き、本文の文字を読む
- 期間は URL の `params=_u.date00%3D開始%26_u.date01%3D終了` で指定する
- 一覧は `r=top-events`、ページ別は `r=all-pages-and-screens`
- 入口別は、イベントの一覧で video_open を押した詳細の画面に出る
