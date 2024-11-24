此頁面將詳細說明如何匯出自己的 cookies.txt ，並透過`/config musicdl upload_cookie`上傳至機器人。
> [!NOTE]
> 以下的教學以 YouTube 作為示範。你也能在進行匯出前，登入其他網站後再行匯出。

> [!IMPORTANT]
> 匯出 cookies 並提供第三方使用，通常是違反服務規範的行為，甚至有**被鎖帳的風險**，請自行承擔。**本機器人不為任何的意外負責。**

# 開始教學
1. 在 Chrome Web Store 中查詢`Get cookies.txt LOCALLY`並安裝；或是透過下方的連結直接進入頁面。
> [!TIP]
> - Google Chrome：https://chromewebstore.google.com/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc
> - Firefox：https://addons.mozilla.org/en-US/firefox/addon/get-cookies-txt-locally/

2. 進入「擴充功能」 (`chrome://extensions/`) 頁面，並點擊「Get cookies.txt LOCALLY」的「詳細資料」按鈕。\
![「Get cookies.txt LOCALLY」的「詳細資料」按鈕](https://github.com/user-attachments/assets/49c81c91-ecb0-4d99-addd-f391a5d9fd68)

3. 開啟「允許在無痕模式中執行」。\
![「允許在無痕模式中執行」的開關位置](https://github.com/user-attachments/assets/fdd27201-76d0-440a-a419-657e6719464b)

3. 打開 Google Chrome (或 Firefox) 的「無痕模式」 (或類似的功能)。\
![無痕模式的選單位置](https://github.com/user-attachments/assets/c7083769-8923-42f4-afd8-07d367b9f21c)

4. 進入 [YouTube](https://youtube.com/) ，並登入你的帳號。

5. 登入完成後，**開啟一個新分頁，再將 YouTube 分頁關閉**。

6. 點擊網址列旁的「Get cookies.txt LOCALLY」圖示，並點擊「Export All Cookies」按鈕，取得你的 cookies.txt 。\
![「Export All Cookies」按鈕](https://github.com/user-attachments/assets/32f09508-d219-43da-8c12-279cdcdd3462)
> [!NOTE]
> 執行此步驟前，你也可以繼續登入其他網頁；大部分網頁會將登入帳號的資訊存在 cookies 中。如果機器人支援該網站，進行`/musicdl`指令時就能下載你帳號內的內容。

> [!WARNING]
> 匯出的 cookies.txt 包含機密資料，任何持有者都能透過此檔案存取你的帳號。**請不要將你的 cookies.txt 外流！**

7. 關閉無痕視窗，開啟 Discord ，在指令區使用`/config musicdl upload_cookie`指令，並在`cookie檔案`選項中上傳 cookies.txt 。\
![/config musicdl upload_cookie 指令的示例](https://github.com/user-attachments/assets/da174ee2-4d0a-4ec1-a8de-80fa24475b35)
