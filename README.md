# Othello AI (Alpha-Beta)

English | 日本語

**🔗 [Play / 遊ぶ](https://kodai-kuno.github.io/othello/)**

---

## English

An Othello (Reversi) game you play against a computer.
You play Black and the AI plays White. The AI looks 5 moves ahead to choose its move.

### Features
- Play against an AI that uses alpha-beta search
- Squares where you can place a disc are highlighted in gold
- Passes are handled automatically when a player has no valid move
- Shows the final disc count and the winner when the game ends
- Works on both PC and smartphone

### How to play
1. You move first as Black. Tap a gold-highlighted square to place a disc.
2. The AI (White) thinks and moves automatically.
3. The game ends when neither player can move. The player with more discs wins.
4. Press **ゲームをリセット** (Reset) to start a new game.

### How the AI works
- **Search:** Alpha-beta pruning in negamax form, looking 5 moves ahead (`AI_DEPTH = 5`)
- **Evaluation:** A weight table for each square. Corners score high, and squares next to corners score low because they make it easier for the opponent to take the corner.
- **Endgame:** When the game is over within the search, the AI judges positions by the final disc count.

You can make the AI stronger by raising `AI_DEPTH` in the code, but each move will take longer.

### Built with
HTML, CSS and JavaScript only. Nothing to install.

---

## 日本語

[English](#english)

コンピューターと対戦できるオセロです。
あなたが黒、AIが白を持ちます。AIは5手先まで読んで手を選びます。

### 機能
- アルファベータ法で探索するAIと対戦できます
- 石を置けるマスが金色で表示されます
- 打てる場所がないときは自動でパスします
- 終了時に石の数と勝敗を表示します
- パソコンでもスマホでも遊べます

### 遊び方
1. 先手はあなた（黒）です。金色に光っているマスを押して石を置きます。
2. AI（白）が考えて、自動で打ち返します。
3. どちらも打てなくなったら終了です。石の多いほうが勝ちです。
4. **ゲームをリセット** を押すと、最初からやり直せます。

### AIのしくみ
- **探索：** アルファベータ法（ネガマックス形式）で5手先まで読みます（`AI_DEPTH = 5`）
- **評価：** マスごとの重み表を使います。角は高く、角のとなりは低くしています。角のとなりに置くと、相手に角を取られやすくなるためです。
- **終盤：** 探索の途中でゲームが終わる場合は、最終的な石の数で判断します。

コードの `AI_DEPTH` を大きくするとAIは強くなりますが、1手ごとの考える時間が長くなります。

### 使っている技術
HTML / CSS / JavaScript だけで作っています。インストールは不要です。
