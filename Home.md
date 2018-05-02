[(English)](https://github.com/memakura/s2speak/wiki/README-en) [(他の拡張ブロック)](https://memakura.github.io/dialogsystem/)

# s2aio (インストーラ版) の使い方
- Scratch 2.0 (オフライン版) から Auduionoを制御できます。
- PC と Arduino は常に接続されている必要があります。
- MrYsLab が作成した [s2aio](https://github.com/MrYsLab/s2aio) にインストーラを加えたものです。
- Python のインストールが不要です。


<img src="https://github.com/memakura/s2aio/blob/msi_installer/icons/ScratchArduino.png" alt="s2aio">
<img src="https://github.com/memakura/s2aio/wiki/block_and_sample_JA.png" alt="block_and_sample" width="435">

## インストール方法
1. FirmataPlus のインストール
    1. https://github.com/MrYsLab/pymata-aio/tree/master/FirmataPlus より libraries.zip をダウンロードします。
    1. Arduino のライブラリフォルダへ展開します。(例: `c:\ユーザー\<ユーザ名>\ドキュメント\Arduino` )
    1. Arduino IDEを立ち上げます。
    1. IDEの「ファイル」 -> 「スケッチの例」 -> Firmata -> StandardFirmataPlus を開き、Arduino へ書き込みます。
1. s2aio のインストール
    1. [ここからダウンロード](https://github.com/memakura/s2aio/wiki/s2aio-1.12-amd64.msi) より msi ファイルをダウンロードします。
    1. ダウンロードされた msi ファイルを実行します。
        1. Windows8 以上では「WindowsによってPCが保護されました」と出る場合があるので、[詳細情報] をクリックして [実行] してください。
        1. Windows7 では「発行元が不明」と出るかもしれませんが、これも同じく[実行] を選んでください。
        1. このほかウイルスチェックソフトでも発行元が不明に関して何かしら警告が出る可能性があります。
    1. インストール先は変えることができますが、特に指定しなければ `C:\Program Files\s2aio` にインストールされます。(以下ではここにインストールしたことを前提に説明します。)
1. COMポートの設定
    1. Arduino IDE（「ツール」->「シリアルポート」）もしくは Windows のデバイスマネージャーで Arduino の接続されている COMポート番号 を確認します。 (以下では COM7 と仮定します。)
    1. デスクトップの s2aio のショートカットにて、右クリックを押してプロパティを選び、リンク先を `"C:\Program Files\s2aio\s2aio.exe" -p COM7` のようにします（`COM7` の部分は使用環境に合わせてください。）。何も指定しない場合は COM5 になります。<br><br>
    ![shortcut](https://github.com/memakura/s2aio/wiki/shortcut.png)

    1. 「これらの設定を変更するには管理者の権限が必要です」といったメッセージが出る場合は「続行」を選びます。

## s2aio の起動方法
- デスクトップ上の s2aio を実行するとコマンドプロンプト（黒い画面）が出てきます。そこに `=== s2aio started (port: 50209) ===`が表示されれば起動完了です。
- 正しく起動されていれば、Scratch の「その他」ブロックの s2aio にて赤丸から緑丸になります。

## s2aio の終了方法
- 実行時に開いたコマンドプロンプトで `Ctrl+C` を押すか、[X]マークで閉じてください。

## デモおよびScratchでのプロジェクトの作り方
- 以下のデモが参考になります。
    - `C:\Program Files\s2aio\00scratch\s2aio_demo.sb2`
    - 旗を押すとLEDが点滅します。
- 新たに作成するとき
    1. Scratch2 offline editor でシフトキーを押しながら「ファイル」->「実験的なHTTP拡張を読み込み」を選んでください。
    1. `C:\Program Files\s2aio\00scratch\s2aio_JA.s2e` を選択してください。（このファイルはデスクトップなど、別の分かりやすい場所にコピーしておいてもよいです。)

## 他のモジュールとの組み合わせ
- [対話システムの全体設計はこちら](https://memakura.github.io/dialogsystem/)

s2aio は Scratch との通信で 50209 番ポートを使用します。

[音声合成 s2speak](https://github.com/memakura/s2speak/wiki) の使用ポートは 50210、[音声認識 s2listen](https://github.com/memakura/s2listen/wiki) の使用ポートは 50211 および 10500 なので、下の図のように同時利用が可能です。組み合わせるとたとえば音声対話ロボットなども作成できます。
*（注意）短時間に多くの処理を行うとき（例：LEDの点滅）などに遅延が生じる場合があります。*

![dialog](https://github.com/memakura/s2aio/wiki/integrated_with_dialog.png)

## トラブルシューティング
- `Initializing Arduino - Please wait... Cannot instantiate serial interface: COM5` が出る場合
    - COM の番号が正しいかを確認してください。
    - COM の指定が正しいにも関わらず同様のメッセージが出る場合は、他に s2aio が立ち上がっていないか確認してみてください。
- ウィンドウがすぐに閉じる場合
    - ショートカットのリンク先を `cmd /k "C:\Program Files\s2aio\s2aio.exe" -p COM7` に変更してコンソールに表示されたメッセージをお知らせください。
- どうにもうまくいかない場合
    - s2aio と同じ作者が以前作成していた *s2a_fm* のインストーラを [こちら](https://github.com/memakura/s2a_fm/tree/develop/dist) に置きます。どちらが安定かは未確認です。また、少なくとも日本語ブロックは互換性がありません。

## ビルド環境
- Python 3.5 (64bit) + cx_Freeze
- Windows 10 (64bit)

## ライセンスおよび第三者の著作権
- GPL3.0
- オリジナルの s2aio や pymata_aio の Copyright は Alan Yorinks さんに帰属します。
- `s2aio/__main__.py` は一部改変しています。また、ブロックを日本語化しています。改変後のファイル、およびインストーラ生成用ファイルは [msi_installer ブランチ](https://github.com/memakura/s2aio/tree/msi_installer)にあります。
