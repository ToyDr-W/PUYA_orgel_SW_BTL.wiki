Welcome to the PUYA_orgel_SW_BTL wiki!

> 💡 **Circuit Schematic Version Notice**
> 本ページは、オリジナル開発元（名張市つつじが丘おもちゃ病院様）の更新に基づき、**「SPIフラッシュのISP書き込み」対応する最新版との共通のピン割り当て・回路図**を掲載しています。
> 
> ※2026年10月26日以前の初期回路（旧プロトタイプ基板など）の情報は、こちらの [v1.0.4_Proto](https://github.com/ToyDr-W/PUYA_orgel_SW_BTL/wiki/v1.0.4_Proto) ページをご参照ください。
> 
> *Please refer to the [v1.0.4_Proto](https://github.com/ToyDr-W/PUYA_orgel_SW_BTL/wiki/v1.0.4_Proto) page for early circuit designs and legacy prototype boards used prior to October 26, 2026.
>


# 🧸 PUYAマイコン搭載 電子オルゴール基板 (SW_BTL)

本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。

## 🌟 プロジェクトの概要と特徴

安価なマイコン **PY32F002A** を使用し、外部メモリを実装しないことで省スペースと超低コスト化を追求した電子オルゴール単一モデルのプロジェクトです。
各地のドクターが修理やカスタマイズに活用できるよう、回路図やソースコードが公開されています。

> 💬 **オリジナル [開発元のブログ ↗](https://tutujith.blog.fc2.com/blog-entry-91.html) から引用**  
> 「おもちゃに使われているＩＣやマイコンが壊れている場合は修理を諦めてしまうことが多いと思うが、つつじが丘おもちゃ病院ではＰＩＣ、ＡＶＲ、ＳＴＭ３２、Ｒ８Ｃ、ＣＨ３２Ｖ等の廉価な１チップマイコンを使って、その代替品を作っている。」


## 🛠 仕様・動作パラメーター (技術情報)
おもちゃの仕様に合わせて、ソースコード内のコメントアウトや設定値を調整して使用します。

- **F002A_8_BTL** : 8ピン `PY32F002A`を採用、おもちゃの効果音や周辺機能の制御を電子オルゴール単一モデルで再現する。
- **F002A_16_BTL** : 16ピン マトリクス含め多点SW入力、CdS光センサやCVDタッチセンスにも対応、周辺制御もカスタマイズ次第。
- **省エネ・省コスト**：電力消費効率に優れた `BTL=3`出力で電池２本での運用に好適、狭小なおもちゃケースに収まる省スペース設計。

---

### 🛠️ 現役ドクターの皆様へ：修理報告・カルテ募集中！
本プログラム（PUYA_orgel シリーズ）を活用し、おもちゃのマイコン換装やオルゴール化による修理（蘇生）に成功しましたら、ぜひ知見をご共有ください！
皆様が残した1つのカルテが、全国の同志の「次の臨床」を支える大きな力になります。

#### 👉 **[おもちゃ修理・マイコン換装 報告フォームからカルテを投稿する](https://github.com/ToyDr-W/PUYA_orgel_SW_BTL/issues)**
（Issues画面右上の「New issue」ボタンをクリックし、報告フォームを選択）
<p align="center">
<br>
  <a href="https://youtu.be/nDzyxNxgCoU?si=-bdgiRvxjjMFzNJV">
 <img src="https://github.com/user-attachments/assets/65468f8d-1609-4c43-92fb-1ea15366466a" alt="260930_prototype" width="45%">
 <br>
      <em>▶️ YouTubeで動作確認動画を再生する</em>
  </a>
</p>

---

## 🛠️ 対象プロジェクト（2モデル）

マイコンのPWM出力を活用したBTL駆動に対応する2つのモデルを内蔵しています。

* **`orgel_SW_F002A_8_BTL`**: 省スペースな8ピンパッケージを使用し、スイッチ切り替えとBTL駆動を両立した小型おもちゃ向けモデル。
* **`orgel_SW_F002A_16_BTL`**: 16ピンパッケージを使用し、複数スイッチやセンサー制御、LED演出などを追加しやすい拡張性の高いモデル。


> [!NOTE]
> ### 📥 最新データのダウンロードについて（v1.2.0正式リリースまで）
> 開発元（名張市つつじが丘おもちゃ病院様）の公開ダウンロードファイルは随時更新されます。次のアップデートがあったときは、本リポジトリへの反映は しばらく様子を見て、安定後に **v1.2.0（安定版）** としてリリース予定です。
> 
>> それまでの間、最新の回路図およびプログラム一式をダウンロードするには、 リポジトリTOPページ右上にある緑色の [ <> Code ] ボタンをクリックし、メニューの一番下にある Download ZIP から一括ダウンロードできます。 
> 若しくは、[ここをクリックしてください。 ⬇️](https://github.com/ToyDr-W/PUYA_orgel_SW_BTL/archive/refs/heads/main.zip)
> ダウンロード（9.0 MBのZIPファイル）が直ちに開始されます。
>
> ---
>
> ### 📥 Downloading the Latest Data (Prior to v1.2.0 Official Release)
> The file made available for download by the developer (Nabari City Tsutsujigaoka Toy Hospital) is updated periodically. When a new update is released, it will not be immediately incorporated into this repository; instead, we will monitor it for a while, and once it has proven stable, we plan to release it as **v1.2.0 (stable version)**.
> 
> In the meantime, [please click here to download ⬇️](https://github.com/ToyDr-W/PUYA_orgel_SW_BTL/archive/refs/heads/main.zip) the latest circuit diagrams and the complete set of programs. The download (9.0 MB ZIP file) will begin immediately.
> 

---

## 📂 リポジトリの構成 (格納ファイル案内)

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :---- | :--- | :--- |
| **orgel1_4_261018** | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ（新）、共通ファイルはビルド中に自動インクルードされるファイルあり要注意|
| ├── **orgel_SW_F002A_8_BTL/** | 8ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **orgel_SW_F002A_16_BTL/** | 16ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **Include/** | 共通のインクルード定義ファイル群 | 各種ヘッダーファイル（`.h`） |
| └── **tool_song/** | 曲データのインデックス処理用ツール | `sss.bat`、`ttt.bat` など |
| └── **voice_xxxx/** | 音声データの作成元フォルダ | `xxxx.bat`、`xxxx_IMA.bat`、`xxxx.wav` など |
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
<img width="80%" alt="PUYA_orgel_F002A_BTL_16" src="https://github.com/user-attachments/assets/c63530c9-95f4-4ac8-9ff2-31c6dc243c36" />
  <br>
  <em>▲ PUYA_orgel_F002A_16_BTL 回路図</em>
  <br>
  <br>
<img width="80%" alt="PUYA_orgel_F002A_8_BTL (2)" src="https://github.com/user-attachments/assets/43c42386-0cfa-43e6-a83b-3cd6572d580b" />
  <br>
  <em>▲ PUYA_orgel_F002A_8_BTL 回路図</em>
</p>
<br>

### 🗺 基板レイアウト (PCB Layout)


<p align="center">
  <!-- 表面と裏面の画像を横に並べたい場合は、2つのimgタグを連続して書きます -->
<img width="46%" alt="v105_orgel_F002A_16_BTL (1)" src="https://github.com/user-attachments/assets/79e2b96c-f0b4-4282-8999-eb3c02b01f94" />
<img width="33%" alt="v105_orgel_F002A_8_BTL (1)" src="https://github.com/user-attachments/assets/fb2f47c7-22f2-4e58-979a-88d3d2cc9d22" />
  <br>
<img width="46%" alt="v105_orgel_F002A_16_BTL (2)" src="https://github.com/user-attachments/assets/e087b6bd-2771-4051-8952-f466657b9bf7" />
<img width="33%" alt="v105_orgel_F002A_8_BTL (2)" src="https://github.com/user-attachments/assets/7eed528c-6f9b-44a8-9cd1-53791f53d5f0" />
  <br>
  <em>▲ 基板レイアウト表面（上：EasyEDA画面 / 下：3Dイメージ）</em>
  <br>
  <br>
<img width="46%" alt="v105_orgel_F002A_16_BTL (3)" src="https://github.com/user-attachments/assets/26cc7750-9e4e-4563-9447-b9cfea746558" />
<img width="33%" alt="v105_orgel_F002A_8_BTL (3)" src="https://github.com/user-attachments/assets/d9d1e8fb-858a-4a8d-825f-c2178848b8cc" />
  <br>
  <em>▲ 基板レイアウト裏面（メッシュGND仕様）</em>
  <br>
</p>

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 本リポジトリの更新情報
- **2026/11/01**: v1.0.5 回路図・基板レイアウトを修正、メッシュGND領域をマイコン系とアンプ系に2分割
- **2026/10/26**: v1.0.4 （評価版を暫定公開） 専用の `wiki/v1.0.4_Proto` を追加
- **2026/10/26**: v1.0.3 16ピン用の回路図・基板レイアウト例を `wiki/Home_draft` に追加更新
- **2026/10/25**: v1.0.2 8ピン用の回路図・基板レイアウト例を `wiki/Home_draft` に追加更新
- **2026/10/25**: v1.0.1 改版作業用フォルダ `orgel1_4_261018/`を追加、`wiki/Home_draft` にフォルダ構成を下書き
- **2026/10/14**: v1.0.0 （GitHub開始時、安定版）

</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [ＰＵＹＡ電子オルゴールVer1_4（ＳＰＩフラッシュのＩＳＰ書き込みのサポート） ↗](https://tutujith.blog.fc2.com/blog-entry-1091.html)
- **開発環境・基板設計ツール**: Keil MDK uVision5 / EasyEDA STD / JLCPCB
