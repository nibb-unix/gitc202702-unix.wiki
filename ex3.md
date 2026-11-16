# 復習問題3：統計学入門

## 目標

* 多数の行、列から構成される数値データを可視化する。
* 多数の行、列から構成される数値データの特徴・低次元表現を計算し、可視化する。
* シミュレーションを通して帰無仮説の概念と第一種過誤率を理解し、帰無仮説下での $p$ 値の分布を学ぶ。
* 自身が着目する統計量について帰無仮説を設定し、評価する過程を学ぶ。

---

## 使用データセットの説明

シロイヌナズナの自然免疫応答に関わる遺伝子の変異体にバクテリアを接種して6時間後のトランスクリプトームデータ（[Sato et al. (2010)](https://journals.plos.org/plospathogens/article?id=10.1371/journal.ppat.1001011)）を使用します。  
[9種のホルモンシグナル伝達や機能に関する22種の変異体](https://journals.plos.org/plospathogens/article/figure?id=10.1371/journal.ppat.1001011.t001)のデータがあるため、クラスタリング（グループ分け）の練習データとして選定しています。

各ファイルは事前準備で配置した **`~/gitc/data/3_statistics/`** フォルダ内に格納されています（個別閲覧は [リポジトリ内のデータフォルダ](https://github.com/nibb-unix/gitc202702-unix/tree/main/ex3) からも可能です）。

* **`sato_et_al_2010_plos_pathog_SBQed.tsv`**
  * ノーマライゼーション済みのトランスクリプトームデータ（数値は二進対数 $\log_2$）
* **`sato_et_al_2010_plos_pathog_exp-ratio_full.tsv`**
  * `sato_et_al_2010_plos_pathog_SBQed.tsv` を線形モデルで解析し、野生型－変異体間で遺伝子発現量に差があったと判定した遺伝子セットのデータ。数値は二進対数の発現量比（log_2(変異体) - log_2(野生型)）
* **`sato_et_al_2010_plos_pathog_exp-ratio_small.tsv`**
  * 練習用に `sato_et_al_2010_plos_pathog_exp-ratio_full.tsv` の一部を抽出したデータ（61遺伝子 × 8遺伝子型）

> **⚠️ Windows版 R をお使いの方へ**
> Windows版 R では、`setwd("~/gitc/data/3_statistics")` を直接実行するとパスが見つからずエラーになります。  
> 先に R のメニューバーから **「ファイル」＞「ディレクトリの変更...」** をクリックし、デスクトップの **`gitc`** ショートカットを辿って `data` ＞ `3_statistics` フォルダを選択してから、以下のコードの `ex3_dir <- "."` に書き換えて実行してください。

---

## 演習問題

### 準備：データの読み込み

コース講義中に受講生が取り組む際には時間の都合上、以下のコードを R コンソールにコピー＆ペーストして実行してください。

```r
ex3_dir <- "~/gitc/data/3_statistics/"
setwd(ex3_dir)

norm_data <- read.delim(
  "./sato_et_al_2010_plos_pathog_SBQed.tsv",
  header=TRUE, row.names=1
)
exp_data <- norm_data[, grep("_exp_val$", colnames(norm_data))]
g1_data  <- exp_data[, grep("^g01_", colnames(exp_data))]
colnames(g1_data) <- gsub(
  "(g\\d{2}_|_Pst.aR2_6h_exp_val)",
  "",
  colnames(g1_data)
)
```

---

### 1. データの分布と相関（スライド 11）

1. 反復データの散布図を描画する
2. 個々のデータの分布を確認する
3. 分布をもとに相関係数を求める

以下のコードのタイピングを簡便にするために、初めにこの例で繰り返し使用するデータをオブジェクトとして定義しておきます。

```r
col0_1 <- g1_data[, 1]
col0_2 <- g1_data[, 9]
```

#### 1-1. 反復データの散布図を描画する

```r
plot(x=col0_1, y=col0_2)

# 軸にラベルもつけたい場合は以下を実行
# plot(x=col0_1, y=col0_2, xlab="Col-0 rep1", ylab="Col-0 rep2")
```

#### 1-2. 個々のデータの分布を確認する

```r
# 複数のサンプルの分布を同じ横軸（階級）で比較するために一旦、全データでヒストグラムを計算しておく
hist_data <- hist(unlist(g1_data))

layout(matrix(1:2, nrow=2))
hist(col0_1, breaks=hist_data$breaks)
abline(v=mean(col0_1), lty=2)
hist(col0_2, breaks=hist_data$breaks)
abline(v=mean(col0_2), lty=2)
```

#### 1-3. 分布をもとに相関係数を求める

```r
cor(x=col0_1, y=col0_2)
cor(col0_1, col0_2, method="spearman")
```

---

### 2. 相関距離による階層クラスタリング（スライド 30-33）

```r
# グラフの画面分割を1画面に戻す
layout(matrix(1, nrow=1))

col0_rps2_data <- g1_data[, c(1, 7, 9, 15, 17, 23)]
cor_table <- cor(col0_rps2_data)
dis_table <- as.dist(1 - cor_table)
plot(hclust(dis_table))
```

---

### 3. 多変量解析・クラスタリング

データセット `sato_et_al_2010_plos_pathog_exp-ratio_small.tsv`（61遺伝子 × 8遺伝子型）を R で読み込んで、`image` 関数、`heatmap` 関数で可視化し、`image` 関数と `heatmap` 関数の違いを確認します。

```r
ex3_dir         <- "~/gitc/data/3_statistics"
data_small_path <- file.path(ex3_dir, "sato_et_al_2010_plos_pathog_exp-ratio_small.tsv")

small_data <- read.delim(
  data_small_path,
  header=TRUE, row.names=1
)

str(small_data)        # 読み込んだデータの構造を確認する
```

`image` 関数で読み込んだ数値行列をカラーコードとして可視化します。

```r
image(t(small_data))
```

`heatmap` 関数で階層クラスタリングしてデータを並び替えて可視化します。

```r
heatmap(as.matrix(small_data))
```

#### （発展）コサイン係数を距離尺度とした階層クラスタリングとヒートマップ描画

新たな距離尺度として**コサイン係数**を使用し、自分で距離行列を作成して階層クラスタリングおよびヒートマップ描画を行います。データセットは引き続き `sato_et_al_2010_plos_pathog_exp-ratio_small.tsv`（61遺伝子 × 8遺伝子型）を使います。  
なお、`PR-1`（`At2g14610`）は *P. syringae* に対する防御応答の主要なホルモンであるサリチル酸を介したシグナル伝達経路のマーカー遺伝子です。

コサイン係数の計算は `coop` パッケージの `tcosine` 関数が高速です。また、`heatmap` および `heatmap.2`（`gplots` パッケージ）では、引数に
* `Rowv=as.dendrogram(...)`（行のクラスタリング結果オブジェクト）
* `Colv=as.dendrogram(...)`（列のクラスタリング結果オブジェクト）

と指定することで、任意のクラスタリング結果でヒートマップを描くことができます。

##### 準備（パッケージの読み込み）

```r
library(coop)
library(gplots)
```

##### 実行 1：コサイン係数を使って行（遺伝子）をクラスタリングする

```r
rowClusters <- hclust(
  as.dist(1 - tcosine(as.matrix(small_data)))
)
```

> **[補足] コサイン係数の扱いを検討する**
> コサイン係数は $-1$ から $1$ までの範囲の値をとり、コサイン係数 $= 1$ は2つのプロファイルの角度が $0^\circ$、コサイン係数 $= -1$ は $180^\circ$、コサイン係数 $= 0$ は $90^\circ$（直角、無相関）です。
> 今回のデータは野生型と変異体の発現プロファイルの対数比であり、ある遺伝子 A から計算したコサイン係数 $= 1$ の遺伝子 B とコサイン係数 $= -1$ の遺伝子 C がある場合には、遺伝子 B と C は対数比の $+/-$ が反転した遺伝子です。
>
> ![cosine_theta_image](https://github.com/user-attachments/assets/6a684ec7-0dac-491a-82b2-2b61ec579004)
>
> 研究者がこれら A, B, C をどのようにクラスタリングしたいかは解析の目的によります。転写の活性化と抑制を「ある共通の転写制御メカニズムによって同時に制御される」と仮定して同じクラスターにまとめたい場合と、分けて解析したい場合があります。以下のコードでそれぞれのデンドログラム（樹形図）を比較して確認してみましょう。

```r
# 活性化・抑制を同じクラスターにまとめたい場合（絶対値 abs をとる）
rowClusters2 <- hclust(
  as.dist(1 - abs(tcosine(as.matrix(small_data))))
)

layout(matrix(1:2, ncol=2))
plot(rowClusters)  # 活性化・抑制を分けてクラスタリングしたい場合
plot(rowClusters2) # 活性化・抑制をまとめてクラスタリングしたい場合
```

##### 実行 2：コサイン係数を距離尺度としたクラスタリング結果をヒートマップで可視化する

コサイン係数を距離尺度とした行データ（遺伝子）のクラスタリング結果は上記で `rowClusters` として定義してあります。  
列データ（サンプル）も同様にコサイン係数の距離行列を求め、`hclust` 関数でクラスタリングを実行します（列方向のコサイン類似度は `cosine` 関数を使用します）。

```r
# 画面分割を1画面に戻す
layout(matrix(1, nrow=1))

# 行のクラスタリング: rowClusters として計算済み
# 列のクラスタリング:
colClusters <- hclust(
  as.dist(1 - cosine(as.matrix(small_data)))
)
```

`heatmap.2` でヒートマップを描きます。`Rowv`, `Colv` 引数には `as.dendrogram` 関数を介して上記クラスタリング結果を渡します。

```r
heatmap.2(
  as.matrix(small_data),
  Rowv=as.dendrogram(rowClusters), Colv=as.dendrogram(colClusters),
  scale="none", trace="none",
  sepcolor="black", colsep=0:ncol(small_data), rowsep=0:nrow(small_data),
  sepwidth=c(0.01, 0.01),
  density.info="none", col=bluered(64),
  cexRow=(0.2 + 1/log10(nrow(small_data)))/3*2,
  RowSideColors=ifelse(rownames(small_data)=="At2g14610", "magenta", "grey")
)
```

---

### 4. 主成分分析（PCA）

同じデータセット（`small_data`）を主成分分析を用いて解析します。この演習では、`PR-1`（`At2g14610`）の主成分得点や、`npr1-1`, `sid2-2` の因子負荷量など、サリチル酸シグナル伝達経路に注目して主成分分析の結果を評価しましょう。

#### 4-1. 主成分分析を行う `PCA` 関数を読み込む

`PCA` 関数は [佐藤講師が作成したカスタム関数](https://github.com/satoxlab/NIBB-GITC-introductory-statistics/blob/main/multivariate_analysis_source.R) です。カスタム関数の内部では R 標準（`base`）の `prcomp` を使用しています（`prcomp` 単体では因子負荷量 loadings を直接出力しないため、カスタム関数を使用しています）。

```r
source("https://raw.githubusercontent.com/satoxlab/NIBB-GITC-introductory-statistics/main/multivariate_analysis_source.R")
```

#### 4-2. 主成分分析の仕組みを理解できる低次元データで試してみる

2次元で直感的に可視化できるようにするために、2サンプル分だけのデータで主成分分析を行います。ここではサリチル酸シグナル伝達変異体の `npr1-1` と `sid2-2`（7列目と8列目）を用います。

```r
test_PCA <- PCA(small_data[, 7:8])
plot(small_data[, 7], small_data[, 8]) # 元データ
abline(h=0, v=0)
plot.PCA(test_PCA, "scores")           # 主成分得点
```

主成分得点が、元データ（`npr1-1`, `sid2-2` の遺伝子発現データ）を主成分分析で回転させた座標に投射したデータになっていることがわかります。主成分分析はこのようにデータの分散を最もよく説明する軸を見つけて回転させるアルゴリズムです。

#### 4-3. `small_data` 全データで主成分分析を実行する

```r
PCAresults <- PCA(small_data)
```

サリチル酸シグナル伝達経路の変異体（`npr1-1`, `sid2-2`）を手がかりに、結果を**因子負荷量（サンプル）**で可視化してみます。ここではデータの大きな特徴を捉えるために、寄与率が高い第1主成分（PC1）と第2主成分（PC2）を用います。

```r
kPC1 <- 1
kPC2 <- 2
plot.PCA(PCAresults, which="loadings", pc.no=c(kPC1, kPC2), cex=0.5, markers=c("npr1.1", "sid2.2"))
text(x=PCAresults$factor.loadings[, kPC1], y=PCAresults$factor.loadings[, kPC2] + 0.05, labels=rownames(PCAresults$factor.loadings))
```

次に、第1主成分、第2主成分に関して**主成分得点（遺伝子）**の情報を可視化してみます。サリチル酸シグナル伝達経路のマーカー遺伝子（`PR-1`: `At2g14610`）を手がかりにするためにハイライトします。

```r
plot.PCA(PCAresults, which="scores", pc.no=c(kPC1, kPC2), cex=0.5, markers=c("At2g14610"))
```

---

### 5. 検定と $p$ 値

#### 5-1. $t$ 検定における帰無仮説と $p$ 値を R を使って確認してみよう

以下の実験を考えてみます。

> キイロショウジョウバエのある系統を 200 匹準備し、その中から 3 匹を使って測定を行う。同一系統からランダムに選ばれた 3 匹を 2 セット準備し、平均値を比較した場合には本来有意な差はないはずである。  
> しかし、$p$ 値とは「帰無仮説（この場合は2セットの個体群からの測定値の平均に差がない）のもとで、得られた統計量以上の差が観察される確率」であり、慣例的に $p < 0.05$ の場合に2群に違いがあると判定される。同じ集団からサンプリングして比較することで帰無仮説のもとでの $p$ 値を 1000 回生成し、その分布を観察する。

以下の R コードを実行して、帰無仮説のもとで得られる $p$ 値を 1000 個取得してください。

```r
prep.and.select.samples <- function(N, n) {
  replicatePopulation <- rnorm(N, 0, 1)
  sample(replicatePopulation, n)
}

generate.null.t.test <- function(N, n) {
  t.test(
    x=prep.and.select.samples(N, n),
    y=prep.and.select.samples(N, n),
    var.equal=TRUE
  )$p.value
}

nullPvalues <- sapply(1:1000, function(x) generate.null.t.test(200, 3))
str(nullPvalues) # nullPvalues に 1000 個の値が入っているか確認
```

* **問 5-1-1.** `nullPvalues` のヒストグラムを描き、この帰無仮説のもとでの $p$ 値の分布を確認しなさい。
* **問 5-1-2.** `nullPvalues` のうち、$0.05$ 以下の検定はいくつあったか？ `length`, `which` 関数等を使って確認しなさい。
* **問 5-1-3.** このシミュレーションを再度行った際には同様な結果が得られるか？確認しなさい。

---

#### 5-2. コサイン係数（類似度）の統計的有意性を並べ替え検定（Permutation test）で評価する

多変量解析用データセット `sato_et_al_2010_plos_pathog_exp-ratio_full.tsv` からコサイン係数（類似度）を求め、ある遺伝子ペアのコサイン係数が統計的にも有意かを調べます。  
ここでの検定は「相関係数が $0$ かどうか」の検定ではなく、**「このデータが取りうるランダムな相関係数とは有意に異なるか」**について帰無仮説を立てて調べます。

* **問 5-2-1.** データ中のある遺伝子（1行目の遺伝子）の発現プロファイルと他の遺伝子の発現プロファイルのコサイン係数が、データ内の数値から偶然得られる値とは有意に異なるかを $p = 0.05$（両側）を基準に評価しなさい。

##### 準備（関数の定義）

```r
library(coop)

# コサイン係数を検定したい遺伝子を行番号（row）で指定し、
# それ以外の遺伝子の発現データについてサンプル（列）の順番を無作為化（ランダム化）して
# 指定遺伝子とのコサイン係数を計算する関数
compute.null.cosine.gene <- function(dat, row) {
  x <- dat
  # 指定行以外の各行について、列の並び順をランダムにシャッフルする
  permutated <- t(apply(x[-row, ], 1, sample))
  permutated <- rbind(x[row, ], permutated)
  tcosine(permutated)[1, -1]
}
```

##### 実行と可視化

```r
dat <- read.delim(
  file.path(ex3_dir, "sato_et_al_2010_plos_pathog_exp-ratio_full.tsv"),
  header=TRUE, row.names=1
)

nullCosineMatrixForGene <- sapply(1:1000, function(x) compute.null.cosine.gene(dat, 1))
obs                     <- tcosine(dat)[1, -1]

RhoThreshold <- round(quantile(nullCosineMatrixForGene, 0.975), 3)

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

* **問 5-2-2.** データ中のある遺伝子の発現プロファイルと他の遺伝子の発現プロファイルのコサイン係数が、**データ内のすべての遺伝子ペアから偶然得られる値**とは有意に異なるかを $p = 0.05$（両側）を基準に評価するための閾値となるコサイン係数を求めなさい。

---

* **[[復習問題3 解答を見る|answer-ex3]]**
* **[[演習問題（Exercise）一覧へ戻る|exercise]]**