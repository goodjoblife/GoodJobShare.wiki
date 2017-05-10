# FacebookProvider
* 原始碼：common/FacebookProvider
* 與 FB SDK 整合，只要透過 onReady callback 就可以操作 window.FB

### Sample code
```js
<FacebookProvider appId="" onReady={fb => console.log(fb)} />

// fb 即 FB SDK 產生的 window.FB
```

### Properties
| Property | Type | Default | Required | Description |
|:---|:---|:---|:---|:---|
| appId | string | - | Y | Facebook APP ID |
| onReady | function | undefined | - | 當 FB SDK init 完成後的 callback |