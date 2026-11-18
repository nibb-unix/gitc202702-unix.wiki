# macOS の環境構築（Step 1 & Step 2）

本ページでは、macOS で UNIXコマンドを実行するための土台を準備し（Step 1）、解析ソフトウェアを一括導入する（Step 2）手順を説明します。

> **💡 はじめに：macOS での解析環境と本コースの位置づけ**
> 
> macOS はもともと UNIX 系の OS（Darwin）をベースとしているため、標準搭載の「ターミナル.app」から基本的な UNIX コマンドを使用できます。ただし、初期状態ではバイオインフォマティクス専用の解析ソフトは入っていないため、開発ツールとパッケージ管理システム（Homebrew）を導入する必要があります。
>
> なお、実際の研究で本格的な大規模解析を行う場合は、高性能な計算機環境を別途用意するのが一般的です（例：**計算科学研究センター [RCCS]** や **遺伝研スーパーコンピュータ [DDBJ]** などの外部スパコン利用、あるいは専用の **Linux サーバー・ワークステーション** を導入して解析を行う方法）。
>
> 本トレーニングコースでは、そうした専用マシンやサーバーを別途用意せず、**「普段お使いの Mac 端末上で、簡潔な解析やコマンド操作をまず試しに使ってみる」** 状況を作るため、お手元の Mac 上に解析環境を構築します。
> *(※今後、ご自身の研究で本格的な大規模解析を行う際は、上記のスパコンや専用 UNIX マシンの利用を推奨します)*

---

## 1. 【Step 1】UNIX環境の土台づくり（ターミナル・Homebrew の導入）

まずは以下の図解PDFマニュアルを開き、手順に従って「ターミナル.app」の起動と、ソフトウェア管理ツール（Homebrew）のインストールを行ってください。

* 📥 **[UNIX環境の構築（macOS編）PDFマニュアルを開く](https://github.com/nibb-unix/gitc202702-unix/blob/main/documents/setup_mac.pdf)**

> ※PDF内の「Installation successful!」の画面まで確認できたら、次の Step 2 へ進んでください。

---

## 2. 【Step 2】解析ソフトウェアの自動インストール

土台の準備ができたら、講習会で使用する解析ソフトウェアを一括インストールします。

1. **ターミナル** を開きます。
2. 以下の2行のコマンドをコピーし、ターミナルの画面に貼り付けて `Enter` キーを押してください。

```bash
curl -O https://raw.githubusercontent.com/nibb-unix/gitc202702-unix/main/scripts/setup_mac.sh
bash setup_mac.sh
```

### 実行中の操作について

* ツールのダウンロードとインストールが自動的に進みます。通信環境やMacの性能により、完了まで **5分〜15分程度** かかる場合があります。
* 途中で画面の動きが止まったように見えても、入力待ち（プロンプト `%` が戻ってくる）状態になるまでそのままお待ちください。PCがスリープしないようご注意ください。

---

## 3. 完了の確認と次のステップ

スクリプトの処理が終わると、画面の最後に **「環境構築セルフチェック結果」** が表示されます。

1. すべてのツール名に緑色の **`[OK]`** がついていれば、ソフトウェアの導入は成功です。
   * *(※赤い `[NG]` が出た場合は、通信エラーの可能性があります。ターミナルを一度閉じて開き直し、再度上記の `bash setup_mac.sh` を実行してください)*
2. メッセージの指示に従い、設定を確実に反映させるために **一度ターミナルのウィンドウを完全に閉じて（`Command + Q`）、開き直してください**。

**▶ 次のステップへ:**  
これで Step 1 と Step 2 は完了です。続いて、**[[Step 3：R および事前パッケージのセットアップ|r_setup]]** へお進みください。

---

## 4. 【参考】自動インストールがうまくいかない場合（手動インストール）

ネットワークのエラー等でスクリプトが途中で止まってしまった場合や、セルフチェックで `[NG]` が消えない場合は、以下の手順で不足しているツールを1つずつ手動でインストールすることができます。  
必要なコマンドの行をコピーして、ターミナルで実行してください。

### A. Homebrew の PATH 設定とデータベース更新

まず、`brew` コマンドが認識されるように設定し、インストール用データベースを更新します（Apple Silicon Mac と Intel Mac のどちらでも動作するコマンドです）。

```bash
if [ -x "/opt/homebrew/bin/brew" ]; then eval "$(/opt/homebrew/bin/brew shellenv)"; fi

brew update

brew tap brewsci/bio
```

### B. 解析ツールの個別インストール（brew install）

セルフチェックで `[NG]` になっていたツールを、1つずつコピーして実行してください（改行ごとに1つのコマンドです）。

```bash
brew install wget

brew install bowtie2

brew install fastqc

brew install seqkit

brew install cutadapt

brew install sratoolkit

brew install samtools

brew install blast

brew install python3
```

### C. Python ライブラリのインストール（pip）

Python ライブラリ（`numpy`, `HTSeq`）が `[NG]` の場合は、以下のコマンドを1つずつ実行してください。

```bash
python3 -m pip install --upgrade --break-system-packages numpy

python3 -m pip install --upgrade --break-system-packages HTSeq
```