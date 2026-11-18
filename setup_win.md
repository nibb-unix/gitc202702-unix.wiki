# Windows 11 の環境構築（Step 1 & Step 2）

本ページでは、Windows 11 に UNIXコマンドを実行できる環境（Ubuntu）を構築し（Step 1）、解析ソフトウェアを一括導入する（Step 2）手順を説明します。

> **💡 はじめに：Windows での解析環境と本コースの位置づけ**
> Windows では標準のままでは UNIX コマンドが使えないため、実際の研究で本格的な大規模解析を行う場合は、UNIX が利用できる計算機環境を別途用意するのが一般的です（例：**計算科学研究センター [RCCS]** や **遺伝研スーパーコンピュータ [DDBJ]** などの外部スパコン利用、あるいは Windows とは別に **Linux 等の UNIX 系マシン** を1台導入して解析する方法）。
>
> 本トレーニングコースでは、そうした専用マシンやサーバーを別途用意せず、**「普段お使いの Windows 端末上で、簡潔な解析やコマンド操作をまず試しに使ってみる」** 状況を作るため、WSL2 を用いて Windows 上に UNIX（Ubuntu）環境を構築します。
> *(※今後、ご自身の研究で本格的な大規模解析を行う際は、上記のスパコンや専用 UNIX マシンの利用を推奨します)*

---

## 1. 【Step 1】UNIX環境の土台づくり（WSL2・Ubuntu 24.04 の導入）

まずは以下の図解PDFマニュアルを開き、手順に従って **Ubuntu 24.04** のインストールと初期設定を行ってください。

* 📥 **[UNIX環境の構築（Windows 11編）PDFマニュアルを開く](https://github.com/nibb-unix/gitc202702-unix/blob/main/documents/setup_win.pdf)**

> **【重要】コマンドを入力する画面（プロンプト）の確認**  
> PDFの手順が完了したら、これ以降の作業はすべて **「Ubuntu」の画面** で行います。
> * **❌ 間違い（PowerShell）：** 文字の先頭が `PS C:\...>` で始まっている画面
> * **⭕ 正解（Ubuntu）：** 文字の最後が `ユーザー名@PC名:~$` で終わっている画面

---

## 2. 【Step 2】解析ソフトウェアの自動インストール

Ubuntu の準備ができたら、講習会で使用する解析ソフトウェアを一括インストールします。

1. **Ubuntu のターミナル** を開きます（プロンプトの末尾が `~$` であることを確認）。
2. 以下の2行のコマンドをコピーし、Ubuntuの画面に貼り付けて `Enter` キーを押してください。

```bash
curl -O https://raw.githubusercontent.com/nibb-unix/gitc202702-unix/main/scripts/setup_win.sh
bash setup_win.sh
```

### 実行中の操作について（パスワード入力）

途中で `[sudo] password for ユーザー名:` と表示されたら、**PDFの手順内でご自身で決めた Ubuntu のパスワード** を入力して `Enter` キーを押してください。
* ※パスワード入力中は、画面に文字や `*` などが一切表示されませんが、キーボードの入力は正常に認識されています。

---

## 3. 完了の確認と次のステップ

スクリプトの処理が終わると、画面の最後に **「環境構築セルフチェック結果」** が表示されます。

1. すべてのツール名に緑色の **`[OK]`** がついていれば、ソフトウェアの導入は成功です。
2. メッセージの指示に従い、設定を反映させるために **一度ターミナル（Ubuntu）のウィンドウを「×」ボタンで完全に閉じてください**。

**▶ 次のステップへ:**  
これで Step 1 と Step 2 は完了です。続いて、**[[Step 3：R および事前パッケージのセットアップ|r_setup]]** へお進みください。

---

## 4. 【参考】自動インストールがうまくいかない場合（手動インストール）

ネットワークのエラー等でスクリプトが途中で止まってしまった場合や、セルフチェックで `[NG]` が消えない場合は、以下の手順で不足しているツールを1つずつ手動でインストールすることができます。  
必要なコマンドの行をコピーして、Ubuntu のターミナルで実行してください。

### A. 基本ツールの個別インストール（apt コマンド）

まずはパッケージのリストを最新に更新します（パスワードを求められます）。

```bash
sudo apt-get update -y

sudo apt-get upgrade -y
```

続いて、以下のコマンドのうち `[NG]` になっているものを1つずつ実行してください（改行ごとに1つのコマンドです）。

```bash
sudo apt-get install -y curl wget unzip

sudo apt-get install -y bowtie2

sudo apt-get install -y samtools

sudo apt-get install -y cutadapt

sudo apt-get install -y fastqc

sudo apt-get install -y ncbi-blast+

sudo apt-get install -y python3-pip python3-numpy python3-htseq
```

### B. sratoolkit の手動インストール

`fasterq-dump (sratoolkit)` が `[NG]` の場合は、以下のコマンドを実行してください。

```bash
mkdir -p ~/bin && cd ~/bin

curl -fsSL -o sratoolkit.tar.gz "https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-ubuntu64.tar.gz"

tar -zxf sratoolkit.tar.gz

mv sratoolkit.*-ubuntu64 sratoolkit

rm sratoolkit.tar.gz
```

### C. seqkit の手動インストール

`seqkit` が `[NG]` の場合は、以下のコマンドを実行してください。

```bash
mkdir -p ~/bin && cd ~/bin

curl -fsSL -o seqkit.tar.gz "https://github.com/shenwei356/seqkit/releases/download/v2.8.2/seqkit_linux_amd64.tar.gz"

tar -zxf seqkit.tar.gz

rm seqkit.tar.gz

chmod +x seqkit
```

### D. パス（PATH）の設定反映

B または C の手動インストールを行った場合は、最後に以下のコマンドを実行してコマンドへの道筋を通し、ターミナルを閉じて開き直してください。

```bash
echo 'export PATH="$HOME/bin:$HOME/bin/sratoolkit/bin:$PATH"' >> ~/.bashrc

echo 'export PATH="$HOME/bin:$HOME/bin/sratoolkit/bin:$PATH"' >> ~/.profile

source ~/.bashrc
```