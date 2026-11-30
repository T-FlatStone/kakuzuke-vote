## kakuzuke-vote v11.19
- screen.html に Firebase Authentication のログイン画面を追加。
- スクリーン画面は管理者または司会アカウントのみ表示可能。認証完了までは本体を描画しないため、未認証時の画面チラ見えを防止。
- publicSetup / publicGame / publicResults の Realtime Database 読み取りを `auth != null` に変更。vote.html は匿名認証後に読むため従来どおり利用可能。
- 既存の進行・投票・画像表示ロジックは変更なし。
