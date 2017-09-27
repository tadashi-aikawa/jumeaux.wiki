Sorry, Now this page supports for Japanese only. (TODO: English)

System structure
================

以下はJumeauxの処理を図で表したものです。  
画像の青色の部分がアドオンレイヤーです。

[![](https://cacoo.com/diagrams/9606d6pSveEhBPoH-89A6C.png)](https://cacoo.com/diagrams/9606d6pSveEhBPoH#89A6C)

Add-on specifications
=====================

各アドオンレイヤーに属するアドオンの仕様は以下のページに記載しています。

| アドオンレイヤー | English | Japanese | アドオンレイヤーの概要                          |
|------------------|---------|----------|-------------------------------------------------|
| log2reqs         |  TODO   |   [SHOW](https://github.com/tadashi-aikawa/jumeaux/wiki/(Ja)-[Add-on]-log2reqs)   | 任意のFormatをリクエスト形式に変換する          |
| reqs2reqs        |  TODO   |   TODO   | リクエスト形式を同し形式の別の値に変換する      |
| res2res          |  TODO   |   TODO   | APIレスポンスを同じ形式の別の値に変換する       |
| res2dict         |  TODO   |   [SHOW](https://github.com/tadashi-aikawa/jumeaux/wiki/(Ja)-[Add-on]-res2dict)   | APIレスポンスを差分比較で利用するdictに変換する |
| judgement        |  TODO   |   [SHOW](https://github.com/tadashi-aikawa/jumeaux/wiki/(Ja)-[Add-on]-judgement)   | dict同士を比較して判定ステータスを決定する      |
| store_criterion  |  TODO   |   TODO   | APIレスポンスを保存する基準を決定する           |
| dump             |  TODO   |   TODO   | APIレスポンスを保存前に加工する                 |
| did_challenge    |  TODO   |   TODO   | 次のchallengeに移る前に処理をする               |
| final            |  TODO   |   TODO   | jumeauxの処理が完了する前に処理をする           |