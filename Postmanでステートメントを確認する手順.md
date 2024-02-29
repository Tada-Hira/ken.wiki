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

下記をPostmanの設定情報に使用
```
name: "myassess",    uid: "myassess",    secret: "secret", purpose: "myassess"
name: "tabdri_live", uid: "tabdri_live", secret: "secret", purpose: "tabdri_live"
name: "cogtr",       uid: "cogtr",       secret: "secret", purpose: "cogtr"
```

## Postman設定
[タブドリ]ログインのステートメントの確認の場合
<br>

***

1. `POST http://localhost:3001/api/v1/tabdri_live/login`を設定
![1](https://github.com/Tada-Hira/ken/assets/146853039/17a6d683-e5fb-4587-bcda-e8953349e632)

<br>

***


2.Authorizationタブ → Typeで「OAuth 2.0」を選択
![2](https://github.com/Tada-Hira/ken/assets/146853039/bea0a8c0-6417-44d7-86c0-5e079d31da6e)

<br>

***


3.Configure New Tokenに各値を設定
<br>

**Token Name**
<br>
「tabdri_live」を入力
<br>
**Grant type**
<br>
「Client Credentials」を選択
<br>
**Access Token URL**
<br>
「http\://localhost:3000/oauth/token」を入力
<br>
**Client ID**
<br>
「tabdri_live」を入力
<br>
**Client Secret**
<br>
「secret」を入力
<br>
![3](https://github.com/Tada-Hira/ken/assets/146853039/8b0d5b49-de78-48ca-b3d6-3e59ca69c0b0)

<br>

***


4.一番下にある「Get New Access Token」をクリックするとアクセストークンが生成される
<br>
![4](https://github.com/Tada-Hira/ken/assets/146853039/c76e5b85-1789-41af-92e9-f82d5766f305)

<br>

***


5.アクセストークンが生成されたら、「Use Token」をクリック
<br>
![5](https://github.com/Tada-Hira/ken/assets/146853039/ecee82e0-5f9e-4539-b7dc-83243b1efb04)

<br>

***

6.Bodyタブ → raw　にサンプルデータを設定 → 「Send」をクリック
<br>
サンプルデータは`spec/fixtures/files/tabdri_live/login/001_example.json`を参照
```
{
  "student_uuid": "97fd1b85-acb7-585a-9260-8248dbc3380a",
  "loggedin_at": 1610000000
}
```
![6](https://github.com/Tada-Hira/ken/assets/146853039/6bf64ac1-632d-44d7-82fd-4d5ac52ca6e1)
### ↓
![6-1](https://github.com/Tada-Hira/ken/assets/146853039/10a3bb14-4419-4e16-993a-594ce87ddfe0)

