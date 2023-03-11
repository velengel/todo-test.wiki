# 2023-03-11
## 背景
* https://github.com/velengel/todo-test/pull/3
* ここでreferencesが原因でエラーが解決できなかったのでこの辺りを調査する

## 調査・学び
読んだもの：https://www.typescriptlang.org/docs/handbook/project-references.html

* Project referencesは、typescriptのプログラムを小さな部分に構築することを許す
  * ビルド時間の短縮、コンポーネント間の論理的な分割の強制などができる
* Build Mode
  * `tsc`コマンドで使える`--build`フラグ
  * 単純なコンパイラよりビルドオーケストラのようにふるまう
  * `tsc --build`を実行したときに行われること
    * すべてのreferenced projectsを見つける
    * それらが最新かどうかを探知
    * 時代遅れのプロジェクトを正しい順序でビルドする
* 注意
  * `noEmitOnError`がonでない限り、tscは存在する文法や型エラーをアウトプットする
    * インクリメンタルビルドシステムの中でこれをやるのはとても悪い
    * 時代遅れの依存関係がある新しいエラーを持っていた場合、それを一度しか見ることができない
  * `noEmitOnError`がすべてのプロジェクトでonであるべき
