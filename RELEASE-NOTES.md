# AegisDashboard RC0 發布說明

- **發布日期**：2027-01-01
- **綁定基線**：提交 `d05f9d7aeaaa606916c2c336439443e0d6c02a31`（main）＋ 交付 ZIP `AegisDashboard-RC0-d05f9d7.zip`（SHA-256 見 `SHA256SUMS.txt`）
- **交付包內容**：62 檔（`AegisDashboard\` 主程式＋`Aegis.CertificateHost\` Companion 工具）；原 68 檔候選包移出 6 枚 .pdb 後重打包，逐檔位元組級核對一致

## 測試實況（如實計數）

| 量測項 | 結果 |
| :-- | :-- |
| FULL 全量回歸 | **511 total／510 pass／1 fail**（唯一失敗 Test17：既有環境性暫判，見 KNOWN-LIMITATIONS.md #2） |
| SuiteI | 23/23 |
| RestoreGuard | 8/8 |
| DesktopBoundary | 8/8 |
| 新增 9 Facts | 9/9 |
| CJS | 26/26 |
| lock drift | 0/5 |
| Release 建置 | 5 專案、0 錯誤（CS0618×3 為基線警告） |

UAT VM 煙霧測試（標準帳號、未安裝、未改系統、零殘留防護全數達成）：

- S1 Dashboard 啟動：**PASS**（綁定 127.0.0.1:5088、UI 完整載入、舊 Vault 唯讀正常）
- S2 CertificateHost fail-closed：**PASS**
- S3 未知模型明確拒絕：**FAIL** → 裁示以已知限制誠實記載（KNOWN-LIMITATIONS.md #1）

## 風險處置（船長裁示，2027-01-01）

| # | 事項 | 裁示 |
| :-- | :-- | :-- |
| 1 | S3 未知模型路由 | **限制**：不改程式，已知限制誠實記載；修正列 1.0 fast-follow |
| 2 | .pdb 隨包散佈 | **移出**：重打包、新 SHA-256、配套重驗 |
| 3 | CertHost 缺 SBOM／TPN | **延後**：誠實記載，RC0 後處理 |
| 4 | 未簽章 PE／安裝文件／Test17 根除 | **照預設**：風險接受＋文件化；安裝說明另行交付（本倉庫）；Test17 根除延後為獨立工作項 |
| 5 | RC0 發布 | **核准發布**（綁定 d05f9d7＋重打包後之 ZIP SHA-256） |

## 紅線覆核

- 主倉 `zephyr7ink/AegisDashboard` 維持 Private；主倉開源為正式版後之獨立決策。
- RA01／TC06 凍結、G1 三檔排除、Gap 3 C2 延後全部維持。
- 未弱化／跳過／刪除任何測試斷言；凍結產物未受任何修改。

## 文件索引

- `INSTALL.md`——前置需求、啟動、完整性驗證、擴充配對限制
- `KNOWN-LIMITATIONS.md`——已知限制（如實記載）
- `SHA256SUMS.txt`——交付物 SHA-256