# 実践演習2：RNA-Seq 解析結果の集計(2)（解答）

### 問題 1：データの読み込みと確認（`read.table`, `head`）

セパレータはタブ（`sep="\t"`）、ヘッダはなし（`header=FALSE`）、1列目を行の名前として読み込みます（`row.names=1`）。

```r
eco_rna <- read.table("ecoli.count_all", sep="\t", header=FALSE, row.names=1)
head(eco_rna)
```

---

### 問題 2：各サンプルの総リード数の計算（`apply` + `sum`）

`eco_rna` の各列を列方向（`MARGIN = 2`）にベクトルとして取り出し、`sum` 関数を適用します。

```r
eco_rna_readsum <- apply(eco_rna, 2, sum)
eco_rna_readsum
```

* **確認：** 最初の要素 `eco_rna_readsum[1]` と `sum(eco_rna[, 1])` を実行し、同じ値になることを確認してください。

---

### 問題 3：CPM 値への標準化と行列の転置（`apply` + `t`）

`eco_rna` を行方向（`MARGIN = 1`）のベクトルとみて、同じ要素数（12個）のベクトル `eco_rna_readsum` で割り、$1,000,000$ 倍します。その後、`t()` 関数で転置行列をとって元の「行＝遺伝子、列＝サンプル」の形に戻します。

```r
eco_rna_cpm0 <- apply(eco_rna, 1, '/', eco_rna_readsum) * 1000000
eco_rna_cpm  <- t(eco_rna_cpm0)
head(eco_rna_cpm)
```

---

### 問題 4：条件ごとのレプリケート平均値の計算（自作関数 `calc_means` + `apply`）

あらかじめ定義した `calc_means` 関数を、`apply` 関数を使って `eco_rna_cpm` の各行（`MARGIN = 1`）に対して適用します。結果は前問と同様に行と列が入れ替わるため、`t()` 関数で転置行列をとります。

```r
# 関数の定義（未実行の場合）
calc_means <- function(v) {
  c( mean(v[1:3]), mean(v[4:6]), mean(v[7:9]), mean(v[10:12]) )
}

# 各行への適用と転置（1行にまとめて記述した例）
eco_rna_mean <- t( apply(eco_rna_cpm, 1, calc_means) )
head(eco_rna_mean)
```

* **補足（列名の付与）：** もし結果をファイルに保存したり見やすく整理したりしたい場合は、`colnames(eco_rna_mean) <- c("MG1655_MPOS", "MG1655_Urine", "CFT073_MPOS", "CFT073_Urine")` のように列名をつけておくと便利です。

---

* **[[実践演習2（問題文）へ戻る|case2]]** ｜ **[[補足（公的DBデータ取得）へ進む|suppl]]** ｜ **[[演習問題（Exercise）一覧へ戻る|exercise]]** ｜ **[[トップページへ戻る|Home]]**