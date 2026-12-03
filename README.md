# MouseTrap

学校を舞台にした2D探索ゲームです。部屋を探索し、人物や物品を調べて会話やイベントを進めます。Unity 6で開発中です。

## 開発状況

タイトル画面から職員室・図書室を探索し、本の返却後にエンディングへ進むデモ用のルートがコード上で設定されています。会話、アイテム取得、キャラクター切り替え、部屋移動に加え、図書室の本棚返却や複数のパズル用UIなどを実装しています。

教室・個室・院長室・秘密の部屋のシーンもありますが、現在はBuild Settingsで無効になっており、通常の部屋移動先には設定されていません。作品全体の完成ルートやクリア条件が確定・実装済みであることを示すものではありません。シーンの起動や通しプレイは、このREADME更新では検証していません。

## 操作

| キー・入力 | 操作 |
| --- | --- |
| W / A / S / D | 移動 |
| E / Space | 対象を調べる、会話を進める。文字表示中は全文を表示 |
| 左クリック | 会話を進める。インタラクト中は対象を調べる／操作を解除 |
| Tab | インベントリを開閉 |
| Q | キャラクター情報を開閉 |
| 1～5 | 解放済みキャラクターに切り替え |
| Escape | インベントリ、キャラクター情報、部屋移動画面を閉じる |

部屋移動画面はE、Space、Escapeでも閉じられます。

## 開発環境

- Unity 6 `6000.0.51f1`
- Input System、Universal Render Pipeline、UI Toolkit、uGUI

Unity Hubで上記バージョンを選び、このフォルダーをプロジェクトとして開いてください。Build Settingsで有効なシーンは`TitleScene`、`StaffroomScene`、`LibraryScene`、`EndingScene`です。

## ドキュメント

- [ゲーム概要と実装状況](Docs/GAME_OVERVIEW.md)
- [開発ガイドと主要システム](Docs/DEVELOPMENT.md)
- [Interactの処理フローとArrangement設計](Docs/INTERACT_SYSTEM.md)
- [現状調査と完成までの課題](Docs/PROJECT_STATUS_AND_TASKS.md)
