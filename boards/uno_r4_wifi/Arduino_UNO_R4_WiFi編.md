<!--
  手順書テンプレート(全ボード共通)
  - このファイルをコピーして、ボードごとのフォルダに保存してから書き始める。
  - 章の番号と名前は変えない。該当しない章は消さずに「本ボードでは作成しない(理由:〜)」と書く。
  - ボード独自の内容は、第9章以降に追加章として書く。
  - このコメントはプレビューには表示されない。消さずに残してよい。
-->

# 【Arduino UNO R4 WiFi】開発手順書

| 項目 | 内容 |
|---|---|
| 対象ボード | Arduino UNO R4 WiFi |
| 開発言語 | C++ |
| IDE・ツール | Arduino IDE 2.3.11 |
| SDK・ライブラリ | Arduino UNO R4 Boards 1.6.0 |
| 開発PCのOS | Windows 11 Pro 25H2 |
| 最終検証日 | 2026/12/18 |

## 改版履歴

| 版 | 日付 | 担当者 | 内容 |
|---|---|---|---|
| 0.1 | 2026/11/17 | 吉田悠作 | 新規作成 |
| 0.2 | 2026/11/25 | 吉田悠作 | 第0章の記述を修正 |
| 0.3 | 2026/11/25 | 吉田悠作 | 第1章の記述を修正 |
| 0.4 | 2026/11/25 | 吉田悠作 | 第2章の記述を修正 |
| 0.5 | 2026/11/25 | 吉田悠作 | 第3章の記述を修正 |
| 0.6 | 2026/11/25 | 吉田悠作 | 第4章の記述を修正 |
| 0.7 | 2026/11/25 | 中西洸 | 第5章の記述を修正 |
| 0.8 | 2026/11/25 | 中西洸 | 第6章の記述を修正 |
| 0.9 | 2026/11/25 | 吉田悠作、中西洸 | 第7章の記述を修正 |
| 0.10 | 2026/11/25 | 吉田悠作、中西洸 | 第8章の記述を修正 |
| 0.11 | 2026/11/27 | 吉田悠作 | 第0章の記述を修正 |
| 0.12 | 2026/11/27 | 吉田悠作 | 第1章の記述を修正 |
| 0.13 | 2026/11/27 | 吉田悠作 | 第2章の記述を修正 |
| 0.14 | 2026/11/27 | 吉田悠作 | 第3章の記述を修正 |
| 0.15 | 2026/11/27 | 吉田悠作 | 第4章の記述を修正 |
| 0.16 | 2026/11/27 | 中西洸 | 第5章の記述を修正 |
| 0.17 | 2026/11/27 | 中西洸 | 第6章の記述を修正 |
| 0.18 | 2026/11/27 | 吉田悠作 | 第1章の画像を修正 |
| 0.19 | 2026/11/27 | 中西洸 | 第4章の画像を修正 |
| 0.20 | 2026/11/27 | 中西洸 | 第5章の画像を修正 |
| 0.21 | 2026/12/02 | 中西洸 | 改版履歴の体裁を調整 |
| 0.22 | 2026/12/02 | 中西洸 | 0章の文言を修正 |
| 0.23 | 2026/12/02 | 中西洸 | 1章の画像の修正、追加 |
| 0.24 | 2026/12/02 | 中西洸 | 2章の文言を修正 |
| 0.25 | 2026/12/02 | 中西洸 | 3章の記述を修正 |
| 0.26 | 2026/12/02 | 中西洸 | 4章に手順を追加、文言を修正 |
| 0.27 | 2026/12/02 | 中西洸 | 4章のコードを修正 |
| 0.28 | 2026/12/02 | 中西洸 | 5章のコードを修正、文言を修正 |
| 0.29 | 2026/12/02 | 中西洸 | 6章の文言を修正 |
| 0.30 | 2026/12/02 | 中西洸 | 7章の文言を修正 |
| 0.31 | 2026/12/03 | 中西洸 | 2章ボーレートの説明を修正 |
| 0.32 | 2026/12/03 | 中西洸 | 3章関数の説明を修正 |
| 0.33 | 2026/12/03 | 中西洸 | 4章検証と書込みに確認画像を追加 |
| 0.34 | 2026/12/03 | 髙瀨彩斗 | 4章のプログラム修正 |
| 0.35 | 2026/12/03 | 中西洸 | 5章検証と書込みに確認画像を追加 |
| 0.36 | 2026/12/03 | 髙瀨彩斗 | 5章のプログラム修正 |
| 0.37 | 2026/12/03 | 中西洸 | 6章ウォッチ式の画像追加 |
| 0.38 | 2026/12/03 | 髙瀨彩斗 | 6章プログラム修正 |
| 0.39 | 2026/12/03 | 中西洸 | 7章にインストール関連の内容追加 |
| 0.40 | 2026/12/04 | 中西洸 | 3章の文言を修正 |
| 0.41 | 2026/12/07 | 中西洸 | 0章の文言を修正 |
| 0.42 | 2026/12/07 | 中西洸 | 1章に日付を追加 |
| 0.43 | 2026/12/07 | 中西洸 | 2章にシリアルモニタの説明追加 |
| 0.44 | 2026/12/07 | 中西洸 | 2章の動作確認手順を修正 |
| 0.45 | 2026/12/07 | 中西洸 | 3章の文言を修正 |
| 0.46 | 2026/12/07 | 髙瀨彩斗 | 4章の手順を修正 |
| 0.47 | 2026/12/07 | 髙瀨彩斗 | 5章の手順を修正 |
| 0.48 | 2026/12/07 | 髙瀨彩斗 | 5章のプログラムを修正 |
| 0.49 | 2026/12/07 | 髙瀨彩斗 | 6章の画像を修正 |
| 0.50 | 2026/12/10 | 髙瀨彩斗 | 0章の文言を修正 |
| 0.51 | 2026/12/10 | 髙瀨彩斗 | 1章にバージョンを追記 |
| 0.52 | 2026/12/10 | 髙瀨彩斗 | 2章の手順を修正 |
| 0.53 | 2026/12/10 | 髙瀨彩斗 | 3章の loop 関数の説明を修正 |
| 0.54 | 2026/12/10 | 髙瀨彩斗 | 4章の文言を修正 |
| 0.55 | 2026/12/10 | 髙瀨彩斗 | 5章の文言を修正 |
| 0.56 | 2026/12/10 | 髙瀨彩斗 | 6章の文言を修正 |
| 0.57 | 2026/12/10 | 中西洸 | 6章の確認手順を修正 |
| 0.58 | 2026/12/14 | 中西洸 | 0章の文言を修正 |
| 0.59 | 2026/12/14 | 中西洸 | 1章のインストール手順を修正 |
| 0.60 | 2026/12/14 | 中西洸 | 2章の動作確認手順を修正 |
| 0.61 | 2026/12/14 | 中西洸 | 2章の誤記を修正 |
| 0.62 | 2026/12/14 | 髙瀨彩斗 | 3章のファイルの保存手順を追加 |
| 0.63 | 2026/12/14 | 髙瀨彩斗 | 4章の文言を修正 |
| 0.64 | 2026/12/14 | 髙瀨彩斗 | 5章の文言を修正 |
| 0.65 | 2026/12/14 | 髙瀨彩斗 | 6章の手順を修正 |
| 0.66 | 2026/12/14 | 髙瀨彩斗 | 6章の誤記を修正 |
| 0.67 | 2026/12/14 | 中西洸 | 7章の文言を修正 |
| 0.68 | 2026/12/14 | 中西洸 | 7章に画像を追加 |
| 0.69 | 2026/12/15 | 中西洸 | 4,5,6章の検証書き込み手順を修正 |
| 0.70 | 2026/12/15 | 髙瀨彩斗 | 1章の誤記を修正 |
| 0.71 | 2026/12/15 | 中西洸 | 1章に注意文を追加 |
| 0.72 | 2026/12/15 | 中西洸 | 2章の文言を修正 |
| 0.73 | 2026/12/15 | 中西洸 | 4章の文言を修正 |
| 0.74 | 2026/12/15 | 中西洸 | 5章の文言を修正 |
| 0.75 | 2026/12/15 | 中西洸 | 6章の文言を修正 |
| 0.76 | 2026/12/15 | 中西洸 | 1章の動作確認手順を追加 |
| 0.77 | 2026/12/15 | 髙瀨彩斗 | 4,5,6章のコードを修正 |
| 0.78 | 2026/12/16 | 髙瀨彩斗 | 0章の文言を修正 |
| 0.79 | 2026/12/15 | 髙瀨彩斗 | 1章のバージョンの誤記を修正 |
| 0.80 | 2026/12/15 | 髙瀨彩斗 | 3章のファイル命名に関する注意文を修正 |
| 0.81 | 2026/12/15 | 髙瀨彩斗 | 4,5,6章にシリアルモニタを開く手順を追加 |
| 0.82 | 2026/12/15 | 髙瀨彩斗 | 6章のデバッグ手順を修正 |
| 0.83 | 2026/12/18 | 中西洸 | リンク漏れの箇所を修正 |
| 0.84 | 2026/12/18 | 中西洸 | 1章のインストール時のウィンドウに関する注意文を追記 |
| 0.85 | 2026/12/18 | 髙瀨彩斗 | 4,5,6章のシリアルモニタのボーレート設定を修正 |
| 0.86 | 2026/12/18 | 中西洸 | 7章にCOMポートに関するトラブルシューティングを追加 |
---

## 0. 概要
この章では、この手順書でできること、手順を進めるうえで必要な機材・前提知識について記述する。

### 0.1 この手順書でできること
<!-- 読者がこの手順書を最後まで進めると何ができるようになるかを書く -->
この手順書は、 Arduino UNO R4 WiFi を使ったマイコンボードプログラミングの開発環境の構築手順と、プログラムの書き込み手順について記述する。<br>
手順書を最後まで読み進めることで、 Arduino UNO R4 WiFi のマイコンボード開発ができるようになる。<br>
なお、手順を進める中で問題が発生した場合や、操作に詰まった場合は、 [7. トラブルシューティング](#7-トラブルシューティング)を参照すること。

### 0.2 必要な機材
この節では、手順を進めるうえで必要な機材について記述する。

| 機材名 | 数量 | 用途 |
|---|---|---|
| Arduino UNO R4 WiFi | 1 台 | プログラムを書き込み実行・検証を行うボード |
| USB ケーブル( Type-C 、データ通信対応) | 1 本 | PC とボードを接続する。給電・書き込み・デバッグで使用する |
| タクトスイッチ | 1 個 | 押下されている・されていない状態をボードに送信する |
| ジャンパワイヤ(オス・メス) | 2 本 | タクトスイッチとボードを接続する |

### 0.3 前提知識・事前準備
<!-- 既存の Git/GitHub 運用・Redmine 運用を参考に、前提とする知識と準備を書く -->
この節では、手順書を進めるうえで必要な前提知識・事前準備について記述する。

- **前提知識**<br>
C++ の基礎知識を有していること。<br>
また、以下の Arduino のマイコンボードプログラミングの用語の意味を理解していること。<br>

    | 用語 | 説明 |
    | --- | --- |
    | スケッチ | Arduino のプログラム(.ino ファイル)のことを指す。<br>手順書の章・節の名前では **プロジェクト** と記述している。 |
    | 検証 | コードをマイコン用のプログラムに変換することを指す。<br>手順書の章・節の名前では **ビルド** と記述している。 |
    | 書き込み | 変換したプログラムをボードへ書き込むことを指す。 |
    | シリアルモニタ | ボードと PC 間で送受信される情報を確認するためのツールを指す。 <br>手順書の章・節の名前では **シリアルターミナル** と記述している。 |
    | ボードパッケージ | Arduino IDE 上でボードを動かすためのデバイスドライバやライブラリのことを指す。 |
    | ボードマネージャ | ボードパッケージを入れるための Arduino IDE の機能のことを指す。 |

- **事前準備**<br>
[0.2 必要な機材](#02-必要な機材)に記述されている機材を準備すること。<br>

---

## 1. 開発環境構築
この章では、開発環境の構築手順について記述する。<br>
>注意：インストール中に手順にないウィンドウが表示された場合、 [7. トラブルシューティング](#7-トラブルシューティング)を参照する。

### 1.1 ツールのインストール
この節では、Arduino IDE のインストール手順を記述する。<br>
また、この手順は 2026 年 12 月 18 日時点の最新のバージョンである Arduino IDE 2.3.11 での手順である。<br>

1. Arduino IDE のダウンロードページ (https://www.arduino.cc/en/software/) へアクセスする。<br>

1. 「Windows Win 10 or newer (64-bit)」 を選択する。<br>
    <img src="./images/u1_tool_install_01.png" width=40%><br>

1. 「DOWNLOAD」 を押下する。<br>
    <img src="./images/u1_tool_install_02.png" width=40%><br>

1. ダウンロードしたインストーラを実行する。<br>
    <img src="./images/u1_tool_install_03.png" width=60%><br>

1. ライセンス条項を確認し、 「同意する」 を押下する。<br>
    <img src="./images/u1_tool_install_04.png" width=40%><br>

1. インストールオプションの選択は変更せず、 「次へ」 を押下する。<br>
    <img src="./images/u1_tool_install_05.png" width=40%><br>

1. インストール先フォルダは変更せず、 「インストール」 を押下する。<br>
    <img src="./images/u1_tool_install_06.png" width=40%><br>

1. 「完了」 を押下する。<br>
    <img src="./images/u1_tool_install_07.png" width=40%><br>
    > 確認：「完了ボタン」押下後、ウィンドウが閉じたらインストールが完了したことが確認できる。<br>

### 1.2 ドライバのインストール
この節では、デバイスドライバのインストール手順を記述する。<br>
>注意：ここでは、インストール環境やセキュリティ設定により手順書に記載しているウィンドウが出ない場合がある。<br>
その場合は、該当手順を読み飛ばし、次の手順に進んでよい。

1. Arduino IDE を起動する。<br>

1. アクセス許可の確認画面が表示された場合、「許可」 を押下してアクセスを許可する。<br>
    <img src="./images/u1_driver_install_01.png" width=40%><br>

1. Adafruit Industries LLC ポート (発行元: Adafruit Industries ) のインストール確認画面が表示された場合、「インストール」 を押下してインストールする。<br>
    <img src="./images/u1_driver_install_02.png" width=60%><br>

1. Arduino USB Driver (発行元: Arduino srl ) のインストール確認画面が表示された場合、「インストール」 を押下してインストールする。<br>
    <img src="./images/u1_driver_install_03.png" width=60%><br>

1. Arduino USB Driver (発行元: Arduino SA ) のインストール確認画面が表示された場合、「インストール」 を押下してインストールする。<br>
    <img src="./images/u1_driver_install_04.png" width=60%><br>

1. Genuino USB Driver (発行元: Arduino LLC ) のインストール確認画面が表示された場合、「インストール」 を押下してインストールする。<br>
    <img src="./images/u1_driver_install_05.png" width=60%><br>

1. 「 File 」 を押下する。<br>
    <img src="./images/u1_driver_install_06.png" width=60%><br>

1. 「 Preferences... 」 を押下する。<br>
    <img src="./images/u1_driver_install_07.png" width=60%><br>

1. 「 Language 」 を日本語に変更する。<br>
    <img src="./images/u1_driver_install_08.png" width=60%><br>

1. 「 OK 」 を押下する。<br>
    <img src="./images/u1_driver_install_09.png" width=60%><br>
    > 確認:Arduino IDE のメニューが日本語で表示されれば、Arduino IDE の初期設定が完了したことが確認できる。<br><img src="./images/u1_driver_install_japanese_check.png" width=40%><br>


1. ボードのアイコンを押下する。<br>
    <img src="./images/u1_driver_install_11.png" width=60%><br>

1. 「検索をフィルタ…」 の入力欄に **Arduino UNO R4 Boards** と入力する。<br>
    <img src="./images/u1_driver_install_12.png" width=60%><br>

1. フィルタで表示された 「Arduino UNO R4 Boards」 の下にある 「インストール」 を押下する。<br>
インストールするバージョンは 2026 年 12 月 18 日時点の最新のバージョンである 1.6.0 を選択する。<br>
    <img src="./images/u1_driver_install_13.png" width=60%><br>

1. Arduino ユニバーサル シリアル バス デバイス (発行元: Arduino SA ) のインストール確認画面が表示された場合、「インストール」 を押下してインストールする。<br>
    <img src="./images/u1_driver_install_14.png" width=60%><br>
    > 確認:Arduino IDE の出力に 「Platform arduino:renesas_uno@1.6.0 installed」 と表示されれば、デバイスドライバのインストールが完了したことが確認できる。<br><img src="./images/u1_driver_install_boards_check.png" width=40%>

### 1.3 インストールできたことの確認
この節では、ツールとデバイスドライバがインストールできたことの確認をする。<br>

1. コントロールパネルを開く。<br>
    <img src="./images/u1_install_check_01.png" width=40%><br>

1. 「プログラム」 を押下する。<br>
    <img src="./images/u1_install_check_02.png" width=40%><br>

1. 「プログラムと機能」 を押下する。<br>
    <img src="./images/u1_install_check_03.png" width=40%><br>

1. 一覧から「Arduino IDE」 を探す。<br>
    <img src="./images/u1_install_check_04.png" width=40%><br>
    > 確認:一覧に「Arduino IDE」があれば、Arduino IDE のインストールが成功したことが確認できる。<br>

1. 開発 PC の USB ポートに Arduino UNO R4 WiFi を USB ケーブルを用いて接続する。<br>

1. Arduino IDE を起動する。<br>
    <img src="./images/u1_install_check_05.png" width=60%><br>

1. 「ボードを選択」を押下する。<br>
    <img src="./images/u1_install_check_boards.png" width=60%><br>

1. 「Arduino UNO R4 WiFi」を押下する。<br>
    <img src="./images/u1_install_check_choice.png" width=60%><br>
    >注意：ポートは USB ケーブルで接続している COM が出るため、画像と異なる COM 番号でも問題ない。

1. 「ツール」 を押下する。<br>
    <img src="./images/u1_install_check_06.png" width=60%><br>

1. 「ボード情報を取得」 を押下する。<br>
    <img src="./images/u1_install_check_07.png" width=60%><br>

1. ボード情報を確認する。<br>
    <img src="./images/u1_install_check_08.png" width=40%><br>
    > 確認:「BN: Arduino UNO R4 WiFi」 と表示されれば、デバイスドライバのインストールが成功したことが確認できる。<br>

## 2. シリアルターミナルの使い方
この章では、シリアルターミナルの使い方について記述する。

### 2.1 使用するツールと接続方法
Arduino IDE にはシリアルターミナルである、**シリアルモニタ**が標準搭載されている。<br>
本手順書ではシリアルモニタを使用する。<br>

### 2.2 通信設定(ポート、ボーレートなど)
この節では、シリアルモニタの通信設定の手順を記述する。

1. 開発 PC の USB ポートに Arduino UNO R4 WiFi を USB ケーブルを用いて接続する。<br>

1. シリアルモニタのアイコンを押下する。<br>
    <img src="./images/u1_serial_terminal_monitor_2.png" width=60%><br>

1. 赤線で囲った箇所を押下する。<br>
    <img src="./images/u1_serial_terminal_baud.png" width=60%><br>

1. 任意の baud を選択する。<br>
    <img src="./images/u1_serial_terminal_choice.png" width=60%><br>

    >確認：選択した baud が表示されていることが確認できる。<br>
<img src="./images/u1_serial_terminal_check.png" width=50%><br>

### 2.3 動作確認
[4.3 題材 3 : UART 出力](#43-題材3uart出力)の実施をもってシリアル通信の動作確認とするため、この節では動作確認を行う必要はない。

## 3. プロジェクト作成
この章では、新規プロジェクトの作成手順、フォルダ・ファイル構成、主要な関数の役割について記述する。

### 3.1 新規プロジェクトの作成
プロジェクトは、Arduino IDE において「スケッチ」にあたる。<br>
この節では、 Arduino IDE におけるスケッチの新規作成手順について記述する。

1. Arduino IDE を起動する。<br>

1. 「ファイル」を押下する。<br>
    <img src="./images/u1_sketch_create_01.png" width=60%><br>

1. 「新規スケッチ」を押下する。<br>
    <img src="./images/u1_new_sketch_create_02.png" width=60%><br>

1. 新しく開かれたスケッチで「ファイル」を押下する。<br>
    <img src="./images/u1_sketch_create_01.png" width=60%><br>

1. 「名前を付けて保存...」を押下する。<br>
    <img src="./images/u1_sketch_create_02.png" width=60%><br>

1. 任意の保存先を選び、「ファイル名」を保存したい名前に変更する。<br>
    <img src="./images/u1_sketch_create_03.png" width=60%><br>
    > 注意:ファイル名に全角文字を使うことはできない。またファイル名の先頭にアンダースコア以外の記号は使用できず、ファイル名の文字数は 63 文字以内であること。以上のルールに抵触した場合は手順7実施時に警告のダイアログが出る。<br>
    <img src="./images/u1_sketch_warning.png" width=25%><br>

1. 「保存」を押下する。<br>
    <img src="./images/u1_sketch_create_04.png" width=60%><br>
    > 確認:保存先フォルダに入力した「ファイル名」と同名のフォルダと、そのフォルダの中に .ino ファイルがあればスケッチの作成が成功したことが確認できる。

### 3.2 プロジェクトの構成(フォルダ・ファイルの役割)
この節では、スケッチを作成した際に生成されるフォルダ・ファイル構成を記述する。

例) **sketch_sample** という名前でスケッチを作成した場合
```
(任意の保存先フォルダ)
  └─sketch_sample            ← スケッチフォルダ
      └─sketch_sample.ino    ← ソースファイル
```
また、スケッチ作成時に、スケッチ内に setup() 関数と loop() 関数が自動で置かれる。<br>
これらの関数の役割を以下に記述する。<br>
| 関数名 | 役割 |
|---|---|
| setup() | プログラム開始時に一度だけ呼ばれる初期化関数。入出力ピンの設定、シリアル通信の初期化などに使用する。 |
| loop() | setup() 関数実行後に呼ばれる、メインとなる処理を行う関数。当関数の実行終了後に、再び呼ばれる。 |

## 4. コーディング・ビルド・書込み(RTOSなし)
この章では、RTOS を使用しないコーディング・ビルド・書き込みを題材を用いて記述する。
<!-- 各題材の節は「作るもの → 配線 → プログラム → ビルドと書込み → 動作確認」の順で書く -->

### 4.1 題材1:LED点滅
この節では、 LED を 0.5 秒ごと点滅させるプログラムを実装する。

- **配線**<br>
この節の題材では配線不要。<br>
- **プログラム**<br>
  1. 開発 PC の USB ポートに Arduino UNO R4 WiFi を USB ケーブルを用いて接続する。<br>

  1. スケッチの新規作成をする( [3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の、手順 1,2,3 を参照)。<br>

  1. スケッチを次のコードに書き換える。<br>
      ```c
      const int ledPin = LED_BUILTIN;    // ボードに標準搭載されているLEDのピン番号

      void setup() {
        pinMode(ledPin, OUTPUT);   // LED_BUILTINを出力モードに設定
      }

      void loop() {
        digitalWrite(ledPin, HIGH);    // LEDを点灯(HIGHは電圧を5Vにする)   
        delay(500);                    // 0.5秒間(500ms)待つ
        digitalWrite(ledPin, LOW);     // LEDを消灯(LOWは電圧を0Vにする)
        delay(500);                    // 0.5秒間(500ms)待つ
      }
      ```

- **ビルドと書込み**<br>
1. 「検証」を押下する。<br>
<img src="./images/u1_serial_terminal_02.png" width=60%><br>
    > 確認: Arduino IDE の右下に「コンパイル完了」と表示されれば検証が成功したことが確認できる。<br><img src="./images/u1_serial_terminal_build.png" width=40%><br>

1. 「書き込み」を押下する。<br>
<img src="./images/u1_serial_terminal_03.png" width=60%><br>
    > 確認: Arduino IDE の右下に「書き込み完了」と表示されれば書き込みが成功したことが確認できる。<br><img src="./images/u1_serial_terminal_weite.png" width=40%><br>

- **動作確認**<br>
  Arduino UNO R4 WiFi の LED (画像の赤枠)を確認する。<br>
      <img src="./images/u1_cording_led.png" width=30%><br>
    > 確認: LED が 0.5 秒ごとに点滅していれば動作が期待通りであることが確認できる。<br>

### 4.2 題材2:ボタン入力
この節では、タクトスイッチを押下している間だけ LED を点灯させるプログラムを実装する。

- **配線**<br>
  画像の赤線部分のようにボードの D2 と GND にジャンパワイヤを配線してタクトスイッチを接続する。<br>
      <img src="./images/u1_cording_wiring.png" width=30%><br>

- **プログラム**<br>
  1. 開発 PC の USB ポートに Arduino UNO R4 WiFi を USB ケーブルを用いて接続する。<br>

  1. スケッチの新規作成をする( [3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の、手順 1,2,3 を参照)。<br>

  1. スケッチを次のコードに書き換える。<br>
      ```c
      const int buttonPin = D2;         // ボタン入力を受け付けるピン番号
      const int ledPin = LED_BUILTIN;   // ボードに標準搭載されているLEDのピン番号
      const int LED_OFF = 0;            // LEDが消灯する状態
      const int LED_ON = 1;             // LEDが点灯する状態
      const int BUTTON_OFF = 1;         // ボタンが押下されていない状態
      const int BUTTON_ON = 0;          // ボタンが押下されている状態
      
      void setup() {
        pinMode(buttonPin, INPUT_PULLUP);   // D2を入力モード(内部プルアップ抵抗有効)に設定
        pinMode(ledPin, OUTPUT);            // LED_BUILTINを出力モードに設定
      }
      
      void loop() {
        if(digitalRead(buttonPin) == BUTTON_ON) {   // ボタンが押下されている
          digitalWrite(ledPin, LED_ON);         // LEDを点灯(LED_ONは電圧を5Vにする)
        }
        else {                                // ボタンが押下されていない
          digitalWrite(ledPin, LED_OFF);          // LEDを消灯(LED_OFFは電圧を0Vにする)
        }
      }
      ```

- **ビルドと書込み**<br>
  検証と書き込みを行う( [4.1 題材 1 : LED 点滅](#41-題材1led点滅)の、**ビルドと書込み**の手順を参照)。<br>

- **動作確認**<br>
  1. Arduino UNO R4 WiFi の LED (画像の赤枠)を確認する。<br>
      <img src="./images/u1_cording_led.png" width=30%><br>
      > 確認: LED が消灯していれば動作が期待通りであることが確認できる。<br>

  1. ボードに接続したタクトスイッチを押下している状態にする。<br>

  1. Arduino UNO R4 WiFi の LED (画像の赤枠)を確認する。<br>
      <img src="./images/u1_cording_led.png" width=30%><br>
      > 確認: LED が点灯していれば動作が期待通りであることが確認できる。<br>

### 4.3 題材3:UART出力
この節では、タクトスイッチを押下した回数をパソコンに表示させるプログラムを実装する。<br>

- **配線**<br>
  タクトスイッチを接続する( [4.2 題材 2 :ボタン入力](#42-題材2ボタン入力)の、**配線**の手順を参照)。

- **プログラム**<br>
  1. 開発 PC の USB ポートに Arduino UNO R4 WiFi を USB ケーブルを用いて接続する。<br>

  1. スケッチの新規作成をする( [3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の、手順 1,2,3 を参照)。<br>

  1. スケッチを次のコードに書き換える。<br>
      ```c
      const int buttonPin = D2;           // ボタン入力を受け付けるピン番号
      const int BUTTON_OFF = 1;           // ボタンが押下されていない状態
      const int BUTTON_ON = 0;            // ボタンが押下されている状態
      const int SERIAL_SPEED = 9600;    // シリアル通信速度

      int buttonState = BUTTON_OFF;       // 今のボタンの状態
      int lastButtonState = BUTTON_OFF;   // 前回のボタンの状態
      int pushCount = 0;                  // ボタンが押下された回数のカウント

      void setup() {
        Serial.begin(SERIAL_SPEED);         // シリアル通信速度を9600bpsに設定
        pinMode(buttonPin, INPUT_PULLUP);   // 押下していないときの状態をLOWに固定
      }

      void loop() {
        buttonState = digitalRead(buttonPin);       // ボタン入力を受け付ける
        if(buttonState == BUTTON_ON){               // ボタンが押下されているなら
          if(buttonState != lastButtonState){       // ボタンの状態が前回と異なるなら
            pushCount++;                            // pushCountを+1する
            Serial.print("ボタンを押した回数 : ");   // "ボタンを押下した回数： "という文字列をシリアル出力する
            Serial.println(pushCount, DEC);         // pushCountを10進数でシリアル出力する
          }
        }
        lastButtonState = buttonState;              // 前回のボタン状態を保持
        delay(10);                                  // ボタンのチャタリング対策として0.01秒間(10ms)待つ
      }
      ```

- **ビルドと書込み**<br>
  検証と書き込みを行う( [4.1 題材 1 : LED 点滅](#41-題材1led点滅)の、**ビルドと書込み**の手順を参照)。<br>

- **動作確認**<br>
  1. プログラムとシリアルモニタの baud を合わせる。ここでは 9600 に設定する( [2.2 通信設定](#22-通信設定ポートボーレートなど)の手順 2,3,4 を参照)。

  1. ボードに接続したタクトスイッチを押下する。<br>

  1. シリアルモニタを確認する。<br>
      <img src="./images/u1_cording_serial.png" width=60%><br>
      > 確認: タクトスイッチを押下する度に押下した回数が出力されれば動作が期待通りであることが確認できる。<br>

### 4.4 題材4:タイマ割込み
この節では、タイマの割込みで LED を点滅させるプログラムを実装する。

- **配線**<br>
この節の題材では配線不要。<br>
- **プログラム**<br>
  1. 開発 PC の USB ポートに Arduino UNO R4 WiFi を USB ケーブルを用いて接続する。<br>

  1. スケッチの新規作成をする( [3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の、手順 1,2,3 を参照)。<br>

  1. スケッチを次のコードに書き換える。<br>
      ```c
      #include <FspTimer.h>   // タイマ割り込みに必要

      const int ledPin = LED_BUILTIN;   // ボードに標準搭載されているLEDのピン番号
      const int LED_OFF = 0;            // LEDが消灯する状態
      const int LED_ON = 1;             // LEDが点灯する状態

      bool interrupt = false;           // 割り込みフラグ

      FspTimer timer;   // FspTimerクラスのオブジェクト化

      void timerCallback(timer_callback_args_t *p_args)   // タイマ割り込みのコールバック関数
      {
        interrupt = true;   // 割り込みフラグをtrue
      }

      void setup() {
        pinMode(ledPin, OUTPUT);    // LED_BUILTINを出力モードに設定

        uint8_t timerType;      // タイマの種類
        int8_t timerChannel;    // タイマのチャンネル番号
        bool result;            // 各処理の成功・失敗

        timerChannel = FspTimer::get_available_timer(timerType);    // 使用可能なタイマとチャンネル番号を取得
        if (timerChannel < 0) {                                     // 取得失敗
          return;
        }

        result = timer.begin(       // タイマ設定(1秒周期で動作)
            TIMER_MODE_PERIODIC,    // 周期的に動作するモード
            timerType,              // 使用するタイマの種類
            timerChannel,           // 使用するチャンネル番号
            1.0,                    // タイマの周波数
            50.0,                   // デューティ比
            timerCallback           // 割り込み時に呼び出す関数
        );

        if (result == false) {    // 取得失敗
          return;
        }
                
        result = timer.setup_overflow_irq();    // 割り込み優先度設定
        if (result == false) {                  // 設定失敗
          return;
        }
            
        result = timer.open();    // タイマオープン
        if (result == false) {    // オープン失敗
          return;
        }

        result = timer.start();   // タイマ開始
        if (result == false) {    // 開始失敗
          return;
        }
      }

      void loop() {
        if (interrupt) {        // タイマ割り込み発生
          interrupt = false;    // 割り込みフラグをfalse

          if(digitalRead(ledPin) == LED_ON) {   // LEDが点灯している
            digitalWrite(ledPin, LED_OFF);        // LEDを消灯(LED_OFFは電圧を0Vにする)
          }
          else {                          // LEDが消灯している
            digitalWrite(ledPin, LED_ON);   // LEDを点灯(LED_ONは電圧を5Vにする)
          }
        }
      }
      ```

- **ビルドと書込み**<br>
  検証と書き込みを行う( [4.1 題材 1 : LED 点滅](#41-題材1led点滅)の、**ビルドと書込み**の手順を参照)。<br>

- **動作確認**<br>
  Arduino UNO R4 WiFi の LED (画像の赤枠)を確認する。<br>
  <img src="./images/u1_cording_led.png" width=30%><br>
  > 確認: LED が 1 秒ごとに点滅していれば動作が期待通りであることが確認できる。<br>

## 5. コーディング・ビルド・書込み(FreeRTOS)
この章では、 FreeRTOS の導入方法、および FreeRTOS を使用したコーディング・ビルド・書き込みを、題材を用いて記述する。<br>

### 5.1 FreeRTOSの導入・設定
この節では、 FreeRTOS の導入・設定を行う。<br>
Arduino UNO R4 Boards のボードパッケージには FreeRTOS がすでに入っているため、追加でインストールは不要。<br>

### 5.2 題材5:複数タスク
この節では、LED を 0.5 秒ごとに点滅させながらタクトスイッチを押下した回数をカウントするプログラムを実装する。<br>

- **配線**<br>
  タクトスイッチを接続する( [4.2 題材 2 :ボタン入力](#42-題材2ボタン入力)の、**配線**の手順を参照)。

- **プログラム**<br>
  1. 開発 PC の USB ポートに Arduino UNO R4 WiFi を USB ケーブルを用いて接続する。<br>

  1. スケッチの新規作成をする( [3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の、手順 1,2,3 を参照)。<br>

  1. スケッチを次のコードに書き換える。<br>
      ```c
      #include <Arduino_FreeRTOS.h>    // FreeRTOSを使うために必要

      void LedTask(void *pvParameters);       // LedTask関数の宣言
      void ButtonTask(void *pvParameters);    // ButtonTask関数の宣言

      const int ledPin = LED_BUILTIN;   // ボードに標準搭載されているLEDのピン番号
      const int buttonPin = D2;         // ボタン入力を受け付けるピン番号
      const int LED_OFF = 0;            // LEDが消灯する状態
      const int LED_ON = 1;             // LEDが点灯する状態
      const int BUTTON_OFF = 1;         // ボタンが押下されていない状態
      const int BUTTON_ON = 0;          // ボタンが押下されている状態
      const int SERIAL_SPEED = 9600;    // シリアル通信速度
      const int DELAY_TIME = 500;       // 遅延時間
      const int CHATTER_TIME = 10;      // チャタリング抑制時間

      int buttonState = HIGH;           // 今のボタンの状態
      int lastButtonState = HIGH;       // 前回のボタンの状態
      int pushCount = 0;                // ボタンが押下された回数のカウント

      void setup() {
        Serial.begin(SERIAL_SPEED);         // シリアル通信速度を9600bpsに設定
        pinMode(buttonPin, INPUT_PULLUP);   // D2を入力モード(内部プルアップ抵抗有効)に設定
        pinMode(ledPin, OUTPUT);            // LED_BUILTINを出力モードに設定

        xTaskCreate(    // タスクを作る
          LedTask,      // 関数名を指定
          "LedTask",    // タスクの名前
          128,          // タスクのスタックサイズ
          NULL,         // タスクに渡す引数
          2,            // タスクの優先度
          NULL          // 作成したハンドルの格納場所
        );

        xTaskCreate(      // タスクを作る
          ButtonTask,     // 関数名を指定
          "ButtonTask",   // タスクの名前
          128,            // タスクのスタックサイズ
          NULL,           // タスクに渡す引数
          1,              // タスクの優先度
          NULL            // 作成したハンドルの格納場所
        );

        vTaskStartScheduler();    // タスクを実行
      }

      void loop(){
        // 使用しない
      }

      void LedTask(void *pvParameters) {
        while(1){
          digitalWrite(ledPin, LED_ON);  // LEDを点灯(LED_ONは電圧を5Vにする)
          delay(DELAY_TIME);             // 0.5秒間(500ms)待つ
          digitalWrite(ledPin, LED_OFF); // LEDを消灯(LED_OFFは電圧を0Vにする)
          delay(DELAY_TIME);             // 0.5秒間(500ms)待つ
        }
      }

      void ButtonTask(void *pvParameters) {
        while(1){
          buttonState = digitalRead(buttonPin);         // ボタン入力を受け付ける
            if(buttonState == BUTTON_ON){               // ボタンが押下されているなら
              if(buttonState != lastButtonState){       // ボタンの状態が前回と異なるなら
                pushCount++;                            // pushCountを+1する
                Serial.print("ボタンを押した回数： ");   // "ボタンを押下した回数： "という文字列をシリアル出力する
                Serial.println(pushCount, DEC);         // pushCountを10進数でシリアル出力する
              }
            }
          lastButtonState = buttonState;              // 前回のボタン状態を保持
          delay(CHATTER_TIME);                        // ボタンのチャタリング対策として0.01秒間(10ms)待つ
        }
      }
      ```
- **ビルドと書込み**<br>
  検証と書き込みを行う( [4.1 題材 1 : LED 点滅](#41-題材1led点滅)の、**ビルドと書込み**の手順を参照)。<br>

- **動作確認**<br>
  1. プログラムとシリアルモニタの baud を合わせる。ここでは 9600 に設定する( [2.2 通信設定](#22-通信設定ポートボーレートなど)の手順 2,3,4 を参照)。

  1. Arduino UNO R4 WiFi の LED (画像の赤枠)を確認する。<br>
  <img src="./images/u2_cording_led.png" width=30%><br>

  1. シリアルモニタを確認する。<br>
  <img src="./images/u2_cording_serial.png" width=60%><br>

  1. ボードに接続したタクトスイッチを押下する。<br>
      > 確認: LED が 0.5 秒ごとに点滅しながら、タクトスイッチを押下した回数がシリアルモニタに表示されることが確認できる。<br>

### 5.3 題材6:タスク間通信
この節では、0.5 秒間隔で点滅している LED を、タクトスイッチを押下することで 0.1 秒間隔の点滅に切り替えるプログラムを実装する。<br>

- **配線**<br>
  タクトスイッチを接続する( [4.2 題材 2 :ボタン入力](#42-題材2ボタン入力)の、**配線**の手順を参照)。

- **プログラム**<br>
  1. 開発 PC の USB ポートに Arduino UNO R4 WiFi を USB ケーブルを用いて接続する。<br>

  1. スケッチの新規作成をする( [3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)の、手順 1,2,3 を参照)。<br>

  1. スケッチを次のコードに書き換える。<br>
      ```c
      #include <Arduino_FreeRTOS.h>    // FreeRTOSを使うために必要

      QueueHandle_t blinkQueue;    // キューのハンドルを取得

      void ButtonTask(void *pvParameters);    // ButtonTask関数の宣言
      void LedTask(void *pvParameters);       // LedTask関数の宣言

      const int buttonPin = D2;         // ボタン入力を受け付けるピン番号
      const int ledPin = LED_BUILTIN;   // ボードに標準搭載されているLEDのピン番号
      const int LED_OFF = 0;            // LEDが消灯する状態
      const int LED_ON = 1;             // LEDが点灯する状態
      const int BUTTON_OFF = 1;         // ボタンが押下されていない状態
      const int BUTTON_ON = 0;          // ボタンが押下されている状態
      const int SLOW_BLINK = 0;         // 遅い点滅間隔
      const int FAST_BLINK = 1;         // 早い点滅間隔

      void setup() {
        blinkQueue = xQueueCreate(1, sizeof(int));   // int型が1つ入るキューを作成

        pinMode(buttonPin, INPUT_PULLUP);   // D2を入力モード(内部プルアップ抵抗有効)に設定
        pinMode(ledPin, OUTPUT);            // LED_BUILTINを出力モードに設定

        xTaskCreate(      // タスクを作る
          ButtonTask,     // 関数名を指定
          "ButtonTask",   // タスクの名前
          128,            // タスクのスタックサイズ
          NULL,           // タスクに渡す引数
          2,              // タスクの優先度
          NULL            // 作成したハンドルの格納場所
        );

        xTaskCreate(      // タスクを作る
          LedTask,        // 関数名を指定
          "LedTask",      // タスクの名前
          128,            // タスクのスタックサイズ
          NULL,           // タスクに渡す引数
          1,              // タスクの優先度
          NULL            // 作成したハンドルの格納場所
        );  

        vTaskStartScheduler();    // タスクを実行
      }

      void loop(){
          // 使用しない
      }

      void ButtonTask(void *pvParameters){    // ボタンの押下でLEDの点滅間隔を変更する関数
        int buttonState = BUTTON_OFF;       // 今のボタンの状態
        int lastButtonState = BUTTON_OFF;   // 前回のボタンの状態
        int blinkMode = SLOW_BLINK;         // 点滅間隔

        while(1){
          buttonState = digitalRead(buttonPin);   // ボタンの状態を取得
            if(buttonState == BUTTON_ON){                 // ボタンが押下されていたら
              if(lastButtonState == BUTTON_OFF){          // 前回のボタンの状態が押下されていない状態だったら
                if(blinkMode == SLOW_BLINK){              // 点滅の間隔を切り替える
                  blinkMode = FAST_BLINK;                 // 前回がSLOW_BLINKだったらFAST_BLINKに切り替え
                }else{
                  blinkMode = SLOW_BLINK;                 // 前回がFAST_BLINKだったらSLOW_BLINKに切り替え
                }
              }
            }

          xQueueSend(blinkQueue, &blinkMode, 0);   // 点滅間隔を送る
          lastButtonState = buttonState;            // 今回のボタンの状態を保持

          vTaskDelay(pdMS_TO_TICKS(10));    // タスクを待ち状態にする
        }
      }

      void LedTask(void *pvParameters){   // LEDを点滅させる関数
        int blinkMode = SLOW_BLINK;     // 点滅間隔
        int ledTime = 500;     // 点灯と消灯の時間
        int ledState = LED_OFF;    // LEDの状態

        while(1){
          xQueueReceive(blinkQueue, &blinkMode, 0);    // 送られた点滅間隔を受け取る

          if (blinkMode == SLOW_BLINK){     // 受け取った点滅間隔から待ち時間を定める
            ledTime = 500;         // 点滅間隔がSLOW_BLINKなら500ミリ秒
          }else{
            ledTime = 100;         // 点滅間隔がFAST_BLINKなら100ミリ秒
          }

          if (ledState == LED_ON){   // LEDの状態を切り替える
            ledState = LED_OFF;      // 前回が点灯なら消灯に切り替え
          }else{
            ledState = LED_ON;       // 前回が消灯なら点灯に切り替え
          }
          
          digitalWrite(ledPin, ledState);        // LEDを点灯消灯させる
          vTaskDelay(pdMS_TO_TICKS(ledTime));    // 定めた時間待機する
        }
      }
      ```
- **ビルドと書込み**<br>
  検証と書き込みを行う( [4.1 題材 1 : LED 点滅](#41-題材1led点滅)の、**ビルドと書込み**の手順を参照)。<br>

- **動作確認**<br>
  1. Arduino UNO R4 WiFi の LED (画像の赤枠)を確認する。<br>
  <img src="./images/u2_cording_led.png" width=30%><br>

  1. ボードに接続したタクトスイッチを押下する。<br>
      > 確認: LED の点滅間隔が 0.5 秒から 0.1 秒に切り替わることが確認できる。<br>

## 6. デバッグ
この章では、デバッガを使ったデバッグ(6.4 にて解説)とシリアル出力を使ったデバッグ(6.5 にて解説)の両方の手順について記述する。<br>

### 6.1 デバッガの接続(配線図・写真)
マイコンボードがデバッグ機能を有しているので、Arduino IDE のデバッガを使用できる。<br>
そのため、追加でのデバッガの接続は不要。<br>

### 6.2 デバッグの開始
この節では、 Arduino IDE のデバッガを使ったデバッグの開始を行う。
> 注意：すでにデバッグを実行したいスケッチを開いてる場合は、手順 1,2,3 は必要ない。<br>
1. 「ファイル」を押下する。<br>
<img src="./images/u1_sketch_create_01.png" width=40%><br>

2. 「スケッチブック」を押下する。<br>
<img src="./images/u1_sketch_book_01.png" width=40%><br>

3. デバッグを実施したいスケッチを押下する。<br>
<img src="./images/u1_sketch_book_02.png" width=40%><br>

> 確認：新しくタブが開き、デバッグを実施したいスケッチが開いていることが確認できる。<br>

4. Arduino IDE の画面上部の「スケッチ」タブを押下する。<br>
<img src="./images/u2_debug_sketch.png" width=40%><br>

5. 「デバッグに最適化」を押下する。<br>
<img src="./images/u2_debug_optimaize.png" width=40%><br>

6. 画面上部の「ツール」タブを押下する。<br>
<img src="./images/u2_debug_tool.png" width=40%><br>

7. 「書き込み装置」を押下する。<br>
<img src="./images/u2_debug_programmer.png" width=40%><br>

8. 「ARM CMSIS-DAP compatible」を押下する。<br>
<img src="./images/u2_debug_ARMCMSIS-DAP.png" width=40%><br>

9. 検証と書き込みを行う( [4.1 題材 1 : LED 点滅](#41-題材1led点滅)の、**ビルドと書込み**の手順を参照)。<br>

10. 画面左上部の「デバッグの開始」ボタンを押下する。<br>
<img src="./images/u2_debug_startdebug.png" width=40%><br>

11. 画面左部から「デバッグ」タブが開き、青丸の数字 ① がついていることを確認する。<br>
<img src="./images/u2_debug_bluenum.png" width=40%><br>

> 確認：画面左部のデバッグのアイコンに青丸の数字 ① がつき、デバッグが開始していることが確認できる。<br>

12. 画面左部の「デバッグ」タブにある「停止」ボタンを押下する。<br>
<img src="./images/u2_debug_stop.png" width=40%><br>

> 確認：画面左部のデバッグのアイコンの青丸の数字 ① が消え、デバッグが終了していることが確認できる。<br>

### 6.3 ブレークポイント・ステップ実行
この節では、ブレークポイントの付与とステップ実行を行う。
1. 実行を止めたい行の行番号の左側を押下することで、ブレークポイントを付与する。<br>
<img src="./images/u2_debug_breakpoint.png" width=40%><br>

2. 画面左部の「デバッグ」タブにある「デバッグの開始」ボタンを押下する。<br>
<img src="./images/u2_debug_startdebugtub.png" width=40%><br>

> 確認：ブレークポイントを付与した箇所で実行が止まることが確認できる。<br>

3. 画面左部の「デバッグ」タブから「ステップオーバー」ボタンを押下する。<br>
<img src="./images/u2_debug_stepover.png" width=40%><br>

> 確認：手順2.で止まった所の次の行が実行されることが確認できる。<br>

4. 画面左部の「デバッグ」タブにある「停止」ボタンを押下する。<br>
<img src="./images/u2_debug_stop.png" width=40%><br>

### 6.4 変数・メモリ・レジスタの確認
この節では、デバッガを使用した変数・メモリ・レジスタの確認を行う。<br>
ここでは、例として [5.3 題材 6 ：タスク間通信](#53-題材6タスク間通信)で作成した**コード**を用いる。

#### 6.4.1 変数
変数タブから確認する方法とウォッチ式から確認する方法を記述する。<br>

#### 変数タブから確認する方法
1. 変数を確認したい箇所にブレークポイントを付与する( [6.3 ブレークポイント・ステップ実行](#63-ブレークポイントステップ実行)の、手順 1 を参照)。<br>
ここでは、例としてコード内の `buttonState` の箇所に付与する。

1. デバッグを開始する( [6.2 デバッグの開始](#62-デバッグの開始)の、手順 10 を参照)。<br>

1. 画面左側の「デバッグ」タブから「変数」タブを押下する。<br>
<img src="./images/u2_debug_variable.png" width=30%><br>

1. 「変数」タブ内の「 Local 」タブを押下する。<br>
<img src="./images/u1_debug_local.png" width=30%><br>

1. 「 Local 」タブ内に、実行中の関数内のローカル変数が表示されることを確認する。<br>
<img src="./images/u2_debug_local.png" width=30%><br>

1. タクトスイッチを押下しながら「続行」ボタンを押下する。<br>
<img src="./images/u1_debug_rerun.png" width=30%><br>
    >注意:手順 6 実行後、「 Local 」タブが閉じない場合は、もう一度タクトスイッチを押下しながら「続行」ボタンを押下する。

1. 再度「 Local 」タブを押下する。<br>
<img src="./images/u1_debug_local.png" width=30%><br>
    >確認：変数の値が変わっていることが確認できる。<br>
    <img src="./images/u1_debug_change_local.png" width=25%><br>

    >注意：Global タブおよび Static タブには、 Arduino コアやライブラリ内部の変数などが表示され、ユーザーが宣言した変数は表示されない場合がある。

#### ウォッチ式から確認する方法
変数タブに表示されない変数は、ウォッチ式に登録して確認することができる。<br>
1. 画面左側の「デバッグ」タブから「ウォッチ式」タブを押下する。<br>
<img src="./images/u1_debug_watch.png" width=30%><br>

1. 「 + 」ボタンを押下する。<br>
<img src="./images/u1_debug_watch_plas.png" width=30%><br>

1. 確認したい変数名を入力する。<br>
ここでは `buttonState` を入力する。<br>
<img src="./images/u1_debug_watch_input.png" width=40%><br>

1. 「 OK 」ボタンを押下する。<br>
<img src="./images/u1_debug_watch_ok1.png" width=40%><br>
    >確認：ウォッチ式タブの中に入力した変数があることが確認できる。<br>
    <img src="./images/u1_debug_watch_check.png" width=25%><br>

1. 変数を確認したい箇所にブレークポイントを付与する( [6.3 ブレークポイント・ステップ実行](#63-ブレークポイントステップ実行)の、手順 1 を参照)。<br>
ここでは、例としてコード内の `buttonState` の箇所に付与する。

1. デバッグを開始する( [6.2 デバッグの開始](#62-デバッグの開始)の、手順 10 を参照)。<br>

1. タクトスイッチを押下しながら「続行」ボタンを押下する。<br>
<img src="./images/u1_debug_watch_rerun.png" width=30%><br>
    >確認：変数の値が変わっていることが確認できる。<br>
    <img src="./images/u1_debug_watch_change.png" width=25%><br>

#### 6.4.2 メモリ
メモリの確認を行う。<br>
ここでは、デバッグコンソールにコマンドを入力して確認する方法を記述する。
1. メモリを確認したい箇所にブレークポイントを付与する( [6.3 ブレークポイント・ステップ実行](#63-ブレークポイントステップ実行)の、手順 1 を参照)。

1. デバッグを開始する( [6.2 デバッグの開始](#62-デバッグの開始)の、手順 10 を参照)。<br>

1. デバッグコンソールの入力欄に以下のコマンドを入力することで、変数のアドレスを 16 進数で取得する。<br>
※変数名の箇所にはアドレスを取得したい変数名を入力する。<br>
　ここでは `blinkMode` を入力する。
    ```
    p/x &変数名
    ```
    <img src="./images/u1_debug_console_input1.png" width=60%><br>
    >確認：指定した変数のアドレスが 16 進数で表示されることが確認できる。<br>
    <img src="./images/u1_debug_addres_check.png" width=60%><br>
    
    >注意：CPU のレジスタに保持されている場合などで、アドレスが取得できないことがある。<br>

1. デバッグコンソールの入力欄に以下のコマンドを入力することで、アドレスのメモリを表示する。<br>
※アドレスの箇所には、前の手順で取得したメモリを確認したい変数のアドレスを入力する。
    ```
    x/4bx アドレス
    ```
    <img src="./images/u1_debug_console_input1.png" width=60%><br>
    >確認：指定したアドレスのメモリが、 4 バイト分 16 進数で表示されることが確認できる。<br>
    <img src="./images/u1_debug_memory_output1.png" width=60%><br>

1. タクトスイッチを押下しながら「続行」ボタンを押下する。<br>
<img src="./images/u1_debug_watch_rerun.png" width=30%><br>

1. 再度メモリを確認する(本手順 3,4 を参照)。
    >確認：メモリの値が変わっていることが確認できる。<br>
    <img src="./images/u1_debug_memory_change.png" width=60%><br>

#### 6.4.3 レジスタ
CPU のレジスタの確認を行う。<br>
ここでは、デバッグコンソールにコマンドを入力して確認する方法を記述する。
1. レジスタを確認したい箇所にブレークポイントを付与する( [6.3 ブレークポイント・ステップ実行](#63-ブレークポイントステップ実行)の、手順 1 を参照)。

1. デバッグを開始する( [6.2 デバッグの開始](#62-デバッグの開始)の、手順 10 を参照)。<br>

1. デバッグコンソールの入力欄に以下のコマンドを入力することで、 CPU のレジスタ情報を取得する。<br>
    ```
    info registers
    ```
    <img src="./images/u1_debug_console_input1.png" width=60%><br>
    >確認：CPU のレジスタ情報が表示されることが確認できる。<br>
    <img src="./images/u1_debug_register.png" width=60%><br>

1. タクトスイッチを押下しながら「続行」ボタンを押下する。<br>
<img src="./images/u1_debug_watch_rerun.png" width=30%><br>

1. 再度レジスタを確認する(本手順 3 を参照)。
    >確認：レジスタの値が変わっていることが確認できる。<br>
    <img src="./images/u1_debug_register_change.png" width=60%><br>

### 6.5 シリアル出力によるデバッグ
この節では、シリアル出力によるデバッグを行う。<br>
今回は Serial 関数を使用することで、コードの実行がどこまで進んでいるか、<br>
変数の値がどうなっているかを [5.3 題材 6 ：タスク間通信](#53-題材6タスク間通信)で作成した**コード**を用いて確認する。

**Serial.print 関数**<br>
Serial.print 関数（シリアルモニタにデータを出力する関数）を使用し、シリアルモニタに関数の開始や変数の値をログとして出力することでデバッグを行う。

  1. プログラムとシリアルモニタの baud を合わせる。ここでは 9600 に設定する( [2.2 通信設定](#22-通信設定ポートボーレートなど)の手順 2,3,4 を参照)。

1. 題材6のコードを以下のように書き換える。
      ```c
      #include <Arduino_FreeRTOS.h>    // FreeRTOSを使うために必要

      QueueHandle_t blinkQueue;    // キューのハンドルを取得

      void ButtonTask(void *pvParameters);    // ButtonTask関数の宣言
      void LedTask(void *pvParameters);       // LedTask関数の宣言

      const int buttonPin = D2;         // ボタン入力を受け付けるピン番号
      const int ledPin = LED_BUILTIN;   // ボードに標準搭載されているLEDのピン番号
      const int LED_OFF = 0;            // LEDが消灯する状態
      const int LED_ON = 1;             // LEDが点灯する状態
      const int BUTTON_OFF = 1;         // ボタンが押下されていない状態
      const int BUTTON_ON = 0;          // ボタンが押下されている状態
      const int SLOW_BLINK = 0;         // 遅い点滅感覚
      const int FAST_BLINK = 1;         // 早い点滅感覚
      const int SERIAL_SPEED = 9600;    // シリアル通信速度
      const int DELAY_TIME = 1000;       // 遅延時間

      void setup() {
        Serial.begin(SERIAL_SPEED);       // シリアル通信速度を9600bpsに設定
        delay(DELAY_TIME);                // シリアル通信の接続を1秒間(1000ms)待つ
        Serial.println("start setup");    // デバッグ文

        blinkQueue = xQueueCreate(1, sizeof(int));   // int型が1つ入るキューを作成

        pinMode(buttonPin, INPUT_PULLUP);   // D2を入力モード(内部プルアップ抵抗有効)に設定
        pinMode(ledPin, OUTPUT);            // LED_BUILTINを出力モードに設定

        xTaskCreate(      // タスクを作る
          ButtonTask,     // 関数名を指定
          "ButtonTask",   // タスクの名前
          128,            // タスクのスタックサイズ
          NULL,           // タスクに渡す引数
          2,              // タスクの優先度
          NULL            // 作成したハンドルの格納場所
        );

        Serial.println("create ButtonTask");    // デバッグ文

        xTaskCreate(      // タスクを作る
          LedTask,        // 関数名を指定
          "LedTask",      // タスクの名前
          128,            // タスクのスタックサイズ
          NULL,           // タスクに渡す引数
          1,              // タスクの優先度
          NULL            // 作成したハンドルの格納場所
        );

        Serial.println("create LedTask");   // デバッグ文

        vTaskStartScheduler();    // タスクを実行
      }

      void loop(){
          // 使用しない
      }

      void ButtonTask(void *pvParameters){    // ボタンの押下でLEDの点滅間隔を変更する関数
        Serial.println("start ButtonTask");   // デバッグ文

        int buttonState = BUTTON_OFF;       // 今のボタンの状態
        int lastButtonState = BUTTON_OFF;   // 前回のボタンの状態
        int blinkMode = SLOW_BLINK;           // 点滅間隔

        while(1){
          buttonState = digitalRead(buttonPin);   // ボタンの状態を取得
            if(buttonState == BUTTON_ON){                 // ボタンが押下されていたら
              if(lastButtonState == BUTTON_OFF){          // 前回のボタンの状態がHIGHだったら
                if(blinkMode == SLOW_BLINK){                // 点滅の間隔を切り替える
                  blinkMode = FAST_BLINK;                   // 前回がSLOW_BLINKだったらFAST_BLINKに切り替え
                  Serial.println("blinkMode FAST_BLINK");   // デバッグ文
                }else{
                  blinkMode = SLOW_BLINK;                   // 前回がFAST_BLINKだったらSLOW_BLINKに切り替え
                  Serial.println("blinkMode SLOW_BLINK");   // デバッグ文
                }
              }
            }

          xQueueSend(blinkQueue, &blinkMode, 0);   // 点滅間隔を送る
          lastButtonState = buttonState;            // 今回のボタンの状態を保持

          vTaskDelay(pdMS_TO_TICKS(10));    // タスクを待ち状態にする
        }
      }

      void LedTask(void *pvParameters){   // LEDを点滅させる関数
        Serial.println("start LedTask");   // デバッグ文

        int blinkMode = SLOW_BLINK;     // 点滅間隔
        int ledTime = 500;     // 点灯と消灯の時間
        int ledState = LED_OFF;    // LEDの状態

        while(1){
          xQueueReceive(blinkQueue, &blinkMode, 0);    // 送られた点滅間隔を受け取る

          if (blinkMode == SLOW_BLINK){     // 受け取った点滅間隔から待ち時間を定める
            ledTime = 500;         // 点滅間隔がSLOW_BLINKなら500ミリ秒
          }else{
            ledTime = 100;         // 点滅間隔がFAST_BLINKなら100ミリ秒
          }

          if (ledState == LED_ON){   // LEDの状態を切り替える
            ledState = LED_OFF;      // 前回が点灯なら消灯に切り替え
          }else{
            ledState = LED_ON;       // 前回が消灯なら点灯に切り替え
          }

          digitalWrite(ledPin, ledState);        // LEDを点灯消灯させる
          vTaskDelay(pdMS_TO_TICKS(ledTime));    // 定めた時間待機する
        }
      }
      ```
1. 検証と書き込みを行う( [4.1 題材 1 : LED 点滅](#41-題材1led点滅)の、**ビルドと書込み**の手順を参照)。<br>

1. シリアルモニタにデバッグ文が表示されることを確認する。<br>
<img src="./images/u2_debug_serialoutput.png" width=40%><br>

> 確認：シリアルモニタに「start setup」「create ButtonTask」「create LedTask」「start ButtonTask」「start LedTask」が出力され、その後タクトスイッチを押下するたびに"blinkMode FAST_BLINK"と"blinkMode SLOW_BLINK"が交互に出力されることが確認できる。

## 7. トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| ツールやドライバのインストール中に手順書に記載されていないウィンドウが表示される | インストール環境やセキュリティ設定によるもの | 自己判断で操作を進めず、表示内容を確認のうえ、担当者に確認する。 |
| ボードにプログラムを書き込めない | 書き込み時のタイムアウト | ボードのリセットボタンをすばやく 2 回押下してボードをリセットする。<br><img src="./images/u1_trable_reset.png" width=40%><br> |
| 書き込み時にポートに関するエラーが表示される | 別のアプリケーションが COM ポートに接続している可能性がある。<br>または、 COM ポートと USB ケーブルの接触不良によるもの | COM ポートが接続されているアプリケーションを終了し、 USB を抜き差ししたうえで、 Arduino IDE を再起動する。 |
| デバッグが開始できない | すでにほかのデバッグが実行中 | 実行中のデバッグをすべて終了し再度デバッグの開始ボタンを押下する。 |
| デバッグのステップ実行時に実行中の行の背景色が変わらない | フォルダに日本語が含まれていることによる動作不備 | 日本語の含まれないフォルダ名に変更する。 |

## 8. 参考資料

- Arduino UNO R4 WiFi ハードウェア仕様<br>
https://docs.arduino.cc/hardware/uno-r4-wifi/

- Arduino プログラミング言語仕様<br>
https://docs.arduino.cc/language-reference/

- Arduino UNO R4のFspTimerライブラリの使い方<br>
https://qiita.com/yasuhiro-k/items/93efb640aa12f3db9086

- Arduino公式 GitHub FspTimer.cpp（関数の実装）<br>
https://github.com/arduino/ArduinoCore-renesas/blob/main/cores/arduino/FspTimer.cpp

- Arduino公式 GitHub FspTimer.h（クラス定義）<br>
https://github.com/arduino/ArduinoCore-renesas/blob/main/cores/arduino/FspTimer.h

- FreeRTOS公式リファレンス<br>
https://www.freertos.org/Documentation/00-Overview

- Arduino UNO R4 WiFi のデバッグ<br>
https://docs.arduino.cc/tutorials/uno-r4-wifi/debugger/

<!-- ボード独自の追加章がある場合は、ここから「## 9. 〜」として追加する -->

<!--
  記述ルール(書きぶりを全章でそろえる)
  1. 見出し:章は「## 1. 開発環境構築」、節は「### 1.1 ツールのインストール」の形にする。
  2. 手順:番号付きリストで書き、1つの番号に1つの操作。文末は「〜する。」にそろえる。
  3. 確認:手順のあとに「> 確認:〜れば成功」と、成功したかどうかの判断方法を書く。
  4. 注意:まちがえやすい所は「> 注意:〜」と書く。
  5. 画像:画面操作にはスクリーンショットを付ける。images/ に置き、名前は担当番号から始める(例:p1_ext.png)。
  6. 図:処理の流れやタスクの関係は Mermaid で書く。配線は図か写真で、ピン番号と信号名を書く。
  7. プログラム:手順書の中にコードブロックで書き、日本語のコメントを付ける。
  8. バージョン:ツールと SDK のバージョンを書く。
  9. 用語:同じものは同じことばで書く。英数字は半角で、日本語との間に半角スペースを入れる。
  10. つまずいた点:第7章に必ず記録する。
-->