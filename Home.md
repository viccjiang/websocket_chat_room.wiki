<img src="https://raw.githubusercontent.com/viccjiang/websocket_chat_room/main/public/logo.svg" width="72" alt="Pulse Chat logo">

# Pulse Chat

免註冊的即時聊天室。輸入暱稱就能加入，訊息會立刻傳給所有在線的人，伺服器不保存聊天紀錄。

**線上體驗：<https://chat.viccjiang.com>**

## 這個作品在做什麼

重點放在「多人即時通訊」要處理的問題：

- 訊息怎麼立刻傳給所有人
- 斷線後怎麼自動恢復，並讓使用者知道發生什麼事
- 怎麼避免有人洗版、冒用暱稱或傳送惡意內容

## 頁面

| 頁面 | 內容 |
|---|---|
| [[功能介紹]] | 可以做什麼、遇到提示時代表什麼 |
| [[本機執行]] | 在自己的電腦啟動專案 |
| [[系統架構]] | 訊息怎麼流動、程式怎麼分工 |
| [[Design System]] | logo、顏色、字級與元件的規則 |
| [[測試與開發流程]] | 怎麼測試、改動怎麼上線 |
| [[常見問題]] | 隱私、暱稱、連線問題 |

各版本的更新內容請看 [Releases](https://github.com/viccjiang/websocket_chat_room/releases)。

## 使用技術

Nuxt 4、Vue 3、TypeScript、WebSocket、Sass、Playwright、GitHub Actions、Cloudflare Workers
