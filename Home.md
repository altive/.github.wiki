### APIレスポンスのモデルクラスをUIコンポーネントでそのまま使用するか

以下に該当する場合は、必要なフィールドのみを個別にUIコンポーネントの引数で渡して利用するようにする。

* 特定のAPIに依存しない共通のUIコンポーネントである
* モデルクラスとの関連性が低いUIコンポーネントである
* モデルクラスに、UIコンポーネントで使用しない余分なフィールドが多く含まれる

以上に該当しない場合や、UIの名前とモデルクラスの名前が一致したり、違和感ない場合はそのまま使用する。

e.g., `EventReport` というモデルクラスを `EventReportListTile` の引数として使用する。

UIに最適化された、専用のIn-houseAPIであれば、そのまま使用できることが多い。

---

### Pageクラスの引数には極力オブジェクトを設定しない
詳細ページや編集ページなどのPageクラスで引数に値を渡したい場合は、ID等のパラメータを設定し遷移先でProviderを通じて必要なオブジェクトを取得する。

なお、コスト的な問題やオブジェクトにした場合のメリットが大きい場合は除く。

---

### `@FormUrlEncoded`を使ってBodyを送信する場合は`@Body(nullToAbsent: true)`を必ず使用する
前提として、`Content-Type: application/x-www-form-urlencoded`でリクエストを送信する場合、各エンドポイントごとに`@FormUrlEncoded()`を付与する必要がある。

`@FormUrlEncoded()`を付与しているエンドポイントのRequestクラスにnullableのフィールドが含まれているとBodyが下記のようになってしまう。

```
x=x&y&z=z
```

以下のように正しい形で送信するために、nullの項目を無視してBodyの形に変換するため、`@Body(nullToAbsent: true)`を必ず使用する必要がある。

```
x=x&z=z
```

将来的にRequestクラスにnullableのフィールドが追加された際に付与するのを忘れることがないように、`@FormUrlEncoded()`を利用する場合はRequestクラスにnullableのフィールドがあるかどうかに関わらず、`@Body(nullToAbsent: true)`を必ず使用する。
