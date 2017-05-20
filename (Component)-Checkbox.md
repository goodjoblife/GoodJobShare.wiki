# Checkbox
* 原始碼：common/form/Checkbox
* 表單核取方塊，顯示效果如下：
  * https://projects.invisionapp.com/d/main#/console/10208710/219772722/preview

### Sample code
```js
<Checkbox
  id="checkbox-red" label="紅色" value="red" onChange={setColor}
  checked={this.state.color === 'red'}
/>
```

### Properties
| Property | Type | Default | Required | Description |
|:---|:---|:---|:---|:---|
| id | string | checkbox-${value} | - | HTML DOM ID |
| name | string | - | - | 欄位名稱 |
| label | string | - | Y | 顯示在 checkbox 後的 text label |
| value | string | - | Y | 此欄位對應的值 |
| checked | boolean | - | Y | 是否被選取 |
| disabled | boolean | - | - | 控制元件 disabled 與否 |
| margin | string | "20px 0 0 0" | - | 讓 margin 可以視排版而被覆寫 |
| onChange | function | - | Y | 當此欄位「是否被選取的狀態」改變時會觸發 |