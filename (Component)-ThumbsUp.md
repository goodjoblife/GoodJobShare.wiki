# ThumbsUp
* 原始碼：common/reaction/ThumbsUp
* 按讚的元件，顯示效果如下：
  * https://projects.invisionapp.com/d/main#/console/10208710/228155274/preview

### Sample code
```js
<ThumbsUp
  toggled count={15} label="好"
  onClick={e => { console.log(e); }}
/>
```

### Properties
| Property | Type | Default | Required | Description |
|:---|:---|:---|:---|:---|
| fontClass | string | "pS" | - | 字型大小 (請使用 [global](https://github.com/goodjoblife/GoodJobShare/blob/master/src/components/common/global.module.css) 的字型設定) |
| label | string | - | - | 顯示在 icon 後的 text label |
| count | number | - | - | 按讚的數量 |
| toggled | boolean | false | - | true 表示按過讚 (icon 會 highlight 起來) |
| onClick | function | - | - | 點擊 icon 時會觸發 (有設定 onClick，icon 才會變成可點擊的樣式) |