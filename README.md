# 喵喵記帳 PWA (v25)

離線優先的雙人共用記帳 PWA，支援：
- 共同/家用、美甲工作室、個人・老公、個人・老婆 四組帳簿
- 數字鍵、語音辨識（HTTPS 環境啟用麥克風）、系統手寫與智慧找零
- 貓咪養成小屋（自訂寵物名字、摸摸名字回應、雙人協作任務、補記券、里程碑、`PetRegistryAPI` 擴充）
- Google Apps Script (`doGet` / `doPost`) 雙向 `SHARED_KEY` 同步與 `perCat_json` 合併

## 部署方式
1. 建立 GitHub Repository 並上傳本資料夾所有檔案至 `main` 分支。
2. 到 Repo **Settings → Pages → Build and deployment** 選擇 **GitHub Actions**。
3. 等待 Actions 完成後，使用輸出的 `https://<帳號>.github.io/<repo>/` 網址開啟（iPhone Safari 可「加入主畫面」；Android Chrome 可「安裝應用程式」）。
