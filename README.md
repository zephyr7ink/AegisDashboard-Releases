# AegisDashboard — 公開發布倉庫

本倉庫為 z7ink studio《AegisDashboard》的**公開發布倉庫**，僅上架發布資產與文件。
主開發倉庫 `zephyr7ink/AegisDashboard` 維持 **Private**；主倉開源為正式版（1.0）後之獨立決策。

## 本次發布：RC0（2027-01-01）

| 項目 | 值 |
| :-- | :-- |
| 綁定提交（main） | `d05f9d7aeaaa606916c2c336439443e0d6c02a31` |
| 交付 ZIP | `AegisDashboard-RC0-d05f9d7.zip`（22,477,536 B、73 zip entries＝62 檔＋11 目錄條目） |
| ZIP SHA-256 | `43A09D588DA5D381230F4B2AA6A4F2426BC33E4AEC8D00A4ED0FAC726746B7D2` |
| 內容 | 62 檔（原 68 檔包移出 6 枚 .pdb，如實記載於 KNOWN-LIMITATIONS.md #5） |

> 本倉庫所有證據僅對綁定位元組有效。任何封裝變更須走完整影響鏈：變更→重建→重打包→重算 zip SHA-256→更新 manifest→配套重驗。

## 資產清單

| 檔案 | 說明 |
| :-- | :-- |
| `AegisDashboard-RC0-d05f9d7.zip` | 交付包（`AegisDashboard\` 主程式＋`Aegis.CertificateHost\`  Companion 工具） |
| `SHA256SUMS.txt` | ZIP 與隨附文件 SHA-256 |
| `SBOM.json` | 軟體物料清單（v5；自包內 `AegisDashboard\SBOM.json` 抽出，雜湊 `D32AA9AC…861D1F`） |
| `THIRD_PARTY_NOTICES.md` | 第三方授權聲明（自包內抽出，雜湊 `424ACE5C…DFAF2`） |
| `INSTALL.md` | 安裝說明（前置需求、啟動方式、完整性驗證、擴充配對限制） |
| `KNOWN-LIMITATIONS.md` | 已知限制（如實記載，未弱化） |
| `RELEASE-NOTES.md` | 發布說明（測試實況與風險處置裁示） |

## 文件語言

文件以繁體中文撰寫，與主倉文件一致。