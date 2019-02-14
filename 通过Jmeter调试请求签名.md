### 1.前言

[Jmeter](https://jmeter.apache.org)是一个非常强大的HTTP发包测试工具,配合[JSR223 Sampler脚本](https://jmeter.apache.org/usermanual/component_reference.html#JSR223%20Sampler)，实现API签名调试。

### 2.API网关签名算法介绍
API网关的签名机制详细可以参考[请求签名说明文档](https://github.com/mangotomato/guardian/wiki/%E8%AF%B7%E6%B1%82%E7%AD%BE%E5%90%8D%E8%AF%B4%E6%98%8E%E6%96%87%E6%A1%A3)。

### 3. 使用JSR223 Sampler实现签名算法

### 3.1 准备
1、将[crypto-js-3.1.9-1.min.js](https://github.com/mangotomato/uploads/blob/master/crypto-js-3.1.9-1.min.js)放入到jmeter/bin目录下