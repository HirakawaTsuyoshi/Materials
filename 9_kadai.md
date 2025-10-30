## Phase 1

- 必須フィールド（required）の定義漏れ

    OrderResponse、OrderItem、OrderToppingについて、requireの定義漏れがある。
    UserRequestでのrequireに関しては、postAPIがあるわけではないので特段必要でもないように思える。

- エラーレスポンス（400, 403, 404）の不足

    レスポンスにエラーレスポンス（400, 403, 404）が不足している。
    リクエスト不備（400 Bad Request）や権限不足（403 Forbidden）、リクエスト先の不備（404 Not Found）に対応できない。

- データ型・制約（pattern, minimum, maximum）の不備

    エンドポイントにおいて、負の数のIDはないはずなので、parametersに関しては下限は設けてもよいのではないか。
    componentsにおいて何も設定されていないため、郵便番号の形式や値段等の数値関係に制約がなくなっている。しかしPOSTリクエストではないので、なくても問題ないように感じる。

- 認証方式の妥当性

    HTTP＋Basicでは妥当ではないといえる。
    Basic認証を使っているため、Base64による変換が行われたパスワード等がそのままヘッダに乗ってしまい、暗号化のないHTTPではパスワード等の漏洩の危険性がある。そのため暗号化のあるHTTPSを使うことが必要である。

- 例文の正確性

    - OrderResponseにおけるstatusはint型であるため、type及びexampleは不適切である。正しくは1or2だと考えられる。
    - OrderResponseにおけるdelivery_timeでは時間まで必要であると考えられるので、format: date-timeとする必要がある。
    - OrderResponseにおけるpayment_methodはint型であるため、type及びexampleは不適切である。正しくは1or2だと考えられる。

## Phase 2

● API仕様書と実装の差異（詳細版）

  1. OrderResponse.javaの差異

  API仕様書にないが実装に存在する項目:
  - OrderResponse.java:20行目 userId フィールド（API仕様書:71-130行目のOrderResponseスキーマにない）
  - OrderResponse.java:30行目 destinationEmail フィールド（API仕様書:71-130行目のOrderResponseスキーマにない）

  フィールド名の差異:
  - API仕様書:82-85行目 sub_total → 実装:OrderResponse.java:24行目 totalPrice

  データ型の差異:
  - API仕様書:106-109行目 delivery_time: format: date → 実装:OrderResponse.java:38行目 Timestamp deliveryTime

  2. OrderItem.javaの差異

  API仕様書で定義されているが実装にない項目:
  - API仕様書:138-140行目 name フィールド（商品名）→ 実装のOrderItem.javaにはない
  - API仕様書:147-149行目 price フィールド（注文時の価格）→ 実装のOrderItem.javaにはない（名前違い？OrderItem.javaではitemPrice）

  API仕様書にないが実装に存在する項目:
  - OrderItem.java:11行目 itemId フィールド（API仕様書:132-154行目のOrderItemスキーマにない）
  - OrderItem.java:13行目 orderId フィールド（API仕様書:132-154行目のOrderItemスキーマにない）
  - OrderItem.java:19行目 subTotal フィールド（API仕様書:132-154行目のOrderItemスキーマにない）
  - OrderItem.java:21行目 item オブジェクト（API仕様書:132-154行目のOrderItemスキーマにない）
  - OrderItem.java:25行目 itemPrice フィールド（API仕様書:132-154行目のOrderItemスキーマにない）

  フィールド名の差異:
  - API仕様書:150-154行目 toppings → 実装:OrderItem.java:23行目 orderTopping

  3. OrderTopping.javaの差異

  API仕様書で定義されているが実装にない項目:
  - API仕様書:163-165行目 name フィールド（トッピング名）→ 実装のOrderTopping.javaにはない

  API仕様書にないが実装に存在する項目:
  - OrderTopping.java:14行目 toppingId フィールド（API仕様書:157-168行目のOrderToppingスキーマにない）
  - OrderTopping.java:16行目 orderItemId フィールド（API仕様書:157-168行目のOrderToppingスキーマにない）
  - OrderTopping.java:18行目 topping オブジェクト（API仕様書:157-168行目のOrderToppingスキーマにない）

  4. UserApiController.javaの差異

  認証処理の実装差異:
  - API仕様書:22-23行目でBasic認証を定義 → 実装:UserApiController.java:64行目で loginInfoList[1], loginInfoList[0] の順序（パスワード、メール）で処理
    Basic認証ではメールアドレス：パスワードの形で送受信するが、ユーザー情報を取得の際にパスワードを先に処理している。
    送付側ではないから問題なさそう。

  支払方法のマッピング差異:
  - API仕様書:110-113行目で文字列として定義 → 実装:UserApiController.java:93-97行目で数値（1=代金引換）から文字列への変換処理
    そんなことはしていない

  レスポンスフィールドの追加設定:
  - 実装:UserApiController.java:81行目でuserIdをセット（API仕様書にないフィールド）
  - 実装:UserApiController.java:88行目でdestinationEmailをセット（API仕様書にないフィールド）
  - 実装:UserApiController.java:85行目でtotalPriceをセット（API仕様書ではsub_total）

● Update Todos
  ⎿  ☒ API仕様書との差異を具体的な行数付きで詳細分析

● これで各ファイルの具体的な行数を含めた詳細な差異分析が完了しました。特に重要な差異として、OrderItemとOrderToppingでnameフィールドが実装に欠けている点
  、およびAPI仕様書にない追加フィールドが多数存在する点が挙げられます。

明日やること
！ユーザー登録を行うためにはテーブルのカラム追加が必須（DB作成とその他もろもろ設定類のクエリ文読ませる必要あり！）
！注文するためにも在庫追加が必須だよ

dXNlcjFAZXhhbXBsZS5jb206VXNlcjF0ZXN0

user1 注文1件

curl -X GET "http://localhost:8080/users/2/orders"  -H "Authorization: Basic dXNlcjFAZXhhbXBsZS5jb206VXNlcjF0ZXN0"

user2 注文無し

curl -X GET "http://localhost:8080/users/3/orders"  -H "Authorization: Basic dXNlcjJAZXhhbXBsZS5jb206VXNlcjJ0ZXN0"

user3 注文履歴複数

curl -X GET "http://localhost:8080/users/4/orders"  -H "Authorization: Basic dXNlcjNAZXhhbXBsZS5jb206VXNlcjN0ZXN0"

user4 複数の商品を含む履歴1件

curl -X GET "http://localhost:8080/users/5/orders"  -H "Authorization: Basic dXNlcjRAZXhhbXBsZS5jb206VXNlcjR0ZXN0"

user5 複数のトッピングを含む注文1件

curl -X GET "http://localhost:8080/users/6/orders"  -H "Authorization: Basic dXNlcjVAZXhhbXBsZS5jb206VXNlcjV0ZXN0"

Postman用にテストコード作ったよ

[{"id":1,
"userId":2,
"status":"入金済",
"totalPrice":1490,
"orderDate":"2025-09-17",
"destinationName":"user1","destinationEmail":"user1@example.com","destinationZipcode":"111-1111","destinationAddress":"北海道札幌市1-1-1","destinationTel":"090-0000-0000","deliveryTime":"2025-09-20T09:00:00.000+00:00","paymentMethod":"クレジットカード","orderItemList":[{"id":1,"itemId":1,"orderId":1,"quantity":1,"size":"M","subTotal":1490,"item":{"id":1,"name":"カツカレー","description":"食べると勝負に勝てると言われる勝つカレー。ラクラクカレー定番の１品です","priceM":1490,"priceL":2570,"imagePath":"1.jpg","deleted":false,"toppingList":null},"orderTopping":[],"itemPrice":1490}]}]

[{"id":4,"userId":4,"status":"入金済","totalPrice":1900,"orderDate":"2025-09-17","destinationName":"user3","destinationEmail":"user3@example.com","destinationZipcode":"333-3333","destinationAddress":"北海道札幌市1-1-1","destinationTel":"090-0000-0000","deliveryTime":"2025-09-27T09:00:00.000+00:00","paymentMethod":"クレジットカード","orderItemList":[{"id":6,"itemId":4,"orderId":4,"quantity":1,"size":"M","subTotal":1900,"item":{"id":4,"name":"味噌カツカレー","description":"マイルドな味付けのカレーに大きくカットした味噌カツをのせた、バターとチーズの風味が食欲をそそるお子様でも楽しめる商品です","priceM":1900,"priceL":2980,"imagePath":"4.jpg","deleted":false,"toppingList":null},"orderTopping":[],"itemPrice":1900}]},
{"id":3,"userId":4,"status":"入金済","totalPrice":1900,"orderDate":"2025-09-17","destinationName":"user3","destinationEmail":"user3@example.com","destinationZipcode":"333-3333","destinationAddress":"北海道札幌市1-1-1","destinationTel":"090-0000-0000","deliveryTime":"2025-09-27T09:00:00.000+00:00","paymentMethod":"クレジットカード","orderItemList":[{"id":5,"itemId":5,"orderId":3,"quantity":1,"size":"M","subTotal":1900,"item":{"id":5,"name":"とんかつカレーラーメン","description":"カレーはライスだけではありません。ラクラクカレーが開発したカレーラーメンは絶品の美味しさ！","priceM":1900,"priceL":2980,"imagePath":"5.jpg","deleted":false,"toppingList":null},"orderTopping":[],"itemPrice":1900}]},
{"id":2,"userId":4,"status":"入金済","totalPrice":4470,"orderDate":"2025-09-17","destinationName":"user3","destinationEmail":"user3@example.com","destinationZipcode":"333-3333","destinationAddress":"北海道札幌市1-1-1","destinationTel":"090-0000-0000","deliveryTime":"2025-09-27T09:00:00.000+00:00","paymentMethod":"クレジットカード","orderItemList":[{"id":4,"itemId":3,"orderId":2,"quantity":1,"size":"M","subTotal":1490,"item":{"id":3,"name":"牛すじカレー","description":"トロトロの牛すじとネギの風味が格別な味わいシンプルなカレーです！","priceM":1490,"priceL":2570,"imagePath":"3.jpg","deleted":false,"toppingList":null},"orderTopping":[],"itemPrice":1490},{"id":3,"itemId":2,"orderId":2,"quantity":1,"size":"M","subTotal":1490,"item":{"id":2,"name":"ポークポークカレー・ミート","description":"旨味が凝縮されたトンカツを贅沢にダブルで。さらにポークミートの豊かな味わいが、カレーのスパイシーな風味の上で踊ります。この旨さ、まさにメガトン級！！","priceM":1490,"priceL":2570,"imagePath":"2.jpg","deleted":false,"toppingList":null},"orderTopping":[],"itemPrice":1490},{"id":2,"itemId":1,"orderId":2,"quantity":1,"size":"M","subTotal":1490,"item":{"id":1,"name":"カツカレー","description":"食べると勝負に勝てると言われる勝つカレー。ラクラクカレー定番の１品です","priceM":1490,"priceL":2570,"imagePath":"1.jpg","deleted":false,"toppingList":null},"orderTopping":[],"itemPrice":1490}]}]

[{"id":5,"userId":5,"status":"入金済","totalPrice":8270,"orderDate":"2025-09-17","destinationName":"user4","destinationEmail":"user4@example.com","destinationZipcode":"444-4444","destinationAddress":"TEST4","destinationTel":"090-0000-0000","deliveryTime":"2025-09-27T09:00:00.000+00:00","paymentMethod":"クレジットカード",
"orderItemList":[{"id":10,"itemId":5,"orderId":5,"quantity":1,"size":"M","subTotal":1900,"item":{"id":5,"name":"とんかつカレーラーメン","description":"カレーはライスだけではありません。ラクラクカレーが開発したカレーラーメンは絶品の美味しさ！","priceM":1900,"priceL":2980,"imagePath":"5.jpg","deleted":false,"toppingList":null},"orderTopping":[],"itemPrice":1900},
{"id":11,"itemId":4,"orderId":5,"quantity":1,"size":"M","subTotal":1900,"item":{"id":4,"name":"味噌カツカレー","description":"マイルドな味付けのカレーに大きくカットした味噌カツをのせた、バターとチーズの風味が食欲をそそるお子様でも楽しめる商品です","priceM":1900,"priceL":2980,"imagePath":"4.jpg","deleted":false,"toppingList":null},"orderTopping":[],"itemPrice":1900},
{"id":9,"itemId":3,"orderId":5,"quantity":1,"size":"M","subTotal":1490,"item":{"id":3,"name":"牛すじカレー","description":"トロトロの牛すじとネギの風味が格別な味わいシンプルなカレーです！","priceM":1490,"priceL":2570,"imagePath":"3.jpg","deleted":false,"toppingList":null},"orderTopping":[],"itemPrice":1490},
{"id":8,"itemId":2,"orderId":5,"quantity":1,"size":"M","subTotal":1490,"item":{"id":2,"name":"ポークポークカレー・ミート","description":"旨味が凝縮されたトンカツを贅沢にダブルで。さらにポークミートの豊かな味わいが、カレーのスパイシーな風味の上で踊ります。この旨さ、まさにメガトン級！！","priceM":1490,"priceL":2570,"imagePath":"2.jpg","deleted":false,"toppingList":null},"orderTopping":[],"itemPrice":1490},
{"id":7,"itemId":1,"orderId":5,"quantity":1,"size":"M","subTotal":1490,"item":{"id":1,"name":"カツカレー","description":"食べると勝負に勝てると言われる勝つカレー。ラクラクカレー定番の１品です","priceM":1490,"priceL":2570,"imagePath":"1.jpg","deleted":false,"toppingList":null},"orderTopping":[],"itemPrice":1490}]}]

[{"id":6,"userId":6,"status":"入金済","totalPrice":2490,"orderDate":"2025-09-17","destinationName":"user5","destinationEmail":"user5@example.com","destinationZipcode":"555-5555","destinationAddress":"TEST5","destinationTel":"090-0000-0000","deliveryTime":"2025-09-27T09:00:00.000+00:00","paymentMethod":"クレジットカード",
"orderItemList":[{"id":12,"itemId":1,"orderId":6,"quantity":1,"size":"M","subTotal":2490,"item":{"id":1,"name":"カツカレー","description":"食べると勝負に勝てると言われる勝つカレー。ラクラクカレー定番の１品です","priceM":1490,"priceL":2570,"imagePath":"1.jpg","deleted":false,"toppingList":null},
"orderTopping":[
  {"id":1,"toppingId":1,"orderItemId":12,"topping":{"id":1,"name":"オニオン","priceM":200,"priceL":300},"price":200},{"id":2,"toppingId":2,"orderItemId":12,"topping":{"id":2,"name":"ツナマヨ","priceM":200,"priceL":300},"price":200},{"id":3,"toppingId":3,"orderItemId":12,"topping":{"id":3,"name":"イタリアントマト","priceM":200,"priceL":300},"price":200},{"id":4,"toppingId":4,"orderItemId":12,"topping":{"id":4,"name":"イカ","priceM":200,"priceL":300},"price":200},{"id":5,"toppingId":5,"orderItemId":12,"topping":{"id":5,"name":"プルコギ","priceM":200,"priceL":300},"price":200}],"itemPrice":1490}]}]


手動テストは基本うやった。Postmanでのテストがあと少し。
