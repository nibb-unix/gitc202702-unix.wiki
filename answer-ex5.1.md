# 復習問題5-1：バイオインフォマティクス基本ツール（解答）

### 問題 1：リードファイルの統計情報の確認（`seqkit`）

```bash
seqkit stats ecoli.[23].fastq
```

*(※ワイルドカードを使わず、ファイル名を並べて `seqkit stats ecoli.2.fastq ecoli.3.fastq` と指定しても同じ結果が得られます)*

---

### 問題 2：リファレンスゲノムへのマッピング（`bowtie2`）

```bash
bowtie2 -x eco -U ecoli.2.fastq,ecoli.3.fastq -S eco_ex.sam
```

* **注意：** 複数ファイルを指定する際、**カンマ（`,`）の後に半角スペースを入れない**でください（スペースを入れると別の引数として解釈されエラーになります）。

---

### 問題 3：SAM フォーマットから BAM フォーマットへの変換（`samtools`）

```bash
samtools view -bS eco_ex.sam -o eco_ex.bam
```

*(※近年の `samtools` では入力が SAM か BAM かを自動判別するため、`-S` オプションは省略して `samtools view -b eco_ex.sam -o eco_ex.bam` と書くこともできます)*

---

### 問題 4：BAM ファイルの座標順ソート（`samtools`）

```bash
samtools sort eco_ex.bam -o eco_ex_sorted.bam
```

* **補足：** 現行の `samtools` では、問題 3（SAM → BAM 変換）と問題 4（座標ソート）を以下のように1コマンドで一括実行できます（中間ファイル `eco_ex.bam` を作らずに済むため、実際の解析ではこの方法が一般的です）。

```bash
samtools sort eco_ex.sam -o eco_ex_sorted.bam
```

---

### 問題 5：BAM ファイルのインデックス作成（`samtools`）

```bash
samtools index eco_ex_sorted.bam
```

*(※同じディレクトリに `eco_ex_sorted.bam.bai` というインデックスファイルが作成されます。特定の染色体や座標範囲を指定して高速にリードを抽出するには、事前にこのインデックス作成が必要です)*

---

### 問題 6：特定遺伝子領域にマップされたリード数の集計（`samtools` + `wc`）

* **`thrA` 領域（`chr:337-2799`）：**

```bash
samtools view eco_ex_sorted.bam chr:337-2799 | wc
```

  * **結果：** **$277$ リード**（`wc` の出力の左端の数値が行数＝リード数です。行数のみ表示したい場合は `wc -l` を使います）

* **`rpoB` 領域（`chr:4179268-4183296`）：**

```bash
samtools view eco_ex_sorted.bam chr:4179268-4183296 | wc
```

  * **結果：** **$1,015$ リード**

---

* **[[復習問題5-1（問題文）へ戻る|ex5.1]]**
* **[[演習問題（Exercise）一覧へ戻る|exercise]]**