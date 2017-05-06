# Button
* 原始碼：common/button/Button
* 套用已定義樣式的按鈕元件，顯示效果如下：
  * https://projects.invisionapp.com/d/main#/console/10208710/225568942/preview

### Sample code
```js
<Button circleSize="md" btnStyle="black" onClick={() => { console.log('test'); }}>立即註冊</Button>
<Button circleSize="lg" btnStyle="gray">看更多</Button>
<Button circleSize="lg" btnStyle="hoverYellow">分享面試經驗</Button>
<Button btnStyle="submit">送出資料</Button>
<Button btnStyle="back">返回列表</Button>
```

### Properties
| Property | Type | Default | Required | Description |
|:---|:---|:---|:---|:---|
| circleSize | string | - | - | 套用圓框外型，並定義圖框的大小 (請填 "lg" 或 "md") |
| btnStyle | string | - | - | 按鈕樣式 (請填 "black", "gray", "hoverYellow", "submit", 或 "back") |
| onClick | function | - | - | 點擊此元件時觸發 |