Welcome to the PUYA_orgel_SW_BTL wiki!

> 💡 **Circuit Schematic Version Notice**
> 本ページは、オリジナル開発元（名張市つつじが丘おもちゃ病院様）の更新に基づき、**「SPIフラッシュのISP書き込み」対応する最新版との共通のピン割り当て・回路図**を掲載しています。
> 
> ※2026年10月14日以前の初期回路（旧プロトタイプ基板など）の情報は、こちらの [v1.0.0_Proto](https://github.com/ToyDr-W/PUYA_orgel_SW_BTL/wiki/v1.0.0_Proto) ページをご参照ください。
> 
> *Please refer to the [v1.0.0_Proto](https://github.com/ToyDr-W/PUYA_orgel_SW_BTL/wiki/v1.0.0_Proto) page for early circuit designs and legacy prototype boards used prior to October 14, 2026.
>


# 🧸 PUYAマイコン搭載 電子オルゴール基板 (SW_BTL)

本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。

## 🌟 プロジェクトの概要と特徴

安価なマイコン **PY32F002A** を使用し、外部メモリを実装しないことで省スペースと超低コスト化を追求した電子オルゴール単一モデルのプロジェクトです。
各地のドクターが修理やカスタマイズに活用できるよう、回路図やソースコードが公開されています。

> 💬 **オリジナル [開発元のブログ](https://tutujith.blog.fc2.com/blog-entry-91.html) から引用**  
> 「おもちゃに使われているＩＣやマイコンが壊れている場合は修理を諦めてしまうことが多いと思うが、つつじが丘おもちゃ病院ではＰＩＣ、ＡＶＲ、ＳＴＭ３２、Ｒ８Ｃ、ＣＨ３２Ｖ等の廉価な１チップマイコンを使って、その代替品を作っている。」


## 🛠 仕様・動作パラメーター (技術情報)
おもちゃの仕様に合わせて、ソースコード内のコメントアウトや設定値を調整して使用します。

- **F002A_8_BTL** : 8ピン `PY32F002A`を採用、おもちゃの効果音や周辺機能の制御を電子オルゴール単一モデルで再現する。
- **F002A_16_BTL** : 16ピン マトリクス含め多点SW入力、CdS光センサやCVDタッチセンスにも対応、周辺制御もカスタマイズ次第。
- **省エネ・省コスト**：電力消費効率に優れた `BTL=3`出力で電池２本での運用に好適、狭小なおもちゃケースに収まる省スペース設計。


## 📂 リポジトリの構成 (格納ファイル案内)

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :---- | :--- | :--- |
| **orgel1_4_261018** | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ（新）、共通ファイルはビルド中に自動インクルードされるファイルあり要注意|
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

初心者でも簡単に無料で新しい部品を使った回路が作れる「EasyEDA」というオンラインソフトを重宝しています。
部品ライブラリに PY32F002A あり、基板レイアウトの設計からオリジナル基板の発注までを一気通貫で実行できます。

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

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 本リポジトリの更新情報
- **2026/10/25**: v1.0.2 新版の 8ピン用の回路図・基板レイアウト例を `wiki/Home_draft` に追加更新
- **2026/10/25**: v1.0.1 改版作業用フォルダ `orgel1_4_261018/`を追加、`wiki/Home_draft` にフォルダ構成を下書き
- **2026/10/14**: v1.0.0 （GitHub開始時、安定版）

</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [ＰＵＹＡ電子オルゴールVer1_4（ＳＰＩフラッシュのＩＳＰ書き込みのサポート） ↗](https://tutujith.blog.fc2.com/blog-entry-1091.html)
- **開発環境・基板設計ツール**: Keil MDK uVision5 / EasyEDA STD / JLCPCB
