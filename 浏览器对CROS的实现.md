# IE浏览器跨域的实现

​    微软在 IE8 中引入了 XDR（ XDomainRequest ）类型。这个对象与 XHR 类似，但能实现安全可靠
的跨域通信。XDR 对象的安全机制部分实现了 W3C 的 CORS 规范。以下是 XDR 与 XHR 的一些不同之
处。

​    XDR对象的使用方法与 XHR对象非常相似。也是创建一个 XDomainRequest 的实例，调用 open()
方法，再调用 send() 方法。但与 XHR 对象的 open() 方法不同，XDR 对象的 open() 方法只接收两个
参数：请求的类型和 URL。

​	所有 XDR 请求都是异步执行的，不能用它来创建同步请求。请求返回之后，会触发 load 事件，
响应的数据也会保存在 responseText 属性中，如下所示。

```javascript
var xdr = new XDomainRequest();
xdr.onload = function(){
alert(xdr.responseText);
};
xdr.open("get", "http://www.somewhere-else.com/page/");
xdr.send(null);
```

​	在接收到响应后，你只能访问响应的原始文本；没有办法确定响应的状态代码。而且，只要响应有
效就会触发 load 事件，如果失败（包括响应中缺少 Access-Control-Allow-Origin 头部）就会触
发 error 事件。遗憾的是，除了错误本身之外，没有其他信息可用，因此唯一能够确定的就只有请求
未成功了。要检测错误，可以像下面这样指定一个 onerror 事件处理程序。

```javascript
var xdr = new XDomainRequest();
xdr.onload = function(){
alert(xdr.responseText);
};
xdr.onerror = function(){
alert("An error occurred.");
};
xdr.open("get", "http://www.somewhere-else.com/page/");
xdr.send(null);
```

> 鉴于导致 XDR 请求失败的因素很多，因此建议你不要忘记通过 onerror 事件处
> 理程序来捕获该事件；否则，即使请求失败也不会有任何提示。

在请求返回前调用 abort() 方法可以终止请求：

> xdr.abort(); //终止请求

与 XHR 一样，XDR 对象也支持 timeout 属性以及 ontimeout 事件处理程序。下面是一个例子。

```javascript
var xdr = new XDomainRequest();
xdr.onload = function(){
alert(xdr.responseText);
};
xdr.onerror = function(){
alert("An error occurred.");
};
xdr.timeout = 1000;
xdr.ontimeout = function(){
alert("Request took too long.");
};
xdr.open("get", "http://www.somewhere-else.com/page/");
xdr.send(null);
```

这个例子会在运行 1 秒钟后超时，并随即调用 ontimeout 事件处理程序。
	为支持 POST 请求，XDR 对象提供了 contentType 属性，用来表示发送数据的格式，如下面的例
子所示

```javascript
var xdr = new XDomainRequest();
xdr.onload = function(){
alert(xdr.responseText);
};
xdr.onerror = function(){
alert("An error occurred.");
};
xdr.open("post", "http://www.somewhere-else.com/page/");
xdr.contentType = "application/x-www-form-urlencoded";
xdr.send("name1=value1&name2=value2");
```

这个属性是通过 XDR 对象影响头部信息的唯一方式。

# 其他浏览器对跨域的实现

​	Firefox 3.5+、Safari 4+、Chrome、iOS版 Safari和 Android平台中的 WebKit都通过 XMLHttpRequest
对象实现了对 CORS 的原生支持。在尝试打开不同来源的资源时，无需额外编写代码就可以触发这个行
为。要请求位于另一个域中的资源，使用标准的 XHR对象并在 open() 方法中传入绝对 URL即可，例如：	

```javascript
var xhr = createXHR();
xhr.onreadystatechange = function(){
if (xhr.readyState == 4){
    if ((xhr.status >= 200 && xhr.status < 300) || xhr.status == 304){
        	alert(xhr.responseText);
        } else {
            alert("Request was unsuccessful: " + xhr.status);
        }
	}
};
xhr.open("get", "http://www.somewhere-else.com/page/", true);
xhr.send(null);
```

​	与 IE 中的 XDR 对象不同，通过跨域 XHR 对象可以访问 status 和 statusText 属性，而且还支
持同步请求。跨域 XHR 对象也有一些限制，但为了安全这些限制是必需的。以下就是这些限制。

- [ ] 不能使用 setRequestHeader() 设置自定义头部。
- [ ] 不能发送和接收 cookie。
- [ ] 调用 getAllResponseHeaders() 方法总会返回空字符串。

​     由于无论同源请求还是跨源请求都使用相同的接口，因此对于本地资源，最好使用相对 URL，在访
问远程资源时再使用绝对 URL。这样做能消除歧义，避免出现限制访问头部或本地 cookie 信息等问题。