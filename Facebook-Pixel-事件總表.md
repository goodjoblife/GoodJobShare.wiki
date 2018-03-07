| 動作 | 事件種類 | 觸發時機 | content_category | content_ids | 其他 |
|---|---|---|---|---|---|
| 瀏覽網頁 | PageView | 進到任一頁面 |   |   |   |
| 瀏覽單篇經驗分享 | ViewContent | 進到單篇經驗分享頁 `/experiences/:id` 即觸發 | VIEW_EXPERIENCE | 文章ID |   |
| 瀏覽單篇小教室 | ViewContent | 進到單篇小教室頁 `/labor-rights/:id` 即觸發 | VIEW_LABOR_RIGHT | 小教室ID |   |
| 搜尋薪資工時  | Search | 以關鍵字搜尋薪資工時 | SEARCH_TIME_AND_SALARY |   | `search_string` 為關鍵字 |
| 搜尋經驗分享  | Search | 以關鍵字搜尋經驗分享  | SEARCH_EXPERIENCES |   | `search_string` 為關鍵字 |
| 進到面試經驗表單頁  | InitiateCheckout | 進到面試經驗表單頁(`/share/interview`) 即觸發  | VISIT_INTERVIEW_FORM |   | `search_string` 為關鍵字 |
| 進到工作經驗表單頁  | InitiateCheckout | 進到工作經驗表單頁 `/share/work-experience` 即觸發  | VISIT_WORK_EXPERIENCE_FORM |  |  |
| 進到薪資工時表單頁  | InitiateCheckout | 進到薪資工時表單頁 `/share/time-and-salary` 即觸發  | VISIT_TIME_AND_SALARY_FORM |  |  |
| 上傳面試經驗  | Purchase | 成功上傳面試經驗  | UPLOAD_INTERVIEW_EXPERIENCE |  |  |
| 上傳工作經驗  | Purchase | 成功上傳工作經驗  | UPLOAD_WORK_EXPERIENCE |  |  |
| 上傳薪資工時  | Purchase | 成功上傳薪資工時  | UPLOAD_TIME_AND_SALARY |  |  |

