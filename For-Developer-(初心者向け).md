ここでは、プログラミング初心者や中規模プロジェクトに初めて携わる方向けに環境構築から順に纏めます。

## 1. 環境構築
### 1.1. GitHubのアカウント
ProloueはGitHubで管理しています。<br>
[GitHub](https://github.co.jp/) にアクセスし、アカウントを作成します。<br>
作製したら [FTEのOrganization](https://github.com/FROM-THE-EARTH) に招待してもらいます。<br>
各代の電子班長か14期代空力班長 ([kuma003](https://github.com/kuma003)) が管理者権限を持っているので、Slackなりで連絡してお願いしてください。<br>

---

### 1.2. 必要なソフトのインストール
Prologueの開発には以下のソフトが必要です。
- **Git**: [Download Link](https://git-scm.com/install/windows)
- **VS Code**: [Download Link](https://code.visualstudio.com/)
- Compiler (**GCC**, **Clang**, **MSVC**, etc., 後述)

---

### 1.3. Gitのセットアップ
Gitとはファイルの変更履歴を管理するためのソフトです。<br>
Gitがローカル (手元のPC) での変更履歴を管理し、GitHubがクラウド上で変更履歴を管理するイメージです。<br>

GitをDLしたら、**Git Bash** を開きます。<br>
黒い画面が出てきたら、以下のように入力してGitにユーザー情報を登録します。<br>
基本GitHubと同一の情報を入れればokです。
```{Git Bash}
git config user.name <自分のユーザー名>
git config user.email <自分のメールアドレス>
```
登録したユーザー情報は次のコマンドで確認できます。
```{Git Bash}
git config -l
(情報が表示される)
```
画面いっぱいに表示される場合はEnterで行送りできます。<br>その場合Qキーで終了です。

---

### 1.4. VS Codeのセットアップ
VS Code (正式名称: Visual Studio Code) とは、高機能なエディタです。<br>
極論メモ帳でも編集できますが、しっかりと開発するときには必須級のエディタです。<br>

VS Codeでは、拡張機能を入れることでより便利にできます。<br>
左側のサイドバーから、拡張機能を開きます (↓アイコン)。<br>
![GitHub Expations](imgs/expantion.png)

Prologueの編集 (i.e. C++のコーディング・デバッグ) に最低限必要な拡張機能を以下に列挙します:
- **Japanese Language Pack for Visual Studio Code**
  - 日本語化
- **C/C++**
  - C/C++に対応させる
- **C/C++ Extension Pack**
  - C/C++の拡張版
- **CMake Tools**
  - CMake (ビルドの自動化ツール) に対応させる

全部Microsoft製のものをインストールすればokです。

また、他にも必要に応じて下記のものをインストールしておくと便利です。
- **indent-rainbow**
  - インデントに色を付ける
- **GitHub Copilot Chat**
  - Copilotを使えるようにする。<br>
    学生の内は申請すればGitHub Copilotを無料で使えます。<br>
    無料で高機能なAIを使えるので、興味ある方は調べてみてください。
- **Codex – OpenAI’s coding agent**
  - (ChatGPTを契約しているなら) Codexを使えるようにする
- **Claude Code for VS Code**
  - (Claudeを契約しているなら) Claudeを使えるようにする

---

### 1.5. コンパイラのインストール

コンパイラについては、Mac環境ならデフォルトでClangが使えます (Appleすげぇ)。<br>
それ以外の場合 (Windows or Linux)、以下の選択肢があります。
- **GCC** (Gnu Compiler Collection)
- **MSVC** (Microsoft Visual C++)


筆者 (kuma003) のおススメは**MSVC**です。<br>
ただし、高機能な分若干容量を必要とするので環境と要相談です（約10GB）。<br>
また、Windows以外には非対応です (Microsoftはケチだね)。

**Clang, GCC, MSVCいずれでも動作確認済みです** <- 後で確認して事実にする!!!!!

#### 1.5.1. MSVC (only for Windows)
MSVCはMicrosoft Visual Community (VS Community) などに付随しているコンパイラです。<br>
VS Community自体も優れた機能を持つエディタですが、高機能すぎるので、エディタ本体はいりません。

そこで、Build Tools for Visual Studioをインストールすることで、最低限のツールのみをインストールします。<br>
(もちろんCommunityをインストールしてもokです)<br>

[このリンク](https://visualstudio.microsoft.com/ja/downloads)にアクセスしたら、スクロールして、**Tools for Visual Studio** > **Build Tools for Visual Studio** をダウンロードします。

ダウンロードしたら、インストーラの指示に従ってインストールを進めます。<br>
インストールするのは、**C++によるデスクトップ開発** だけでokです。


#### 1.5.2. GCC
GCCはフリーで使えるコンパイラです。<br>

- **Windows**<br>
[この記事](https://qiita.com/yomei_o/items/2e706a5fa3ac5ffc3a50)に従ってインストールを進めてください。<br>
インストールする場所は、Cドライブ直下でなくてもよいですが、日本語が混じらないパスが望ましいです (例えばC:/Users/Username)。

- **Mac**<br>
[この記事](https://qiita.com/DaikiSuyama/items/09f5aa399aad37783146)に従ってインストールを進めてください。<br>
(未検証ですが、)『[3] GCC環境への切り替え』以降はやらなくても大丈夫です。

- **Linux**<br>
  ```{Bash}
  sudo apt install build-essential
  ```
  でインストールできます。

#### 1.5.3. Clang
**Windows**向けのセットアップは筆者が動作確認できなかったため、省略します。<br>

**Mac**環境では最初から入っているのでセットアップは不要です。


