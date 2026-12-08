# 拙政園図詩冊

文徴明　明（中国）

この作品の、パブリックドメインの画像を集めたものです。書のお手本として見たり、臨書や研究に使ったりできます。

## 画像

| ファイル | 説明 | 作者・所蔵 | 権利 | 出典 |
|---|---|---|---|---|
| [images/01.jpg](images/01.jpg) | China; Album; Paintings | Wen Zhengming | CC0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%E6%98%8E-%E6%96%87%E5%BE%B5%E6%98%8E_%E6%8B%99%E6%94%BF%E5%9C%92%E5%9C%96%E8%A9%A9_%E5%86%8A-Garden_of_the_Inept_Administrator_MET_DP235627.jpg) |
| [images/02.jpg](images/02.jpg) | China; Album; Paintings | Wen Zhengming | CC0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%E6%98%8E-%E6%96%87%E5%BE%B5%E6%98%8E_%E6%8B%99%E6%94%BF%E5%9C%92%E5%9C%96%E8%A9%A9_%E5%86%8A-Garden_of_the_Inept_Administrator_MET_DP235625.jpg) |

- `images/` は元の画像の解像度のままです。台・色見本・定規の写った撮影は作品の部分を切り抜き、meta.json の rect に元の画像のどこかを書いています。`thumbs/` は幅 500px のサムネイルです。

## 法帖・書跡の面 (books/)

所蔵館の公開した画像 (PDF・写真) の面から、作品の部分を切り抜いて向きを立てたものです。meta.json の rect は元の面 (原寸) のどこを切り抜いたか、rotate は切り抜いたあとに回した向き (時計回りの度数) です。

| フォルダ | 本 | 面数 | 出典・権利 |
|---|---|---|---|
| [books/cm-w235/](books/cm-w235/) | 拙政園図詩冊 (Wikimedia Commons) | 2 | [Wikimedia Commons 「明-文徵明 拙政園圖詩 冊-Garden of the Inept Administrator MET DP235627.jpg」 Wen Zhengming / CC0、「明-文徵明 拙政園圖詩 冊-](https://commons.wikimedia.org/wiki/File:%E6%98%8E-%E6%96%87%E5%BE%B5%E6%98%8E_%E6%8B%99%E6%94%BF%E5%9C%92%E5%9C%96%E8%A9%A9_%E5%86%8A-Garden_of_the_Inept_Administrator_MET_DP235627.jpg) |

- `books/<名前>/images/` は元の面の原寸から切り抜いたもの (縮めていません)、`thumbs/` は幅 500px のサムネイルです。

## 書誌 (catalog.json)

作品の題・読み・別名 (aliases: 表記ゆれや通称。墨海の作品検索はこれでも探せます)・書家と書家の読み・書体・時代・国と、伝本や拓本の公開されているページへのリンク (witnesses) です。墨海の作品ページは、ここから書誌情報を出しています。誤りがあれば issue か pull request で知らせてください。

## 書き下しと現代語訳 (kundoku.json)

本文を段落ごとに分け、原文 (gen)・書き下し (kaki)・現代語訳 (yaku) を並べたものです。墨海で書いたもので、CC0 1.0 です。状態は「校正済み」です。誤りがあれば issue で知らせてください。

- `meta.json` に、画像ごとの出典・作者・権利・元の画像の URL をまとめています。

## 権利

画像は、出典のページでパブリックドメイン (または CC0) とされているものだけです。
このリポジトリは [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.ja) です (LICENSE)。
使うときに「墨海」と、画像の所蔵先・出典を書いていただけると助かります。

## 誤りを見つけたら

別の作品の画像が入っている、字の読みや枠がずれている、権利の表示が違う、などに気づいたら、issue で知らせてください。

ほかの作品の画像は [github.com/boku-kai](https://github.com/boku-kai) にあります。
