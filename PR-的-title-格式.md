[Reference](https://github.com/goodjoblife/GoodJobShare/issues/343)

這個 issue 是延續 #340 的討論，來決定一下之後 PR 的 title 格式。
如果大家覺得不會太麻煩的話，我們是否就試試以這個 format 當作每個 PR 的 title：

**Tag: Description (#1234)**

1. 第一部份的 `Tag` 是簡易的分類[1]
2. 第二部份的 `Description` 是簡易的 PR 說明 (詳細的說明就請填寫 #342 的 template)
3. 第三部份括號的內容是選填，如果有相關的 issue 或 PR 的話，可以 reference 一下
4. 如果該 PR 所對應的 issue 有 milestone，可以一併標上去

E.g.,

New: 完成面試經驗填寫功能開發 (#1234)

-------------------

[1] `Tag`類別

- `Fix`：主線 (master) 的 bug 修正
- `New`：增加的新功能 (比較大型的 feature，像是面試經驗填寫等)
- `Update`：既有的功能調整 (效能、樣式 ... ，或是一些小型功能的增減，例如 table 的某個欄位開始支援排序等)

以上 3 項是比較像是可以放進 release notes 的分類，下面幾項則是比較偏我們自己參考的分類

- `Refactor`：dev branch 的程式重構、問題修正 (typo、流程調整 ... 等)
- `Build`：CI/CD、NPM scripts、webpack、docker ... 等的調整
- `Chore`：更新文件、增加測試案例、升級 dependency ... 等 (目前這些對我們的 repo 來說都不是頻繁更新的項目，若之後有比較大的變革，像是導入 testing 的話，再獨立拉出來分類)

