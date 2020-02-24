# 操作の流れ

## ログイン

ログインすると、メインメニューが出るので、操作を選ぶ。
   - **Search Item by Camera**: カメラを使ったアイテム検索
   - **Search Item by Item Code/Name**: アイテムコード／アイテム名検索
   - **Create Image Key for the Item**: カメラを使ったアイテム検索を行うためのイメージキー作成

**NOTE**: これらのメニューは、画面上のメニューバーからも選べる。



## カメラを使ったアイテム検索

カメラでアイテムのラベルを撮影し、データベースに照合する。マッチするアイテムの候補を表示するので、（候補が複数ある場合は目当てのものをクリックして選択したのちに）[Show Item] ボタンを押すと、商品の詳細情報を表示する。

 [ログインと、カメラによる検索の操作イメージを見る](https://github.com/ChiekoN/Documents/blob/master/WSM_webapp/Login_SearchByCamera.gif)


## アイテムコード／アイテム名検索

**Name** もしくは **Code** 入力欄にインプットする。マッチする品目の候補が出てくるので、それをクリックしてもよい。

[操作イメージを見る](https://github.com/ChiekoN/Documents/blob/master/WSM_webapp/SearchByName.gif)

（動画ではわかりづらいが、ドロップダウンメニューから **"Search Item" - "By Name/Code"** を選択して、アイテム検索画面へ行っている）


## カメラを使ったアイテム検索を行うためのイメージキー作成

「カメラを使ったアイテム検索」を行うためには、そのアイテムに対応する「イメージキー」をデータベースに登録しておかなければならない。この「イメージキー」は、カメラが検出するべきテキスト（単語、複数可）である。カメラ検索を行う際に、カメラが検出した文字を元に、当てはまるアイテムをデータベースから探し出すために使われる。

アイテムのイメージキーを登録した後は、カメラによる検索が機能する（はず）。

[イメージキー作成の操作イメージを見る](https://github.com/ChiekoN/Documents/blob/master/WSM_webapp/SearchByCamera2.gif)

この操作イメージのデモでは、

1. 「Knorr Liquid Seasoning Original Flavor」をカメラ検索する：

    まだイメージキー作成を行っていないため（この製品のイメージキーがデータベースにない）、アイテムがみつからない。

2. 「Knorr Liquid Seasoning Original Flavor」のイメージキーを作成：

    メニューから、**Create Image Key** を選択し、商品のラベルを撮影し、キーワードを検出。余分な検出文字を削除したり、編集したりして、データベースに登録する。

3. 再び「Knorr Liquid Seasoning Original Flavor」をカメラ検索する：

    今度はカメラで検索が成功。
