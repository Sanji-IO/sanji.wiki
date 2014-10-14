# bundle.json configuration

Each bundle of Sanji Framework **must have** a `bundle.json` file in root directory of bundle. When system starts, it will bootstrap your bundles depends on `bundle.json`'s settings.

```
/home/model/network/openvpn // root directory of bundle
|- config/
|- db/
|- utils/
|- .../
|
|-bundle.json // must have bundle.json here
```

## Properties of bundle.json
### name
```
"name": "openvpn"
```
Bundle's name.

### version
```
"version": "1.0"
```
Bundle's version, **If this property is empty**, bundle would not be bootstrapped.

### author
```
"author": "Zack YL Shih"
```
Bundle's main maintainer.


### email
```
"email": "ZackYL.Shih@moxa.com"
```
Bundle's main maintainer's email.

### description
```
"description": "This is an openvpn model"
```
What is this bundle's purpose.

### license
```
license": "MOXA"
```
Bundle's license. Ex:MIT, GPL, MOXA, etc.

### main
```
main": "openvpn.py"
```
Bundle's main file. Sanji will automatically load `class Openvpn` of `openvpn.py` to run this bundle.


### argument
```
"argument": "-p root -port 80"
```
Execution 

### priority
```
"priority": 82
```
Bundle's bootstrapping sequence, the smaller number will be executed before the larger one.
For example: log bundle must be bootstrapped at the beginning, sets it's priority to 0.

**A priority list (example)**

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

## retry
```
"retry" : 5
```
Retry times of registering to Controller. Defaults to `infinity`.


## retryInterval
```
"retryInterval" : 200
```
Retry interval of registering to Controller in milliseconds. Defaults to `200` ms.


## concurrent
```
"concurrent": "True"
```
If concurrent sets to True, bundle will be bootstrapped with no wait. Otherwise, it would wait until bundle has been bootstrapped.

## resource
In resource section, bundle could setup which resources **would be exposed** to RESTful API. The Sanji WebService will load resources settings and mapping between *HTTP Request* and *Sanji Message* (used in message bus, here we use MQTT).

### Sanji Message

- **id** Random number.
- **method** Same as http's method. Only supports get, put, post, delete.
- **resource** Same as http's uri.
- **data** JSON Object.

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

#### Example 1. Basic Setting
```
"resources": [
  {
    "methods": "get",
    "resource": "/system/log"
  },
  {
    "methods": "get",
    "resource": "/system/log/:name"
  },
  {
    "resource": "/system/config"
  }
]
```
The previous code will generated **6** endpoints for http request:

1. **GET**    //localhost/api/v1/system/log
2. **GET**    //localhost/api/v1/system/log/:name
3. **POST**   //localhost/api/v1/system/config
4. **GET**    //localhost/api/v1/system/config
5. **PUT**    //localhost/api/v1/system/config
6. **DELETE** //localhost/api/v1/system/config

#### Example 2. Basic Setting (cont.)

```
"resources": [
  {
    "methods": ["post", "get"],
    "resource": "/system/log"
  }
]
```
The previous code will generated **2** endpoint for http request:

1. **GET** //localhost/api/v1/system/log
2. **POST** //localhost/api/v1/system/log

Here we are going to explain about `methods`, `resource` and `downloadFile`, `uploadFile`, `deleteFile` with it's details.

### resource
http's uri equals to resource. If bundle needs variable inside resource, just simply put `:variable` in resource and it would take the rest of work for you.

**Example**
**Config**: GET /system/log/**:name**/config
**Input**: GET /system/log/**cellular**/config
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
If resource matches the rules, Sanji Message would be routed to this bundle.

### methods
```
# set single method
"method": "get"
# set multiple methods
"method": ["get", "put"]
```
[Http Method](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html) which would be routed. Sanji only supports CRUD.

1. POST   (Create)
2. GET    (Read)
3. PUT    (Update)
4. DELETE (Delete)

If **methods** is empty, defaults to `["post", "get", "put", "delete"]`

### downloadFile [GET]
Bundle wants to provide file downloading function could setup(path, filename) this property.

**Notice**: If this property is stetted. Instead of translating Http Request to Sanji Message on this [GET] resource, it would return file directly.

**Parameters of downloadFile**
- **path** Directory of download files.
```
"path": "/network/openvpn/config/download"
```
`path` is related to `bundle.json`'s directory and restricts to bundle's own directory only.

- **ramdisk** File is in Ramdisk or not.
```
"ramdisk": true
```
If `ramdisk` is set to `true`, root directory of file would be `/run/shm/`

- filename Download filename *(optional)*
```
"filename": "export.tar"
```
Backend will send `/path/filename` to user. If this properties is not set, you must set variable in resource like `/system/export/:filename`.

#### Example 1. Specify a filename
```
{
  "resource": "/network/openvpn/config/download",
  "downloadFile": {
    "path": "config/files/",
    "filename": "export.tar"
  }
}
```
GET `/network/openvpn/config/download` would get file at `BUNDLE_ROOT/config/files/export.tar`

#### Example 2. Filename as variable
```
{
  "resource": "/network/openvpn/config/files/:filename",
  "downloadFile": {
    "path": "config/files/"
  }
}
```
GET `/network/openvpn/config/files/test.ovpn` will get file at `BUNDLE_ROOT/config/files/test.ovpn`
GET `/network/openvpn/config/files/test2.ovpn` will get file at `BUNDLE_ROOT/config/files/test2.ovpn`

### deleteFile [DELETE]
All parameters as same as downloadFile, just http method change to DELETE.

### uploadFile [POST] [PUT]
Bundle could support upload file function via setup uploadFile property.

**Notice**: This function only apply to Http Method POST, PUT and `content-type: multipart/form-data` requests.

> Send Sanji Message while uploading file, just add a field name as `formData` and encode JSON Object in string.

- **allowedFiles** *(Optional)* Allow files which could be uploaded. If this property is set, uploaded files will rename to specify field name as filename and move to specify path. (see example 1); Otherwise, uploda file list will embedded with Sanji Message send to bundle, named as `fileName` (see example 2).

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

- **path** Upload file directory
```
"path": "config/files/"
```

- **limits** *(optional)* file's limitation. (bypass multer's config)

Below information is from [Multer](https://github.com/expressjs/multer/blob/master/README.md) document.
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
The settings as shown will restrict filename(form's field name)'s length max to 100 bytes(fieldNameSize), upload two files at same time(files), 5 non-file fields, file size limit to 1024 bytes(fileSize)

#### Example 1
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

#### Example 2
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


Below is a full example about `bundle.json`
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
      "resource": "/network/openvpn/files/",
      "downloadFile": {
        "path": "/home/model/network/openvpn/config/files/",
        "filename": "export.tar"
      }
    },
    {
      "methods": ["put", "get"],
      "resource": "/network/openvpn",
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