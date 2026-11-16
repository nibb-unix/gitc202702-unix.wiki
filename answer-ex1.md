# 復習問題1：UNIX 基本コマンド（解答）

> **💡 ヒント（セミコロン `;` の使い方）**  
> コマンドを `;` で区切ると、複数のコマンドを1行に続けて実行できます。たとえば `mkdir Human; mkdir Mouse` と書くことは、以下のように2行に分けて実行することと同じ意味になります。
> ```bash
> mkdir Human
> mkdir Mouse
> ```

---

### 問題 1：ディレクトリの移動と確認

1. **Windows 11 の場合：** スタートメニュー（または検索）から「ターミナル」を開き、`Ubuntu-24.04` のタブを開きます。  
   **macOS の場合：** Finder から「アプリケーション」＞「ユーティリティ」＞「ターミナル.app」を開きます。
2. カレントディレクトリの移動：
   ```bash
   cd ~/gitc/data/1_unix/exercise
   ```
3. カレントディレクトリのパス確認：
   ```bash
   pwd
   ```
4. カレントディレクトリの内容表示：
   ```bash
   ls
   ```

---

### 問題 2：ディレクトリ作成とファイルのコピー・移動

1. `test` ディレクトリの作成：
   ```bash
   mkdir test
   ```
2. すべての FASTA ファイルを `test` へコピー：
   ```bash
   cp *.fasta test
   ```
3. `test` ディレクトリの内容確認：
   ```bash
   ls test
   ```
4. `test` ディレクトリへ移動：
   ```bash
   cd test
   ```
5. `Human` と `Mouse` ディレクトリの作成：
   ```bash
   mkdir Human; mkdir Mouse
   ```
6. 生物種ごとのディレクトリへファイルを移動：
   ```bash
   mv *HUMAN.fasta Human; mv *MOUSE.fasta Mouse
   ```
7. 移動結果の確認：
   ```bash
   ls Human; ls Mouse
   ```

---

### 問題 3：ファイルの結合とリダイレクト

1. `Mouse` ディレクトリへ移動：
   ```bash
   cd Mouse
   ```
2. すべての FASTA ファイルの内容を画面に出力：
   ```bash
   cat *.fasta
   ```
3. 出力を `mouse.fasta` に書き出し：
   ```bash
   cat *.fasta > mouse.fasta
   ```

---

### 問題 4：パターン検索とパイプ処理

1. 遺伝子配列名を表す行（`>` で始まる行）を検索：
   ```bash
   grep '^>' mouse.fasta
   ```
   * **解説：** FASTA ファイルの配列名を表す行頭文字と、シェルにおけるリダイレクト記号はどちらも `>` です。リダイレクトではなく単なる文字（および行頭を表す正規表現 `^`）として検索させるため、シングルクォーテーション `''` で囲みます。
2. 検索結果を `mouse_list` に書き出し：
   ```bash
   grep '^>' mouse.fasta > mouse_list
   ```
3. `mouse_list` の行数を調べる：
   ```bash
   wc mouse_list
   ```
   *(※行数だけを表示したい場合は `wc -l mouse_list` とします)*
4. 中間ファイルを作らずにパイプ `|` で行数を数える：
   ```bash
   grep '^>' mouse.fasta | wc
   ```
   *(※行数だけを表示したい場合は `grep '^>' mouse.fasta | wc -l` とします)*

---

### 問題 5：<u>＊</u> アーカイブの作成とディレクトリの削除

1. `~/gitc/data/1_unix/exercise/test` ディレクトリへ移動：
   ```bash
   cd ..
   ```
   *(または `cd ~/gitc/data/1_unix/exercise/test`)*
2. `Human` ディレクトリの圧縮アーカイブを作成：
   ```bash
   tar zcvf human.tar.gz Human
   ```
3. 圧縮アーカイブの中身を確認：
   ```bash
   tar ztvf human.tar.gz
   ```
4. 元の `Human` ディレクトリを削除：
   ```bash
   rm -rf Human
   ```
   * **注意：** `rm -rf` は確認メッセージなしでディレクトリごと完全に削除する強力なコマンドです。削除対象の名前や現在のディレクトリ位置を十分に確認してから実行してください。

---

### 問題 6：<u>＊</u> ファイルの検索

```bash
find ~ -name 2D2L_rep1_R1.fastq
```

* **解説：** `find` コマンドは、検索の起点になるディレクトリパス（ここではホームディレクトリ `~`）を最初に指定し、評価式 `-name` の後ろにファイル名を指定することでディレクトリツリー全体を再帰的に検索します。指定するファイル名にはワイルドカード `*` などを使用したパターンマッチによる検索も可能です。
* *(※演習データ内には複数箇所に同名ファイルが存在するため、複数のパスが表示されることがあります)*

---

* **[[復習問題1（問題文）へ戻る|ex1]]**
* **[[演習問題（Exercise）一覧へ戻る|exercise]]**