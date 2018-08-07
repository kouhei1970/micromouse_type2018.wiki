Welcome to the micromouse_type2018 wiki!
[f:id:kouhei_ito:20180807180542p:plain]

物作りは決心の積み重ね。
物作りは決心の行ったり来たり。
この記事が完成した時には、新しいマイクロマウスができているはず。
自分用のモノづくりテンプレ記事です。


[https://github.com/kouhei1970/micromouse_type2018.git:title]



## マイクロマウスを作るための思考整理
* マイクロマウス に取り組む目的
    * 制御工学の実際の活用に関する技術的知見を得るため
    * 同好の士との交流（仲間づくり）
    * 仲間と美味しくお酒を飲んだり食事をする
    * 生涯学習（老化防止）
    * 後ろ姿を見せる
    * 世界平和（技術は世界を救う）
    * 海外遠征に行く
    * 嫁さんと旅行に行く
    * 要するに楽しむため
* 新マウスのコンセプト
    * 吸引を積む
    * 普通２輪
    * ARMマイコンを使う
    * ホームリフロー
    * SLAM
    * 斜め探索
    * １０位以内ぐらいには入りたい
    * 電流制御
    * タイヤテスター
    * セグウエイ
    * Fusion360をマスター
    * KiCADをマスター
* マイコン
    * STM32F413CHU6
        * SRAM 320KB 
        * ROM 1.5MB
        * [https://www.st.com/resource/en/reference_manual/dm00305666.pdf]
* 走行モータ
    * 1717T003SR
    * [http://www.shinkoh-faulhaber.jp/wp-content/uploads/2013/06/JP_1717_SR_DFF.pdf]
* 吸引モータ
    * M716PA
        * [http://www.aitendo.com/product/12274:title]
* センサ
    * フォトトランジスタ
    * IRLED
* 電流センサ
    * MAX9918
* ジャイロ
    * ICM-20948
* ホイール
* タイヤ
    * MINIZ用のタイヤ
* 歯車
    * M0.3
* 基板
    * KiCADで設計
* 吸引ファン
    * 卓上NCで切削
    * 3Dプリンタでプリント
* 電源・電池
   * 走行用と吸引ファン用に分けるか検討
* 先輩方のページ
    * [http://4th-laboratory.cocolog-nifty.com/:title]
    * [http://anikinonikki.cocolog-nifty.com/blog/:title]
    * [http://makerobot25.blogspot.com/:title]
    * [https://karakuri-isys.jimdo.com/:title]
    * [http://kojimousenote.blogspot.com/:title]
        * [http://www.kikaiken.org/cgi/WikiSlicer/WikiSlicer.cgi?IndexPage#Robots:title]
        * [http://www.ktechinfowell.net/:title]
    * [http://idken.net/:title]
    * [http://pu-chin.blogspot.com/:title]
    * [https://blog.tokor.org/:title]
    * [https://www.rt-shop.jp/blog/archives/author/sshun:title]

## Work Breakdown Structure (WBS)
* 概念設計
     * 加速度
     * 角加速度
     * 直線速度
     * 旋回速度
     * 吸引圧力
     * インターフェース
     * 書き込み方法
* 部品選定
    * マイコン
    * ジャイロ
    * フォトトランジスタ
    * IRLED
    * ゲートドライバ
    * FET
    * 走行モータ
    * 吸引モータ
    * 電池
    * 歯車
    * ホイール
    * ベアリング
    * ボタン
    * コネクタ
        * 電池
        * UART
        * 書き込み
        * その他インターフェース
* 機械設計
    * CADモデリング
        * 足回り
            * モータブラケット
            * ホイール
            * 歯車
            * 軸
            * 軸受け
        * 吸引機構
            * モータブラケット
            * 吸引ファン
        * センサホルダ
        * シャシ
        * 電池取り付け
* 回路設計
    * CPU電源周り
    * CPUクロック周り
    * CPUリセット回路周り
    * UART周り
    * SPI周り
    * ADC周り
    * モータドライバ周り
        * ゲートドライバ
        * Hブリッジ
   * エンコーダ周り
* ソフトウェア設計
    * マップデータ構造
    * 状態変数把握
    * ペリフェラルの設定
        * クロックの設定
        * 割り込み設定
        * GPIOの設定
        * ADCの設定
        * UARTの設定
        * SPIの設定        
    * モータ制御
    * センサ制御
    * SLAM
        * 自己位置推定
        * マッピング
    * 最適経路割り出し
    * 誘導制御
    * ロギング
* 調達
* 資料整理

## 機械設計

###足回り

###吸引ファン
 
## 回路設計

## 調達

## ソフトウェア設計

## 資料

### 先輩方のページ
偉大な先輩方のブログやホームページ参考になります。

* [http://4th-laboratory.cocolog-nifty.com/:title]
* [http://anikinonikki.cocolog-nifty.com/blog/:title]
* [http://makerobot25.blogspot.com/:title]
* [https://karakuri-isys.jimdo.com/:title]
* [http://kojimousenote.blogspot.com/:title]
    * [http://www.kikaiken.org/cgi/WikiSlicer/WikiSlicer.cgi?IndexPage#Robots:title]
    * [http://www.ktechinfowell.net/:title]
* [http://idken.net/:title]
* [http://pu-chin.blogspot.com/:title]
* [https://blog.tokor.org/:title]
* [https://www.rt-shop.jp/blog/archives/author/sshun:title]

### 部品のデータシート
* [マイコンSTM32F413CHU6](https://www.st.com/resource/en/reference_manual/dm00305666.pdf)
* [走行用モータ717T003S](http://www.shinkoh-faulhaber.jp/wp-content/uploads/2013/06/JP_1717_SR_DFF.pdf)

### 論文やテクニカルノートなどなど


[https://github.com/kouhei1970/micromouse_type2018.git:embed:cite]


