# Portfolio — 張煥志 (Danny Chang)

台科大資工。先列近期的個人專案（Python，重點是效能優化與結果驗證），後面是大學期間的遊戲開發專案（Unity / C# / Python）。

## 個人專案
| 專案 | 內容 |
|---|---|
| [monte-carlo-sim](https://github.com/danny-0429/monte-carlo-sim) | NumPy 向量化蒙地卡羅模擬，20 萬條路徑約 2 秒，比純 Python 迴圈快約 24 倍 |
| [tenhou-log-analysis](https://github.com/danny-0429/tenhou-log-analysis) | 解析 1,696 場天鳳牌譜，附瀏覽器版牌譜檢討工具 |
| [retirement-sim](https://github.com/danny-0429/retirement-sim) | 退休提領蒙地卡羅模擬，附[線上試算器](https://danny-0429.github.io/retirement-sim/) |

以下是大學期間的遊戲開發專案。

## 戰棋策略 SLG（4 人團隊，負責底層框架）
- 將遊戲狀態機、戰鬥邏輯與畫面元件分離，以統一 API 讓組員各自擴充動畫、場景與角色屬性，減少平行開發的溝通成本
- 9 種角色與怪物，各有不同的血量、攻擊力、攻擊範圍與移動步數
- 商店與金幣系統、單機存檔（名稱、破關進度、角色與 BUFF）

## 直播用 Live2D 角色（個人）
- 以 Python 人臉辨識即時擷取臉部動作，串接 Unity 驅動 Live2D 模型的嘴巴、眼睛、身體角度與頭部
- 視窗去背、去標題列、置頂顯示，縮放時人物不變形

## 非對稱連線對戰（2 人）
- 線上自訂房間，單房上限 5 人，開場隨機分配 1 鬼 4 人
- 地圖目標（發電機、地牢、逃生門）與雙方道具系統

## 第一人稱迷宮（2 人）
- 隨機生成迷宮，含事件、BOSS 關與 9 種支線結局
- 搭配骨架動畫的擊退、畫面震動與傷害數字特效

## 其他
- 橫向卷軸射擊遊戲（2 人）、象棋、五子棋、抽卡模擬等小遊戲

## 技術能力
- Unity 串接 Google 試算表，同步所有玩家的名稱與分數排行榜
- 以 Xcode 編譯 Unity 專案，完成 App Store 上架全流程（開發者帳號、憑證與簽章）
- Compute Shader、Fragment Shader
- Python：神經網路、爬蟲、輸入自動化
- 參與單元測試與整合測試；使用 Git 版本控制
