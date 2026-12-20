# Wintavia

開いている Word・Excel・PowerPoint のファイルを、縦のタブで切り替えられる Windows アプリです。AI をつなぐと、資料の直しを頼んで、直した所を確かめられます。Windows 11 とデスクトップ版の Office で、無料で使えます。

**紹介サイト: [wintavia.yorihako.com/ja/](https://wintavia.yorihako.com/ja/)**（実演の動画と、できることの紹介）
**Website (English): [wintavia.yorihako.com](https://wintavia.yorihako.com/)** — *English follows Japanese.*

<p align="center"><a href="https://wintavia.yorihako.com/ja/"><img src="https://wintavia.yorihako.com/assets/video/hero-ja.png" alt="Wintavia の実演の動画の一場面。タブバーに、開いている Word・Excel・PowerPoint のファイルが一覧で並ぶ（押すと紹介サイトで動画を再生）" width="820"></a></p>

## できること

- 開いている Word・Excel・PowerPoint の文書を、アプリやウィンドウをまたいで 1 本のタブバーに並べる
- マウスを乗せると文書名が読める幅に広がる（幅はドラッグで調整）
- お気に入り・履歴から文書を開く、右クリックで名前を付けて保存・フォルダを開く・パスや URL のコピー・ウィンドウを集める・まとめて閉じる
- Win + 矢印キーでのウィンドウの整列に対応
- コマンド（`wintavia-cli`）や AI クライアント（MCP）からも、タブバーと同じ操作ができる
- 日本語 / 英語、ダーク / ライト

## 動作環境

- Windows 11 以降（64 ビット）
- Microsoft 365 / Office 2016 以降のデスクトップ版 Word・Excel・PowerPoint
- 管理者権限は不要です。.NET などの追加のインストールも不要です。

## ダウンロードとインストール

1. [最新のインストーラーをダウンロード](https://wintavia.yorihako.com/download)します（これまでの版は [Releases](../../releases)）。
2. ダウンロードしたファイルが本物か確かめます（下の「ファイルの確認」）。
3. 実行して「OK」を押すとインストールされます。

**AI に頼んでインストール・更新する**: Word・Excel・PowerPoint を保存して閉じてから、PC でコマンドを実行できる AI（Claude Code や Codex など）に、次の文を送ります。

```text
https://wintavia.yorihako.com/install.md を読んで、Wintavia をインストールして。インストール済みなら、更新して。
```

> **「Windows によって PC が保護されました」と表示された場合**
> Wintavia は有償のコード署名証明書を使っていないため、この表示が出ます。「ファイルの確認」で本物であることを確かめてから、「詳細情報」→「実行」を押してください。
> 会社の PC では、情報システム部門の方針で実行できない場合があります。その場合は、下のハッシュ値を添えて担当者にご相談ください。

### ファイルの確認（SHA-256）

各リリースの説明と `SHA256SUMS.txt` に、インストーラーの SHA-256 ハッシュ値を載せています。PowerShell で次を実行し、表示された値が一致することを確かめてください。

```powershell
Get-FileHash .\Wintavia-Setup-<版>.exe -Algorithm SHA256
```

一致しない場合は実行せず、ファイルを削除してください。

### サイレントインストール（管理者向け）

```powershell
.\Wintavia-Setup-<版>.exe /silent [/autostart] [/start]
```

アンインストールは「設定 > アプリ > インストールされているアプリ」から行えます。

## 利用規約・ライセンス

- 個人・法人、商用・非商用を問わず、無料でお使いいただけます。
- 利用条件は [LICENSE.txt](LICENSE.txt)（利用規約）をご覧ください。インストールすると利用規約に同意したものとみなします。
- 同梱している第三者ソフトウェアのライセンスは、インストール先の `THIRD-PARTY-NOTICES.txt`（アプリの「設定」→「アプリの情報」からも開けます）をご覧ください。
- ソースコードは公開していません。

## プライバシー

Wintavia はパソコンの中だけで動作し、文書の内容・ファイル名・利用状況などを外部に送信しません。設定・お気に入り・履歴と、AI やコマンドが変えた所の記録（14 日分。変更前と変更後の抜粋を含みます）は、パソコンの中にだけ保存します。記録は設定から消せます。

## AI ツールとつなぐ（Office の MCP サーバー・上級者向け）

Wintavia には、Claude（デスクトップアプリ・Claude Code）・Codex・Antigravity などの AI ツールから、開いている文書の一覧・内容の読み取り・切り替えなどを行うための **MCP サーバー（`wintavia-mcp`）** と、**コマンド（`wintavia-cli`）** が入っています。使わなくても、タブバーの機能には影響ありません。

Word・Excel・PowerPoint のための Office の MCP サーバーとして、次の点が特長です。

- ファイルではなく、デスクトップ版の Office で**いま開いている文書**をそのまま扱う
- 1 回の頼みごとの途中で失敗したら、その頼みごとの変更を**元に戻す**（戻せなかったものがあれば、そう知らせる）
- AI が変えた所は、タブバーの「AI の変更」に**変更前と変更後**が残る
- MCP サーバーはパソコンの中だけで動く（文書の内容を AI サービスに送るかどうかは、使う AI ツールしだい）

### Claude のデスクトップアプリに追加する

1. Wintavia をインストールして起動しておきます。
2. [Releases](../../releases) から `Wintavia-<版>.mcpb` をダウンロードします。
3. Claude のデスクトップアプリで「設定」→「デスクトップアプリ」を開き、「拡張機能」の「管理」を押します。
4. 開いた画面に、ダウンロードしたファイルをドラッグし、「インストール」を押します。もう一度確認が出たら「インストール」を選びます。
5. Wintavia の「設定」→「AI・コマンドからの操作」で「AI やコマンドから使えるようにする」をオンにします（最初はオフ）。

> 追加のときに、提供元が Anthropic によって検証されていないという注意が出ます。上の [Releases](../../releases) からダウンロードしたファイルであることを確かめてください（ハッシュ値は `SHA256SUMS.txt` にあります）。
>
> Wintavia を更新したあとに、Claude から Wintavia を使えなくなったら、Claude を開き直してください。

### Claude Code・Codex・Antigravity（コマンド版）に登録する（PowerShell で実行）

```powershell
# Claude Code
claude mcp add --transport stdio --scope user wintavia -- "$env:LOCALAPPDATA\Programs\Wintavia\app\wintavia-mcp.exe"

# Codex
codex mcp add wintavia -- "$env:LOCALAPPDATA\Programs\Wintavia\app\wintavia-mcp.exe"

# Antigravity
agy mcp add wintavia "$env:LOCALAPPDATA\Programs\Wintavia\app\wintavia-mcp.exe"
```

- Wintavia を起動しておいてください（タブバーを隠していても使えます）。
- AI ツールやコマンドから文書を見るには、タブバーの「設定」→「AI・コマンドからの操作」で「AI やコマンドから使えるようにする」をオンにします（最初はオフ）。オンにすると、設定の「AI とのつなぎ方」から上のコマンドをコピーできます。
- オンにすると「見るだけ」「書き換えも」「保存も」から選べます。文書の**書き換え**は「書き換えも」を選んだときだけ使えます。変更は保存されないまま Office に残り、保存するかどうかは自分で決められます。**保存・閉じる**は「保存も」を選んだときだけです。これらの許可は AI ツールやコマンドからは変えられません。
- AI やコマンドが Wintavia を通して変えた所は、タブバーの「AI の変更」で、シート・スライドごとに変更前と変更後を確かめられます（押すとその場所へ移ります）。14 日分の履歴が残り、閉じた文書も「開いて見る」で確かめられます。Word では、AI の変更は変更履歴にも残ります。戻したいときは、AI に頼んでください。
- これらの許可と記録は、Wintavia を通した操作だけに働きます。AI ツールがスクリプトなどで Office を直接操作すると、許可に関係なく変更でき、「AI の変更」にも載りません（Word の変更履歴にも残らないことがあります）。
- **AI ツールに読ませた文書の内容は、その AI サービスに送られます。** 会社の文書を扱うときは、社内の決まりを確認してください。Wintavia 自身は外部に送信しません。
- マクロの実行はできません。

### コマンドで使う

```powershell
& "$env:LOCALAPPDATA\Programs\Wintavia\app\wintavia-cli.exe" list          # 開いている文書の一覧
& "$env:LOCALAPPDATA\Programs\Wintavia\app\wintavia-cli.exe" list --json   # スクリプト向け
```

引数なしで実行すると、使い方が表示されます。インストール時に `/addtopath` を付けると、`wintavia-cli` だけで呼べるようになります。

## 不具合の報告・要望

- [Issues](../../issues) から「不具合の報告」または「要望」を選んで書いてください。**書いた内容は誰でも見られます。** 会社の文書名・ファイルのパス・画面の機密情報は書かないでください。
- お返事や対応の時期はお約束できませんが、いただいた報告はすべて確認し、改善に役立てます。
- GitHub のアカウントがなくても、[ご意見・ご要望のフォーム](https://wintavia.yorihako.com/ja/feedback/)から送れます（内容は公開されません）。
- 公開したくない内容は、メール（support@yorihako.com）でお知らせください。
- セキュリティ上の問題は、公開の issue ではなく [SECURITY.md](SECURITY.md) の方法で非公開でお知らせください。

---

## English

Find and switch between your open Word, Excel and PowerPoint files with vertical tabs. Connect an AI assistant to edit them, then review what it changed. Free on Windows 11 with desktop Office.

**Website: [wintavia.yorihako.com](https://wintavia.yorihako.com/)** (demo video and features)

<p align="center"><a href="https://wintavia.yorihako.com/"><img src="https://wintavia.yorihako.com/assets/video/hero-en.png" alt="A scene from the Wintavia demo video: the tab bar lists your open Word, Excel and PowerPoint files (click to play the video on the website)" width="820"></a></p>

### Features

- One tab bar for all open Word / Excel / PowerPoint documents, across apps and windows
- Hover to expand and read full document names (drag to resize)
- Favorites and history; right-click to save as, open the folder, copy the path or URL, gather windows or close documents
- Works with Win + arrow window snapping
- The same operations are available from the command line (`wintavia-cli`) and AI clients (MCP)
- Japanese / English, dark / light themes

### Requirements

- Windows 11 or later (64-bit)
- Desktop Word / Excel / PowerPoint of Microsoft 365 or Office 2016 or later
- No administrator rights or additional runtimes required

### Download and install

1. [Download the latest installer](https://wintavia.yorihako.com/download) (earlier versions are in [Releases](../../releases)).
2. Verify the file (see "Verify the file" below).
3. Run it and click "OK".

**Ask your AI to install or update it**: save and close Word, Excel and PowerPoint, then send this to an AI that can run commands on your PC, such as Claude Code or Codex.

```text
Read https://wintavia.yorihako.com/install.md and install Wintavia. If it is already installed, update it.
```

> **If you see "Windows protected your PC"**: Wintavia is not signed with a paid code signing certificate, so Windows shows this warning. After verifying the file, click "More info" and then "Run anyway". On company PCs, your IT policy may block it; please contact your IT department with the hash value below.

#### Verify the file (SHA-256)

Each release lists the SHA-256 hash of the installer in its notes and in `SHA256SUMS.txt`. Run the following in PowerShell and make sure the value matches. If it does not match, do not run the file and delete it.

```powershell
Get-FileHash .\Wintavia-Setup-<version>.exe -Algorithm SHA256
```

### License

Free to use for personal and commercial purposes. See [LICENSE.txt](LICENSE.txt) (the Japanese text is the official version). By installing, you agree to the license terms. Third-party licenses are in `THIRD-PARTY-NOTICES.txt` in the installation folder. The source code is not published.

### Privacy

Wintavia runs only on your PC and does not send document contents, file names or usage data anywhere. Settings, favorites, history and the record of changes made by AI tools and commands (14 days, including short before/after excerpts) are stored only on your PC. You can delete the record in Settings.

### Connect AI tools: Office MCP server for Word, Excel and PowerPoint (advanced)

Wintavia includes an **MCP server (`wintavia-mcp`)** and a **command-line tool (`wintavia-cli`)** so that AI tools such as Claude (desktop app and Claude Code), Codex and Antigravity can list, read and switch your open documents. You do not need them to use the tab bar.

As an Office MCP server for Word, Excel and PowerPoint, it:

- works on the documents **you have open** in desktop Office, not on files on disk
- **undoes the changes of a request** if a step of that request fails (and says so if something could not be undone)
- keeps **before and after** for each change an AI tool made, under "AI changes" in the tab bar
- runs only on your PC (whether document contents go to an AI service depends on the AI tool you use)

#### Add it to the Claude desktop app

1. Install Wintavia and keep it running.
2. Download `Wintavia-<version>.mcpb` from [Releases](../../releases).
3. In the Claude desktop app, open Settings > Desktop app. Next to Extensions, choose Manage.
4. Drag the file you downloaded onto that screen and choose Install. Choose Install again if Claude asks you to confirm.
5. In Wintavia, turn on "Let AI tools and commands use your documents" under Settings > "Access from AI and commands" (off by default).

> Claude warns that the developer has not been verified by Anthropic. Make sure you downloaded the file from [Releases](../../releases) (its hash is in `SHA256SUMS.txt`).
>
> If Claude can no longer use Wintavia after an update, restart Claude.

#### Register it with Claude Code, Codex or Antigravity CLI (PowerShell)

```powershell
# Claude Code
claude mcp add --transport stdio --scope user wintavia -- "$env:LOCALAPPDATA\Programs\Wintavia\app\wintavia-mcp.exe"

# Codex
codex mcp add wintavia -- "$env:LOCALAPPDATA\Programs\Wintavia\app\wintavia-mcp.exe"

# Antigravity
agy mcp add wintavia "$env:LOCALAPPDATA\Programs\Wintavia\app\wintavia-mcp.exe"
```

- Keep Wintavia running (the tab bar may be hidden).
- To let AI tools and the command line see your documents, turn on "Let AI tools and commands use your documents" in the tab bar: Settings > "Access from AI and commands" (off by default). Then "How to connect your AI" in Settings lets you copy the command above.
- Once it is on, choose "Read only", "Edit too" or "Save too". **Changing** documents needs "Edit too". Changes stay unsaved in Office, so you decide whether to save. **Saving and closing** need "Save too". AI tools and the command line cannot change these permissions.
- Changes made by AI tools and commands through Wintavia are listed under "AI changes" in the tab bar, sheet by sheet and slide by slide, with before and after (click one to go there). Changes are kept for 14 days; for a closed document, choose "Open and show". In Word, AI edits are also recorded with Track Changes. To revert a change, ask your AI tool.
- These permissions and records apply only to what goes through Wintavia. If an AI tool drives Office directly, for example with a script, it can make changes regardless of these permissions, and they do not appear in "AI changes" (and may not be recorded with Track Changes).
- **Document contents read by an AI tool are sent to that AI service.** Check your company's rules before using it with work documents. Wintavia itself sends nothing.
- Macros cannot be run.

Command line: `& "$env:LOCALAPPDATA\Programs\Wintavia\app\wintavia-cli.exe" list` (run without arguments for help; install with `/addtopath` to call `wintavia-cli` directly).

### Bug reports and requests

Use [Issues](../../issues) and choose "Bug report" or "Feature request". **Issues are public**: do not include company document names, file paths or confidential screenshots. We cannot promise when we will reply or fix an issue, but we read every report and use it to improve Wintavia. Without a GitHub account, use the [feedback form](https://wintavia.yorihako.com/feedback/); it is not public. For anything you would rather not post publicly, email support@yorihako.com. Report security issues privately as described in [SECURITY.md](SECURITY.md).

---

**[wintavia.yorihako.com](https://wintavia.yorihako.com/)** · **[日本語のサイト](https://wintavia.yorihako.com/ja/)**

Copyright (c) 2026 Yorihako Studio
