# 台帳防衛ゲームの実装記録

## 対象

Fintech NerdCon 向けに制作されたブラウザーゲームです。プレイヤーは台帳を守り、各ラウンドの得点と到達数を記録します。最高記録はブラウザーに保存されます。デスクトップではマウス操作に対応します。 [配信版](https://nerd-of-duty.vercel.app)

## 操作

| 入力 | 操作 |
| --- | --- |
| W A S D、矢印キー | 移動 |
| マウス、左クリック、右クリック | 視点の移動、発射、照準 |
| Z、X | 旋回 |
| Shift | 走る |
| Space | 跳ぶ |
| Ctrl、C | しゃがむ |
| B | 伏せる |
| Q、E | 左右に身を傾ける |
| R | 装填 |
| F | 操作対象を使用 |
| G | ゲーム内アイテムを投げる |
| 1、2、Tab | 装備を切り替える |
| Esc | マウスの捕捉を解除する |

## 実行とビルド

```sh
npm install
npm run dev
npm run build
npm run shot
```

ビルド成果物は `dist/` に出力されます。撮影対象は `node tools/capture.mjs --list` で確認できます。

## 実装資料

得点、ラウンド、再開の実装は `src/game/` にあります。設計と仕様は [`ARCHITECTURE.md`](ARCHITECTURE.md) と [`NERDCON_CONTRACT.md`](NERDCON_CONTRACT.md) を参照してください。

## 出典とライセンス

MIT。Matt Shumer による [Claude-of-Duty](https://github.com/mshumer/Claude-of-Duty) を基に Fintech NerdCon が改変しました。描画には three.js を使用します。
