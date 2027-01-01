# AegisDashboard

z7ink studio 的 Windows 桌面應用程式——本機優先（Local-First）的個人安全與 AI 防護中樞。
本倉庫為其**公開發布倉庫**，僅上架發布資產與文件；主開發倉庫 `zephyr7ink/AegisDashboard` 維持 **Private**。

## 這是什麼

**AegisDashboard** 是一套本機優先的 Windows 桌面程式。依主倉架構規格之產品定位：買斷授權、本機優先、端對端加密、使用者自備雲端儲存空間（BYOC）——資料主權在使用者，廠商零託管。

**本次發布（RC0，2027-01-01，prerelease）內容**：

| 項目 | 值 |
| :-- | :-- |
| 綁定提交（main） | `d05f9d7aeaaa606916c2c336439443e0d6c02a31` |
| 交付 ZIP | `AegisDashboard-RC0-d05f9d7.zip`（22,477,536 B、73 zip entries＝62 檔＋11 目錄條目） |
| ZIP SHA-256 | `43A09D588DA5D381230F4B2AA6A4F2426BC33E4AEC8D00A4ED0FAC726746B7D2` |
| 包件內容 | 62 檔：`AegisDashboard\` 主程式＋`Aegis.CertificateHost\` 憑證託管 Companion 工具 |

RC0 為**候選發布**、非正式 1.0 版；已知限制如實記載於 `KNOWN-LIMITATIONS.md`，未弱化、未隱瞞。

## 為什麼可信

- **綁定與完整性**：所有產物綁定提交 `d05f9d7` 與交付 ZIP 之 SHA-256（見上表與 `SHA256SUMS.txt`）；安裝前請先驗證雜湊，不一致即停止安裝。
- **測試實況如實計數**：FULL 全量回歸 **511 total／510 pass／1 fail**——唯一失敗（Test17）為既有環境性暫判（測試埠區間與宿主 OS 排除埠範圍碰撞），非程式缺陷；不報告「全綠」。SuiteI 23/23、RestoreGuard 8/8、DesktopBoundary 8/8、CJS 26/26；Release 建置 5 專案、0 錯誤。
- **誠實揭露**：`KNOWN-LIMITATIONS.md` 逐項記載已知限制（未知模型路由、Test17 環境性失敗、CertHost 子包缺 SBOM、未簽章 PE 等）；`RELEASE-NOTES.md` 記載風險處置裁示與紅線覆核。
- **供應鏈透明**：隨附 `SBOM.json`（軟體物料清單）與 `THIRD_PARTY_NOTICES.md`（第三方授權聲明）；vendor 前端資產雜湊經三方對帳一致。
- **證據效力範圍**：本倉庫所有證據僅對綁定位元組有效。任何封裝變更須走完整影響鏈：變更→重建→重打包→重算 zip SHA-256→更新 manifest→配套重驗。

## 怎麼安裝

1. **下載**：Releases → `RC0`（prerelease）→ `AegisDashboard-RC0-d05f9d7.zip`。
2. **前置需求**：Windows x64（RC0 測試環境：Windows 11）；.NET 10 Desktop Runtime；Microsoft Edge WebView2 Runtime（系統級元件、未隨封裝）。
3. **完整性驗證**（安裝前必做，PowerShell）：

   ```powershell
   Get-FileHash .\AegisDashboard-RC0-d05f9d7.zip -Algorithm SHA256
   ```

   輸出應與 `SHA256SUMS.txt` 完全一致；不一致即停止安裝。
4. **解壓與啟動**：執行 `AegisDashboard\AegisDashboard.exe`，瀏覽器開啟 `http://127.0.0.1:5088`（僅綁定 loopback）。`Aegis.CertificateHost\` 為 Companion 工具，無參數執行時 fail-closed，一般使用者勿隨機啟動。
5. **解除安裝**：刪除解壓所得兩個資料夾即可（Vault 等程式資料位於使用者 Roaming 目錄，如需清除請自行確認位置）。

細節見 `INSTALL.md`；安裝前請先讀 `KNOWN-LIMITATIONS.md`。

## 資產清單

| 檔案 | 說明 |
| :-- | :-- |
| `AegisDashboard-RC0-d05f9d7.zip` | 交付包（Release RC0 資產；`AegisDashboard\` 主程式＋`Aegis.CertificateHost\` Companion 工具） |
| `SHA256SUMS.txt` | ZIP 與隨附文件 SHA-256 |
| `SBOM.json` | 軟體物料清單（v5；自包內 `AegisDashboard\SBOM.json` 抽出，雜湊 `D32AA9AC…861D1F`） |
| `THIRD_PARTY_NOTICES.md` | 第三方授權聲明（自包內抽出，雜湊 `424ACE5C…DFAF2`） |
| `INSTALL.md` | 安裝說明（前置需求、啟動方式、完整性驗證、擴充配對限制） |
| `KNOWN-LIMITATIONS.md` | 已知限制（如實記載，未弱化） |
| `RELEASE-NOTES.md` | 發布說明（測試實況與風險處置裁示） |

## 文件語言

文件以繁體中文撰寫，與主倉文件一致。