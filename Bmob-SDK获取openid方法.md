## 先决条件

1. 使用Bmob初始化项目

下面的代码记得写在 app.js 中

```js
import Bmob from './utils/bmob.min.js'
const ApplicationId = '.....'
const ApiKey = '.....'
Bmob.initialize(ApplicationId, ApiKey)
```

2. 引入 wxPromise 

> 引用之前记得把本库的 wxPromise.js copy 到项目中,然后把下面的代码复制到app.js

```js
import './utils/wxPromise.js'
```

## 代码

> 下面代码的执行，需要先引入 Bmob：`import Bmob from './utils/bmob.min.js'`

```js
  /**
   * 获取 openid
   * @type {[type]}
   */
  const getOpenId = () => {
    return new Promise((resolve, reject) =>{
      wx.pro.login().then(res => {
        Bmob.User.requestOpenId(res.code).then(res => {
          resolve(res.openid)
        })
      }).catch(err => {
        reject(err)
      })
    })
  }
```