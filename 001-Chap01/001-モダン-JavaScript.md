# 1. モダン JavaScriptの基本

## 変数の宣言
|命令|概要|例|
|:---|:---|:---|
|let|変数を宣言|let name = "Y.YAMADA";|
|const|再代入できない変数(定数)を宣言|const name = "Y.YAMADA";|
|var|変数を宣言|var name = "Y.YAMADA";|

## アロー関数
```
(arg ...) => { statement }

arg        :引数
statement  :関数の本体
```

## モジュールをインポートする
```構文
import { member,...} from module

member: インポートするメンバー
module: モジュール
```

## 動的インポート
```構文
import (path).then(module => {
    statements
})

path : モジュールのパス
module: インポートされたモジュール
statements: インポート成功時に実行するコード
```