# 【参考】自動インストールがうまくいかない場合（Windows11）

自動セットアップスクリプト（`setup_win.sh`）の実行途中でエラーが発生した場合や、最後のセルフチェックで `[NG]` が表示された場合は、このページの手順で不足しているソフトウェアを個別に導入できます。

**最初からすべての手順をやり直す必要はありません。** セルフチェックで `[NG]` になった項目に対応する手順だけを実行してください。すでに正常に利用できるソフトウェアを再インストールする必要はありません。

> **⚠️ 注意**  
> 以下の手順はすべて、Windows 11 の WSL2 上に構築した **Ubuntu 24.04** を対象としています。**Ubuntu のターミナル**で実行してください（Windows の PowerShell やコマンドプロンプトでは実行しないでください）。

---

## 1. 最初に CPU アーキテクチャを確認する

SRA Toolkit と SeqKit は、お使いの PC の CPU アーキテクチャによってダウンロードするファイルが異なります。まず、次のコマンドを実行してください。

```bash
uname -m
```

表示結果は主に次のいずれかです。

| 表示結果 | Windows PC の例 |
| :--- | :--- |
| `x86_64` | Intel / AMD 搭載 PC（一般的な Windows PC） |
| `aarch64` | ARM64 搭載 PC（Snapdragon 搭載機など） |

以降の SRA Toolkit と SeqKit の手順では、この表示結果に合ったものを選んでください。

---

## 2. 基本ツールの個別インストール（`apt`）

まず、Ubuntu のパッケージリストを更新します。パスワードを求められた場合は、Ubuntu の初期設定時に決めたパスワードを入力してください（入力中に文字や `*` が表示されないのは正常です）。

```bash
sudo apt-get update
```

更新がエラーになった場合は、後続のインストールに進まず、「7. よくあるエラーと対処」を確認してください。

続いて、`[NG]` になったソフトウェアに対応するコマンドだけを実行してください。

| 不足しているソフトウェア | 実行するコマンド |
| :--- | :--- |
| `curl` / `wget` / `unzip` | `sudo apt-get install -y curl wget unzip` |
| `bowtie2` | `sudo apt-get install -y bowtie2` |
| `samtools` | `sudo apt-get install -y samtools` |
| `cutadapt` | `sudo apt-get install -y cutadapt` |
| `fastqc` | `sudo apt-get install -y fastqc` |
| `blastn`（`ncbi-blast+`） | `sudo apt-get install -y ncbi-blast+` |
| Python と `numpy` / `HTSeq` | `sudo apt-get install -y python3 python3-numpy python3-htseq` |

> **Python ライブラリに関する注意**  
> Python ライブラリは、Ubuntu 24.04 の公式パッケージから導入します。**`sudo pip` や `pip install --break-system-packages` は実行しないでください。** Ubuntu が管理する Python 環境と競合するおそれがあります。

`python3-htseq` が「パッケージが見つからない（`Unable to locate package`）」と表示される場合は、Ubuntu の Universe リポジトリが有効になっていない可能性があります。次のコマンドを実行してから、上記のインストールを再試行してください。

```bash
sudo apt-get install -y software-properties-common
sudo add-apt-repository -y universe
sudo apt-get update
```

---

## 3. SRA Toolkit の手動インストール

セルフチェックで `fasterq-dump (sratoolkit)` が `[NG]` の場合に実施します。

### ARM64（`aarch64`）の場合

Ubuntu の公式パッケージからインストールします。

```bash
sudo apt-get update
sudo apt-get install -y sra-toolkit
```

*(※ARM64 では Ubuntu の `apt` パッケージを使用するため、Intel / AMD 向けに NCBI から取得するバイナリとは SRA Toolkit のバージョンが異なる場合があります。導入後は「6. インストール結果を確認する」でバージョンを確認してください)*

### Intel / AMD（`x86_64`）の場合

NCBI が公開している Ubuntu 用バイナリをダウンロードします。以下のコマンドは、一時フォルダに展開してから `~/bin/sratoolkit` に配置します（既存の配置先がある場合は、削除せず日時付きの名前に変更して退避します）。

```bash
(
    set -e
    TMP_DIR="$(mktemp -d)"
    trap 'rm -rf "$TMP_DIR"' EXIT

    curl --fail --location --retry 3 \
        --output "$TMP_DIR/sratoolkit.tar.gz" \
        "https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-ubuntu64.tar.gz"

    tar -xzf "$TMP_DIR/sratoolkit.tar.gz" -C "$TMP_DIR"

    SRA_DIR="$(find "$TMP_DIR" -mindepth 1 -maxdepth 1 -type d -name 'sratoolkit.*-ubuntu64' -print -quit)"
    test -n "$SRA_DIR"

    mkdir -p "$HOME/bin"

    if [ -e "$HOME/bin/sratoolkit" ]; then
        mv "$HOME/bin/sratoolkit" "$HOME/bin/sratoolkit.backup.$(date +%Y%m%d%H%M%S)"
    fi

    mv "$SRA_DIR" "$HOME/bin/sratoolkit"
)
```

ダウンロードや展開でエラーが表示された場合は、そのエラー内容を確認してください。成功した場合は、次の「5. PATH（コマンドへの道筋）の設定」に進みます。

---

## 4. SeqKit の手動インストール

セルフチェックで `seqkit` が `[NG]` の場合に実施します（自動セットアップスクリプトと同じ `v2.14.0` を導入します）。

```bash
(
    set -e

    case "$(uname -m)" in
        x86_64)  SEQKIT_ARCH="amd64" ;;
        aarch64) SEQKIT_ARCH="arm64" ;;
        *) echo "未対応の CPU アーキテクチャです: $(uname -m)" >&2; exit 1 ;;
    esac

    SEQKIT_VER="v2.14.0"
    TMP_DIR="$(mktemp -d)"
    trap 'rm -rf "$TMP_DIR"' EXIT

    curl --fail --location --retry 3 \
        --output "$TMP_DIR/seqkit.tar.gz" \
        "https://github.com/shenwei356/seqkit/releases/download/${SEQKIT_VER}/seqkit_linux_${SEQKIT_ARCH}.tar.gz"

    tar -xzf "$TMP_DIR/seqkit.tar.gz" -C "$TMP_DIR"
    test -f "$TMP_DIR/seqkit"

    mkdir -p "$HOME/bin"

    if [ -e "$HOME/bin/seqkit" ]; then
        mv "$HOME/bin/seqkit" "$HOME/bin/seqkit.backup.$(date +%Y%m%d%H%M%S)"
    fi

    install -m 0755 "$TMP_DIR/seqkit" "$HOME/bin/seqkit"
)
```

---

## 5. PATH（コマンドへの道筋）の設定

SRA Toolkit または SeqKit を `~/bin` 以下に手動で配置した場合は、Ubuntu がコマンドの場所を見つけられるように PATH を設定します。

次のコマンドは、設定が `~/.bashrc` にまだ存在しない場合だけ追記します（PATH の先頭に追加するため、今回配置したツールを優先して呼び出せます）。

```bash
PATH_LINE='export PATH="$HOME/bin:$HOME/bin/sratoolkit/bin:$PATH"'

if ! grep -Fqx "$PATH_LINE" "$HOME/.bashrc"; then
    printf '\n%s\n' "$PATH_LINE" >> "$HOME/.bashrc"
fi

source "$HOME/.bashrc"
```

`source ~/.bashrc` を実行した時点で、現在開いているターミナルに設定が反映されます。反映されない場合は、Ubuntu のターミナルを閉じて開き直してください。

---

## 6. インストール結果を確認する

最後に、各コマンドが見つかるか確認します。

```bash
for cmd in curl wget unzip bowtie2 samtools cutadapt fastqc blastn fasterq-dump seqkit python3; do
    if command -v "$cmd" >/dev/null 2>&1; then
        printf '[OK] %-15s %s\n' "$cmd" "$(command -v "$cmd")"
    else
        printf '[NG] %s\n' "$cmd"
    fi
done
```

続いて、Ubuntu 標準の Python で `numpy` と `HTSeq` を読み込めるか確認します。

```bash
/usr/bin/python3 -c "import numpy, HTSeq; print('numpy:', numpy.__version__); print('HTSeq: import OK')"
```

SeqKit と SRA Toolkit のバージョンも確認します。

```bash
seqkit version
fasterq-dump --version
```

すべてのコマンドが `[OK]` となり、Python の確認とバージョン確認でエラーが出なければ、基本的な導入確認は完了です。

同じコマンドが複数の場所に存在する場合は、次のコマンドで候補を確認できます（表示された最初のパスが通常は実際に優先して使われます）。

```bash
type -a seqkit fasterq-dump python3
```

> **Python に関する注意**  
> Conda や Python の仮想環境（venv）を有効にしている場合、`python3` が Ubuntu 標準の Python ではないことがあります。`apt` で導入した `python3-numpy` と `python3-htseq` は、基本的に Ubuntu 標準の `/usr/bin/python3` で確認してください。解析で Conda 等の別環境を使う場合は、その環境にも必要なライブラリを別途導入する必要があります。

---

## 7. よくあるエラーと対処

### `Unable to locate package`（パッケージが見つからない）

まず、パッケージリストを更新します。

```bash
sudo apt-get update
```

`python3-htseq` が見つからない場合は、「2. 基本ツールの個別インストール」にある Universe リポジトリの設定も確認してください。

---

### `Could not resolve host` / `Connection timed out`（通信エラー）

Ubuntu からインターネットに接続できていない可能性があります。ブラウザ等で Windows 側の通信ができることを確認し、少し時間を置いて再試行してください。WSL の通信が復旧しない場合は、**Windows の PowerShell** で次を実行して WSL を再起動してから、Ubuntu を開き直してください。

```powershell
wsl --shutdown
```

*(※このコマンドは Ubuntu のターミナルではなく、Windows の PowerShell で実行します)*

---

### `command not found`（コマンドが見つからない）

手動インストール後に PATH の設定をしていない、または設定が現在のターミナルに反映されていない可能性があります。「5. PATH（コマンドへの道筋）の設定」を実行し、それでも解決しなければ「6. インストール結果を確認する」で実行ファイルの場所を確認してください。

---

### `ModuleNotFoundError: No module named 'HTSeq'`（Python ライブラリが見つからない）

Conda や venv など、Ubuntu 標準とは別の Python 環境を使用している可能性があります。まず次を実行し、Ubuntu 標準の Python で読み込めるか確認してください。

```bash
/usr/bin/python3 -c "import numpy, HTSeq; print('OK')"
```

このコマンドが成功する場合、`apt` による導入自体はできています。解析に使用する Python 環境が別にある場合は、その環境に合わせた導入方法を講習担当者に確認してください。システム Python に対して `pip install --break-system-packages` を実行しないでください。

---

### `dpkg was interrupted`（パッケージ設定が中断された）

`apt` の処理が途中で中断された場合は、次を実行して未完了の設定を修復してから、インストールを再試行してください。

```bash
sudo dpkg --configure -a
sudo apt-get -f install
sudo apt-get update
```

---

### SRA のデータ取得時に接続・設定エラーが出る

`fasterq-dump --version` が成功しても、NCBI からデータを取得する際に別の接続・設定エラーが出ることがあります。その場合は、SRA Toolkit の設定画面を起動する次のコマンドや、NCBI の公式設定ガイドを確認してください。

```bash
vdb-config -i
```

設定画面が表示されたら、NCBI の案内に従って `Main` 画面の `Remote Access` を有効にしてください（キャッシュを利用する場合は `Cache` タブの設定も確認します）。  
*(※テキストベースの操作画面が開きます。`Tab` キーや矢印キーで項目を移動し、`s` キーで保存、`x` キーで終了できます)*  
画面の項目や操作方法が異なる場合は、[NCBI の Quick Toolkit Configuration](https://github.com/ncbi/sra-tools/wiki/03.-Quick-Toolkit-Configuration) を参照してください。

---

## 8. それでも解決しない場合（ChatGPT 等に相談する場合）

上記を試しても解決しない場合は、ChatGPT 等に相談してください。相談するときは、**実行したコマンドと、エラーが表示された部分を省略せずに**伝えると原因を特定しやすくなります。

次の情報をまとめて提示してください。

1. 実行したコマンド
2. エラーメッセージ全文（最初にエラーが出た箇所から）
3. `uname -m` の実行結果
4. `cat /etc/os-release` の実行結果
5. `command -v 対象コマンド` の実行結果（対象コマンドを置き換えて実行）

ChatGPT に相談する場合は、次の文章をコピーして、末尾にコマンドやエラー内容を貼り付けてください。

```text
Windows 11 の WSL2 上に Ubuntu 24.04 を構築し、解析ソフトウェアを導入しています。
以下のコマンドを実行したところエラーが発生しました。

【実行したコマンド】
ここに実行したコマンドを貼り付ける

【エラーメッセージ】
ここにエラー全文を貼り付ける

【uname -m の結果】
ここに結果を貼り付ける

【cat /etc/os-release の結果】
ここに結果を貼り付ける

原因と、初心者でも安全に実行できる対処手順を教えてください。
既存のファイルやソフトウェアを削除・上書きするコマンド、sudo を使うコマンドを提案する場合は、実行前にその目的と影響を説明してください。
```

> **⚠️ セキュリティ上の注意**  
> パスワード、API キー、個人情報などは貼り付けないでください。また、内容を理解できないまま `rm -rf`、`chmod 777`、`sudo pip`、`--break-system-packages` などを含むコマンドを実行しないでください。

---

## 参考リンク

- [NCBI: Installing SRA Toolkit](https://github.com/ncbi/sra-tools/wiki/02.-Installing-SRA-Toolkit)
- [NCBI: Quick Toolkit Configuration](https://github.com/ncbi/sra-tools/wiki/03.-Quick-Toolkit-Configuration)
- [SeqKit: Download / Installation](https://bioinf.shenwei.me/seqkit/download/)
- [Ubuntu 24.04: python3-htseq package](https://packages.ubuntu.com/noble/python3-htseq)

---

* **[[Windows 11 の環境構築（Step 1 & Step 2）へ戻る|setup_win]]**
* **[[Step 3：R および事前パッケージのセットアップへ進む|r_setup]]**