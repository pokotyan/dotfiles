# chezmoi ガイド

## chezmoi とは

ホームディレクトリの設定ファイル（dotfiles）を Git リポジトリで一元管理するツール。
テンプレート機能があり、マシンごとに異なる値（メールアドレス、プロジェクトID等）を埋め込める。

**ポイント:**

- ホームディレクトリのファイルを直接 Git 管理するのではなく、**source directory**（リポジトリ）にある「元ファイル」を **destination directory** に**コピー**する仕組み
- `dot_zshrc.tmpl` → `~/.zshrc` のように、命名規則で destination のパスが決まる
- `.tmpl` 拡張子のファイルは Go テンプレートとして処理され、変数が展開される

### 用語

| chezmoi の用語 | 実体 | 意味 |
| --- | --- | --- |
| **source directory** | `~/.local/share/chezmoi/`（`chezmoi init` のデフォルトクローン先） | chezmoi が管理する「あるべき姿」の定義 |
| **destination directory** | `~/`（ホームディレクトリ） | 実際にツールが読み込む設定ファイルの場所 |
| **target state** | テンプレート展開後の理想状態 | source から計算された「destination はこうあるべき」という状態 |
| **actual state** | destination の現在のファイル内容 | 今ホームに実際にあるファイルの状態 |

## 仕組みの全体像

```text
[source directory]           chezmoi apply          [destination directory]
~/.local/share/chezmoi/  ──────────────────>    ~/
  dot_zshrc.tmpl          テンプレート展開         .zshrc
  dot_gitconfig.tmpl      + コピー               .gitconfig
  dot_vimrc                                      .vimrc
  private_dot_config/                            .config/
    starship.toml                                  starship.toml
```

- `chezmoi apply`: source → destination へ反映（一方向）
- `chezmoi add`: destination → source へ取り込み（逆方向）
- source と destination は独立したファイル。シンボリックリンクではない

### source directory と GitHub リポジトリの関係

```text
GitHub: pokotyan/dotfiles
         ↕ git push / pull
ローカル: ~/.local/share/chezmoi/   ← chezmoi の source directory
         ↓ chezmoi apply
ホーム:   ~/                        ← chezmoi の destination directory
```

source directory は通常の git リポジトリ。ローカルのディレクトリ名は `chezmoi/` だが、GitHub 上のリポジトリ名は `dotfiles`（`chezmoi init` が自動でリネームする）。`chezmoi cd` で source directory に移動し、`git push` / `git pull` で同期する。

## 命名規則

chezmoi は source directory 内のファイル名から destination のパスを自動決定する。

### ファイル名の変換

| prefix / suffix | 意味 | 例 |
| --- | --- | --- |
| `dot_` | `.` に変換 | `dot_zshrc` → `~/.zshrc` |
| `private_` | パーミッション 0700（ディレクトリ）/ 0600（ファイル） | `private_dot_config/` → `~/.config/` |
| `.tmpl` | Go テンプレートとして処理 | `dot_zshrc.tmpl` → `~/.zshrc` |

### スクリプト

| prefix | 実行タイミング | 用途 |
| --- | --- | --- |
| `run_once_before_` | 同一内容につき1回だけ（apply 前） | 初期セットアップ |
| `run_once_after_` | 同一内容につき1回だけ（apply 後） | 設定ファイル展開後の後処理 |
| `run_onchange_before_` | 内容が変わるたびに apply 前 | パッケージインストール等 |
| `run_onchange_after_` | 内容が変わるたびに apply 後 | 変更に追従する後処理 |

`run_once` と `run_onchange` の違い:

どちらもスクリプト内容の **SHA256 ハッシュ**で実行履歴を追跡する。

- `run_once`: 同じ SHA256 が**過去に一度でも実行されていれば再実行しない**。内容を変更すれば SHA256 が変わるため再実行される。ファイル名を変えても内容が同じなら実行されない
- `run_onchange`: SHA256 が**前回の実行時と異なれば再実行**される。`run_once` と似ているが、内容を A→B→A と変えた場合、`run_once` は A を2回目はスキップするが `run_onchange` は再実行する

### 特殊ファイル（chezmoi 自身が使うファイル）

これらは `dot_` prefix ではなく**リテラルなドット始まりの名前**で source directory に配置する。destination には展開されない。

| ファイル | 役割 |
| --- | --- |
| `.chezmoi.toml.tmpl` | `chezmoi init` 時の対話設定テンプレート。入力値は `~/.config/chezmoi/chezmoi.toml` に保存される |
| `.chezmoiignore` | chezmoi 管理対象から除外するファイルのパターン（README.md, docs/ 等） |
| `.chezmoidata.toml` | テンプレート変数の静的定義（対話入力が不要な共通値） |
| `.chezmoiexternal.toml` | 外部 URL からファイルやアーカイブを取得する定義 |
| `.chezmoitemplates/` | 複数ファイルで共有するテンプレート断片 |
| `.chezmoiversion` | 必要な chezmoi の最低バージョン |

## このリポジトリのファイル解説

### 設定ファイル（destination に展開されるもの）

| source ファイル | destination | 説明 |
| --- | --- | --- |
| `dot_zshrc.tmpl` | `~/.zshrc` | zsh の設定。テンプレート化されており、`gcloud_project` や `gog_account` を条件分岐で埋め込む。末尾で `~/.env.secrets` と `~/.zshrc.local` を読み込む |
| `dot_gitconfig.tmpl` | `~/.gitconfig` | Git の設定。`git_username` と `email` をテンプレートで注入。OAuthトークンやSourcetree設定は除外済み |
| `dot_vimrc` | `~/.vimrc` | Vim の設定。Dein プラグインマネージャで airline, NERDTree, copilot 等を管理。パスは `expand('~/')` でポータブル化済み |
| `dot_gitignore_global` | `~/.gitignore_global` | グローバル gitignore（`.DS_Store`, `*~`） |
| `dot_tool-versions` | `~/.tool-versions` | asdf のバージョン定義（Go, Java, Python, Node.js） |
| `dot_aerospace.toml` | `~/.aerospace.toml` | AeroSpace タイリングウィンドウマネージャの設定。ワークスペース割り当て（D=VSCode, T=Terminal, W=Chrome 等）とキーバインド |
| `private_dot_config/starship.toml` | `~/.config/starship.toml` | Starship プロンプトの設定。AWS/GCP のカスタムセグメント表示 |
| `private_dot_config/atuin/config.toml` | `~/.config/atuin/config.toml` | Atuin シェル履歴の設定。`enter_accept = false` で即時実行を無効化 |
| `private_dot_config/git/ignore` | `~/.config/git/ignore` | Git のグローバル ignore（`.claude/settings.local.json`） |
| `Library/private_Application Support/com.mitchellh.ghostty/config` | `~/Library/Application Support/com.mitchellh.ghostty/config` | Ghostty ターミナルの設定。tokyonight テーマ、JetBrains Mono フォント、背景透過 |

### スクリプト

| source ファイル | 実行タイミング | 説明 |
| --- | --- | --- |
| `run_onchange_before_install-packages.sh.tmpl` | Brewfile 内容の変更時（apply 前） | Homebrew インストール → `brew bundle`（全パッケージ埋め込み）→ asdf プラグイン追加。macOS でのみ実行（`{{ if eq .chezmoi.os "darwin" }}`） |
| `run_once_after_setup.sh.tmpl` | 初回 apply 後に1回だけ | Dein（Vim プラグインマネージャ）インストール → `asdf install` → fzf キーバインド設定。macOS でのみ実行 |

### chezmoi 特殊ファイル

| source ファイル | 説明 |
| --- | --- |
| `.chezmoi.toml.tmpl` | 初回 `chezmoi init` で対話入力される変数の定義。`email`, `git_username`, `gcloud_project`, `gog_account` の4つを `promptStringOnce` で入力し、`~/.config/chezmoi/chezmoi.toml` に保存 |
| `.chezmoiignore` | chezmoi 管理対象外のファイル。`README.md`, `docs/`, `.gitignore`, `dot_env.secrets.example` 等を除外 |

### リポジトリ専用ファイル（destination に展開されない）

| ファイル | 説明 |
| --- | --- |
| `dot_env.secrets.example` | `~/.env.secrets` の雛形。APIキー・トークン10個分のテンプレート。`.chezmoiignore` で除外されているため destination には展開されない |
| `README.md` | リポジトリの使い方ドキュメント |
| `docs/chezmoi.md` | このファイル。chezmoi 自体のガイド |

## テンプレート

`.tmpl` ファイルでは Go テンプレート構文で変数を埋め込める。

```text
# dot_gitconfig.tmpl の例
[user]
    name = {{ .git_username }}
    email = {{ .email }}
```

変数の値は `~/.config/chezmoi/chezmoi.toml` に保存される。
初回の `chezmoi init` 時に `.chezmoi.toml.tmpl` の `promptStringOnce` で対話入力される。

### 条件分岐

```text
{{ if .gcloud_project -}}
export GCLOUD_PROJECT={{ .gcloud_project }}
{{ end -}}
```

空文字列の場合はブロックごとスキップされる。

### OS 分岐

```text
{{- if eq .chezmoi.os "darwin" -}}
#!/bin/bash
# macOS でのみ実行される内容
{{ end -}}
```

chezmoi が提供する組み込み変数（`.chezmoi.os`, `.chezmoi.arch`, `.chezmoi.hostname` 等）で環境に応じた分岐ができる。

## アプリが更新するファイルの管理

### 自分が書いた設定のみのファイル（静的管理で OK）

Ghostty の config や starship.toml のように、**自分が書いた設定だけ**が含まれるファイルは、アプリがバージョンアップしてもファイル内容は変わらない（新オプションが増えるだけで既存設定は影響を受けない）。そのまま chezmoi で静的管理すればよい。

このリポジトリの設定ファイルはすべてこのケースに該当する。

### アプリが自動で書き換えるファイル

VS Code の `settings.json` のように、アプリ自体がファイルを書き換えるケースでは、chezmoi で静的管理すると `apply` のたびにアプリの変更が巻き戻されてしまう。

対処法は3つ:

#### A. `re-add` で source を定期的に更新する

```bash
# destination で変わったファイルをまとめて source に取り込み直す
chezmoi re-add
```

管理中のファイルのうち、destination 側が変わったものを source に反映する。定期的に実行してコミットする運用。最もシンプルだが、アプリの変更と自分の変更が混ざる。なお `re-add` はテンプレート（`.tmpl`）ファイルは上書きしない。

#### B. chezmoi 管理から外す

頻繁にアプリが書き換えるファイルはそもそも chezmoi で管理しない。`.chezmoiignore` に追加するか、最初から `chezmoi add` しない。

#### C. `modify_` スクリプトで部分的に管理する（推奨）

ファイル全体ではなく**自分が管理したい部分だけ**を書き換えるスクリプトを書く。

```bash
# source: modify_private_dot_config/Code/User/settings.json
#!/bin/bash
# destination の現在の内容を stdin で受け取り、
# 自分の設定だけ上書きして stdout に出す
jq '. + {"editor.fontSize": 14, "editor.theme": "Dracula"}' < /dev/stdin
```

`modify_` prefix のファイルは destination の actual state を stdin で受け取り、stdout の内容で destination を更新する。アプリが追加した設定は保持しつつ、自分の設定だけ確実に適用できる。

| 方法 | メリット | デメリット |
| --- | --- | --- |
| A. `re-add` | シンプル | アプリの変更と自分の変更が混在 |
| B. 管理外にする | 衝突なし | 新マシンで再現できない |
| C. `modify_` | 部分管理で衝突なし | スクリプトを書く手間 |

## `chezmoi init` の仕組み

### リポジトリの指定方法

`chezmoi init` に渡す引数によってクローン元が変わる:

| 引数 | 解釈されるURL |
| --- | --- |
| `pokotyan` | `https://github.com/pokotyan/dotfiles.git` |
| `pokotyan/my-configs` | `https://github.com/pokotyan/my-configs.git` |
| `https://github.com/pokotyan/dotfiles.git` | そのまま |
| `git@github.com:pokotyan/dotfiles.git` | そのまま |

GitHub ユーザー名だけ渡すと、chezmoi は自動的に `github.com/<ユーザー名>/dotfiles` リポジトリを推定する。
リポジトリ名が `dotfiles` 以外の場合や GitHub 以外のホスティングの場合はフル URL を指定する。

### `init` のオプション

| コマンド | 動作 |
| --- | --- |
| `chezmoi init pokotyan` | クローン + 変数入力のみ。destination には触らない |
| `chezmoi init --apply pokotyan` | クローン + 変数入力 + apply まで一括実行 |
| `chezmoi init --one-shot pokotyan` | 一時環境向け。apply 後に chezmoi 自体を削除 |

新しいマシンで一発セットアップしたい場合は `--apply`、既存環境で慎重に進めたい場合は `init` と `apply` を分ける。

### クローン先

`chezmoi init` はリポジトリを `~/.local/share/chezmoi/` にクローンする。
このディレクトリが chezmoi の **source directory** になる。

別の場所を source directory にしたい場合は `~/.config/chezmoi/chezmoi.toml` で変更できる:

```toml
sourceDir = "/home/user/.dotfiles"
```

## データフロー

```text
chezmoi init --apply pokotyan
  │
  ├─ 1. git clone github.com/pokotyan/dotfiles
  │     → ~/.local/share/chezmoi/（source directory）
  │
  ├─ 2. .chezmoi.toml.tmpl を処理
  │     → 対話プロンプトで変数入力（email, git_username 等）
  │     → ~/.config/chezmoi/chezmoi.toml に保存
  │
  ├─ 3. run_onchange_before_*.sh を実行
  │     → brew bundle（パッケージインストール）
  │     → asdf plugin add
  │
  ├─ 4. テンプレート展開 + ファイルコピー（source → destination）
  │     → dot_zshrc.tmpl + chezmoi.toml → ~/.zshrc
  │     → dot_gitconfig.tmpl + chezmoi.toml → ~/.gitconfig
  │     → dot_vimrc → ~/.vimrc（テンプレートなし、そのままコピー）
  │
  └─ 5. run_once_after_*.sh を実行
        → Dein インストール
        → asdf install（.tool-versions の言語）
        → fzf キーバインド設定
```

## 冪等性

### ファイル展開は chezmoi が冪等性を保証する

chezmoi は**三状態モデル**（source state / target state / actual state）で動く。
`chezmoi apply` のたびに source から計算した target state と destination の actual state を比較し、**差分がある場合のみ上書き**する。

```text
source state（リポジトリ）  →  target state（テンプレート展開後の理想）
                                    ↕ 比較
                              actual state（destination の現在のファイル）
```

- 既に target state と同じ内容なら**何もしない**
- 内容が違えば target state で**上書き**する（マージではない）
- 何度 `apply` しても結果は同じ

### スクリプトの冪等性は自分で書く

公式ドキュメントより:

> Scripts break chezmoi's declarative approach and should be used sparingly.
> **All scripts should be idempotent**, including `run_onchange_` and `run_once_` scripts.

chezmoi がやるのは**「いつ実行するか」の制御だけ**:

| 種類 | 記録先 bucket | 再実行条件 |
| --- | --- | --- |
| `run_once_` | `scriptState`（SHA256 で記録） | 同じ SHA256 が過去に一度でも実行済みならスキップ |
| `run_onchange_` | `entryState`（SHA256 で記録） | SHA256 が前回と異なれば再実行 |

スクリプトの中身が冪等かどうかは chezmoi は関知しない。
例えば `brew bundle` は元々冪等（インストール済みならスキップ）なので問題ないが、`echo "foo" >> ~/.zshrc` のような追記処理は冪等ではないので NG。

### 実行状態のリセット

スクリプトを強制的に再実行したい場合は、chezmoi の永続ステートを削除する:

```bash
# run_onchange_ のステートをクリア（次の apply で再実行される）
chezmoi state delete-bucket --bucket=entryState

# run_once_ のステートをクリア
chezmoi state delete-bucket --bucket=scriptState
```

## 既存の設定があるPCでの初回セットアップ

### `init` と `apply` は別のコマンド

```bash
chezmoi init pokotyan     # source のクローン + 変数入力のみ。destination には一切触らない
chezmoi diff              # target state と actual state の差分を確認
chezmoi apply             # 確認後、target state で destination を上書き
```

`chezmoi init --apply` は上記をまとめて一発で実行するショートカット。
既存環境で慎重にやりたい場合は `init` と `apply` を分けて実行する。

### `chezmoi diff` の読み方

```text
chezmoi diff
```

出力は `diff` 形式で、**「apply したら destination がこう変わる」** を意味する:

- 赤（削除）= destination にあるが target state にない内容（apply で消える）
- 緑（追加）= target state にあるが destination にない内容（apply で追加される）

### 衝突の解消パターン

| 状況 | やること | コマンド |
| --- | --- | --- |
| diff を見て target state が正しい | そのまま apply | `chezmoi apply` |
| diff を見て actual state が正しい | destination の内容で source を更新 | `chezmoi add ~/.zshrc` |
| 両方に活かしたい変更がある | 三方向マージ | `chezmoi merge ~/.zshrc` |
| 特定ファイルだけ apply したい | ファイル指定 | `chezmoi apply ~/.zshrc` |
| 全部見てから判断したい | ドライラン | `chezmoi apply --dry-run --verbose` |

### 推奨手順（既存環境への初回適用）

```bash
# 1. source をクローン（destination には触らない）
chezmoi init pokotyan

# 2. target state と actual state の差分を確認
chezmoi diff

# 3. 問題のあるファイルを個別にマージ
chezmoi merge ~/.zshrc
chezmoi merge ~/.gitconfig

# 4. 残りを一括適用
chezmoi apply
```

## 公式ドキュメント

- [chezmoi.io](https://www.chezmoi.io/) - 公式サイト
- [Quick Start](https://www.chezmoi.io/quick-start/) - クイックスタート
- [Reference](https://www.chezmoi.io/reference/) - コマンドリファレンス
