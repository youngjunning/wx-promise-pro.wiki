最外层传入 `api` 返回的是一个方法，该方法返回一个另一个方法（这个方法就是最后得到的方法），这个方法返回一个 `Promise` 对象。

用` wx.login` 做个例子：

这里login就成了这样一个方法:

```js
const login = (options, ...params) => {
    return new Promise((resolve, reject) => {
        //...
    });
}
```

此时调用 `login` 的话就会得到一个 `Promise` 对象，就可以使用 `then` 和 `catch` 了:

```js
login().then((res)=>{
    //success
}).catch((res)=>{
    //fail
})
```