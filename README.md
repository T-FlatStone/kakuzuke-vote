## kakuzuke-vote v11.24
- 最終結果は publicResults を `on(value)` でリアルタイム監視。結果到着時に自動更新し、スクリーンの手動リロードを不要化。
- sessionId に加えて current（問題番号）も一致確認し、前回結果・別問題結果の誤表示を防止。
- final から離れたら publicResults の監視を解除。
- v11.22 の投票エラー診断、スクリーン認証・レイアウトを維持。Database Rules変更なし。
