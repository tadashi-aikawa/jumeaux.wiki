レスポンスから変換したdict同士を比較し、判定ステータスを決定します。

https://github.com/tadashi-aikawa/jumeaux/tree/master/jumeaux/addons/judgement

.. section-numbering::
.. contents::

=================
ignore_properties
=================

以下2つの情報を生成します。

* プロパティを無視した上で判定したステータス
* 無視したプロパティのキー と 無視するために参照した設定
  * Reportのignoresプロパティに出力されます

.. warning::

  既に同レイヤーのアドオンでSameと判定されている場合、本アドオンは実行されません。今のところ他のアドオンはありませんが...


config
======

Usage
-----

* path ``/api1`` の ``items[].id`` は値が変更されていても無視する

.. code:: yml

  - name: jumeaux.addons.judgement.ignore_properties
    config:
      ignores:
        - title: API1のitems[].idの値は無視
          conditions:
            - path: /api1
              changed:
                - root<'items'><\d+>.id

* pathが ``/api`` から始まる ``id`` は追加されていても無視する
* nameに ``check`` を含む ``debug`` または ``url`` は削除されていても無視する

.. code:: yml

  - name: jumeaux.addons.judgement.ignore_properties
    config:
      ignores:
        - title: /apiから始まるidは無視
          conditions:
            - path: /api.*
              added:
                - root<'id'>
        - title: タイトルにcheckを含む場合はdebugとurlを無視
          conditions:
            - name: .*check.*
              removed:
                - root<'(debug|url)'>

Definition
----------

Root
++++

.. list-table::
   :widths: 15, 15, 20, 45, 15
   :header-rows: 1

   * - キー
     - 型
     - 説明
     - 例
     - default
   * - ignores
     - list[`Ignore <_ignore>`_]
     - 無視設定
     - 
     - なし(必須)


.. _ignore:

Ignore
++++++

.. list-table::
   :widths: 15, 15, 20, 45, 15
   :header-rows: 1

   * - キー
     - 型
     - 説明
     - 例
     - default
   * - title
     - string
     - タイトル
     - IDは毎回変わるので無視
     - なし(必須)
   * - conditions
     - list[Condition]
     - 本設定を反映させるRequestの条件
     - 
     - なし(必須)
   * - image
     - string
     - 画像のURL (Jumeaux Viewerで表示される)
     - https://hoge.png
     - 
   * - link
     - string
     - 参考URL (Jumeaux Viewerでリンクが生成される)
     - https://reference.html
     - 

.. _condition:

Condition
+++++++++

.. list-table::
   :widths: 15, 15, 20, 45, 15
   :header-rows: 1

   * - キー
     - 型
     - 説明
     - 例
     - default
   * - name
     - string
     - 絞り込むnameの正規表現(完全一致)
     - ``api.+``
     - 
   * - path
     - string
     - 絞り込むpathの正規表現(完全一致)
     - ``/api.*``
     - 
   * - added
     - list[string]
     - 追加されていても無視するプロパティの正規表現リスト(完全一致)
     - | - root<'id'>
       | - root<'items'><\d+><'id'>] 
     - 
   * - changed
     - list[string]
     - 値が変更されていても無視するプロパティの正規表現リスト(完全一致)
     - | - root<'id'>
       | - root<'items'><\d+><'id'>] 
     - 
   * - removed
     - list[string]
     - 削除されていても無視するプロパティの正規表現リスト(完全一致)
     - | - root<'id'>
       | - root<'items'><\d+><'id'>] 
     - 

.. |def_request| replace:: Requestの定義は こちら_
.. _こちら: https://github.com/tadashi-aikawa/jumeaux/wiki/(Ja)-[Add-on]-log2reqs#id18