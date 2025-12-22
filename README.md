# じゃんけんゲーム


## 概要

このプロジェクトはBot相手にじゃんけんゲームをすることができます。  
主に以下のことができます。

- クリックした出し手にBotが返し手を出す
- チートモードではクリックした出し手にBotの出し手は負けを選ぶ

## デモ / スクリーンショット

<img width="1346" height="1275" alt="スクリーンショット 2025-12-22 17 04 34" src="https://github.com/user-attachments/assets/b02b8622-df29-441b-ae6f-06e52d1ca180" />
<img width="1365" height="1291" alt="スクリーンショット 2025-12-22 17 04 10" src="https://github.com/user-attachments/assets/8136a673-ba1d-4300-945e-4d47e1a4388b" />
<img width="1378" height="1289" alt="スクリーンショット 2025-12-22 17 04 20" src="https://github.com/user-attachments/assets/f3a4d58b-4d53-42d8-943b-89f46ae5d9ad" />


## 使用技術

- 言語: Javascript

## 仕様内容
　１、出し手を数値に変換する
 ２、computer = Math.floor(Math.random() * 3) + 1;
 　ここでランダムな1~3の数値を出してplayerの出力にあわせて条件分岐していく
  ３、結果に合わせて出力を返す
