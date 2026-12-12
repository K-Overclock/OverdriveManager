# Overdrive Manager

<p align="center">
  <img src="docs/images/OverdriveManager-Logo.png" alt="Overdrive Manager Logo" width="180">
</p>

<h3 align="center">Your Race. Your Control.</h3>

<p align="center">
  Assetto Corsaを、もっと自由に。もっと快適に。
</p>

<p align="center">
  車両・コース・MOD・天候・コントローラー設定から、レースの起動まで。
  <br>
  Assetto Corsaの管理をひとつのソフトウェアに。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.3.0-E8683A?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-333333?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/.NET-10-512BD4?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/UI-WPF-0078D4?style=flat-square" alt="WPF">
</p>

---

## Overview

**Overdrive Manager** は、Assetto Corsaをより快適に管理・プレイするためのWindows向けアプリケーションです。

車両やコースのライブラリ管理、MODのインストール、ゲームの起動設定、コントローラー・FFBの調整、天候設定など、Assetto Corsaに関するさまざまな操作をひとつのアプリケーションに集約することを目指しています。

複数のツールを行き来することなく、ゲームの管理から実際のドライブまでをスムーズに行える環境を目指しています。

## Features

### 🚗 Drive

車両・コース・スキン・セッションなどを選択し、そのままAssetto Corsaを起動できます。

- 車両・スキンの選択
- コース・レイアウトの選択
- 車両やコースの検索
- 練習・ホットラップ・予選・レースの設定
- 周回数・セッション時間の設定
- 天候・時刻・気温・路面温度の設定
- 設定内容を反映してゲームを起動
- 起動前の `race.ini` 自動バックアップ
- バックアップからの復元

### 🚙 Car & Track Library

インストール済みの車両・コースを画像付きで管理できます。

- 車両・コースの一覧表示
- プレビュー画像
- メーカー・国・年などの情報表示
- 車両・コースの詳細情報
- スキン・コースレイアウトの表示
- 名前・フォルダ名・メーカーなどによる検索
- 名前・メーカー・国・年などによる並び替え
- お気に入り登録
- お気に入りのみの表示
- 保存場所を開く

### 📦 Mod Manager

ZIP・7z形式のMODを簡単にインストール・管理できます。

- ZIP・7zファイル対応
- ドラッグ＆ドロップ
- 複数ファイルの読み込み
- インストール前の内容確認
- 車両・コース・スキンの判別
- インストール先の確認
- 上書き防止
- 安全性チェック
- MODの有効化・無効化
- MODのゴミ箱への移動
- MODのバックアップ
- MOD情報の編集
- 重複の可能性の検出
- インストール・操作履歴

MODをインストールする際は、一時フォルダで展開・検証してからゲームフォルダへ移動します。

既存のフォルダを無断で上書きしない設計です。

### 🎮 Controller & FFB

コントローラー・ステアリング・ペダルの設定を管理できます。

- ステアリングロック角
- ステアリングガンマ
- ステアリングフィルター
- スピード感度
- FFBゲイン
- FFBフィルター
- 最小フォース
- センターブースト
- 縁石・路面・スリップ・ABSなどのFFB設定
- アクセル・ブレーキ・クラッチの調整
- ペダルの反応カーブ表示
- リアルタイム入力モニター
- ゲーム中の入力モニター
- FFB出力モニター
- FFBクリッピングの目安表示
- コントローラープロファイルの保存・読み込み

設定変更前にはバックアップを作成し、変更した項目だけを書き換えます。

### 🌤️ Weather・Pure・Sol

CSPのWeather FXやPure・Solの導入状態を確認し、天候関連の設定を管理できます。

- CSPの導入状況・バージョン確認
- Weather FXの有効・無効確認
- Pureの導入状況確認
- Solの導入状況確認
- Pure・Solのバージョン情報表示
- 天候コントローラーの切り替え
- 天候スタイルの切り替え
- PPフィルターの選択
- 設定変更前のバックアップ
- Pure Planner・Sol Plannerのフォルダを開く

存在するフォルダや設定ファイルを確認してから選択肢を表示する仕組みです。

PPフィルターについても、実際に存在するファイルだけを選択できます。

---

## Supported Games

| Game | Support |
|---|---|
| Assetto Corsa | メイン対応 |
| Assetto Corsa EVO | ゲームの検出・起動のみ |

**Assetto Corsa EVOについて**

現在はゲームの検出と起動に対応しています。EVOのMOD管理などには対応していません。

---

## Roadmap

Overdrive Managerは今後も機能追加・改善を続けていく予定です。

### v1.4.0 — CSP Settings

現在予定している主な追加機能です。

- CSP設定画面の追加
- General設定
- Graphics設定
- Lighting設定
- その他のCSP設定項目

`extension\config` 内の設定ファイルを読み取り、実際に存在する設定項目をもとに画面を構成する方式を予定しています。

### Future Plans

今後の対応候補です。実装時期は未定です。

- Pureの詳細設定
- Sol・Pureの天候設定拡張
- 雨量・雲量などの調整
- 天候プリセットの編集
- Pure設定の保存・読み込み
- ステアリングのボタン割り当て
- Hパターン・シーケンシャル設定
- AI台数・AI難易度の設定
- 燃料・ダメージ・タイヤ摩耗などのレース設定
- Assetto Corsa EVOの管理機能拡張

これらは今後の検討項目であり、すべての実装を確約するものではありません。

---

## Compatibility & Limitations

現在の対応状況と制限事項です。

| 項目 | 状況 |
|---|---|
| 車両・コース管理 | 対応 |
| スキン管理 | 対応 |
| ZIPインストール | 対応 |
| 7zインストール | 対応 |
| MOD有効化・無効化 | 車両・コースのみ |
| MODバックアップ | 対応 |
| コントローラー調整 | 対応 |
| FFB調整 | 対応 |
| リアルタイム入力表示 | 対応 |
| ボタン割り当て編集 | 未対応 |
| Hパターン設定 | 未対応 |
| 雨量・雲量の詳細設定 | 未対応 |
| Pure設定の保存・読み込み | 未対応 |
| Assetto Corsa EVOのMOD管理 | 未対応 |

その他の注意事項：

- パスワード付き7z・RARは未対応です。
- 複数のMODをまとめたパックのインストールは未対応です。
- FFBクリッピングの判定は目安です。
- ステアリング図の入力連動は確認できているAXLE 0〜2を対象とします。
- Assetto Corsaの設定ファイルに存在しない項目は変更できません。
- 管理者権限が必要なゲームフォルダでは操作に失敗する場合があります。

---

## Installation

### Windows向けインストーラー

正式版のインストーラーはGitHub Releasesから配布します。

1. [Releases](../../releases) を開きます。
2. 最新バージョンを選択します。
3. `OverdriveManager-x.x.x-Setup.exe` をダウンロードします。
4. インストーラーを実行します。
5. 画面の指示に従ってインストールします。
6. Overdrive Managerを起動します。

インストーラーが公開されていない場合は、ソースコードからの実行も可能です。

### Run from Source

開発者向けの起動方法です。

必要なもの：
- Windows
- .NET 10 SDK

リポジトリをクローンします。

```powershell
git clone <repository-url>
cd OverdriveManager
```

アプリケーションを起動します。

```powershell
dotnet run --project .\src\OverdriveManager.App\OverdriveManager.App.csproj
```

---

## Build

Release版の発行例：

```powershell
dotnet publish .\src\OverdriveManager.App\OverdriveManager.App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=false -o .\publish\win-x64
```

---

## User Data & Backups

ユーザー固有の設定やデータは、主に以下に保存されます。

```text
%LOCALAPPDATA%\OverdriveManager\
```

主な保存データ：

- お気に入り
- MOD情報
- インストール履歴
- MODバックアップ
- コントローラープロファイル
- その他のアプリ設定

ゲーム側の設定ファイルを変更する機能では、変更前にバックアップを作成する設計です。

また、ゲーム起動中は一部の設定保存を停止します。

大切なゲームデータは、MODの導入や設定変更の前に別途バックアップすることをおすすめします。

---

## Changelog

### v1.3.0
- 天候・Pure・Sol管理機能を追加
- CSP・Weather FX・Pure・Solの導入状態確認
- 天候スタイル・コントローラー切り替え
- PPフィルター選択
- 設定変更前の自動バックアップ

### v1.2.0
- コントローラー・FFB設定画面を追加
- ステアリング・ペダル設定
- リアルタイム入力モニター
- ゲーム中のFFB出力モニター
- FFBクリッピングの目安表示
- コントローラープロファイル

### v1.1.0
- ドライブ機能を追加
- 車両・スキン・コース・レイアウト選択
- セッション設定
- 天候・時刻・気温設定
- race.iniのバックアップと復元

### v1.0.0
- UI・操作性を大幅改善
- ダッシュボードの改良
- スキン選択画面の改善
- スキンのゴミ箱移動
- 設定画面の改善

### v0.9.0
- お気に入り機能
- 並び替え・絞り込み
- 車両・コース詳細画面
- 複数レイアウト対応
- ライブラリ読み込みの高速化

### v0.8.1
- UIデザインの刷新
- ダークテーマの改善
- サイドバー・ボタン・入力欄の統一

### v0.8.0
- MOD管理画面の改良
- MODの有効化・無効化
- ゴミ箱への移動
- MODバックアップ
- MOD情報編集
- 重複の可能性の検出
- 操作履歴の拡張

### v0.7.1
- 7zファイル対応
- ZIP・7zの読み込み処理を共通化
- スキンMODの判別改善

### v0.7.0
- ZIPのドラッグ＆ドロップ
- 複数ZIPの読み込み
- インストール前確認画面
- インストール履歴
- 安全な展開処理

### v0.6.0
- ZIP形式の車両・コースMODインストール
- MOD種類の自動判別
- 上書き防止
- 一時フォルダを利用したインストール処理

### v0.5.0
- Steamのインストール先自動検出
- 複数Steamライブラリ対応
- 車両・コースライブラリ
- 画像付きカード表示
- 検索機能
- ゲーム起動機能

---

## Disclaimer

Overdrive Managerは、Assetto CorsaおよびAssetto Corsa EVO向けの第三者製ソフトウェアです。

Kunos Simulazioni、505 Gamesその他のゲーム関連企業とは提携・公認関係にありません。

Assetto Corsaおよび関連製品の名称は、それぞれの権利者に帰属します。

サードパーティ製MODの導入・管理は、各MODの利用条件を確認したうえで行ってください。

---

<p align="center">
  <b>Overdrive Manager</b>
  <br>
  Your Race. Your Control.
</p>
