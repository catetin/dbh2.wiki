今回のハンズオンで簡易分析/可視化するデータに付いて説明します。

#### 2.1 データの概要
本ハンズオンでは、Kaggle で公開されている以下のデータセットを使用します。

Brazilian E-Commerce Public Dataset by Holist
https://www.kaggle.com/olistbr/brazilian-ecommerce

- ブラジル市場最大のデパートのeコマースストアの公開データセット
- 2016-2018年までの10万件の注文データ
- 小売店はeコマースストアを通じて製品を販売、提携物流会社を用いて、顧客に直接商品を出荷


#### 2.2 簡易分析・可視化の目的
今回は、以下のストーリーで複数の CSV データを結合・簡易分析を行い、可視化することを目的とします。

- 最近顧客満足度 (レビュースコア) が下がっているようだ原因を探って改善策を練ろう。
- ざっと見る限り、デリバリの遅れと製品カテゴリに相関しそうだ。
- まずは定量的に評価しやすいように、視覚化してみよう。


#### 2.3 CSVファイルのダウンロード
[**こちら**](https://github.com/catetin/dbh2) よりCSVファイル x 5 をダウンロードしてください。


#### 2.4 データテーブル概要
公開されているデータセットには8つのテーブルが含まれています。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/5e481e6d-00cc-5d53-f926-49e642adcdae.png)


黄色が注文の製品データ、オレンジが注文の明細データです。赤が注文のヘッダー情報、紫がカスタマーレビューです。この4テーブルと翻訳テーブル、合わせて5つのテーブルを結合後、中間テーブルを作成、集計用のクエリを下記、可視化します。

- Order Item Dataset
- Order Review Dataset
- Orders Dataset
- Products Dataset
- Product Category Name Translation


