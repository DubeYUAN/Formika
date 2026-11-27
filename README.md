# みかの誕生日 (Mika's Birthday Postcards)

一頁式互動生日明信片網站，支援點擊 3D 翻轉卡片檢視正面照片與背面手寫插畫／祝福，解壓縮後即可直接上傳至 GitHub Pages 部署。

## 專案檔案清單

```text
mika-birthday-card/
├── index.html     # 網站主程式（含樣式與 3D 翻轉互動）
├── README.md      # 部署說明文件
├── 1.jpg          # 第 1 張正面
├── 1back.jpg      # 第 1 張背面
├── 2.jpg          # 第 2 張正面（已自動順時針轉正 90 度）
├── 2back.jpg      # 第 2 張背面
├── 3.jpg          # 第 3 張正面
└── 3back.jpg      # 第 3 張背面
```

## GitHub Pages 上線步驟

1. 解壓縮此 ZIP 檔，將資料夾內的全部檔案上傳至 GitHub Repository 根目錄（例如 `mika-birthday`）。
2. 前往 Repository 的 **Settings** > 左側 **Pages**。
3. 在 **Source** 選擇 **Deploy from a branch**，Branch 選擇 `main`、資料夾選擇 `/ (root)`，點擊 **Save**。
4. 等待約 1 分鐘即可透過 `https://dubeyuan.github.io/mika-birthday/` 瀏覽網站。
