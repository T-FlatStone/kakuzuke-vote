## kakuzuke-vote v11.22
- 投票保存/確定エラー時に原因候補、Firebaseエラーコード、診断IDを表示し、Consoleへ UID・team・question・phase・sessionId を出力。
- 最終結果 `publicResults` に sessionId を付与。スクリーンは現在セッションと一致する結果だけを表示。
- final 以外では古い `publicResults` を削除し、前回開催の結果が残って表示されるのを防止。
- v11.21 のスクリーン認証・ログインレイアウトは維持。Database Rules の変更なし。
