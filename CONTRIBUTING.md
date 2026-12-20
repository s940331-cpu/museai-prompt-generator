# 如何貢獻

謝謝你願意一起讓這個知識庫變得更好！

## 可以貢獻什麼

- **新增範例**：在 `knowledge/examples.md` 加入「原文 → 健檢 → 優化後 → 修改對照」的範例。
- **修正規則**：如果臉書公開了新的推播原則，請更新 `knowledge/facebook-reach-guide.md`。
- **新增用途**：在 `index.html` 的 `TASKS` 中加入新的提示詞模板。

## 規則一致性

健檢規則同時存在三個地方，修改時請一起更新：

1. `knowledge/facebook-reach-guide.md`（給人和 AI 讀的說明）
2. `knowledge/facebook-rules.json`（機器可讀的規則）
3. `index.html` 中的 `checkDraft()`（網頁的即時健檢）

## 注意事項

- **移除個人資料**：範例中不要包含真實姓名、電話、Email、網址中的私人 ID。
- **附上來源**：新增規則時，盡量附上 Meta 官方說明的出處。
- **不誇大**：不要寫「保證爆紅」「保證觸及提升」這類說法。

## 提交流程

1. Fork 這個專案
2. 建立分支：`git checkout -b add-example`
3. 提交修改：`git commit -m "新增範例：○○"`
4. 推送並開 Pull Request
