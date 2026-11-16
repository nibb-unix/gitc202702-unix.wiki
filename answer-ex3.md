# 復習問題3：統計学入門（解答）

> **💡 事前のデータ読み込み**
> 本ページのコードを実行する前に、[[復習問題3（問題文）|ex3]] の「準備」および「5-1」のシミュレーション関数（`nullPvalues` の生成）を実行しておいてください。

---

## 5. 検定と $p$ 値

### 5-1. $t$ 検定における帰無仮説と $p$ 値の確認

#### 問 5-1-1. `nullPvalues` のヒストグラムを描き、帰無仮説のもとでの $p$ 値の分布を求める

```r
hist(nullPvalues)
```

ヒストグラムのビンの幅（階級幅）を $0.05$ 刻みに指定して再度描いてみます（`breaks` 引数）。

```r
hist(nullPvalues, breaks=seq(0, 1, by=0.05))
```

* **解説：** 帰無仮説が正しい（2群の母平均にまったく差がない）場合、$p$ 値は $0$ から $1$ の間で**一様分布**（どの階級もほぼ同じ頻度になる平坦な分布）に従います。そのため、$0.05$ 刻みの階級（全 20 階級）に分けると、各階級に全体の約 $5\%$（1000回中 約50回）ずつが均等に落ちます。

---

#### 問 5-1-2. `nullPvalues` のうち、$0.05$ 以下の検定はいくつあったか？

`which` で条件を満たす要素の位置を取り出し、`length` でその個数を数えます。

```r
length(which(nullPvalues <= 0.05))
```

*(※シミュレーションの乱数によって毎回多少前後しますが、理論上の期待値である **50 個前後** になります。このように、本当は差がないにもかかわらず偶然 $p \le 0.05$ となって有意差ありと判定してしまう誤りを **第一種過誤（偽陽性）** と呼びます)*

---

#### 問 5-1-3. このシミュレーションを再度行った際には同様な結果が得られるか？

`sapply(1:1000, function(x) generate.null.t.test(200, 3))` から再度実行することで確認できます。

```r
nullPvalues <- sapply(1:1000, function(x) generate.null.t.test(200, 3))
hist(nullPvalues, breaks=seq(0, 1, by=0.05))
length(which(nullPvalues <= 0.05))
```

* **（発展）** 上記の「1000回の $t$ 検定」をさらに 100 セット繰り返し、それぞれのセットで $p \le 0.05$ となる回数（第一種過誤の回数）がどのように分布するかを確認してみましょう。

```r
NlowerThan0.05 <- sapply(1:100, function(x)
  length(which(sapply(1:1000, function(x) generate.null.t.test(200, 3)) <= 0.05))
)
hist(NlowerThan0.05)
```

---

### 5-2. シロイヌナズナのトランスクリプトームデータにおけるコサイン係数の検定

コサイン係数については、[[復習問題3（問題文）|ex3]] の「3. 多変量解析・クラスタリング」も参照してください。  
相関係数が $0$ ではないことを検定する一般的な方法（無相関検定）は別にありますが、ここでは **「このデータが取りうるランダムな相関係数とは有意に異なるか」** という2種類の帰無仮説を立てて評価します。

```r
library(coop)    # コサイン係数を高速に計算する関数が含まれている coop パッケージを呼び出す
```

---

#### 問 5-2-1. 特定遺伝子のプロファイルを基準にした並べ替え検定（$p = 0.05$）

まず、帰無分布を生成するための関数を定義します。

```r
## function

# random sampling of values across samples:
# 指定した行（row）以外の遺伝子について、サンプル（列）の並び順を無作為化し、
# 生物学的な対応関係を崩した状態で指定行とのコサイン係数を計算する関数
compute.null.cosine.gene <- function(dat, row) {
  x <- dat                                        # 元の発現量比データをオブジェクト x にコピーする
  permutated <- t(apply(x[-row, ], 1, sample))    # 指定行以外の各遺伝子について、列（サンプル）の値をランダムに並べ替える
  permutated <- rbind(x[row, ], permutated)       # 1行目に元の指定行を置き、その下に無作為化した行を結合する
  tcosine(permutated)[1, -1]                      # 1行目（指定行）と他の全行とのコサイン係数を計算して取り出す
}
```

次に、発現量比データを読み込みます。

```r
## main
ex3_dir <- "~/gitc/data/3_statistics"
dat <- read.delim(
  file.path(ex3_dir, "sato_et_al_2010_plos_pathog_exp-ratio_full.tsv"),
  header=TRUE, row.names=1
)
```

帰無仮説となるコサイン係数の分布（1000回の無作為化）と、実測データのコサイン係数を求めます。

```r
nullCosineMatrixForGene <- sapply(1:1000, function(x) compute.null.cosine.gene(dat, 1))
obs <- tcosine(dat)[1, -1]
```

帰無仮説のコサイン係数（無作為化したデータから求めた値）の上位 $2.5\%$ 点（$97.5$ パーセンタイル：$p < 0.05$ の両側検定における片側 $0.025$ の閾値）を求めます。

```r
RhoThreshold <- round(quantile(nullCosineMatrixForGene, 0.975), 3)
RhoThreshold
```

以上をまとめてヒストグラムで可視化します（上段：実測値の分布、下段：帰無分布）。

```r
par(mfrow=c(2, 1))
par(mar=c(4, 4, 1, 1))
histData <- hist(
  obs,
  xlim=c(-1, 1),
  main="",
  xlab=expression(paste("Observed correlations (", italic(R), ")"))
)
abline(v=RhoThreshold, col="magenta")
text(
  x=RhoThreshold + 0.05, y=max(histData$counts),
  label=expression(paste(italic("R")[p=0.05])),
  adj=c(0, 1)
)

par(mar=c(5, 4, 1, 1))
hist(
  nullCosineMatrixForGene,
  xlim=c(-1, 1),
  main="",
  xlab=expression(paste("Null distribution (", italic(R), ")"))
)
abline(v=RhoThreshold, col="magenta")
```

---

#### 問 5-2-2. データ内の「すべての遺伝子ペア」を基準にした閾値の算出（$p = 0.05$）

考え方は問 5-2-1 と同じですが、帰無仮説の立て方が異なります。問 5-2-1 では「1行目の遺伝子プロファイルに対してサンプルをシャッフルした場合」を帰無仮説としましたが、ここでは **「データ内のすべての遺伝子ペアからランダムに抽出した場合」** を帰無仮説としています。

```r
## function
# random sampling of correlations to collect correlation of random gene pairs:
# 全遺伝子ペアのコサイン類似度行列からランダムにサンプリングを行い、
# 両側 alpha（0.05）の分位点を返す関数
compute.null.cosine.genes <- function(dat, alpha) {
  rhoMatrix <- tcosine(dat)
  rhoDist   <- as.dist(rhoMatrix)

  nullCosines <- sample(rhoDist, nrow(dat), replace=TRUE)
  quantile(nullCosines, c(alpha / 2, 1 - alpha / 2))
}

## main（問 5-2-1 で読み込んだ dat をそのまま使用）
nullCosineMatrixForGenes <- sapply(1:1000, function(x) compute.null.cosine.genes(dat, 0.05))
RhoThresholdAllGenes     <- rowMeans(nullCosineMatrixForGenes)

cat("Null correlation values at p-value in two-sided:",
    RhoThresholdAllGenes, sep="\n")
```

* **結果と考察：**
  * ここで得られる両側検定の閾値は、乱数により毎回多少異なりますが、目安として **`-0.859` と `0.895`** 程度の値が得られます（下側 $2.5\%$ 点と上側 $2.5\%$ 点）。
  * **帰無仮説の置き方による違い：** 通常の無相関検定では「相関係数が $0$ と異なるか」を検定しますが、今回のように共通の刺激（バクテリア接種）に応答した遺伝子群のデータでは、多くの遺伝子ペアがもともと高い正または負の相関を示します。そのため、
    * **問 5-2-1** のように「サンプルの対応関係を崩したランダムデータ」を帰無仮説にする場合と、
    * **問 5-2-2** のように「データ内の全遺伝子ペアの分布」を帰無仮説にする場合
    とでは、有意と判定するための閾値の厳しさが大きく異なります。解析の目的に応じて適切な帰無仮説を設定することが重要です。

---

* **[[復習問題3（問題文）へ戻る|ex3]]**
* **[[演習問題（Exercise）一覧へ戻る|exercise]]**