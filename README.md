# FC-SFC-PATCH

> [!CAUTION]
> これらのパッチは、個人利用を目的として作成されました。

> [!IMPORTANT]
> Enjoy Famicom!
- [キャプテン翼 II スーパーストライカー](#キャプテン翼-ii-スーパーストライカー)
- [ドラゴンクエスト III そして伝説へ...](#ドラゴンクエスト-iii-そして伝説へ)
- [レッキングクルー](#レッキングクルー)
- [ウィザードリィ 狂王の試練場](#ウィザードリィ-狂王の試練場)

> [!IMPORTANT]
> Enjoy Super Famicom!
- [第4次スーパーロボット大戦](#第4次スーパーロボット大戦)
- [重装機兵ヴァルケン](#重装機兵ヴァルケン)

　　　<!-- ******************************************************************** -->

# キャプテン翼 II スーパーストライカー

ファミコン「キャプテン翼 II スーパーストライカー」に、以下の機能を追加します。\
オリジナルのゲーム性は損なわず、より快適にプレイできることを目的としています。

## FC : Captain Tsubasa Vol. II save & fastforward-jp

### 機能

- vhernandezm 氏の [Captain Tsubasa Vol. II: Super Striker - PLUS](https://www.romhacking.net/hacks/10127/) から、セーブ・ロード機能をオリジナル版に移植
- 試合中にセレクトボタンを押している間、早送りできる機能を追加

　　セーブ時\
　　<img src="docs\image\t2_2_1.png" width="30%"> <img src="docs\image\t2_2_2.png" width="30%">

　　ロード時\
　　<img src="docs\image\t2_1_1.png" width="30%"> <img src="docs\image\t2_1_2.png" width="30%">

### サポート

- Database match: Captain Tsubasa Vol. II - Super Striker (Japan).nes
- File/ROM SHA-1: 43c26781d88e062afa81c1a32f8345011fe53b8c

　※NESエミュレータ／Mister FPGA NESコア／EverDrive N8 PRO Fami にて確認済み

　　　<!-- ******************************************************************** -->

# ドラゴンクエスト III そして伝説へ…

ファミコン「ドラゴンクエスト III そして伝説へ…」に、以下の機能を追加します。\
オリジナルのゲーム性は損なわず、より快適にプレイできることを目的としています。

## FC : Dragon Quest III dash & record-jp

### 機能

- コマンドを拡張して、きろく（どこでもセーブ）機能を追加\
王様セーブと併用可（王様セーブの場合は、後述移動速度モードはリセットされる）
- コマンドを拡張して、あるく／はしる（内部移動速度モード切替）機能を追加\
コマンドが「あるく」の時：内部は倍速の走りモード\
コマンドが「はしる」の時：内部は通常の歩きモード
- 移動中にBボタンを押しながら移動すると、移動速度が変化になる機能を追加\
Bボタンを押している間、内部移動速度モードが反転する\
コマンドが「あるく」の時：内部は倍速の走りモード → Bボタンを押している間歩く\
コマンドが「はしる」の時：内部は通常の歩きモード → Bボタンを押している間走る

　　どこでもセーブ\
　　<img src="docs\image\dq3_s.png" width="30%">

　　内部移動速度モード切替\
　　<img src="docs\image\dq3_d1.png" width="30%"> <img src="docs\image\dq3_d2.png" width="30%">

### サポート

- Database match: Dragon Quest III - Soshite Densetsu e... (Japan) (Rev B).nes
- File/ROM SHA-1: 9c3c5db50c7c56ffe054469bdbaee3edf1c424c5

　※NESエミュレータ／Mister FPGA NESコア／EverDrive N8 PRO Fami にて確認済み

　　　<!-- ******************************************************************** -->

# レッキングクルー

ファミコン「レッキングクルー」に、以下の機能を追加します。\
オリジナルのゲーム性は損なわず、より快適にプレイできることを目的としています。

## FC : WreckingCrew 2P CO-OP

### 機能

- Q____, puchiedarcy 氏の [Wrecking Two](https://www.romhacking.net/hacks/3824/) から、2P同時協力プレイをオリジナル版に移植\
- 1P側はマリオ、2P側はブラッキー\
ブラッキーは常に裏にいて、敵に触れても画面外に出ても死なないため、マリオをサポートしてプレイ

　　2P同時協力プレイ\
　　<img src="docs\image\wc_2p_1.png" width="30%"> <img src="docs\image\wc_2p_2.png" width="30%">

### サポート

- Database match: Wrecking Crew (World).nes
- File/ROM SHA-1: 31635f1a5255fe8954c5a275b067f603bb7af408

　※NESエミュレータ／Mister FPGA NESコア／EverDrive N8 PRO Fami にて確認済み

　　　<!-- ******************************************************************** -->

# ウィザードリィ 狂王の試練場

ファミコン「ウィザードリィ 狂王の試練場」に、以下の機能を追加します。\
オリジナルのゲーム性は損なわず、より快適にプレイできることを目的としています。

## FC : Wizardry I - Gold

### 機能

- ダンジョン内の移動時にアニメーションを追加（ダンジョンの描画は「面画」に固定される）\
　　<img src="docs\image/wiz_0101.png" width="30%">

- 戦闘開始時にモンスターのプレビュー表示を追加\
モンスターとの通常エンカウント時に、先頭3種までのモンスターグラフィックを表示\
（敵が先制した場合や、敵がこちらに気づいていない場合は、プレビューは省略される）\
　　<img src="docs\image\wiz_0201.png" width="30%">

- 訓練場メニューの「じゅんばんを　かえる」を追加\
SFC版ウィザードリィV基準のキャラクターの並び替え機能\
　　<img src="docs\image\wiz_0301.png" width="30%"> <img src="docs\image\wiz_0302.png" width="30%">

- デュマピック使用時のマップ表示、および踏破マスのオートマップ機能を追加\
マロール使用時は同様のマップを使用してマス指定が可能\
　　<img src="docs\image\wiz_0401.png" width="30%"> <img src="docs\image\wiz_0402.png" width="30%">

- Chaotic Gate 氏の [Wizardry I - Resolution](https://advent.ivory.ne.jp/gate/wizardry/index.html) を組み込み反映

### 調整

- タイトル画面のSELECT SWITCH内の選択項目について、\
現在選択されているフォントカラーを白に変更し、わかりやすいように調整\
　　<img src="docs\image\wiz_0501.png" width="30%">

- 後発のシリーズタイトルにあわせ、\
まちはずれメニューの「ちかめいきゅうに　はいる」を、リストの一番上に移動\
　　<img src="docs\image\wiz_0502.png" width="30%">

### サポート

- Database match: Wizardry - Proving Grounds of the Mad Overlord (Japan).nes
- File/ROM SHA-1: dbc6bd22f79055f48347707c8f0281a49ad777a6

　※NESエミュレータ／Mister FPGA NESコア／EverDrive N8 PRO Fami にて確認済み

　　　<!-- ******************************************************************** -->

　　　<!-- ******************************************************************** -->

# 第4次スーパーロボット大戦

スーパーファミコン「第4次スーパーロボット大戦」に、以下の機能を追加します。\
オリジナルのゲーム性は損なわず、より快適にプレイできることを目的としています。

## SFC : SRW4 - Combat Custom

### 機能

- 戦闘アニメのON/OFF機能を追加\
戦闘開始前にセレクトボタンで切り替え可能\
戦闘アニメをOFFにすると、戦闘はミニ戦闘画面で行われる

　　戦闘アニメのON/OFF切り替え\
　　<img src="docs\image\SRW4_000.png" width="30%">

　　ミニ戦闘画面\
　　<img src="docs\image\SRW4_001.png" width="30%"> <img src="docs\image\SRW4_002.png" width="30%">

- 上記機能追加に付随して、味方攻撃時に攻撃確認画面を追加

- 戦闘中にBボタンで戦闘終了機能を追加\
  戦闘中にAボタンを長押ししている間、戦闘アニメの3倍速モードを追加\
  （戦闘中の上記機能のキーキャプションは、セレクトボタンでON/OFFできる）\
　　<img src="docs\image\SRW4_003.png" width="30%"> <img src="docs\image\SRW4_004.png" width="30%">

### 調整

- シナリオ「ダカールの日」の次のステージにおいて、\
コンバトラーとダンクーガの離脱機体の選択時に、「他の戦力を回す」として、どちらも離脱しない選択肢を追加\
コンバトラーかダンクーガを選択すればオリジナル版通りに進行させることも可能\
　　<img src="docs\image\SRW4_005.png" width="30%">

### サポート

- Database match: Dai-4-ji Super Robot Taisen (Japan).sfc
- File/ROM SHA-1: 3ec883d427724d6dc655f431f901cde60d16af3e

　※SNESエミュレータ／Mister FPGA SNESコア／EverDrive FXPAK PRO にて確認済み

　　　<!-- ******************************************************************** -->
   
# 重装機兵ヴァルケン

スーパーファミコン「重装機兵ヴァルケン」に、以下の機能を追加します。\
オリジナルのゲーム性は損なわず、より快適にプレイできることを目的としています。

## SFC : Valken FastROM

### 機能

- ハイスピードモードROM化
重装機兵ヴァルケンは、元々ハイスピードモードROMが搭載されていたが、\
プログラム側のバグで、ハイスピードモードに対応していなかった\
ハイスピードモードに対応させることで一部の動作が軽くなり、本来、開発が目指していた、重装機兵ヴァルケンに生まれ変わる

### サポート

- Database match: Juusou Kihei Valken (Japan).sfc
- File/ROM SHA-256: 749b591fe5060e07ae5435da1b4c95f9dae83fc2d719233d25e6a308623cb0df

　※SNESエミュレータ／Mister FPGA SNESコア／EverDrive FXPAK PRO にて確認済み
