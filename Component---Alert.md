# Alert
* 原始碼：common/Alert
* 警示視窗，用來顯示如下的效果：
  * https://projects.invisionapp.com/d/main#/console/10208710/223064457/preview
  * https://projects.invisionapp.com/d/main#/console/10208710/223064456/preview

### Sample code
```js
let cmpALert;

<Alert ref={c => { cmpAlert = c; }}>
  放置想顯示的內容
</Alert>

// 顯示 Alert：cmpAlert.show();
// 關閉 Alert：cmpAlert.close();
```

### Properties
| Property | Type | Default | Required | Description |
|:---|:---|:---|:---|:---|
| closeIn | number | 3000 (毫秒) | - | 預設會於 3 秒後自動關閉。將此值設為 0 可以停止自動關閉視窗功能。 |

### Methods
| Method | Description |
|:---|:---|
| show() | 顯示 Alert |
| close() | 關閉 Alert |