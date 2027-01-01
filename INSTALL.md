# AegisDashboard RC0 安裝說明

> 適用地圖：`AegisDashboard-RC0-d05f9d7.zip`（綁定提交 `d05f9d7`）。
> 已知限制請先讀 `KNOWN-LIMITATIONS.md`。

## 1. 前置需求

1. **Windows x64**（RC0 測試環境：Windows 11）。
2. **.NET 10 Desktop Runtime**——套件建置目標框架為 `net10.0-windows`；RC0 驗測環境為 .NET 10.0.16。
3. **Microsoft Edge WebView2 Runtime**——**系統級元件、未隨封裝**。封包內含 WebView2 managed 函式庫與 WebView2Loader 原生載入器，但 Runtime 本體必須存在於系統（RC0 驗測環境：Evergreen 159.0.4402.78）。

## 2. 完整性驗證（安裝前必做）

於 ZIP 所在目錄执行（PowerShell）：

```powershell
Get-FileHash .\AegisDashboard-RC0-d05f9d7.zip -Algorithm SHA256
```

輸出應與 `SHA256SUMS.txt` 所載 SHA-256 完全一致（64 字元十六進位，不區分大小寫）。不一致即停止安裝，並向發布倉庫反映。

## 3. 解壓與結構

解壓 ZIP 後產生兩個資料夾：

| 資料夾 | 內容 |
| :-- | :-- |
| `AegisDashboard\` | 主程式（`AegisDashboard.exe`）＋ `SBOM.json`＋`THIRD_PARTY_NOTICES.md`＋`wwwroot\`（含 vendor 前端資產） |
| `Aegis.CertificateHost\` | **Companion 工具**（憑證託管）。無參數執行時 fail-closed：輸出 `{"success":false,"error":"CUSTODIAN_OPERATION_FAILED"}` 並以 ExitCode 1 退出。需明確操作參數（如 `--isolated-root <目錄>`）才會執行對應操作，一般使用者勿随意啟動。 |

## 4. 啟動

1. 執行 `AegisDashboard\AegisDashboard.exe`。
2. 程式綁定 **127.0.0.1:5088**（僅 loopback），以瀏覽器開啟 `http://127.0.0.1:5088`。
3. 程式關閉時預設隱藏至系統匣（非直接退出）。

## 5. 瀏覽器擴充配對限制（如實載明）

依主倉 `docs/ARCHITECTURE.md` 之安全契約（第 5 節）：

- **配對協定**：短效 QR Code ＋ ECDH（X25519）＋ SAS 螢幕短碼核對；金鑰輪替以 HPKE 裝置公鑰信封封裝主導、手動重新配對保底。
- **Native Messaging IPC**：擴充套件優先透過標準輸入與輸出通訊，不使用 HTTP 工作階段。瀏覽器依主機清單限制來源，主機再核對命令列來源白名單，來源缺失或不符即拒絕。
- **擴充套件 HTTP 通道（`/api/extension/*`）**：僅 `status` 免驗工作階段權杖；其餘端點須持有效權杖，擴充套件改用 HTTP 時由使用者從桌面端複製權杖配對。非空白 `Origin` 須符合白名單。揭露明文或覆寫既有憑證均須同一行程簽發的一次性能力權杖（最長 30 秒）；簽發前須經桌面端使用者核准，核准機制未就緒即拒絕簽發。

## 6. 解除安裝

刪除解壓所得之兩個資料夾即可。程式資料（Vault 等）位於使用者 Roaming 目錄，如需一併清除請自行確認位置後處理。