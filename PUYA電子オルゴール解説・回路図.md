
Welcome to the PUYA_orgel_SW_BTL wiki!

# 🧸 PUYAマイコン搭載 電子オルゴール基板 (SW_BTL)

本プロジェクトは先達の修理事例をリサーチし、その成果を共有する精神に基づき公開されています。安価なマイコン **PY32F002A** を使用し、外部メモリを実装しないことで省スペースと超低コスト化を追求した電子オルゴールプロジェクトです。各地のドクターが修理やカスタマイズに活用できるよう、回路図やソースコードが公開されています。

## 🌟 プロジェクトの概要と特徴

- **省エネ・省コスト**：電力消費効率に優れた BTL=3 出力で、100均のおにぎり容器に収まる省スペース設計。
- **特上レベルの音質**：SYSCLK 48MHz、PWM周期は 21μs、PWMステップ数 999 などの優れた設計。
- **豊かな音楽表現力**: オルゴール演奏は、約180曲の楽曲とエフェクト制御による豊かな音楽表現。
- **楽しく遊べる設計**：タクトSW、CVDタッチセンス、LED点滅をサポート。

## 🛠 仕様・動作パラメーター (技術情報)

- **orgel_SW_F002A_8_BTL**: 省スペースな8ピンパッケージ仕様。
- **orgel_SW_F002A_16_BTL**: 拡張性の高い16ピンパッケージ仕様。
- **音声出力モード**: PWMブリッジ出力によるBTL駆動をサポート。

## 📂 リポジトリの構成 (格納ファイル案内)

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :---- | :--- | :--- |
| **orgel1_4_260929** | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ、共通ファイルはビルド中に自動インクルードされるファイルあり要注意|
| ├── **orgel_SW_F002A_8_BTL/** | 8ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **orgel_SW_F002A_16_BTL/** | 16ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **Include/** | 共通のインクルード定義ファイル群 | 各種ヘッダーファイル（`.h`） |
| └── **tool_song/** | 曲データのインデックス処理用ツール | `sss.bat`、`ttt.bat` など |
| **apl_xxxx.c** | プロジェクト共通のアプリ機能ソースコード | アプリ機能別の処理ロジック |
| **common.c** | プロジェクト共通のコア処理ソースコード | 各ピン仕様共通の処理ロジック |
| **dev_xxxx.c** | 共通化のためのデバイス設定ソースコード | デバイス別の処理ロジック |
| **effect_XXXX.asm** | 内蔵効果音のソースコード | `effect_BLINKER.asm`、`effect_KANE.asm` など |
| **enve_XXXX.asm** | オルゴール曲の減衰波形データ | `enve_EXP.asm`、`enve_TREMOLO.asm`、`enve_VIB.asm` など |
| **func_xxxx.c** | プロジェクト共通の操作処理ソースコード | 操作別の処理ロジック |
| **onpu_XXXX.asm** | オルゴール曲の音符データ群 | `onpu_ANPANMAN.asm` 〜 `onpu_FURUSATO.asm` など多数の楽曲データ |
| **orgel.?** | オルゴールエンジン部 | `orgel.h`、`orgel.inc`、`orgel.c` |
| **pitch_XXXX.asm** | ピッチ制御のソースコード | `song_ANPANMAN.asm` 〜 `song_FURUSATO.asm` など多数の楽曲データ |
| **song_XXXX.asm** | オルゴール曲の設定ファイル群 | `song_ANPANMAN.asm` 〜 `song_FURUSATO.asm` など多数の楽曲データ |
| **voice_XXXX.c** | 内蔵音声のソースコード | `voice_WAN.c`、`voice_DAME.c`、`voice_CHIKO.c` などの短い音声データ |
| **wave_XXXX.asm** | オルゴール曲の音源波形データ | `wave_SIN14.asm`、`wave_RING3.asm`、`wave_SHEPARD.asm` など |


---

## 📊 回路図・基板レイアウト・プロトタイプ

新人ドクターを迎えてマイコン換装の技術も次世代への承継を念頭に、我流のやり方を見直しました。
初心者でも簡単に無料で新しい部品を使った回路が作れる「EasyEDA」というオンラインソフトと、日本語での導入チュートリアルを見つけました。
部品ライブラリに PY32F002A あり、基板レイアウトの練習がてら、オリジナル基板の発注までを一気通貫で体験してみました。

### ⚙ 回路図 (Circuit Schematic)
<p align="center">
  <img src="https://github.com/user-attachments/assets/f583e18f-b7db-4700-ba5c-98af3d5ab051" alt="回路図 (Circuit Schematic)" width="80%">
  <br>
  <em>▲ orgel_SW_F002A_16_BTL 回路図</em>
  <br>
  <br>
  <img src="https://github.com/user-attachments/assets/6af5f3b5-39c0-47ed-bab8-632e11de04d4" alt="回路図 (Circuit Schematic)" width="80%">
  <br>
  <em>▲ orgel_SW_F002A_8_BTL 回路図</em>
</p>
<br>

### 🗺 基板レイアウト (PCB Layout)


<p align="center">
  <!-- 表面と裏面の画像を横に並べたい場合は、2つのimgタグを連続して書きます -->
  <img src="https://github.com/user-attachments/assets/575b4ab1-3ec4-4659-802b-34ffa69fee4e" alt="基板レイアウト 表面" width="45%">
  <br>
  <em>▲ 基板レイアウト表面（上：EasyEDA画面 / 下：3Dイメージ）</em>
  <br>
  <br>
  <img src="https://github.com/user-attachments/assets/c7e3c0d4-2b7c-45d7-a99f-5bd0791f124b" alt="基板レイアウト 表面" width="45%">
  <img src="https://github.com/user-attachments/assets/63de5c29-9c4a-4214-aa15-116ae269ca57" alt="基板レイアウト ３D" width="45%">
  <br>
  <em>▲ 基板レイアウト表面（左：EasyEDA画面 / 右：3Dイメージ）</em>
  <br>
  <br>
  <img src="https://github.com/user-attachments/assets/1dcc09d1-b760-42a4-a1a4-fe760be0ac2b" alt="基板レイアウト 裏面" width="45%">
  <br>
  <em>▲ 基板レイアウト裏面（メッシュGNDノイズ対策仕様）</em>
  <br>
</p>



### 💡 プロトタイプで面実装（SMD）の練習
1. **手はんだ付けの練習**: 表面実装IC（PY32等）のはんだ付けには、フラックスを活用するのがコツです。
2. **CVDチューニング**: プロジェクトのメインソースでタッチセンスの微調整が可能。

<p align="center">
<img src="https://github.com/user-attachments/assets/e7f65155-3a3e-41f7-acee-d145ba4721b1" alt="260929_PWM_test" width="45%">
  <br>
  <br>
  <a href="https://github.com/user-attachments/files/33174356/CVD_tuning_Prototype.xlsx"> <img src="https://github.com/user-attachments/assets/5981b142-e56e-45d3-b08a-67aa292eb0ef" alt="261001_CVD_tuning" width="45%">
       <br>▶️ ここをクリックすると、エクセル表をダウンロードできる
</a>
  <br>
  <br>
  <a href="https://youtu.be/nDzyxNxgCoU?si=-bdgiRvxjjMFzNJV">
 <img src="https://github.com/user-attachments/assets/65468f8d-1609-4c43-92fb-1ea15366466a" alt="260930_prototype" width="45%">
       <br>▶️ YouTubeで動作確認動画を再生する
  </a>
</p>

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 更新情報
- **2026/9/28 (Rev 1.1)**: 一部バグ修正とアップデート。
- **2026/9/12*: 初版リリース。SW1、CdS、CVD0によるトリガー動作確認。

</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [PUYA電子オルゴールVer1_4 (ADPCMをサポート) - 名張市つつじが丘おもちゃ病院 ↗](https://tutujith.blog.fc2.com/blog-entry-1077.html)
- **解説ブログ**: [おもちゃ修理「電子カルテ」（ToyDr.わたなべ個人ブログ） ↗](https://blog.canpan.info/charts/archive/527)
- **開発環境・基板設計ツール**: Keil MDK uVision5 / EasyEDA STD / JLCPCB
- **EasyEDA チュートリアル**: [ 日本語での導入チュートリアル ↗ ](https://youtu.be/f1jv_B2dU3c?si=TX5pJxuUM355UPdr)
