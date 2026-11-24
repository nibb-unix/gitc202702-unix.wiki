# 【参考】自動インストールがうまくいかない場合（macOS 手動インストール手順）

自動セットアップスクリプト（`setup_mac.sh`）の実行途中でエラーが発生した場合や、最後のセルフチェックで `[NG]` が表示された場合は、このページの手順で不足しているソフトウェアを個別に導入できます。

**最初からすべての手順をやり直す必要はありません。** セルフチェックで `[NG]` になった項目に対応する手順だけを実行してください。すでに正常に利用できるソフトウェアを再インストールする必要はありません。

> **⚠️ 注意（対象環境）**  
> 以下の手順はすべて、**Apple Silicon 搭載 Mac（M1 / M2 / M3 / M4 / M5 チップ等）かつ macOS Sequoia (15) 以降** の **「ターミナル.app」** を対象としています（動作環境の詳細は **[[事前準備の総合案内|setup]]** をご確認ください）。macOS Sonoma (14) 以前および Intel Mac は Homebrew 公式仕様によりサポート対象外です。

---

## 1. 最初に CPU アーキテクチャと macOS バージョンを確認する

お使いのターミナルが正しい環境（Apple Silicon ネイティブかつ macOS Sequoia 15 以降）で動作しているか確認するため、次の2つのコマンドを実行してください。

```bash
uname -m
sw_vers -productVersion
```

| 確認項目 | 正常な表示結果（サポート対象） | 対象外・要確認となる表示結果 |
| :--- | :--- | :--- |
| `uname -m` | **`arm64`**（Apple Silicon） | `x86_64`（Intel Mac は対象外。Apple Silicon Mac で `x86_64` と出る場合は「7. よくあるエラーと対処」の Rosetta 2 解除を確認） |
| `sw_vers -productVersion` | **`15.0` 以上**（Sequoia 15 / Tahoe 26 等） | `14.x` 以前（「システム設定」＞「一般」＞「ソフトウェアアップデート」から macOS Sequoia 15 以降へアップデートしてください） |

---

## 2. 前提となる土台（Command Line Tools と Homebrew）の確認

解析ツールをインストールする前に、2つの土台が正しく認識されているか確認します。

```bash
xcode-select -p
brew --version
```

- `xcode-select -p` で `/Library/Developer/CommandLineTools` 等のパスが表示され、`brew --version` でバージョンが表示されれば、土台は正常です。
- **`zsh: command not found: brew`** と表示される場合は、Homebrew の PATH が通っていない可能性があります。次のコマンドを実行してから再度 `brew --version` をお試しください（詳しくは「5. PATH（コマンドへの道筋）の設定」も参照してください）。

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

---

## 3. 基本解析ツールの個別インストール（`brew install`）

まず、Homebrew のパッケージ一覧を最新に更新します。

```bash
brew update
```

更新がエラーになった場合は、後続のインストールに進まず、「7. よくあるエラーと対処」を確認してください。

続いて、`[NG]` になったソフトウェアに対応するコマンドだけを実行してください（本コースで使用するツールはすべて Homebrew 公式リポジトリに含まれているため、外部リポジトリの `brew tap` は不要です）。

| 不足しているソフトウェア | 実行するコマンド |
| :--- | :--- |
| `wget` | `brew install wget` |
| `bowtie2` | `brew install bowtie2` |
| `samtools` | `brew install samtools` |
| `cutadapt` | `brew install cutadapt` |
| `fastqc` | `brew install fastqc` |
| `blastn`（`blast`） | `brew install blast` |
| `fasterq-dump`（`sratoolkit`） | `brew install sratoolkit` |
| `seqkit` | `brew install seqkit` |
| `python3` | `brew install python3` |

---

## 4. Python ライブラリ（`numpy`, `HTSeq`）の手動インストール

セルフチェックで `Pythonライブラリ (numpy, HTSeq)` が `[NG]` の場合に実施します。

> **⚠️ Python ライブラリに関する重要な注意（PEP 668）**  
> 現在の Homebrew の Python 環境では、システム管理領域への直接インストール（`pip install ...`）が安全のために制限されています。**`pip3 install --break-system-packages` は実行しないでください。** Homebrew が管理する Python 環境と競合するおそれがあります。

代わりに、ホームディレクトリ直下に専用の仮想環境（`~/.gitc_venv`）を作成して安全に導入します。以下のコマンドを上から順に実行してください。

```bash
# 1. Homebrew 版の python3 で専用仮想環境（~/.gitc_venv）を作成
/opt/homebrew/bin/python3 -m venv "$HOME/.gitc_venv"

# 2. 仮想環境内の pip を更新し、numpy と HTSeq をインストール
"$HOME/.gitc_venv/bin/pip" install --upgrade pip
"$HOME/.gitc_venv/bin/pip" install numpy HTSeq

# 3. htseq-count コマンドをターミナルから直接呼び出せるようにリンクを作成
mkdir -p "$HOME/bin"
ln -sfn "$HOME/.gitc_venv/bin/htseq-count" "$HOME/bin/htseq-count"
```

---

## 5. PATH（コマンドへの道筋）の設定（`~/.zprofile`）

新しいターミナルを開いたときにも `brew` や `htseq-count` が認識されるよう、設定ファイル `~/.zprofile` に PATH を設定します。

次のコマンドは、設定が `~/.zprofile` にまだ存在しない場合だけ安全に追記します。

```bash
touch "$HOME/.zprofile"

# Homebrew (/opt/homebrew) の PATH を追記
BREW_LINE='eval "$(/opt/homebrew/bin/brew shellenv)"'
if ! grep -Fqx "$BREW_LINE" "$HOME/.zprofile"; then
    printf '\n%s\n' "$BREW_LINE" >> "$HOME/.zprofile"
fi

# ~/bin（htseq-count リンク先）の PATH を末尾に追記
BIN_LINE='export PATH="$PATH:$HOME/bin"'
if ! grep -Fqx "$BIN_LINE" "$HOME/.zprofile"; then
    printf '\n%s\n' "$BIN_LINE" >> "$HOME/.zprofile"
fi

source "$HOME/.zprofile"
```

`source ~/.zprofile` を実行した時点で、現在開いているターミナルに設定が反映されます。確実に反映させるため、一度ターミナルを完全に終了（`Command + Q`）して開き直すこともおすすめします。

---

## 6. インストール結果を確認する

最後に、各コマンドが見つかるか確認します。

```bash
for cmd in wget bowtie2 samtools cutadapt fastqc blastn fasterq-dump seqkit python3; do
    if command -v "$cmd" >/dev/null 2>&1; then
        printf '[OK] %-15s %s\n' "$cmd" "$(command -v "$cmd")"
    else
        printf '[NG] %s\n' "$cmd"
    fi
done
```

続いて、専用仮想環境（`~/.gitc_venv`）または標準の Python で `numpy` と `HTSeq` を読み込めるか確認します。

```bash
if [ -x "$HOME/.gitc_venv/bin/python3" ]; then
    "$HOME/.gitc_venv/bin/python3" -c "import numpy, HTSeq; print('numpy:', numpy.__version__); print('HTSeq:', HTSeq.__version__)"
else
    python3 -c "import numpy, HTSeq; print('numpy:', numpy.__version__); print('HTSeq:', HTSeq.__version__)"
fi
```

SeqKit と SRA Toolkit のバージョンも確認します。

```bash
seqkit version
fasterq-dump --version
```

すべてのコマンドが `[OK]` となり、Python の確認とバージョン確認でエラーが出なければ、基本的な導入確認は完了です。

同じコマンドが複数の場所（Homebrew と Conda など）に存在する場合は、次のコマンドで候補を確認できます。表示された最初のパスが実際に優先して使われます。

```bash
type -a seqkit fasterq-dump python3
```

---

## 7. よくあるエラーと対処

### `zsh: command not found: brew`（`brew` コマンドが見つからない）

Homebrew のインストール自体は終わっているものの、PATH の設定が現在のターミナルに反映されていない状態です。「5. PATH（コマンドへの道筋）の設定」を実行し、ターミナルを `Command + Q` で終了してから開き直してください。

### `Error: Cannot install under Rosetta 2 in ARM default prefix (/opt/homebrew)!`

Apple Silicon Mac で、ターミナルアプリが Intel 互換モード（Rosetta 2）で起動している場合に発生します（この場合 `uname -m` も `x86_64` と表示されます）。

1. ターミナルを `Command + Q` で完全に終了します。
2. Finder で「アプリケーション」＞「ユーティリティ」＞「ターミナル.app」を右クリックし、**「情報を見る」** を開きます。
3. **「Rosetta を使用して開く」のチェックを外して** から、再度ターミナルを起動してください。

### `Homebrew on macOS is only supported on Apple Silicon processors!` または `You are using macOS 14 (or older)`

Homebrew の公式仕様変更により、**Intel プロセッサ搭載 Mac** および **macOS Sonoma (14) 以前** はサポート対象外となっています。

- **Apple Silicon 搭載 Mac で macOS 14 以前をお使いの場合：** 「システム設定」＞「一般」＞「ソフトウェアアップデート」から **macOS Sequoia (15) 以降** へアップデートしたうえで再度お試しください。
- **Intel Mac をお使いの場合：** 本手順での構築には対応していないため、Windows 11 搭載 PC など別の対応環境をご利用ください。

### `error: externally-managed-environment`（`pip` 実行時のエラー）

Homebrew 管理下の Python 環境に直接 `pip install` しようとしたときに表示される保護機能です。「4. Python ライブラリ（`numpy`, `HTSeq`）の手動インストール」の手順に従い、仮想環境 `~/.gitc_venv` の中にインストールしてください。

### `curl: (35) LibreSSL / BoringSSL` や `Failed to connect to github.com`（通信エラー）

学内・社内ネットワークのプロキシ制限や一時的な通信障害の可能性があります。別のネットワーク（テザリングや自宅回線など）に切り替えるか、少し時間を置いてから `brew update` と該当パッケージの `brew install` を再実行してください。

### SRA のデータ取得時に接続・設定エラーが出る

`fasterq-dump --version` が成功しても、NCBI からデータを取得する際に別の接続・設定エラーが出ることがあります。その場合は、SRA Toolkit の設定画面を起動する次のコマンドや、NCBI の公式設定ガイドを確認してください。

```bash
vdb-config -i
```

*(※テキストベースの操作画面が開きます。`Tab` キーや矢印キーで項目を移動し、`Main` 画面の `Remote Access` を有効にしたあと、`s` キーで保存、`x` キーで終了できます)*

画面の項目や操作方法が異なる場合は、[NCBI の Quick Toolkit Configuration](https://github.com/ncbi/sra-tools/wiki/03.-Quick-Toolkit-Configuration) を参照してください。

---

## 8. それでも解決しない場合（ChatGPT 等に相談する場合）

上記を試しても解決しない場合は、ChatGPT 等に相談してください。相談するときは、**実行したコマンドと、エラーが表示された部分を省略せずに**伝えると原因を特定しやすくなります。

次の情報をまとめて提示してください。

1. 実行したコマンド
2. エラーメッセージ全文（最初にエラーが出た箇所から）
3. `uname -m` の実行結果
4. `sw_vers` の実行結果
5. `command -v 対象コマンド` の実行結果（対象コマンドを置き換えて実行）

ChatGPT に相談する場合は、次の文章をコピーして、末尾にコマンドやエラー内容を貼り付けてください。

```text
Apple Silicon 搭載 Mac（macOS Sequoia 15 以降）上に Homebrew を使ってバイオインフォマティクス解析ソフトウェアを導入しています。
以下のコマンドを実行したところエラーが発生しました。

【実行したコマンド】
ここに実行したコマンドを貼り付ける

【エラーメッセージ】
ここにエラー全文を貼り付ける

【uname -m の結果】
ここに結果を貼り付ける

【sw_vers の結果】
ここに結果を貼り付ける

原因と、初心者でも安全に実行できる対処手順を教えてください。
既存のファイルやソフトウェアを削除・上書きするコマンド、sudo を使うコマンド、--break-system-packages を使うコマンドは避け、実行前にその目的と影響を説明してください。
```

> **⚠️ セキュリティ上の注意**  
> パスワード、API キー、個人情報などは貼り付けないでください。また、内容を理解できないまま `rm -rf`、`chmod 777`、`sudo pip`、`--break-system-packages` などを含むコマンドを実行しないでください。

---

### 参考リンク

- [Homebrew 公式ドキュメント](https://docs.brew.sh/)
- [NCBI: Installing SRA Toolkit](https://github.com/ncbi/sra-tools/wiki/02.-Installing-SRA-Toolkit)
- [NCBI: Quick Toolkit Configuration](https://github.com/ncbi/sra-tools/wiki/03.-Quick-Toolkit-Configuration)
- [SeqKit: Download / Installation](https://bioinf.shenwei.me/seqkit/download/)

---

* **[[macOS の環境構築（Step 1 & Step 2）へ戻る|setup_mac]]**
* **[[Step 3：R および事前パッケージのセットアップへ進む|r_setup]]**
* **[[トップページ（講義資料一覧）へ戻る|Home]]**