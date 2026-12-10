# kakuzuke-vote v11.39 修正版
- 保存エラー `revealSettings is not defined` を修正。Admin設定値の読込・保存・JSON出力を接続。
- `normalizeSetup()` に reveal 設定の初期値と旧データ互換を追加。
- Screenの `SETUP.reveal.showRank` 未定義エラーを防止し、左側ランク一覧を表示可能に修正。
- 左側のランク一覧、演出速度、既存の進行・投票機能は維持。Rules変更なし。
