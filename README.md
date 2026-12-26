# August1ne-zzy

中央大学で情報工学を学んでいます。日々の仕事を支える社内システムや、クラウド基盤の運用・自動化に関心があります。個人開発では、通信が途中で切れたときや、同じ操作を繰り返したときにも、安心して使える仕組みを考えています。

## [ProjectT｜声で予定を管理するアシスタント](https://github.com/August1ne-zzy/ProjectT-Showcase)

<a href="https://github.com/August1ne-zzy/ProjectT-Showcase/blob/main/docs/gallery.md"><img align="right" width="282" src="https://raw.githubusercontent.com/August1ne-zzy/ProjectT-Showcase/main/assets/screenshots/home.png" alt="ProjectT のホーム画面。予定と室内環境を一覧で表示"></a>

**個人開発**　SwiftUI · Python · FastAPI · SQLite

「15 分後に知らせて」を英語でどう言うか聞いただけで、予定が登録されたことがありました。翻訳の質問と登録依頼を区別し、再送時には時刻を計算し直す前に処理履歴を確認するようにしました。

公開デモでは、同じ依頼を **6 スレッドから同時に送っても登録は 1 件** です。架空のデータで試せます。

[81 秒の操作動画](https://github.com/August1ne-zzy/ProjectT-Showcase/blob/main/assets/demo/walkthrough.mp4)　·　[登録処理](https://github.com/August1ne-zzy/ProjectT-Showcase/blob/main/projectt/reminders.py)　·　[同時実行テスト](https://github.com/August1ne-zzy/ProjectT-Showcase/blob/main/tests/test_reminders.py)

<br clear="right">

## [鮮住民（鲜住民）｜家族で使う食品在庫アプリ](https://github.com/August1ne-zzy/fresh-resident)

<a href="https://github.com/August1ne-zzy/fresh-resident#sync"><img align="right" width="100" src="https://raw.githubusercontent.com/August1ne-zzy/fresh-resident/main/screens/pieces-pending.png" alt="卵の追加と消費を記録し、再接続を待っている画面"></a>

**個人開発 · Android**　Flutter · Dart · Kotlin · SQLite · ONNX Runtime

親端末のロック中も、使った食材をその場で記録したい。家族の声を受け、端末に操作を保存し、再接続したら在庫を同期する仕組みを作りました。

卵を **30 個 → 31 個 → 26 個** と変更し、データベースを開き直してから 2 回同期しました。両側で残りは 26 個、履歴も購入と変更の計 3 件で一致しました。

[オフラインの記録と同期](https://github.com/August1ne-zzy/fresh-resident#sync)　·　[レシート認識](https://github.com/August1ne-zzy/fresh-resident#receipt)　·　[検証条件](https://github.com/August1ne-zzy/fresh-resident#tests)

<br clear="right">

## [東京の一部を対象とした 3D 都市モデル｜地面判定の改善](https://github.com/August1ne-zzy/point-cloud-ground-building-classifier)

<a href="https://github.com/August1ne-zzy/point-cloud-ground-building-classifier"><img align="right" width="268" src="https://raw.githubusercontent.com/August1ne-zzy/point-cloud-ground-building-classifier/main/docs/district.png" alt="公開用の合成格子から作成した架空の街区。緑が地面、橙が建物"></a>

**大学のチーム開発 · 5 人**　Python · Matplotlib

もう 1 人のメンバーと地面判定を担当しました。欠測点の補い方で、離れた地点の判定まで変わることに着目しました。

8 点の合成格子で、欠けた 1 点を 8 近傍の平均で先に補うと、残り 7 点のうち 4 点が建物から地面に変わります。判定と補完を分け、既知の点のラベルを保ったまま欠測を補えるようにしました。

[判定処理](https://github.com/August1ne-zzy/point-cloud-ground-building-classifier/blob/main/pointcloud/classifier.py)　·　[比較実験](https://github.com/August1ne-zzy/point-cloud-ground-building-classifier/blob/main/demo/queue.py)　·　[回帰テスト](https://github.com/August1ne-zzy/point-cloud-ground-building-classifier/blob/main/tests/test_demo.py)

<br clear="right">

各プロジェクトで生成 AI を活用しています。担当範囲、検証条件、公開しているデータの範囲は各リポジトリに記載しています。

<details>
<summary>その他の制作物・学習内容</summary>

- [GPTea FGO Plugin](https://github.com/August1ne-zzy/astrbot-plugin-gptea-fgo)　権限管理、SQLite のデータ更新、障害時の旧データ保持。[開発・運用の記録（中国語）](docs/gptea-engineering.md)
- [QGIS Evacuation Analysis](https://github.com/August1ne-zzy/qgis-evacuation-analysis-demo)　避難施設・津波浸水想定・人口データを重ね合わせた空間分析。
- 大学で学んだ言語・ツール　C、C++、Java、Python、SQL、QGIS、Matplotlib

</details>
