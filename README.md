# KYOTO RECORD MAP

**VINYL DIG — DISCOVER KYOTO**

京都市内（11区限定）のレコードショップを発見するための、モバイルファーストなインタラクティブマップです。京都市外の店舗は掲載対象外です。

## 現在の実装
- MapLibre GL JS と OpenFreeMap の地図表示
- 京都市中心部を初期表示し、市内全域を探索
- REAL 3D / MINIATURE 表示切替（カメラ角度・傾斜の切替）
- 店名・エリア検索UI、ジャンルフィルターUI
- スマートフォン向けレイアウト

## データ品質
店舗データは、店名・所在地・営業情報などを確認した後に追加します。未確認の店舗を実在店として掲載しません。現段階では店舗データは未登録です。

## 技術
静的HTML/CSS/JavaScript、MapLibre GL JS。ビルド工程・APIキーは不要です。

## 公開
GitHub Pagesで公開します。公開URL: https://vinyldigstore-sketch.github.io/kyoto-record-map/


## Deployment
GitHub Pages is configured to be enabled automatically by the deployment workflow.


## 対象エリア
京都市11区（北区・上京区・左京区・中京区・東山区・下京区・南区・右京区・伏見区・山科区・西京区）。宇治市・向日市・長岡京市など京都市外は対象外です。
