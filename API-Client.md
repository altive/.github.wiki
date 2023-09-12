# Dio

# Retrofit
### `@FormUrlEncoded`を使ってBodyを送信する場合は`@Body(nullToAbsent: true)`を必ず使用する
前提として、`Content-Type: application/x-www-form-urlencoded`でリクエストを送信する場合、各エンドポイントごとに`@FormUrlEncoded()`を付与する必要がある。

`@FormUrlEncoded()`を付与しているエンドポイントのRequestクラスにnullableのフィールドが含まれているとBodyが下記のようになってしまうためである。

```
x=x&y&z=z
```

以下のように正しい形で送信するために、nullの項目を無視してBodyの形に変換するため、`@Body(nullToAbsent: true)`を必ず使用する必要がある。

```
x=x&z=z
```

将来的にRequestクラスにnullableのフィールドが追加された際に付与するのを忘れることがないように、`@FormUrlEncoded()`を利用する場合はRequestクラスにnullableのフィールドがあるかどうかに関わらず、`@Body(nullToAbsent: true)`を必ず使用する。
