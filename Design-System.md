Pulse Chat 的介面規則。顏色、字級、間距與圓角都定義在 [`_tokens.scss`](https://github.com/viccjiang/websocket_chat_room/blob/main/app/assets/styles/_tokens.scss)，元件只使用變數，不直接寫數值。

## 參考來源

不自己發明規則，優先採用使用者已經熟悉的做法：

| 參考 | 用在哪裡 |
|---|---|
| [Mattermost](https://github.com/mattermost/mattermost)（開源團隊聊天） | 版面、訊息列、側邊欄與表情標籤的尺寸 |
| [Slack](https://slack.com/help/articles/202931348-Use-emoji-and-reactions) | 滑過訊息加上表情，自己按過的表情以顏色標示 |
| [Microsoft Fluent 2](https://fluent2.microsoft.design/layout) | 4px 間距級距、手機的主要按鈕至少 44px |

## Logo

<img src="https://raw.githubusercontent.com/viccjiang/websocket_chat_room/main/public/logo.svg" width="72" alt="Pulse Chat logo">

對話框加上脈搏波形，代表即時傳遞的訊息。放在深色底上時加白色圓角底，不要變形或改色。

## 顏色

| 用途 | 變數 | 色碼 |
|---|---|---|
| 品牌、主要按鈕 | `--brand` | `#5b5bf5` |
| 標題、名稱 | `--text-strong` | `#1f2228` |
| 內文 | `--text-primary` | `#3f4350` |
| 時間、說明 | `--text-secondary` | `#646873` |
| 側邊欄底色 | `--sidebar-bg` | `#1f1d47` |
| 在線 | `--online` | `#3db887` |
| 錯誤文字 | `--danger-text` | `#a8323a` |

文字與底色的對比都在 4.5 以上。狀態不只用顏色表示，旁邊一定有文字。

## 字級、間距與圓角

- **字級：** 11、12、14、16、22px，內文 14px
- **間距：** 2、4、8、12、16、24、40px
- **圓角：** 按鈕 4px、輸入框 8px、卡片 12px

## 元件

- **訊息：** 所有人都靠左。同一個人五分鐘內連續發言會合併，只顯示一次頭像與名稱
- **表情選單：** 滑鼠滑過、手機點一下，或用鍵盤打開
- **主要按鈕：** 品牌色底，一個畫面只放一個，例如「送出」
- **次要按鈕：** 平常沒有底色，滑過才出現，例如「離開」
- **提示：** 黃色是暫時狀況，紅色是需要使用者處理；內容要說明發生什麼事、該怎麼做

## 版面

- 寬度 768px 以下改為手機版：側邊欄變成從「成員」打開的面板，主要按鈕加大到 44px，表情標籤為 32px
- 輸入框文字在手機為 16px，避免 iPhone 自動放大畫面
