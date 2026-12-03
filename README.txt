ChatGPT AI 全方位美術創作工作室 v19.2
AI 一鍵圖片分析與智慧再創作版

【不用 API 的操作】
解壓 ZIP，直接開啟 index.html；GitHub Pages 也可以使用 index.html。
在專業／更多創作工具／看懂一張圖片，先加入原圖，選本機快速分析，
按「一鍵圖片分析」。可取得實際色彩、明暗、像素尺寸、比例及四組繪圖指令。
本機模式不能辨識人物、畫風、場景等語意，此類項目標為未辨識。
複製指定指令，開啟 Gemini 或 ChatGPT 並重新上傳原圖、貼上送出。

【真正的一鍵 Gemini 深度分析】
1. 電腦需要 Python 3.9 以上（不需額外套件）。
2. 取得自己的 Gemini API Key：https://aistudio.google.com/apikey
3. 解壓整個 ZIP。Windows：可雙擊「啟動深度分析.bat」，或在解壓資料夾開啟命令提示字元，執行
   py -3 server.py
   macOS/Linux：python3 server.py
4. 在終端機輸入自己的 API Key（輸入不顯示，不儲存於 HTML）。
   服務只監聽 127.0.0.1:8765，會嘗試自動開啟瀏覽器。
5. 進入 http://127.0.0.1:8765 ，到「看懂一張圖片」。
   選 Gemini 深度圖片分析，勾選同意傳送，按分析。
   20 項分析結果及四組指令將顯示在原頁面，不需操作 JSON。
6. Ctrl+C 停止服務。分析請求可能產生費用，取決於帳號、模型與 API 配額。
   如需改模型，在執行前設定環境變數 GEMINI_MODEL；預設 gemini-4-hydrogen。
   API Key 也可透過 GEMINI_API_KEY 環境變數提供。
   圖片經縮小後由本機伺服器傳送給 Gemini；程式不保存金鑰或圖片上傳紀錄。
   此服務只供個人電腦本機使用，不可直接改成公開服務而無登入、額度等保護。
   GitHub Pages 是純靜態頁面，只能使用本機分析與原有免 API 功能；不會自動啟用此 Python 後端。
   若未來需手機或公共網頁的一鍵深度分析，須另設安全、有登入的 HTTPS 後端。
