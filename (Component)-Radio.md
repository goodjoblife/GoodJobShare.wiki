# Radio
* 原始碼：common/form/Radio
* 表單選項按鈕，顯示效果如下：
  * https://projects.invisionapp.com/d/main#/console/10208710/219772722/preview

### Sample code
```js
<Radio
  id="radio-apple" label="蘋果" value="apple"
  onChange={setFruit}
  checked={this.state.fruit === 'apple'}
/>
```

### Properties
| Property | Type | Default | Required | Description |
|:---|:---|:---|:---|:---|
| id | string | radio-${value} | - | HTML DOM ID |
| name | string | - | - | 欄位名稱 |
| label | string | - | Y | 顯示在 radio 後的 text label |
| value | string | - | Y | 此欄位對應的值 |
| inline | boolean | false | - | true: 水平排列; false: 垂直排列  |
| checked | boolean | - | Y | 是否被選取 |
| margin | string | "20px 0 0 0" (若 inline 為 true，預設是 "0 30px 0 0") | - | 讓 margin 可以視排版而被覆寫 |
| onChange | function | - | Y | 當此欄位「是否被選取的狀態」改變時會觸發 |