### 1.前言

[Jmeter](https://jmeter.apache.org)是一个非常强大的HTTP发包测试工具,配合[JSR223 Sampler脚本](https://jmeter.apache.org/usermanual/component_reference.html#JSR223%20Sampler)，实现API签名调试。

### 2.API网关签名算法介绍
API网关的签名机制详细可以参考[请求签名说明文档](https://github.com/mangotomato/guardian/wiki/%E8%AF%B7%E6%B1%82%E7%AD%BE%E5%90%8D%E8%AF%B4%E6%98%8E%E6%96%87%E6%A1%A3)。

### 3. 使用JSR223 Sampler实现签名算法

#### 3.1 准备
1、将[crypto-js-3.1.9-1.min.js](https://github.com/mangotomato/uploads/blob/master/crypto-js-3.1.9-1.min.js)放入到jmeter/bin目录下  
2、新建Sampler
![JSR223 Sampler](https://github.com/mangotomato/uploads/blob/master/jmeter_JSR223_sampler.png)
```
"use strict";

//log.info(">>"+sampler.getParameters());
load("crypto-js-3.1.9-1.min.js");
var appKey = "xxx";
var appSecret = "default"; // define request

// 还不知道怎么从Http Request动态获取请求数据？？？
var request = {
  method: "POST",
  headers: {
    accept: "application/json;chatset=utf-8",
    "content-type": "application/json;chatset=utf-8",
    "content-md5": "",
    "x-gw-timestamp": ""
  },
  data: "",
  url: "192.168.2.206/gcpay/option"
}; // define pm

var pm = {
  globals: {}
};
var md5 = calcMd5(); //var date = new Date().toString();

var date = "";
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
var sortedKeys = Object.keys(headers).sort();

for (var i = 0; i < sortedKeys.length; i++) {
  var headerName = sortedKeys[i];
  textToSign += headerName + ":" + headers[headerName] + "\n";
  signatureHeaders = signatureHeaders ? signatureHeaders + "," + headerName : headerName;
}

textToSign += urlToSign();
//log.info('\n'+textToSign.replace(/\n/g,'#'));

var hash = CryptoJS.HmacSHA256(textToSign, appSecret);
var signature = hash.toString(CryptoJS.enc.Base64);
pm.globals['AppKey'] = appKey;
pm.globals['Md5'] = md5;
pm.globals["Date"] = date;
pm.globals["Signature"] = signature;
pm.globals["SignatureHeaders"] = signatureHeaders;
pm.globals["Nonce"] = nonce;
pm.globals["Timestamp"] = millis;
vars.put("AppKey", appKey);
vars.put("Md5", md5);
vars.put("Date", date);
vars.put("Signature", signature);
vars.put("SignatureHeaders", signatureHeaders);
vars.put("Nonce", nonce);
vars.put("Timestamp", millis);

function headersToSign() {
  var headers = {};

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
      headers['x-gw-timestamp'] = millis;
      continue;
    }

    headers[name] = value;
  }

  headers['x-gw-key'] = appKey;
  headers['x-gw-nonce'] = nonce;
  return headers;
}

function urlToSign() {
  var params = {};
  var contentType = request.headers["content-type"];

  if (contentType && contentType.startsWith('application/x-www-form-urlencoded')) {
    var formParams = request.data.split("&");
    formParams.forEach(function (p) {
      var ss = p.split('=');
      params[ss[0]] = ss[1];
    });
  }

  var ss = request.url.split('?');

  if (ss.length > 1 && ss[1]) {
    var queryParams = ss[1].split('&');
    queryParams.forEach(function (p) {
      var ss = p.split('=');
      params[ss[0]] = ss[1];
    });
  }

  var sortedKeys = Object.keys(params);
  sortedKeys.sort();
  //ss[0] = ss[0].substring(8);
  var l1 = ss[0].indexOf('/');
  log.info(ss[0])
  var url = ss[0].substring(l1);
  var first = true;
  var qs;

  for (var i = 0; i < sortedKeys.length; i++) {
    var k = sortedKeys[i];
    var s = k + "=" + params[k];
    qs = qs ? qs + "&" + s : s;
  }

  return qs ? url + "?" + qs : url;
}

function calcMd5() {
  var contentType = request.headers["content-type"];

  if (request.data && !contentType.startsWith('application/x-www-form-urlencoded')) {
    var data = request.data;
    var md5 = CryptoJS.MD5(data);
    var md5String = md5.toString(CryptoJS.enc.Base64);
    return md5String;
  } else {
    return "";
  }
}

function createUuid() {
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function (c) {
    var r = Math.random() * 16 | 0,
        v = c == 'x' ? r : r & 0x3 | 0x8;
    return v.toString(16);
  });
}
```
3、新建Http Header
![Http Header](https://github.com/mangotomato/uploads/blob/master/jmeter_http_header.png)

#### 3.2 Jmeter脚本
[signhelper.jmx](https://github.com/mangotomato/uploads/blob/master/signhelper.jmx)