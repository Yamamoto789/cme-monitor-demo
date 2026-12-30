# CME Monitor · 舊網址轉址

本倉庫保留主圖及回放的舊書籤。新版已改由[主倉庫的 GitHub Actions](https://github.com/Yamamoto789/cme-monitor/actions/workflows/pages.yml)在每次推送到 `main` 後自動建置、測試與發布。請直接在主倉庫更新程式碼，不需要手動複製 HTML。

[完整原始碼](https://github.com/Yamamoto789/cme-monitor) · [MIT 授權](LICENSE) · [建置指南](https://github.com/Yamamoto789/cme-monitor#快速建置)

[開啟訂單流 Demo](https://yamamoto789.github.io/cme-monitor/) · [試用 ES／NQ 逐單回放](https://yamamoto789.github.io/cme-monitor/pulse/)

主圖使用 Binance USDⓈ-M 永續合約的公開行情，預設顯示 BTCUSDT 最近 30 個完整 UTC 日和當日成交。縮小看 K 線，放大查看 Footprint。公開深度按價位彙總（MBP），無法直接追蹤每張委託的排隊順位。

ES／NQ 回放使用合成的逐筆委託（MBO）範例。按「單步」即可觀察個別委託和價位總量如何變化。這個範例不提供 CME 即時行情。

## 本機版的兩種 CME 行情接入方式

本機版保留 ATAS X 橋接與 Rithmic R | Protocol API 直連。兩者共用 Rust 閘道和監控介面，啟動時選擇其中一種，斷線後不會自動切換來源。

| 接入方式 | 如何啟動 | 驗證進度 |
| --- | --- | --- |
| ATAS X 橋接 | 在已連線且有 MBO 權限的圖表掛載「CME Monitor - MBO 2」，再執行 `開啟 ATAS X 行情.command`。合約須與圖表一致，無須再次登入。 | 已用 NQ 即時行情驗證毫秒版。微秒版已備妥，尚待實測。 |
| Rithmic API 直連 | 執行 `開啟 Rithmic 行情.command`，按 Enter 使用 Rithmic Test 開發帳號。可獨立執行，無須開啟 ATAS X。 | Rust 版已通過離線與本機回環測試。先前連上 Test 的是 Python 版。Paper Trading 即時 MBO 直連尚待核准與驗證。 |

橋接可以讀取 ATAS 的冰山、掃單與停損連鎖分類。API 直連不包含這些 ATAS 標註。即使 ATAS X 已能顯示 MBO，自製程式仍需完成 Rithmic Conformance 審查，確認應用程式和行情權限後，才能使用 Paper Trading 直連。

核心演算法、ATAS X 指標、啟動捷徑和 Rust 閘道均可在[主倉庫](https://github.com/Yamamoto789/cme-monitor)取得，專案自有程式碼採用 MIT 授權。第三方行情與 SDK 另依供應商條款使用。兩種本機接入方式都只讀取行情，不下單，也不會將私人行情轉發到公開頁面。
