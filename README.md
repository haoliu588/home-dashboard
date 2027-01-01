# 家庭資訊看板（Galaxy S20+ 直立版）

## 目前功能
- 大字時鐘、繁體中文日期
- 板橋天氣（Open-Meteo，約每 15 分鐘更新）
- 0050、00878、台灣加權指數行情入口
- 家庭行事曆預留區（未嵌入私人行程，避免公開隱私）

## GitHub Pages 部署
1. Repository → Settings → Pages
2. Build and deployment 選 Deploy from a branch
3. Branch 選 main，資料夾選 /(root)，按 Save
4. 等待 GitHub Pages 顯示網站網址，通常是 https://haoliu588.github.io/home-dashboard/

## S20+ 設定
- 安裝 Fully Kiosk Browser，開啟上述網站網址
- 啟用全螢幕、開機自動啟動、網路恢復後重新載入
- 夜間排程關閉螢幕或使用低亮度；避免 AMOLED 長時間顯示固定畫面
- 長期供電時確認手機不發熱、電池無膨脹，並啟用裝置支援的電池保護

## 私人 Google 日曆
不要把私人日曆設成公開。若要嵌入，請使用 Google 日曆「整合日曆」產生的嵌入網址，並確認分享範圍只包含必要家人。之後可再把 iframe 加入 index.html。
