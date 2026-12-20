# Muse.ai 提示詞產生器 ＆ 臉書觸及優化知識庫

**👉 線上直接使用：https://s940331-cpu.github.io/museai-prompt-generator/**

一個開源的小工具和知識庫，幫你：

- 為上傳到 **Muse.ai** 的影片產生標題、說明、標籤、章節、搜尋詞、摘要與字幕校正的提示詞
- 把寫好的 **Facebook 貼文**丟進去健檢與優化，讓它更符合臉書的推播偏好
- 讓 **AI 學會這套方法**：把 `knowledge/` 資料夾交給任何 AI，它就會照同一套標準工作

> 臉書沒有公開推播演算法的實際權重。本專案能讓內容更符合臉書公開的偏好，
> 但**無法保證**觸及率一定提升。

## 專案結構

```
├── index.html                       網頁工具（直接用瀏覽器開啟，不需安裝）
├── knowledge/                       給 AI 學習用的知識庫
│   ├── system-prompt.md             系統指令：貼到 AI 的角色設定 / 自訂指示
│   ├── facebook-reach-guide.md      臉書觸及優化指南與檢查清單
│   ├── video-metadata-guide.md      Muse.ai 影片資料製作指南
│   ├── examples.md                  優化前後對照範例
│   └── facebook-rules.json          機器可讀的健檢規則（給程式或 AI 讀取）
├── CONTRIBUTING.md                  如何貢獻
└── LICENSE                          MIT 授權
```

## 使用方式

### 方式一：網頁工具
1. 直接打開 [線上版](https://s940331-cpu.github.io/museai-prompt-generator/)，或下載專案後用瀏覽器開啟 `index.html`。
2. 兩種方式都在你的瀏覽器中執行，不會上傳資料。
3. 選擇用途 → 填入資訊或貼上貼文 → 複製提示詞 → 貼進你用的 AI。

### 方式二：讓 AI 學會這套方法
1. 打開你的 AI 工具（ChatGPT 的 GPTs、Claude 的 Projects、Gemini 的 Gems，或其他支援知識庫的 AI）。
2. 把 `knowledge/system-prompt.md` 的內容貼到「指示 / 系統指令」欄位。
3. 把 `knowledge/` 裡其他檔案上傳為「知識庫 / 參考檔案」。
4. 之後直接把貼文丟給它，它就會依照健檢清單與範例的方式優化。

> 這裡的「學習」是指把方法和規則交給 AI 當作參考資料，不是重新訓練 AI 模型。
> Muse.ai 本身是影片平台，不會讀取這些檔案；它們是給幫你寫內容的 AI 用的。

## 隱私

網頁工具完全在你的瀏覽器中執行，不會把資料上傳到任何伺服器。
儲存的提示詞只存在你瀏覽器的 localStorage。

## 貢獻

歡迎新增範例、修正規則或加入新用途，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 授權

[MIT](LICENSE)
