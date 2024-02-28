## Postmanインストール
https://www.postman.com/

<br>

## ストアを確認
```
$ dip rails.lrs c

$ OAuth::Application.all.to_a
=> [#<OAuth::Application _id: 65def6cc0b3dcd000d7beb73, created_at: 2024-02-28 09:03:08.005 UTC, updated_at: 2024-02-28 09:03:08.005 UTC, scopes: "all introspection", store_id: BSON::ObjectId('65def6cb0b3dcd000d7beb71'), name: "Converter", uid: "converter", secret: "secret", redirect_uri: nil, confidential: true, purpose: "converter">,
 #<OAuth::Application _id: 65def6cc0b3dcd000d7beb74, created_at: 2024-02-28 09:03:08.012 UTC, updated_at: 2024-02-28 09:03:08.012 UTC, scopes: "openid all", store_id: BSON::ObjectId('65def6cb0b3dcd000d7beb71'), name: "myassess", uid: "myassess", secret: "secret", redirect_uri: nil, confidential: true, purpose: "myassess">,
 #<OAuth::Application _id: 65def6cc0b3dcd000d7beb75, created_at: 2024-02-28 09:03:08.015 UTC, updated_at: 2024-02-28 09:03:08.015 UTC, scopes: "openid all", store_id: BSON::ObjectId('65def6cb0b3dcd000d7beb71'), name: "tabdri_live", uid: "tabdri_live", secret: "secret", redirect_uri: nil, confidential: true, purpose: "tabdri_live">,
 #<OAuth::Application _id: 65def6cc0b3dcd000d7beb76, created_at: 2024-02-28 09:03:08.017 UTC, updated_at: 2024-02-28 09:03:08.017 UTC, scopes: "openid all", store_id: BSON::ObjectId('65def6cb0b3dcd000d7beb71'), name: "cogtr", uid: "cogtr", secret: "secret", redirect_uri: nil, confidential: true, purpose: "cogtr">]
```

```
下記をPostmanの設定情報に使用
name: "myassess",    uid: "myassess",    secret: "secret", purpose: "myassess"
name: "tabdri_live", uid: "tabdri_live", secret: "secret", purpose: "tabdri_live"
name: "cogtr",       uid: "cogtr",       secret: "secret", purpose: "cogtr"
```