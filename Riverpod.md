## 命名規則
### Notifierの命名は末尾に State をつける
Statefulである(Async)NotifierProviderか、それ以外のStatelessであるプロバイダかを瞬時に名前から見分けられるため。

### その他
### 原則、UIのみで使用する場合はClassを作らず、Recordを使用する
UIのみで使用するものの場合、Classを定義するコストがメリットを上回らないため。
ただし、Classを定義した方が取り回ししやすいケースや、 `abstract interface` で済むような場合を除く。

