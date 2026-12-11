# TWStockBot：台股 5% 變動提醒 LINE Bot

在 LINE 輸入股票代號，股價相對基準價**每漲或跌超過 5%** 就推播提醒你一次，並自動把基準價重設成目前價格。

股價來源是台灣證券交易所的即時行情 API（MIS），目前只支援上市股票。

## 使用方式（在 LINE 對話框輸入）

| 輸入 | 功能 |
|---|---|
| `2330` | 開始監控這檔股票 |
| `list` | 查看目前監控中的股票與基準價 |
| `del 2330` 或 `刪除 2330` | 停止監控 |
| `help` 或 `說明` | 顯示使用說明 |

## 運作方式

- Flask 提供 `/callback` 作為 LINE Webhook
- 背景執行緒每 10 秒檢查一次所有監控中的股價，超過門檻就用 `push_message` 推播
- 監控清單存在記憶體裡，**服務重啟後會清空**

## 環境變數

| 變數 | 說明 |
|---|---|
| `LINE_CHANNEL_ACCESS_TOKEN` | LINE Messaging API 的 Channel access token |
| `LINE_CHANNEL_SECRET` | LINE Messaging API 的 Channel secret |
| `PORT` | 本機執行時的連接埠，預設 `5000` |

## 本機執行

```bash
pip install -r requirements.txt
export LINE_CHANNEL_ACCESS_TOKEN=你的token
export LINE_CHANNEL_SECRET=你的secret
python app.py
```

本機測試時可以用 ngrok 等工具把網址公開，再到 LINE Developers 後台把 Webhook URL 設成 `https://你的網址/callback`。

## 部署

專案附有 `Procfile`（`web: gunicorn app:app`），可直接部署到 Heroku、Render 等支援 Procfile 的平台，記得在平台上設定上面兩個 LINE 環境變數。
