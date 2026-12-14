# August1ne-zzy

中央大学で情報工学を学ぶ学生です。システム運用・管理、ITインフラ、データ活用に関心があります。

Information Engineering student at Chuo University, interested in system operation, IT infrastructure, and data utilization.

## 個人開発ピックアップ / Featured project

### [鮮住民（鲜住民）｜家族で使う冷蔵庫アプリ](https://github.com/August1ne-zzy/fresh-resident)

<a href="https://github.com/August1ne-zzy/fresh-resident"><img align="right" src="https://raw.githubusercontent.com/August1ne-zzy/fresh-resident/main/screens/stock.png" width="108" alt="鮮住民の在庫一覧"></a>

中国語のレシートから食材を登録し、同じ Wi-Fi にいる家族と残量を共有できます。10 品の注文画像では、画像選択後に確認画面が出るまでの時間を **6.41 秒から 0.87 秒** に短縮しました（Android エミュレーター、同一画像で各 1 回）。

*Android grocery tracker with on-device OCR and local Wi-Fi sharing.*

**Flutter · Dart · Kotlin · SQLite · ONNX Runtime**

[画面・計測条件・同時更新の検証を見る →](https://github.com/August1ne-zzy/fresh-resident)

<br clear="right">

## その他のプロジェクト / Other projects

| Project | 内容 / Overview | Tools |
| --- | --- | --- |
| [GPTea FGO Plugin](https://github.com/August1ne-zzy/astrbot-plugin-gptea-fgo) | 群単位の権限管理、SQLiteデータ同期、障害時の旧データ保持、オフライン検証を備えたAstrBotプラグイン。 / FGO reference plugin with explicit permissions and validated data updates. | Python, SQLite, asyncio |
| [Point Cloud Ground / Building Classifier](https://github.com/August1ne-zzy/point-cloud-ground-building-classifier) | 近傍点の高さ・傾きを用いたルールベースの地面・建物分類。大学のチーム課題。 / Rule-based classification of gridded elevation data; coursework team project. | Python, Matplotlib |
| [QGIS Evacuation Analysis](https://github.com/August1ne-zzy/qgis-evacuation-analysis-demo) | 避難施設・津波浸水想定・人口データを重ね合わせた空間分析。 / Coursework spatial analysis of evacuation facilities, tsunami inundation, and population. | QGIS |

Each repository describes its workflow, available results, and current limitations.

## Current personal project

**GPTea** — a Windows-based group chat bot built on AstrBot and OneBot.

The reusable [FGO plugin](https://github.com/August1ne-zzy/astrbot-plugin-gptea-fgo) is now published with configurable group permissions, validated SQLite snapshot updates, entertainment simulation, and 79 offline core tests. Private account sessions, chat histories, provider credentials, and running bot configuration are excluded. The wider system remains under development.

[最近の開発・障害調査・検証記録 / Recent engineering work](docs/gptea-engineering.md) — review-only reply experiments, isolated sticker libraries, message formatting, image-history debugging, and deployment/rollback practices. Updated 2026-11-03; implementation evidence through 2026-10-26.

## Coursework and tools

- Programming coursework: C, C++, Java, Python
- Database fundamentals: SQL filtering, aggregation, and basic operations
- Data tools: Excel, QGIS, Matplotlib
- Current interests: reliable operation, troubleshooting, data processing, and maintainable documentation

## About this portfolio

This profile collects coursework and personal projects. Project descriptions distinguish implemented features from future work; evaluation results and production-readiness are stated only where verified.
