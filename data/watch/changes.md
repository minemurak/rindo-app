通行止め情報のページが更新されました。内容を確認し、必要なら `data/roads/` の設定を直して `python3 tools/road.py build` と `bundle` を実行し、Supabase で all-roads.sql を実行してください。

## 上野村 通行止めのお知らせ

- ページ：https://www.uenomura.jp/admin/life/seikatsu/road/tsukoudome.html
- 関係する林道の設定：`mikabo-super`、`yakyuzawa`、`ushiroyama`、`kamakake`、`ueno-otaki`

```diff
--- 前回
+++ 今回
@@ -3,3 +3,3 @@
 
-令和8年12月4日時点の通行止め情報となります。
+令和8年12月14日時点の通行止め情報となります。
 最新の状況はお問い合わせください。
@@ -7,3 +7,3 @@
 待避所設置工事に伴い、全面通行止め
-期間：令和8年９月１４日（月）～ 令和8年１２月１０日（木）
+期間：令和8年９月１４日（月）～ 令和9年3月26日（金）予定
 村道1087号線 【神寄集落先～上野消防出張所】
```
