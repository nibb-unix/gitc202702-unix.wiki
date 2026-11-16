# 復習問題2：R（解答）

---

## （基本演算編）

### 問題 1：データフレームの作成と単位変換

1. 身長の列（1列目）を抜き出して cm に変換：

```r
h <- women[, 1] * 2.54
```

2. 体重の列（2列目）を抜き出して kg に変換：

```r
w <- women[, 2] * 0.454
```

3. 新しいデータフレーム `women2` を作成：

```r
women2 <- data.frame(height=h, weight=w)
```

---

### 問題 2：ボディマス指数（BMI）の計算

身長の単位を cm から m に直すため `100` で割ってから 2 乗します。

```r
women2[, 2] / (women2[, 1] / 100)^2
```

* **計算結果：** `24.05638 23.65213 23.45671 ... 22.19570 22.26216` となります。

---

### 問題 3：データの並べ替え（`sort` と `order`）

1. `Murder` のカラムを抽出し、大きい順（降順：`decreasing=TRUE`）に並べ替え：

```r
sort(USArrests$Murder, decreasing=TRUE)
```

2. `order` を使って並べ替えの位置情報を取得し、その順に `USArrests` の行を並べ替え：

```r
murder_order <- order(USArrests$Murder, decreasing=TRUE)
USArrests[murder_order, ]
```

*(※変数 `murder_order` を介さずに、以下のように1行にまとめて書くこともできます)*

```r
USArrests[order(USArrests$Murder, decreasing=TRUE), ]
```

---

## （統計解析編）

### 問題 1：条件によるデータの抽出とファイル出力

1. 男性で喫煙歴がある人のデータを抽出し、その行数を数えます。`A %in% B`（「`A` が `B` の要素のうちどれかと一致する」という意味の演算子）を使います。

```r
cancer.subset <- subset(cancer, gender=="male" & smoking %in% c("former", "current"))
nrow(cancer.subset)
```

* **結果：** `62` 人

2. `cancer.subset` から `gene1` の発現データを抜き出して平均値を計算：

```r
mean(cancer.subset$gene1)
```

* **結果：** `11.44719`

3. タブ区切りテキストファイル（`sep="\t"`）として保存：

```r
write.table(cancer.subset, sep="\t", file="cancer.subset.txt")
```

---

### 問題 2：散布図・回帰直線・凡例の作成

> **💡 R 4.0 以降での色分け指定（`as.factor`）について**
> 現在の標準的な R（バージョン 4.0 以降）では、テキストファイルから読み込んだ文字列データは自動的に因子型（`factor`）にならず、文字列型（`character`）として扱われます。そのため、`col=cancer$gender` とそのまま指定すると `invalid color name 'male'` というエラーになります。以下のように **`as.factor(...)`** で囲んで因子型に変換して指定してください（またはデータ読み込み時に `read.table(..., header=TRUE, stringsAsFactors=TRUE)` を指定します）。

1. `gene1` と `gene2` の散布図を作成し、`gender` によって点を色分け：

* **解 1）** `x` 軸、`y` 軸のデータをそれぞれ指定する一般的な書き方です（`xlab`, `ylab` で各軸のラベルを見やすく書き直しています）。

```r
plot(cancer$gene1, cancer$gene2, col=as.factor(cancer$gender), xlab="gene1", ylab="gene2")
```

* **解 2）** モデル式（`y ~ x`）を使った書き方です。

```r
plot(gene2 ~ gene1, cancer, col=as.factor(gender))
```

* **（参考 1）** 解 1 は `attach` を使うと以下のように簡潔に書けます。`attach` は変数名をデータフレームからとる（変数名のサーチパスに加える）ことを指示する関数です。

```r
attach(cancer)
plot(gene1, gene2, col=as.factor(gender))
```

* **（参考 2）** 任意の色を指定して色分けしたい場合は以下のような書き方があります。

```r
color <- c("red", "blue")    # 1番目を赤、2番目を青に設定する
plot(gene2 ~ gene1, cancer, col=color[as.factor(gender)])
```

*(※この動作を理解するために、`color[as.factor(cancer$gender)]` をコンソールで実行して中身を見てみましょう)*

2. 散布図に回帰直線を引きます。まず `lm` で線形モデルへのあてはめを行い、結果を変数（`ex.lm`）に格納します。それを用いて `abline` で回帰直線を引きます。

```r
ex.lm <- lm(gene2 ~ gene1, cancer)
abline(ex.lm)
summary(ex.lm)
```

* **有意性の判定：** `summary(ex.lm)` の出力結果の最後の行から `p-value: 0.3965` と読み取れます。有意水準 $0.01$ より大きいため、**有意ではありません**。

3. 凡例（レジェンド）の作成：

```r
legend('topleft', legend=c('female', 'male'), pch=1, col=c(1, 2))
```

---

### 問題 3：<u>＊</u> 主成分分析（PCA）

1. 主成分分析の実行（1〜3 を順に実行）：

```r
gene_exp <- cancer[, 5:10]
gene_exp.prcomp <- prcomp(gene_exp)
biplot(gene_exp.prcomp)
```

2. 散布図への色づけ：

* **a) `tissue` での色づけ：**

```r
plot(gene_exp.prcomp$x[, c(1, 2)], col=as.factor(cancer$tissue))
```

* **b) `gender` での色づけ：**

```r
plot(gene_exp.prcomp$x[, c(1, 2)], col=as.factor(cancer$gender))
```

* **考察：** 第1主成分（PC1：横軸）は **`tissue`（`tumor` か `normal` か）**、第2主成分（PC2：縦軸）は **`gender`（`male` か `female` か）** を反映しています。

---

## （関数の作成）

### 問題 1：二乗平均平方根（RMS）を計算する関数の作成

関数は以下の通りです。ただし仮引数 `x` は（関数内で一貫していれば）どんな名前に置き換えても構いません。

```r
RMS <- function(x) {
  return( sqrt(mean(x^2)) )
}

RMS(1:5)
```

* **計算結果：** `RMS(1:5)` の値は `3.316625` となります。

---

### 問題 2：<u>＊</u> `plotAll` 関数の仕組みの理解

1. R のメニューから `plotAll.R` を開き、コード全体を選択して実行（Mac は `Command + Enter`、Windows は `Ctrl + R`）したあと、コンソールで以下を実行します。

```r
plotAll(cancer[, 1:4])
```

2. `plotAll.R` のプログラム中に2つある `plot` コマンドのうち、最初のものは対角線上（`x` 軸と `y` 軸の列番号が等しい場合）、2番目がそれ以外のプロットを作成します。タイトルやラベルを無視すると以下の通りになります。

* **左上のプロット（1行1列目）：**
  ```r
  plot(cancer[, 1])
  ```
* **その下のプロット（2行1列目）：**
  ```r
  plot(cancer[, 2], cancer[, 1])
  ```

*(※参考：タイトルやラベルまで再現すると以下のようになります)*

```r
# 左上（1行1列目）
plot(cancer[, 1], main=names(cancer[, 1:4])[1])

# 2行1列目
plot(cancer[, 2], cancer[, 1], xlab=names(cancer[, 1:4])[2], ylab=names(cancer[, 1:4])[1])
```

---

* **[[復習問題2（問題文）へ戻る|ex2]]**
* **[[演習問題（Exercise）一覧へ戻る|exercise]]**