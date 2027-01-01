# AegisDashboard RC0 已知限制（如實記載）

> 本文件依船長裁示（2027-01-01）誠實記載 RC0 之已知限制與風險處置，未弱化、未隱瞞。
> 綁定：提交 `d05f9d7` ＋ 交付 ZIP（SHA-256 見 `SHA256SUMS.txt`）。

## 1. 未知模型路由（S3，UAT 煙霧測試發現）

- **實測事實**：已知未整合模型（如 `gpt-4o`）明確回 HTTP 400 拒絕；但**任意未知模型字串會落入預設供應商路徑；若該供應商已存 Key，可能被轉發**（RC0 驗測時僅因 Vault 無對應 Key 而中斷，回 HTTP 500 `key_not_found`）。
- **處置**：RC0 **不改程式**，以本文件如實記載（裁示選項 B「限制」）；修正列為 1.0 fast-follow 獨立工作項。

## 2. Test17 環境性失敗（全量回歸唯一失敗項）

- **實測事實**：FULL 511 total／510 pass／1 fail。唯一失敗 Test17 屬**既有環境性暫判**——測試埠公式 `53000 + Random(1000)` 落入宿主 OS excluded-port 範圍之機率實測約 71.8%；獨立埠探針證明空閒埠 bind 路徑正常。非確定性失敗、非程式缺陷；凍結測試未受任何修改。
- **措辭紀律**：不報告「等效 511/511」；確證標準未滿足，僅「暫判」。
- **處置**：根除方向（測試改用 port 0 動態指派）為獨立工作項，**延後**，非本次發布阻塞項。

## 3. CertHost 子包缺 SBOM／第三方聲明

- **實測事實**：`THIRD_PARTY_NOTICES.md` 之 Notice Scope 文字已宣稱涵蓋 `Aegis.CertificateHost` 散佈，惟 CertHost 子包**未實際隨附** `SBOM.json`／`THIRD_PARTY_NOTICES.md`（二者僅見於 `AegisDashboard\` 主程式子包）。
- **處置**：**延後**至 RC0 後處理（裁示選項 c），以本文件誠實記載；本次發布未補附、未修文（補附／修文皆屬封包或 repo 變更，須走完整影響鏈）。

## 4. 未簽章 PE（風險接受＋文件化）

- **實測事實**：封裝內 30 枚 PE 中 **10 枚 NotSigned**——8 枚第一方 Aegis 二進位（CertHost.dll／.exe、Core.dll×2、Platforms.Windows.dll×2、Dashboard.dll／.exe）＋2 枚 `QRCoder.dll`（上游即未簽章）；其餘 20 枚 Valid 全為 Microsoft／Google 供應商函式庫。
- **可能後果**：SmartScreen／防毒軟體提示、企業部署政策攔截。
- **處置**：RC0 裁示**風險接受＋文件化**；程式碼簽章（會改變 PE 位元組、觸發完整影響鏈）為獨立工作項。

## 5. .pdb 已移出交付包

- **背景**：原候選封包（`FD812969…683D9`，22,670,892 B，68 檔）含 6 枚 .pdb；抽樣實測其 Source Link 中繼資料暴露建置機本地路徑與指向 Private 倉庫之 raw 映射 URL。
- **處置**：船長裁示**移出**——RC0 交付包為 62 檔之重打包版本，重新計算 zip SHA-256 並配套重驗；原封包保留為歷史證據、不上架。本限制條目同時說明新舊包差异來源。

## 6. 其他維持中事項

- **RA01／TC06 凍結**：維持，未解除。
- **G1 三檔（Durable Ledger）排除**：維持，未納入交付。
- **Gap 3 C2 延後**：未實作。
- **未簽章例外路徑觀察項**（LEG4 補註①：建構與 Register 位於 try 外，拋錯時 finally 不清理 host）：觀察項，未見實際影響，延後處置。