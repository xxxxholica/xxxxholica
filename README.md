# xxxxholica

余計な手間や迷いをなくすことを意識して、身の回りのツールから遊べる作品まで幅広く開発しています。

## 受賞

Web×IoT メイカーズチャレンジ PLUS in 鳥取

- 2025年度 特別賞 — Safekitty（メイン実装・タスク分担）
- 2024年度 特別賞 — AgriCare Watch（API連携の実装）

[2025年 作品](https://webiotmakers.github.io/gallery/?category=%E3%82%B3%E3%83%9F%E3%83%A5%E3%83%8B%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3&location=%E9%B3%A5%E5%8F%96&year=2025) / [2025年 開催報告](https://webiotmakers.github.io/static/docs/2025/tottori-report.pdf) / [2024年 作品](https://webiotmakers.github.io/gallery/?category=%E9%AB%98%E9%BD%A2%E8%80%85%E3%83%BB%E4%BB%8B%E8%AD%B7&location=%E9%B3%A5%E5%8F%96&year=2024) / [2024年 開催報告](https://webiotmakers.github.io/static/docs/2024/tottori-report.pdf)

## 公開作品

**[lacquer](https://github.com/xxxxholica/lacquer)** — Next.jsとiTunes APIによる音の系譜をCDに刻む音楽アプリ

- 狙い: 曲との出会いや影響の道すじを1枚12曲・最大3枚組のCDに編む音楽ポートレート
- 体験: 非交差の系譜マップ上で1曲ずつ試聴し、3項目穴埋めNOTEで文脈を残せる
- 設計: 原本JSON埋め込みPNGカードと、外部依存ゼロのNode+SQLite短縮URLサーバー

**[shop-of-many-orders](https://github.com/xxxxholica/shop-of-many-orders)** — Agent PlatformとCloud Runによる購入画面の手直し開発スタジオ

- 狙い: ダークパターンを含む通販画面で、売り手と顧客の両立を探るUI設計練習
- 体験: 赤ペンの手描き囲みと対話で対象部品を指定し、コードを書かずに画面を改修できる
- 設計: 制約の異なる顧客9人の操作シミュレーションと、発言本文を残さないテレメトリ計測

**[8hour](https://github.com/xxxxholica/8hour)** — Canvas APIとMarkedによる8時間限定の裏紙アプリ

- 狙い: 仕様にもタスクにもなっていない思考の種を、迷わず書き捨てる個人用の一時メモ
- 体験: 描き始めから8時間で紙がロックされ、全消去するとタイマーが巻き戻る
- 設計: ペン・マーカーの手描きとリスト記法対応の行テキストをブラウザローカルのみで完結

**[gamecenter](https://github.com/xxxxholica/gamecenter)** — Three.jsとWebSocketによる展示用ブラウザアーケードゲーム集

- 狙い: 学祭展示で思わずリトライしたくなる体験を目指したミニゲーム集（3日間で延べ723回起動）
- 体験: レバーとボタンだけで回遊から自動復帰まで完結する、筐体向けの共通UI
- 設計: 死因・死亡座標・軽量リプレイを記録するテレメトリ基盤と全体設計を担当
