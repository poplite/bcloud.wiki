简介
-------
`auth.json`是 bcloud 储存授权信息的文件，位于`～/.cache/bcloud/帐号名/tmp`文件夹。

登录成功后，bcloud 将从百度服务器获得的 cookie 和 token 转成 JSON 字符串，然后写入到对应账户文件夹里的`auth.json`。如果选择“使用缓存登录”，bcloud 直接从`auth.json`读取授权信息，不进行登录操作。

`auth.json`的有效期暂时设定为6个月。

文件结构
-------
`auth.json`文件的结构: 

    [cookie_str, token_dict]

元素说明: 
* **cookie_str:** 一个以`key1=value1; key2=value2...`格式储存 cookie 的长字符串。例如: `"BAIDUID=4AF4B9F7BA7281B6D124A17B31140485:FG=1; PANWEB=1; cflag=15%3A3"`

* **token_dict:** 一个字典，有`token`和`bdstoken`两个键。键值都是字符串，其中`token`的键值可以是空字符串。例如: `{"token": "", "bdstoken": "5f88a6084fc9ca36f2183d4291500c7c"}`

一个例子: 
```
["BAIDUID=2E063BD4521A96AF37D09FD943BD9BAA:FG=1; BDUSS=gFUIlfehMzTgrCNTduiiwODoIWW13QBMJC5V9kV4AR0fS72K1XqzyXKVJjB605usL01yMa3Eq9wJ46BFVrTFDoqmEGVvWkhtICLfHYXVc84qo9genkU4Xg4UatvDr6IgLcHHbiVbkoAC1v5gjELJ6NQDIHHdX7cGAoeklXrfxSwtNVyb4Kdn8LzP8t0xKvmRQpJ8VEKlV01wZnAyzKl6bdrrihs90AoG2T5agoRgKZtftu9oyDPmaQjIc7DYiksjpIPTnk77GZ2b6DwPfdl568Z6fvcDazau7nTxjSqbLEKGKtb6vsqOeWn5HfNd3e1tq6dLNzT75kXh3Du87Dek1zgfamIBWmO1A1QOCae4fJkjnTCycf5q3svY8L5oUC32bgRj71FbZ337fEKGEH0zpAoCDpWXq5kPx3TJMFSc2zXBjfiyroVTb2XMQCq03izRPkIV2q0eb6Ae3eqjbGgfEpGLnw8DdoaCwCljSMmaA0gMmoFXWK4Eda7bKsWBMe; PANWEB=1; PTOKEN=7dfd4428d3ce1e9ccded9c303ce1e9c8; SCRC=df7cd8b5070f2781168c646feb6f1ad6; STOKEN=f9795f8d7ad4ddd410756559c614a81c8e346782decc1bca5abd7586c38abe44; cflag=15%3A3;", {"token": "", "bdstoken": "5f88a6084fc9ca36f2183d4291500c7c"}]
```