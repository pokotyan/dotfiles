# dotfiles

[chezmoi](./docs/chezmoi.md) で管理する dotfiles リポジトリ。

## 新しいマシンの初期構築

```bash
# 1. chezmoi インストール
brew install chezmoi

# 2. リポジトリから初期化（クローン + apply を一発で実行）
chezmoi init --apply pokotyan

# 対話プロンプトで以下を入力:
#   - Email address
#   - Git username
#   - GCP project ID（不要なら空Enter）
#   - GOG account（不要なら空Enter）
```

これだけで以下が全て実行される:

1. リポジトリのクローン（→ source directory）
2. テンプレートの変数入力
3. Homebrew + asdf のセットアップ（`run_onchange_before`）
4. 全設定ファイルの destination への展開
5. Vim プラグイン等の後処理（`run_once_after`）

## 既存マシンでの初期セットアップ

既にローカルにこのリポジトリがある場合（初めて chezmoi を導入するマシン）:

```bash
# 1. chezmoi インストール
brew install chezmoi

# 2. リポジトリを chezmoi のデフォルト source directory に移動
mv ~/workspace/dotfiles ~/.local/share/chezmoi

# 3. 差分を確認（既存の設定ファイルとの差分が表示される）
chezmoi diff

# 4. 問題なければ適用
chezmoi apply
```

chezmoi は `~/.local/share/chezmoi/` を source directory として使う。
別の場所に置きたい場合は `~/.config/chezmoi/chezmoi.toml` で `sourceDir` を設定する:

```toml
sourceDir = "/Users/yourname/workspace/dotfiles"
```

## 日常の操作

### 設定ファイルを編集する（推奨フロー）

```bash
# 1. source のファイルを直接編集
chezmoi edit ~/.zshrc

# 2. target state と actual state の差分を確認
chezmoi diff

# 3. destination に反映
chezmoi apply

# 4. 変更をコミット & プッシュ
chezmoi cd    # → ~/.local/share/chezmoi/ に移動（git リポジトリ）
git add -A && git commit -m "update zshrc" && git push
```

`chezmoi cd` は source directory（`~/.local/share/chezmoi/`）に cd するコマンド。
このディレクトリは GitHub 上の `pokotyan/dotfiles` リポジトリと繋がっている通常の git リポジトリなので、`git push` / `git pull` がそのまま使える。

`chezmoi edit` は source directory 側のファイル（`dot_zshrc.tmpl`）をエディタで開く。
`chezmoi cd` で source directory に移動して直接編集しても同じ。

### リモートの変更を取り込む（別マシンで更新した場合）

```bash
# pull + 差分確認 + 適用を一発で
chezmoi update

# 慎重にやる場合
chezmoi git pull
chezmoi diff
chezmoi apply
```

### destination のファイルを直接編集してしまった場合（drift）

`~/.zshrc` を直接編集した場合、source との差分が生じる。

```bash
# 1. まず差分を確認
chezmoi diff

# 出力の見方:
#   - 赤（削除）= destination にあるが target state にない内容
#   - 緑（追加）= target state にあるが destination にない内容
# つまり「apply したら destination がこう変わる」という意味

# 2a. destination の変更を source に取り込む場合（actual state が正）
chezmoi merge-all
# または特定ファイルだけ
chezmoi merge ~/.zshrc

# 2b. target state で destination を上書きする場合（source が正）
chezmoi apply

# 2c. destination の内容で source を丸ごと更新する場合
chezmoi add ~/.zshrc
```

| やりたいこと | コマンド |
| --- | --- |
| destination の変更を捨てて target state に戻す | `chezmoi apply` |
| destination の変更を source に反映 | `chezmoi add ~/.zshrc` |
| 差分を見ながらマージ | `chezmoi merge ~/.zshrc` |

### 新しいファイルを chezmoi 管理に追加する

```bash
# destination にある既存ファイルを source に追加
chezmoi add ~/.config/some/config.toml

# テンプレートとして追加（変数展開が必要な場合）
chezmoi add --template ~/.config/some/config.toml
```

## リポジトリ構成

```text
.
├── .chezmoi.toml.tmpl                           # chezmoi 初期化時の対話設定
├── .chezmoiignore                               # chezmoi 管理外ファイル
├── dot_zshrc.tmpl                               # ~/.zshrc
├── dot_gitconfig.tmpl                           # ~/.gitconfig
├── dot_vimrc                                    # ~/.vimrc
├── dot_gitignore_global                         # ~/.gitignore_global
├── dot_tool-versions                            # ~/.tool-versions（asdf）
├── dot_aerospace.toml                           # ~/.aerospace.toml
├── dot_env.secrets.example                      # シークレットの雛形（chezmoi管理外）
├── private_dot_config/
│   ├── starship.toml                            # プロンプト設定
│   ├── atuin/config.toml                        # シェル履歴
│   └── git/ignore                               # グローバル gitignore
├── Library/
│   └── private_Application Support/
│       └── com.mitchellh.ghostty/config         # ターミナル設定
├── run_onchange_before_install-packages.sh.tmpl # Homebrew + asdf（内容変更時に再実行）
└── run_once_after_setup.sh.tmpl                 # Vim プラグイン等の後処理（同一内容につき1回）
```

## シークレットの管理

APIキー・トークンはリポジトリに含めない。各マシンで `~/.env.secrets` を手動作成する。

```bash
# リポジトリの雛形を参考に作成
# （dot_env.secrets.example は .chezmoiignore で destination に展開されない）
cp ~/.local/share/chezmoi/dot_env.secrets.example ~/.env.secrets
vim ~/.env.secrets
```

マシン固有の追加設定（会社固有の alias 等）は `~/.zshrc.local` に書く。
どちらも `.zshrc` の末尾で自動的に読み込まれる。

## よく使うコマンド一覧

| コマンド | 説明 |
| --- | --- |
| `chezmoi diff` | target state と actual state の差分を表示 |
| `chezmoi apply` | target state で destination を更新 |
| `chezmoi apply --dry-run` | 反映のドライラン |
| `chezmoi edit ~/.zshrc` | source 側のファイルを編集 |
| `chezmoi add ~/.xxx` | destination のファイルを source に追加 |
| `chezmoi update` | リモートから pull して apply |
| `chezmoi merge-all` | 全ファイルの差分をマージ |
| `chezmoi cd` | source directory に cd |
| `chezmoi managed` | 管理中のファイル一覧 |
| `chezmoi doctor` | 環境の診断 |
