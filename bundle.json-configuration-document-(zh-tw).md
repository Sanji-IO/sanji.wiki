# bundle.json configuration (zh-tw)

每一個 Sanji Framework 的 bundle 都必須擁有一個 `bundle.json` 的檔案在該 bundle 根目錄下
系統啟動時，會依照 `bundle.json` 所提供的資訊執行

```
/home/model/network/openvpn // bundle 根目錄
|- config/
|- db/
|- utils/
|- .../
|
|-bundle.json // 必須將 bundle.json 放在 bundle 之根目錄位置
```

一個完整的 `bundle.json` 範例
```
{
  "name": "openvpn",
  "version": "1.0",
  "author": "Zack YL Shih",
  "email": "ZackYL.Shih@moxa.com",
  "description": "This is an openvpn model",
  "license": "MOXA",
  "main": "openvpn.py",
  "argument": "",
  "priority": 82,
  "retry": 200,
  "retryInterval": 500,
  "hook": [],
  "dependencies": {},
  "repository": {},
  "resources": [
    {
      "uri": "/network/openvpn/files/",
      "downloadFile": {
        "path": "/home/model/network/openvpn/config/files/",
        "name": "export.tar"
      }
    },
    {
      "methods": ["put", "get"],
      "uri": "/network/openvpn",
      "uploadFile": {
        "allowedFiles": [
          "static.key",
          "clientCa.crt",
          "clientPublic.crt",
          "clientPrivate.key",
          "tlsAuth.key",
          "client.opvn"
        ],
        "path": "/home/model/network/openvpn/config/files/"
      }
    }
  ]
}
```
以下將針對每項設定進行說明


----------


name
----
```
"name": "openvpn"
```
bundle 的名子，需要與 \*.pid 檔案名稱一致

例如：`"name": "cellular"`，當啟動完成時必須產生 `cellular.pid` 檔案讓 init 程式知道此 bundle 已經啟動完畢。


----------


version
-------
```
"version": "1.0"
```
描述此 bundle 的版本資訊，**如為空**將不啟動此 bundle

----------

author
------
```
"author": "Zack YL Shih"
```
bundle 負責人

----------

email
-----
```
"email": "ZackYL.Shih@moxa.com"
```
bundle 負責人聯絡方式

----------

description
-----------
```
"description": "This is an openvpn model"
```
描述此 bundle 用途

----------

license
-------
```
license": "MOXA"
```
bundle 授權方式。如：MIT, GPL, MOXA, etc.

----------

main
----
```
main": "openvpn.py"
```
bundle 主程式，也就是 init 程序會執行的程式名稱

----------

argument
--------
```
"argument": "-p root -port 80"
```
執行參數

----------

priority
--------
```
"priority": 82
```
執行優先順序(數值越小越早被執行)
例如：log 要最先啟動所以 `"priority": 0`

### 參考清單

```plaintext
20 Log
25 Time

30 Ethernet
32 Wireless
34 Cellular
36 Serial
38 Node.js

52 SNMPd
54 SSHd
56 Reboot

62 DNS
64 DHCP

72 NextHop
74 Executer
76 Migration

82 OpenVPN
85 Shorewall
86 Scenario
88 IPSec
90 VRRP
```

retry
-----
```
"retry" : 5
```
與 Sanji controller 嘗試註冊次數上限

----------

retryInterval
-------------
```
"retryInterval" : 200
```
與 Sanji controller 嘗試註冊間隔時間，單位 ms

----------

concurrent
----------

```
"concrrent": "True"
```

執行是否為 concurrent 模式，如果是 concurrent 模式將不會等待 bundle 執行完畢，會直接執行下一個 bundle

----------

resource
--------

撰寫 Resource 設定檔，Backend 即可自動產生相對應路徑 RESTful API 並透過 MQTT 轉送 Sanji Message 至 Controller；Controller 所回應之訊息將利用 Http Response 返還。

#### 轉送的格式 (Sanji Message)

- id
隨機產生，用來對應 message session
- method
同 Http Method
- data
Request 為 `application/json` 格式的資料

```
{
  "id": 87812332,
  "method": "get",
  "resource": "/network/ethernet",
  "data": {
    "key1": "value",
    "key2": "value2",
    "key3": "value3"
  }
}
```

#### 範例片段 1. 基本設定

```
"resources": [
  {
    "methods": "get",
    "uri": "/system/log"
  },
  {
    "methods": "get",
    "uri": "/system/log/:name"
  },
  {
    "uri": "/system/config"
  }
]
```
依照上述描述將會產生 **6** 個 URL 規則

1. **GET**    //localhost/api/v1/system/log
2. **GET**    //localhost/api/v1/system/log/:name
3. **POST**   //localhost/api/v1/system/config
4. **GET**    //localhost/api/v1/system/config
5. **PUT**    //localhost/api/v1/system/config
6. **DELETE** //localhost/api/v1/system/config

#### 範例片段 2. 基本設定(續)

```
"resources": [
  {
    "methods": ["post", "get"],
    "uri": "/system/log"
  }
]
```
依照上述描述將會產生兩個 URL

1. **GET** //localhost/api/v1/system/log
2. **POST** //localhost/api/v1/system/log


底下將說明 `methods`, `uri` 與上傳、下載與刪除檔案功能 `downloadFile`, `uploadFile`, `deleteFile` 參數設定細項

### uri

uri 通常等於 resource，若有變數需求可使用 :variable 來設定，其中 variable 為變數名稱。

#### 範例片段
設定 GET /system/log/**:name**/config
輸入 GET /system/log/**cellular**/config
```
{
  "id": "....",
  "method": "get",
  "resource": "/system/log/cellular/config",
  "data": {
    "...": "HTTP Request content"
  }
}
```
將會符合這條規則，並轉送上面 Sanji Message 到此 bundle



### methods
```
# 設定單一 method
"method": "get"
# 設定多個 method
"method": ["get", "put"]
```
設定哪些 [Http Method](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html) 要被 Routeing，常見的 CRUD 為

1. POST   (Create)
2. GET    (Read)
3. PUT    (Update)
4. DELETE (Delete)

此項目不設定時，將套用預設值 ["post", "get", "put", "delete"] 亦即 CRUD 對應到此 resource

### downloadFile [GET]
bundle 若需提供下載檔案功能可透過 `downloadFile` 來設定檔案名稱、路徑。

**注意：若設定此功能，則使用者請求將不會轉換成 Sanji Message 轉送至 controller，而是直接由 Backend 將檔案回傳給使用者。**

#### 參數
- path 下載檔案的目錄
```
"uri": "/network/openvpn/config/download"
```
根目錄為該 bundle.json 存放目錄

- ramdisk 是否放置在記憶體目錄中
```
"ramdisk": true
```
如果開啟這個選項則根目錄將由 bundle.json 存放位置轉為 ramdisk (/run/shm/)

- filename 下載檔案的檔名 *(optional)*
```
"filename": "export.tar"
```
如沒有指定檔名則必須在 uri 中設置變數 `:filename`，系統將搜尋 `/bundle.json 所在位置/**path**/**filename**` 底下之檔案並回傳給使用者。

#### 範例片段 1. 指定檔名
```
{
  "uri": "/network/openvpn/config/download",
  "downloadFile": {
    "path": "config/files/",
    "filename": "export.tar"
  }
}
```

#### 範例片段 2. 不指定檔名
不指定檔名則必須帶入變數 `:filename` 在 uri
```
{
  "uri": "/network/openvpn/config/files/:filename",
  "downloadFile": {
    "path": "config/files/"
  }
}
```

### deleteFile [DELETE]

參數與用法同 downloadFile, 差別在於 Http Method 是 DELETE

### uploadFile [POST] [PUT]
bundle 需要上傳檔案功能，可設定 `uploadFile` 設定存放檔案位置，上傳檔案名稱。

**注意：此功能只對 `post`, `put` 生效，且 HTTP 須以 `content-type: multipart/form-data` 送出請求**

>如需轉送 Sanji Message 只需將 multipart/form-data 中加入欄位 `formData` 並以 **JSON String** 形式傳入，即可達成上傳檔案+轉送 Sanji Message 功能。

#### 參數
- allowedFiles 允許上傳的欄位名稱, 對應 form->file->name 欄位 *(optional)*
如果設定此一選項，**上傳檔案完畢系統將自動把使用者上傳的檔案名稱改為欄位名稱**並放置到指定上傳位置(範例片段1)；若此參數不存在，則上傳檔案清單將隨著 Sanji Message 一同送往 bundle，並以 `fileName` 命名(範例片段2)。
```
"allowedFiles": [
  "static.key",
  "clientCa.crt",
  "clientPublic.crt",
  "clientPrivate.key",
  "tlsAuth.key",
  "client.opvn"
]
```

- path 檔案上傳位置
```
"path": "/home/model/network/openvpn/config/files/"
```

- limits 檔案限制 *(optional)*

以下截取自 [Multer](https://github.com/expressjs/multer/blob/master/README.md) 說明文件
>An object specifying the size limits of the following optional properties. This object is passed to busboy directly, and the details of properties can be found on [busboy's page](https://github.com/mscdex/busboy#busboy-methods)

* `fieldNameSize` - integer - Max field name size (Default: 100 bytes)
* `fieldSize` - integer - Max field value size (Default: 1MB)
* `fields` - integer - Max number of non-file fields (Default: Infinity)
* `fileSize` - integer - For multipart forms, the max file size (in bytes) (Default: Infinity)
* `files` - integer - For multipart forms, the max number of file fields (Default: Infinity)
* `parts` - integer - For multipart forms, the max number of parts (fields + files) (Default: Infinity)
* `headerPairs` - integer - For multipart forms, the max number of header key=>value pairs to parse Default: 2000 (same as node's http).

```
limits: {
  fieldNameSize: 100,
  files: 2,
  fields: 5,
  fileSize: 1024
}
```
上面設定將限制上傳檔案名稱(form's field name)最大長度為 100 bytes(fieldNameSize), 同時間最大上傳兩個檔案(files), 5 個 non-file 的 fields, 檔案大小上限為 1024 bytes (fileSize)

#### 範例片段 1
這個範例將允許使用者上傳檔案到目的資料夾，上傳完畢系統將該上傳檔案重新命名為上傳欄位之名稱。`/network/openvpn` 將支援 `put`(檔案上傳以及轉送 Sanji Message，如果 request 中帶有 formData 值), `get`(只轉送 Sanji Message) 兩種方式，並提供上傳檔案功能。

- 設定
```
{
  "methods": [
    "put",
    "get"
  ],
  "uri": "/network/openvpn",
  "uploadFile": {
    "allowedFiles": [
      "static.key",
      "clientCa.crt",
      "clientPublic.crt",
      "clientPrivate.key",
      "tlsAuth.key",
      "client.opvn"
    ],
    "path": "/home/model/network/openvpn/config/files/"
  }
}
```

- curl 程式碼
```
curl "http://192.168.31.105/api/v1/network/openvpn" -X PUT -H "Origin: http://192.168.31.105" -H "Accept-Encoding: gzip,deflate,sdch" -H "Accept-Language: zh-TW,zh;q=0.8,en-US;q=0.6,en;q=0.4" -H "User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/35.0.1916.153 Safari/537.36" -H "Content-Type: multipart/form-data; boundary=----WebKitFormBoundarySlICVfmh1RlpbtiY" -H "Accept: application/json, text/plain, */*" -H "Referer: http://192.168.31.105/settings/openvpn" -H "Cookie: connect.sid=s"%"3AnOWQrB9VHjayb2QtlzP3ZZn4.i"%"2BvGMvPETuSBQ6pPlXfmtqhRqfzCtU3x1AQayzuFyBM" -H "Connection: keep-alive" --data-binary "------WebKitFormBoundarySlICVfmh1RlpbtiY"^
"Content-Disposition: form-data; name=""formData"""^

"{""username"":"""",""password"":"""",""certificationType"":""Certification Password (TLS)"",""vpnRemoteSubnetMask"":""255.255.255.0"",""enable"":0,""renegotiationInterval"":""120"",""cipherAlgo"":""None"",""tunProtocol"":1,""remoteServerIp"":""192.168.27.202"",""listenPort"":1194,""additionalTlsAuthDirection"":0,""vpnRemoteIp"":""10.8.0.1"",""cbAdditionalTlsAuth"":0,""mode"":0,""hmacAuthAlgo"":""None"",""lzoDatacompression"":1,""vpnLocalIp"":""10.8.0.2"",""id"":1,""currentStatus"":0,""isDirty"":false,""formSetting"":{""remoteServer"":{""maxLength"":16,""required"":true},""port"":{""maxLength"":5,""required"":true},""localIp"":{""maxLength"":16,""required"":true},""remoteIp"":{""maxLength"":16,""required"":true},""remoteMask"":{""maxLength"":16,""required"":true},""renegotiation"":{""maxLength"":20,""required"":true},""username"":{""maxLength"":30,""required"":true},""password"":{""maxLength"":30,""required"":true}},""caCertificationFile"":""ca.crt""}"^
"------WebKitFormBoundarySlICVfmh1RlpbtiY"^
"Content-Disposition: form-data; name=""clientCa.crt""; filename=""ca.crt"""^
"Content-Type: application/x-x509-ca-cert"^


"------WebKitFormBoundarySlICVfmh1RlpbtiY--"^
"" --compressed
```

#### 範例片段 2
這個範例將允許使用者上傳檔案到目的資料夾，上傳完畢系統將**不對檔案進行任何處理**。`/system/executer/program/:id` 將支援 `put`, `get`, `delete` 3種方式，並提供上傳檔案功能。

- 設定
```
{
  "methods": [
    "get",
    "put",
    "delete"
  ],
  "uri": "/system/executer/program/:id",
  "uploadFile": {
    "path": "/home/user_program/"
  }
}
```