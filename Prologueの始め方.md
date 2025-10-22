## 事前準備

- Gnuplot の導入 (Optional)

   - **Windows**: [ここ](https://sourceforge.net/projects/gnuplot/files/gnuplot/)から最新版をインストール<br>
     gnuplotのデフォルト出力形式での選択で **wxt** を選択

   - **macOS**: [Homeblew](https://brew.sh/ja/)をインストール後、ターミナルで`brew install gnuplot`

   - **Linux**: ターミナルで`sudo apt install gnuplot`

- その他
   - **Linux**: `--open-result`オプション指定時にエラーが発生することがあるため以下を実行  
       ```sh
       sudo apt install samba-common-bin
       sudo mkdir -p /var/lib/samba/usershares
       ```
