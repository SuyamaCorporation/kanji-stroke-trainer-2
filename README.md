# 漢字 筆順なぞり練習

- **スラグ**: kanji-stroke-trainer
- **カテゴリ**: H:education
- **配分バケット**: 実用 (cycle2 2/5)
- **スコア**: F=9 N=7 V=9 FUN=8 R=1 / 総合=8.9

## 機能要旨

内蔵12漢字（一/二/三/十/口/日/月/木/水/火/山/川）の筆順を SVG polyline で表示。再生ボタンで stroke-dashoffset アニメによる筆順アニメーション。隣の Canvas で実際になぞり、採点ボタンでガイド線分への最短距離平均から 0-100 点を算出（画数不一致はペナルティ）。

## 使い方

1. 上部タブから練習する漢字を選択
2. 左ペイン「▶ 再生」で筆順アニメを再生（1画ずつ朱色で描画）
3. 右ペイン Canvas にマウス/タッチでなぞる
4. 「採点」ボタンで結果カード表示（点数 + コメント）
5. 履歴は最大20件保存・タブ切替で別漢字へ

## localStorage キー一覧

- `kanji-stroke-trainer:scores` — 直近20件の採点履歴（漢字/点数/時刻）

## ビジュアル要件 (v1.2)

- 和紙風背景（fefce8 ベース + 紙繊維テクスチャ radial-gradient + diagonal線）
- 朱色アクセント (#b91c1c) + 筆跡 stroke-dashoffset アニメーション
- score-card は amber グラデ + pop アニメ
- アクティブタブは朱色背景反転

## アクセシビリティ最低限 (v1.2)

- 全 button / Canvas / SVG に `aria-label`
- タブ群に `role="tablist"`・各 tab に `role="tab"`
- 画数表示 / 採点結果 / 履歴は `aria-live="polite"`
- escapeHtml() をユーザに見える全 innerHTML 経由のテキスト（漢字・タイムスタンプ・スコア値・コメント）に適用
- キーボード Tab で全操作可能（マウス操作不可ユーザは履歴・再生のみ・採点はCanvas必須）

## 外部依存

- Tailwind CDN のみ
- システムフォントスタック
- 外部 API・画像なし（漢字データ・SVG path は内蔵）

## 起動方法

`index.html` をブラウザで開く。
