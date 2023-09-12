## 命名規則
### Notifierの命名は末尾に State をつける
Statefulである(Async)NotifierProviderか、それ以外のStatelessであるプロバイダかを瞬時に名前から見分けられるため。

## その他
### 原則、UIのみで使用する場合はClassを作らず、Recordを使用する
UIのみで使用するものの場合、Classを定義するコストがメリットを上回らないため。
ただし、Classを定義した方が取り回ししやすいケースや、 `abstract interface` で済むような場合を除く。

### 任意のタイミングで`Provider`を破棄したいとき場合は`invalidateSelf`を使うことができないか考える
例えば`XxxCommandProvider`等から対象の`Provider`を`invalidate`で破棄する形は命令的で漏れが発生する場合があるため、
可能であれば破棄したい`Provider`内で任意のstateを監視して`invalidateSelf`で破棄する。