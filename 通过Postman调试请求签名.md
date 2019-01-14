### 1.前言

[Postman](https://www.getpostman.com)是一个非常强大的HTTP发包测试工具,配合[Pre-request Script脚本](https://www.getpostman.com/docs/v6/postman/scripts/pre_request_scripts)，实现API签名调试。

### 2.API网关签名算法介绍
API网关的签名机制详细可以参考[请求签名说明文档](https://github.com/mangotomato/guardian/wiki/%E8%AF%B7%E6%B1%82%E7%AD%BE%E5%90%8D%E8%AF%B4%E6%98%8E%E6%96%87%E6%A1%A3)。

### 3. 使用Pre-request Script实现签名算法

根据上一节的描述，实现API网关调试的关键问题在于如何实现请求签名，Postman提供了可以通过JavaScript进行定制的, 通过阅读[Pre-request Script的开发文档](https://www.getpostman.com/docs/v6/postman/scripts/pre_request_scripts), 我们可以通过**Pre-request Script脚本**实现API网关的签名功能。

#### 3.1. 使用全局变量预制签名需要添加的头

不过目前**Postman**不允许直接在脚本中修改请求，所以我们只能使用预制签名头并使用全局变量赋值的方式完成签名头的添加，我们将需要签名的头都预制在Postman的请求Header中，可以通过**Bulk Edit**模式实现添加，**Bulk Edit**请参照下图进行切换
![postman bulkedit](https://github.com/mangotomato/uploads/blob/master/postman.png)

切换为**Bulk Edit**模式后，可以将如下字符串复制粘贴到输入框当中，被**{{}}**括住的就是Postman的全局变量，我们在脚本中实现替换。Form内容的可以不添加Content-MD5头
```
Date:{{Date}}
X-Gw-Nonce:{{Nonce}}
X-Gw-Key:{{AppKey}}
X-Gw-Signature:{{Signature}}
X-Gw-Signature-Headers:{{SignatureHeaders}}
X-Gw-Timestamp:{{Timestamp}}
```
粘贴后的效果如图：
![postman bulkedit](https://github.com/mangotomato/uploads/blob/master/postman-editbulk.png)

#### 3.2使用Pre-request Script脚本实现签名功能
在Pre-request Script区域，请复制粘贴下面提供的代码到文本框当中
![postman-prescripts](https://github.com/mangotomato/uploads/blob/master/postman-prescript.png)

```
var appKey = "xxx";
var appSecret = "default";
var md5 = calcMd5();
var date = new Date().toString();
var nonce = createUuid();
var millis = Date.now();

var textToSign = "";
textToSign += request.method + "\n";
textToSign += request.headers["accept"] + "\n";
if (request.method != 'GET' && request.headers["content-md5"]) { 
    textToSign += md5 + "\n";
} else {
    textToSign += "\n";
}
textToSign += request.headers["content-type"] + "\n";
textToSign += date + "\n";
var headers = headersToSign();
var signatureHeaders;
var sortedKeys = Array.from(headers.keys()).sort()
for (var headerName of sortedKeys) {
    textToSign += headerName + ":" + headers.get(headerName) + "\n";
    signatureHeaders = signatureHeaders ? signatureHeaders + "," + headerName : headerName;
}
textToSign += urlToSign();
console.log("textToSign\n" + textToSign.replace(/\n/g, "#"));
var hash = CryptoJS.HmacSHA256(textToSign, appSecret)
console.log("hash:" + hash)
var signature = hash.toString(CryptoJS.enc.Base64)
console.log("signature:" + signature)

pm.globals.set('AppKey', appKey);
pm.globals.set('Md5', md5);
pm.globals.set("Date", date);
pm.globals.set("Signature", signature);
pm.globals.set("SignatureHeaders", signatureHeaders);
pm.globals.set("Nonce", nonce);
pm.globals.set("Timestamp", millis);

function headersToSign() {
    var headers = new Map();
    for (var name in request.headers) {
        name = name.toLowerCase();
        if (!name.startsWith('x-gw-')) {
            continue;
        } 
        if (name === "x-gw-signature" || name === "x-gw-signature-headers" || name == "x-gw-key" || name === 'x-gw-nonce') {
            continue;
        }
        var value = request.headers[name];
        if (name === 'x-gw-timestamp') {
            headers.set('x-gw-timestamp', millis);
            continue;
        } 
        headers.set(name, value);
        
    }
    headers.set('x-gw-key', appKey);
    headers.set('x-gw-nonce', nonce);
    return headers;
}
function urlToSign() {
    var params = new Map();
    var contentType = request.headers["content-type"];
    if (contentType && contentType.startsWith('application/x-www-form-urlencoded')) {
        const formParams = request.data.split("&");
        formParams.forEach((p) => {
            const ss = p.split('=');
            params.set(ss[0], ss[1]);
        })
    }
    const ss = request.url.split('?');
    if (ss.length > 1 && ss[1]) {
        const queryParams = ss[1].split('&');
        queryParams.forEach((p) => {
            const ss = p.split('=');
            params.set(ss[0], ss[1]);
        })
    }
    var sortedKeys = Array.from(params.keys())
    sortedKeys.sort();
    var l1 = ss[0].indexOf('/');
    var url = ss[0].substring(l1);
    var first = true;
    var qs
    for (var k of sortedKeys) {
        var s = k + "=" + params.get(k);
        qs = qs ? qs + "&" + s : s;
        console.log("key=" + k + " value=" + params.get(k));
    }
    return qs ? url + "?" + qs : url;
}
function calcMd5() {
    var contentType = request.headers["content-type"];
    if (request.data && !contentType.startsWith('application/x-www-form-urlencoded')) {
        var data = request.data;
        var md5 = CryptoJS.MD5(data);
        var md5String = md5.toString(CryptoJS.enc.Base64);
        console.log("data:" + data + "\nmd5:" + md5String);
        return md5String;
    } else {
        return "";
    }
}
function createUuid() {
   return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
        var r = Math.random()*16|0, v = c == 'x' ? r : (r&0x3|0x8);
        return v.toString(16);
    });
}
```
接下来我们就可以实现API网关的调试了。