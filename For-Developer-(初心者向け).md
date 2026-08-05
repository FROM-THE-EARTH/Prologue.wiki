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

<details>

<summary> MacでのGit・のインストールについて </summary>

Macの場合、以下のコマンドを使うのを推奨します:
```{Bash}
xcode-select --install
```
これによって、Git、コンパイラのほか、ビルドツールなど必要なツールもすべて一括でダウンロードできます。
</details>

---

### 1.3. Gitのセットアップ
Gitとはファイルの変更履歴を管理するためのソフトです。<br>
Gitがローカル (手元のPC) での変更履歴を管理し、GitHubがクラウド上で変更履歴を管理するイメージです。<br>

GitをDLしたら、**Git Bash** を開きます。<br>
黒い画面が出てきたら、以下のように入力してGitにユーザー情報を登録します。<br>
基本GitHubと同一の情報を入れればokです。
```{Git Bash}
git config --global user.name <自分のユーザー名>
git config --global user.email <自分のメールアドレス>
```
登録したユーザー情報は次のコマンドで確認できます。
```{Git Bash}
git config -l
(情報が表示される)
```
画面いっぱいに表示される場合はEnterで行送りできます。<br>その場合Qキーで終了です。

---

### 1.4. コンパイラのインストール

コンパイラについては、Mac環境ならデフォルトでClangが使えます (Appleすげぇ)。<br>

Windowsの場合は、それ以外に必要なツール (リンカなど) が付随している**MSVCをインストールするのが無難**です。<br>
ただし、高機能な分若干容量を必要とするので環境と要相談です（約10GB）。<br>
また、Windows以外には非対応なので (Microsoftはケチだね) 、**Macの場合はそれぞれ複数ファイルを結合してコンパイルできるcmake, makeもインストールする必要があります**。

#### 1.4.1. MSVC (for Windows)
MSVCはMicrosoft Visual Community (VS Community) などに付随しているコンパイラです。<br>
VS Community自体も優れた機能を持つエディタですが、高機能すぎるので、エディタ本体はいりません。

そこで、Build Tools for Visual Studioをインストールすることで、最低限のツールのみをインストールします。<br>
(もちろんCommunityをインストールしてもokです)<br>

[このリンク](https://visualstudio.microsoft.com/ja/downloads)にアクセスしたら、スクロールして、   **Tools for Visual Studio > Build Tools for Visual Studio** をダウンロードします。

ダウンロードしたら、インストーラの指示に従ってインストールを進めます。<br>
インストールするのは、**C++によるデスクトップ開発** だけでokです。

<!-- #### 1.5.2. GCC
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
  でインストールできます。 -->

#### 1.4.2. Clang (for Mac)
Mac環境では最初から入っています。<br>
が、ビルドやライブラリなど必要なツールはデフォルトで入っていないため、以下のコマンドでインストールします:
```{Bash}
xcode-select --install
```

#### 1.4.3 for Linux
PCにLinuxを入れている逸般の誤家庭の方は自分で頑張ってください。


---

### 1.5. VS Codeのセットアップ
VS Code (正式名称: Visual Studio Code) とは、高機能なエディタです。<br>
極論メモ帳でも編集できますが、しっかりと開発するときには必須級のエディタです。<br>

まずはじめに日本語化をします。<br>
画面上部のメニューから「**view**」->「**Command Pallette**」を選択し、コマンドパレットを開きます。<br>
コマンドパレットが表示されたら、「**language**」と入力し、表示された「**Configure Display Language**」を選択します。<br>
表示する言語を選べるので、**日本語** (ないし希望する言語) を選択すればokです。

また、VS Codeでは拡張機能を入れることでより便利にできます。<br>
左側のサイドバーから、拡張機能を開きます (↓アイコン)。<br>
![GitHub Expations](imgs/expantion.png)

Prologueの編集 (i.e. C++のコーディング・デバッグ) に最低限必要な拡張機能を以下に列挙します:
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
- **Rainbow CSV**
  - csvを行ごとに色づけする
- **GitHub Copilot Chat**
  - Copilotを使えるようにする。<br>
    学生の内は申請すればGitHub Copilotを無料で使えます。<br>
    無料で高機能なAIを使えるので、興味ある方は調べてみてください。
- **Codex – OpenAI’s coding agent**
  - (ChatGPTを契約しているなら) Codexを使えるようにする
- **Claude Code for VS Code**
  - (Claudeを契約しているなら) Claudeを使えるようにする

---

## 2. Prologueを編集する

### 2.1. ブランチを切る
同じプロジェクトに同時並行で別の新機能を実装すると、作業履歴がこんがらがって大変なことになります。<br>
そこで、GitHubを用いたプロジェクト開発においては、基本的に一度ブランチを切ることで、別々の流れの中で作業します。<br>
ブランチの模式図を以下に示します。<br>

![Image of Branchs](imgs/branch.png)

- **mainブランチ**<br>
主流となる流れです。<br>
基本的にこれを直接編集することは滅多になく、後述のdevelopブランチから新規に実装された機能を取り込む形で更新していきます<br>
Prologueでは、mainブランチに変更が生じるとGitHub Actionsによって自動でコンパイルされ、テストコードが実行されます。<br>
また、mainブランチへ v.x.x.x のような形でタグをつけてpushすると、同様に自動でコンパイル・テストが実行され、成功した場合はそれがリリース版として公開されます。<br>

- **developブランチ**<br>
開発用の流れです。<br>
少人数の開発では直接developブランチで開発することも多いですが、基本的にはさらにブランチを切って作業することが多いです。<br>
開発に区切りが付いたらmainブランチへマージ (変更を反映させること) します。<br>
いわゆるβ版と思えばokです (実際のゲーム開発では更にbetaブランチを切ることが多いですが)。

- **branch1**
特定の機能を実装するために、developブランチからさらに切られたブランチです。<br>
ここでは模式図としてbranch1という名前にしましたが、例えば新機能を実装する場合には、「**features/xxxx**」のように分かりやすい名前を付けます。<br>
目的となる機能が実装できたら、developブランチにマージします。<br>
このとき、**マージリクエスト**を出すことも多いです。<br>
マージリクエストとは、特定の人にプログラムのチェックをお願いし、問題なければその人にマージしてもらいます (権限があれば自分でチェックしてマージすることもできます)。<br

ブランチを切るには、ブラウザで[Prologue](https://github.com/FROM-THE-EARTH/Prologue)のページで **mian**とかかれたボタンをクリックします。

![Branch button](imgs/make_branch.png)

**View all branch**をクリックすると、ブランチの一覧を確認できます。<br>
**New brach**というボタンをクリックすると、新規にブランチを作成できます。<br>

![Create new branch](imgs/create_new_branch.png)

ブランチの名前と元となるブランチ (通常develop) を選択して作成します。

### 2.2. クローンする
次に、Prologueをクローン (ローカルのPCにコピー) します。<br>

まず初めに、vs codeを起動したら、**ファイル > フォルダーを開く** からコピー先の適当なフォルダーを開きます。<br>
開いたら **ctrl + @** でターミナルを開き、以下のコマンドを入力します:<br>
```{bash}
git clone https://github.com/FROM-THE-EARTH/Prologue.git
```
自動でPrologueのダウンロードが開始されます。<br>
先に開いたフォルダーの中にPrologueフォルダが生成されるので、**ファイル > フォルダーを開く** からPrologueのフォルダを開きます。<br>
これでクローン (コピー) は終わりです。

### 2.3. ブランチを切り替える
クローン直後、作業するブランチはmainブランチのままです。<br>
そこで、ブランチを切り替えます。<br>
**ctrl + @** でターミナルを開いたら、以下のコマンドを実行してブランチを切り替えます:<br>
(#はコメントでターミナルで基本使えないので注意。> の行だけ入力する (>自体は不要))

```{pwsh}
> git branch -a             # ブランチの一覧を確認. qキーで中止
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/develop
(以下略)

> git checkout [ブランチ名]  # ブランチ切替。remotes/origin は不要

> git branch -a             # 切り替えられたか確認。現在のブランチに*が付く
* [ブランチ名]
  main
(以下略)
```

次に、切替先のブランチの状態をローカルに反映させます。
```{pwsh}
> git pull
```
**このコマンドは作業開始時に毎回実行するのを推奨します**。<br>
複数人で同時に同じブランチを作業しているとき、他の人がブランチを変更したのに気づかずに、自分の変更を反映させようとすると、コンフリクトが生じるためです。


### 2.4. コンパイルしてみる
それではまず初めに、コンパイルが上手くいくかを確認しましょう。<br>
vs codeの章で紹介した拡張機能がすべて入っていれば、左下に↓のように表示されているはずです。<br>

![run cmake extention](imgs/run_cmake.png)

▷ (右の三角) ボタンをクリックします。<br>
コンパイラの一覧が表示されるので (下図)、適当なコンパイラを開きます。<br>

![Select Compiler](imgs/compilers.png)

Windowsなら **Visual Studio Build Tools** のどれかを、Macなら**Clang**のどれかを選択しておけばokです。<br>

途中で変更する場合は、左のメニューバーからcmakeの拡張機能を開き、構成からキットの選択をクリックすると変更できます。<br>

![cmake extention](imgs/cmake_extention.png)


コンパイルが成功すれば、そのままPrologueが下部のコンソールで開始されるはずです。