## 事前準備

- Gnuplot の導入 (Optional)

   - **Windows**: [ここ](https://sourceforge.net/projects/gnuplot/files/gnuplot/)から最新版をインストール<br>
     gnuplotのデフォルト出力形式での選択で **wxt** を選択

   - **macOS**: [Homeblew](https://brew.sh/ja/)をインストール後、ターミナルで `brew install gnuplot`

   - **Linux**: ターミナルで`sudo apt install gnuplot`


- その他
   - **Linux**: `--open-result` オプション指定時にエラーが発生することがあるため以下を実行  
       ```sh
       sudo apt install samba-common-bin
       sudo mkdir -p /var/lib/samba/usershares
       ```


## ダウンロード

[最新版のPrologue](https://github.com/FROM-THE-EARTH/Prologue/releases/latest) をダウンロードし、zip ファイルを展開


## パラメータの設定

[各パラメータの入力形式](https://github.com/FROM-THE-EARTH/Prologue/blob/master/docs/INPUT.md)に沿ってファイルを作成


## シミュレーションの実行

Prologue を起動、指示に従ってシミュレーションを実行<br>
macOS、Linux の場合はターミナル上でのみ実行可能<br>

結果は`result/`フォルダに格納されます<br><br>

**コマンドラインオプション**

ターミナルで実行時、`./Prologue --command`のようにして以下のオプションを指定できる

- `--no-save`: 結果を保存しない
- `--no-plot`: 結果をプロットしない
- `--dry-run`: 結果を保存もプロットしない（`--no-save --no-plot`と同値）
- `--open-result`: シミュレーション実行後に結果のフォルダをエクスプローラーなどで開く