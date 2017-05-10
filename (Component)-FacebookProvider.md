# FacebookProvider
* 原始碼：common/FacebookProvider

### Sample code
```js
<FacebookProvider appId="" onReady={FB => console.log(FB)} />
```

### Properties
| Property | Type | Default | Required | Description |
|:---|:---|:---|:---|:---|
| appId | string | - | Y | Facebook APP ID |
| onReady | function | undefined | - | 當 FB SDK init 完成後的 callback |