<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/higa4yama3/higa4yama3/output/animation-dark.svg">
  <img src="https://raw.githubusercontent.com/higa4yama3/higa4yama3/output/animation.svg" width="100%" alt="パックマンがGitHubの活動マスを食べるアニメーション" />
</picture>

### 15a4

小さなWebサイトとRSSツールをつくっています。

**[Maru — Hair & Life Style](https://higa4yama3.github.io/maru-hair-salon/)**<br>
ヘアサロンの予約サイト。メニュー、日時、名前の3ステップ。選んだメニューが収まる時間だけを出します。

肝は空き時間の計算です。選んだメニューの合計時間から、始められる時刻をそのつど割り出します。

- カット（60分）とカラー（90分）なら、続けて150分空いているところを探す
- 営業時間の外と昼休みを外し、前後の予約とは15分空ける。受付は4時間前まで
- カレンダーで押せるのは、そのメニューが入る日だけ。選んだあとで満席だとわかることがない
- 予約が決まると、その時間はもう出ない

たとえば営業が10:00–20:00、昼休みが13:00–14:00、予約が15:00–16:15に1件ある日。カットとカラーを始められるのは10:00、10:30、16:30、17:00、17:30の5通りです。カットだけなら11通りに増えます。

デモなので、予約が残るのはページを開いている間だけです。[計算の手順（英語）](https://github.com/higa4yama3/maru-hair-salon#availability-algorithm)

**[あっ、好きな記事をまとめたRSS](https://higa4yama3.github.io/tech-blog-rss-feed/)**<br>
つくった、動かした、仕組みを掘った記事を上に出す技術ブログのフィード。告知や採用の記事は沈み、点数には理由が付きます。

[English](https://github.com/higa4yama3) · [Español](https://github.com/higa4yama3/higa4yama3/blob/main/README.es.md)
