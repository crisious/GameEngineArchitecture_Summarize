[한국어](README.md) · [English](README.en.md) · [中文](README.zh-CN.md) · **日本語**

# ゲームエンジンアーキテクチャ要約ノート

**Game Engine Architecture (2nd Edition) · 韓英対照学習記録**

ジェイソン・グレゴリー（Jason Gregory）の原著『Game Engine Architecture』（第2版）と韓国語訳書を併読しながら、商用ゲームエンジンの階層構造と開発ツール体系を図表とともにまとめた学習ノートです。

[エンジン階層構造](#エンジン階層構造) · [まとめ目次](#まとめ目次) · [資料構成](#資料構成)

![ランタイムゲームエンジンアーキテクチャ全体階層図](assets/arch.jpg)

## エンジン階層構造

ハードウェア・ドライバ・OS の上で、プラットフォーム独立層、コアシステム、リソースマネージャ、レンダリング・物理・アニメーション・オーディオの各サブシステム、ゲームプレイ基盤、そしてゲーム固有ロジックがどのように噛み合うかを中心に扱っています。

## まとめ目次

| 区分 | ドキュメント | 主な内容 |
| --- | --- | --- |
| **全体索引** | [`SUMMARY.md`](SUMMARY.md) · [`contents.md`](contents.md) | 要約ノートの目次構成 |
| **Part 1 概要** | [`part1foundations.md`](part1foundations.md) | Part 1. Foundations（基礎編の導入） |
| **Chapter 1** | [`chapter1-typicalgameteamstructure.md`](chapter1-typicalgameteamstructure.md) | 開発チームの職種構成（エンジニア・アーティスト・デザイナー）、データ駆動アーキテクチャ、ジャンル別エンジンの特徴とランタイムエンジン階層分析 |
| **Chapter 2** | [`chapter2-toolsofthetrade.md`](chapter2-toolsofthetrade.md) | バージョン管理、C/C++ ビルドパイプライン、デバッガ・メモリ／パフォーマンスプロファイラなどの実務ツール整理 |

## 資料構成

- [`assets/`](assets/): ランタイムエンジンアーキテクチャ全体階層図（[`assets/arch.jpg`](assets/arch.jpg)）および第1章の詳細構造図表（`1_1.PNG` ~ `1_34.PNG`）
- [`_config.yml`](_config.yml): 静的ドキュメントレンダリング設定
