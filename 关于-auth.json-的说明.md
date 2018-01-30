## 目录
* [简介](https://github.com/poplite/bcloud/wiki/%E5%85%B3%E4%BA%8E-auth.json-%E7%9A%84%E8%AF%B4%E6%98%8E#%E7%AE%80%E4%BB%8B)

* [文件结构](https://github.com/poplite/bcloud/wiki/%E5%85%B3%E4%BA%8E-auth.json-%E7%9A%84%E8%AF%B4%E6%98%8E#%E6%96%87%E4%BB%B6%E7%BB%93%E6%9E%84)

* [从浏览器中获取授权信息](https://github.com/poplite/bcloud/wiki/%E5%85%B3%E4%BA%8E-auth.json-%E7%9A%84%E8%AF%B4%E6%98%8E#%E4%BB%8E%E6%B5%8F%E8%A7%88%E5%99%A8%E4%B8%AD%E8%8E%B7%E5%8F%96%E6%8E%88%E6%9D%83%E4%BF%A1%E6%81%AF)

* [生成 auth.json](https://github.com/poplite/bcloud/wiki/%E5%85%B3%E4%BA%8E-auth.json-%E7%9A%84%E8%AF%B4%E6%98%8E#%E7%94%9F%E6%88%90-authjson)

* [注意](https://github.com/poplite/bcloud/wiki/%E5%85%B3%E4%BA%8E-auth.json-%E7%9A%84%E8%AF%B4%E6%98%8E#%E6%B3%A8%E6%84%8F)

## 简介
`auth.json`是 bcloud 临时储存授权信息的文件，位于`～/.cache/bcloud/帐号名/tmp`文件夹。

登录成功后，bcloud 将从百度服务器获得的 cookie 和 token 转成 JSON 字符串，然后写入到对应账户文件夹里的`auth.json`中。**如果登录时选择“使用缓存登录”，bcloud 会直接从`auth.json`读取授权信息，不进行登录操作。**

`auth.json`的有效期暂时设定为6个月。

## 文件结构

    [cookie_str, token_dict]

元素说明: 
* **cookie_str:** 一个以`key1=value1; key2=value2...`格式储存 cookie 的长字符串。例如: `"BAIDUID=4AF4B9F7BA7281B6D124A17B31140485:FG=1; PANWEB=1; cflag=15%3A3"`

* **token_dict:** 一个字典，有`token`和`bdstoken`两个键。键值都是字符串，其中`token`的键值可以是空字符串。例如: `{"token": "", "bdstoken": "5f88a6084fc9ca36f2183d4291500c7c"}`

一个例子: 
```
["BAIDUID=2E063BD4521A96AF37D09FD943BD9BAA:FG=1; BDUSS=gFUIlfehMzTgrCNTduiiwODoIWW13QBMJC5V9kV4AR0fS72K1XqzyXKVJjB605usL01yMa3Eq9wJ46BFVrTFDoqmEGVvWkhtICLfHYXVc84qo9genkU4Xg4UatvDr6IgLcHHbiVbkoAC1v5gjELJ6NQDIHHdX7cGAoeklXrfxSwtNVyb4Kdn8LzP8t0xKvmRQpJ8VEKlV01wZnAyzKl6bdrrihs90AoG2T5agoRgKZtftu9oyDPmaQjIc7DYiksjpIPTnk77GZ2b6DwPfdl568Z6fvcDazau7nTxjSqbLEKGKtb6vsqOeWn5HfNd3e1tq6dLNzT75kXh3Du87Dek1zgfamIBWmO1A1QOCae4fJkjnTCycf5q3svY8L5oUC32bgRj71FbZ337fEKGEH0zpAoCDpWXq5kPx3TJMFSc2zXBjfiyroVTb2XMQCq03izRPkIV2q0eb6Ae3eqjbGgfEpGLnw8DdoaCwCljSMmaA0gMmoFXWK4Eda7bKsWBMe; PANWEB=1; PTOKEN=7dfd4428d3ce1e9ccded9c303ce1e9c8; SCRC=df7cd8b5070f2781168c646feb6f1ad6; STOKEN=f9795f8d7ad4ddd410756559c614a81c8e346782decc1bca5abd7586c38abe44; cflag=15%3A3;", {"token": "", "bdstoken": "5f88a6084fc9ca36f2183d4291500c7c"}]
```

## 从浏览器中获取授权信息
下面以Firefox 57为例，需要熟悉使用开发者工具，其他浏览器的话可以用作参考。

### 1. 获取Cookie
需要获取以下Cookie:
* **BAIDUID**
* **BDUSS**
* **PANPSC**
* **SCRC**
* **STOKEN**

还有两个Cookie的值是固定的，不在上面列出，分别为: **PANWEB**(值为`1`)、**cflag**(值为`15%3A3`)

**步骤:** 
1. 打开登录后的网盘主页，在键盘上按下`Ctrl+Shift+I`调出开发者工具。
2. 切换到“存储”标签，点击 “Cookie” 下的 `https://pan.baidu.com`，出现下图。

![](https://img.vim-cn.com/34/839feb7a35e10b571b9b6113d04acb86d65aec.jpg)

3. 找出上面提到的Cookie，双击“值”列中的字符串，然后把它复制下来。(如果出现多个同名Cookie，选择域名为`.pan.baidu.com`的)

### 2. 获取bdstoken
bdstoken可以直接从网页源代码获取。

**步骤:**
1. 调出开发者工具，切换到“查看器”标签。
2. 在“搜索 HTML”框中输入`bdstoken`，按下回车。

![](https://img.vim-cn.com/40/c59db566d492815f13448eea1d220ca8c670b8.jpg)

3. 找到类似上图红色框的部分，上图的`2e1371e72d3aaeef7eae5e5ab0aa4f2a`就是bdstoken。

## 生成 auth.json
写了一个用于生成 auth.json 的Python3脚本:

```
import json

cookie_dict = {
    "BAIDUID" : "BAIDUID粘贴在这里",
    "BDUSS"   : "BDUSS粘贴在这里",
    "PANPSC"  : "PANPSC粘贴在这里",
    "SCRC"    : "SCRC粘贴在这里",
    "STOKEN"  : "STOKEN粘贴在这里",
}
bdstoken = "bdstoken粘贴在这里"

cookie_str = ""
token_dict ={"token" : "", "bdstoken" : bdstoken}
for key, value in cookie_dict.items():
    cookie_str += "%s=%s; "%(key, value)
cookie_str += "PANWEB=1; cflag=15%3A3"
with open("auth.json", "w") as fh:
    fh.write(json.dumps([cookie_str, token_dict]))
    fh.close()
print("auth.json generated.")
```

先将上面的脚本保存为`auth_json_generate.py`文件，然后把获得的授权信息粘贴到脚本里。

使用下面的命令执行脚本，`auth.json`文件会生成到当前目录下。

    python3 auth_json_generate.py

## 注意
* **请妥善保管好`auth.json`文件！** 授权信息一旦被泄露，任何人都可以访问你的网盘资源乃至账户信息。
* `auth.json`的有效期是估计的，如果 bcloud 无法列出目录和下载文件，授权信息就可能过期了。
