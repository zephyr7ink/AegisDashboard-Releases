# THIRD-PARTY SOFTWARE NOTICES AND INFORMATION

> **Notice Scope**: This document contains the copyright notices, license terms, and attribution disclosures for third-party open-source and proprietary components included in or referenced by the **AegisDashboard** and **Aegis.CertificateHost** binary distributions (`publish/`) and source repository (`src/`).
>
> **Scope limitation**: These notices describe the reviewed dependencies. Redistribution terms, trademark clearance, artwork and external services remain subject to independent review before release.
>
> **Calibration note (2027-01-01)**: All SHA-256 values below were re-measured against the actual repository files and `dotnet publish -c Release` outputs (SDK 10.0.403). For two vendor files (Font Awesome `all.min.css`, Tailwind `tailwind.min.js`) an earlier supply-chain pass recorded CRLF-form measurement artifacts (`5a4d854d...` / `f095de8d...`) that do not match the shipped bytes: the shipped files are LF-normalized per `src/AegisDashboard/.gitattributes` (`text eol=lf`, 0 CRLF in both files) and hash to the originally recorded values (`1edb1725...` / `176e8946...`). Those shipped-byte values are restored here and in SBOM v5, with both EOL forms documented; see `DEPENDENCY_AND_LICENSE_AUDIT_REPORT.md` §4.3 and `SBOM.json` for the full measured inventory.

---

## 1. Bundled .NET & Native Runtime Components (`publish/`)

### 1.1 Microsoft.Web.WebView2 (`1.0.4258.31`)
- **Files in Distribution** (SHA-256 measured 2027-01-01 against the AegisDashboard publish output; the repository file and the publish copy are byte-identical):
  - `Microsoft.Web.WebView2.Core.dll` (`d60e6e94245078cb56e44ebd5f360dc04bf18e460136be93bfc4cfca43b98505`)
  - `Microsoft.Web.WebView2.Core.xml` (`8684cd74000c77533e563785208308ada63808da85825206856cab11a9eeffce`)
  - `Microsoft.Web.WebView2.Wpf.dll` (`4cbabd120344cc47f313f168fb86022d8f7423e09adff43da643e0e88570fa0c`)
  - `Microsoft.Web.WebView2.Wpf.xml` (`0eff898556c2010ad07f29d9ada70fb1e14255c6ae574df8be4396de0f397c3a`)
  - `Microsoft.Web.WebView2.WinForms.dll` (`84b5772260dbdfe95591197edc9315dcd2cc86ad610e4b14ddd5e4291e31a381`)
  - `Microsoft.Web.WebView2.WinForms.xml` (`6a8ec199373824fdebceda7b3d780d0b31c82edceae04d92391027c971dea6c2`)
  - `runtimes/win-x64/native/WebView2Loader.dll` (`3426dcc55fdfb8b5e7ac623cf33b4ccf283fbf68a0c5a65bddfdb4d749a8abee`)
  - `runtimes/win-x86/native/WebView2Loader.dll` (`87c61e2cae380112c60853e28178b8ea9a0d63739fc03cead680d4ad3fde6b7d`)
  - `runtimes/win-arm64/native/WebView2Loader.dll` (`4f48cb32d34298c86cca2108057eea0d900b5e422575e926e8086318a0b9cbf0`)
- **Package source folders**: shipped `Core.dll` comes from `lib/net462` (byte-identical to `lib_manual/netcoreapp3.0`); shipped `Wpf.dll` from `lib_manual/net5.0-windows10.0.17763.0`; shipped `WinForms.dll` from `lib_manual/netcoreapp3.0`; shipped XML docs match the `lib/net462` copies.
- **Distribution scope**: shipped in the AegisDashboard delivery only; Aegis.CertificateHost does not reference this package.
- **Project URL**: https://aka.ms/webview
- **Copyright**: Copyright (C) Microsoft Corporation. All rights reserved.
- **License Terms** (`LICENSE.txt` from NuGet package `Microsoft.Web.WebView2@1.0.4258.31`):
```text
Copyright (C) Microsoft Corporation. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * The name of Microsoft Corporation, or the names of its contributors 
may not be used to endorse or promote products derived from this
software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

### 1.2 Microsoft.ML.Tokenizers & Tokenizer Data Packages (`2.0.1`)
- **Packages & Files in Distribution** (SHA-256 measured 2027-01-01; identical in both deliveries):
  - `Microsoft.ML.Tokenizers` (`2.0.1`) — `Microsoft.ML.Tokenizers.dll` (`3130d6ab12517ce8b0bae3c59cc6edc8145b1bcc64221c06ad7d603a802ee5b5`, from `lib/net8.0`)
  - `Microsoft.ML.Tokenizers.Data.Cl100kBase` (`2.0.1`) — `Microsoft.ML.Tokenizers.Data.Cl100kBase.dll` (`3f0f8da45a21563bdc8874a1dbd548c623c211fb8b10dd6e001b62ab5fa2fd69`, from `lib/net8.0`)
  - `Microsoft.ML.Tokenizers.Data.O200kBase` (`2.0.1`) — `Microsoft.ML.Tokenizers.Data.O200kBase.dll` (`82fd8c524b775032de706c3283202bc8ba7219f4ee9d441d53725660404a3933`, from `lib/net8.0`)
- **Repository**: https://github.com/dotnet/machinelearning
- **Copyright**: Copyright (c) Microsoft Corporation. All rights reserved.
- **License**: MIT License

---

### 1.3 Windows framework dependency — System.Security.Cryptography.ProtectedData
- **Packages**:
  - System.Security.Cryptography.ProtectedData 10.0.12 is referenced by Core and Windows projects. The desktop package uses the installed Windows Desktop shared framework.
  - System.Drawing.Common and Microsoft.Win32.SystemEvents 6.0.0 are present in the resolved dependency graph but are not separate NuGet runtime assets in the AegisDashboard net10.0-windows desktop build: their DLLs are pruned there because the Windows Desktop shared framework provides them; Aegis.CertificateHost (no WindowsDesktop framework reference) ships them as package assets — see Delivery scope below.
  - Shared framework servicing versions depend on the target host.
- **Project URL**: https://dot.net/
- **Copyright**: Copyright (c) Microsoft Corporation. All rights reserved.
- **License**: MIT License
- **Delivery scope (measured 2027-01-01, per `packages.lock.json` and publish outputs)**:
  - All three packages are present in the resolved `net10.0` dependency graph (see the lock files of `Aegis.Core`, `Aegis.Platforms.Windows`, `Aegis.CertificateHost` and `Aegis.Tests`).
  - **AegisDashboard** (which carries `<FrameworkReference>` to `Microsoft.WindowsDesktop.App`): the NuGet copies of these DLLs are **pruned** from the publish output; the Windows Desktop shared framework (10.0.16 on the measurement machine) provides `System.Security.Cryptography.ProtectedData.dll` (`de8ce91b9a4bc7559e2d631554b167796ac2f47525c2fd39689929712b8d1562`), `System.Drawing.Common.dll` (`dc3ad6e1c37ddd69b3388361295936ffd06fde8f7891ee31d5547453da0c5c94`) and `Microsoft.Win32.SystemEvents.dll` (`6827400f84fc1119eb43a53478f13074e74ff6f1b5eb4930eb8469f2fc6c1500`) instead. Shared framework servicing versions depend on the target host.
  - **Aegis.CertificateHost** (no WindowsDesktop framework reference): these DLLs **are shipped as package assets** — `System.Security.Cryptography.ProtectedData.dll` (`b61a1445b99a1486a5d9abbd45d766497f136270f5b04862defee1fc054ded14`, `lib/net10.0`), `System.Drawing.Common.dll` (`98d07e6b1e7d3641a8608a360b3dc273fe8a0f78926b6e1e5f679a7a074d491f`, `lib/net6.0`, plus `runtimes/win` `4d3001697df50cca54f32ed2dbbd1f3f415b48d5d756b1bf9500a43ae9b68da0` and `runtimes/unix` `89ea595ccb1fd1384480c1e30bd487c92af5d06d3b06f295323eff601acd9019`), `Microsoft.Win32.SystemEvents.dll` (`ca495bf6c86b7f092d624928101985a941532d149dcd8acfea170f8a53be8850`, `lib/net6.0`, plus `runtimes/win` `142cce4ed8ac9da22d69c38a6f22738abfb22090dc9313e8b58e6f91978e89af`).
  - The notices above apply to the package code in either case; the framework-provided copies on a given host carry the same Microsoft copyright and MIT license terms via the .NET runtime redistribution.

---

### 1.4 QRCoder (`1.8.1`)
- **File in Distribution**: `QRCoder.dll` (SHA-256 `c4c40d29f6f96b8b1833f298dd45d2199c12b117d08da20b5a3e62694f984e4c`, from `lib/net6.0`; identical in both deliveries)
- **Repository**: https://github.com/Shane32/QRCoder
- **Copyright**: Copyright (c) 2013-2025 Raffael Herrmann. Copyright (c) 2024-2025 Shane Krueger. All rights reserved.
- **License**: MIT License

---

### 1.5 Google.Protobuf (`3.30.2` — Transitive Dependency via `Microsoft.ML.Tokenizers`)
- **File in Distribution**: `Google.Protobuf.dll` (SHA-256 `b71be7a4e721d1b79456a0b52602a01a4414eb09bab4a04400f6f9d8a3895157`, from `lib/net5.0`; identical in both deliveries)
- **Repository**: https://github.com/protocolbuffers/protobuf
- **Copyright**: Copyright 2015, Google Inc.
- **License Terms** (`BSD-3-Clause`):
```text
Copyright 2015, Google Inc. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

    * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
    * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
    * Neither the name of Google Inc. nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

## 2. Frontend UI Bundled Vendor Components (`wwwroot/vendor/`)

### 2.1 Font Awesome Free (`6.4.0` — Bundled Locally in `wwwroot/vendor/fontawesome/`)
- **Bundled Files** (SHA-256 measured 2027-01-01; repository files and publish copies are byte-identical):
  - `wwwroot/vendor/fontawesome/css/all.min.css` (`SHA-256: 1edb1725a9ea8ca4dcf2f5508cee183218aa1685e47c1b23056717f754f58ebf`) — *re-measured 2027-01-01 (delivery reconciliation): the shipped bytes are LF-normalized (8 bare LF, 0 CRLF) per `src/AegisDashboard/.gitattributes` and hash to this value, which equals the originally recorded value. The intermediate value `5a4d854df191c15c17a5747ac238a6dced61ae3ef85a9139b680f9873252b257` recorded by SBOM v4 was a CRLF-form measurement artifact and does not match the shipped bytes; SBOM v5 restores this value.*
  - `wwwroot/vendor/fontawesome/webfonts/fa-solid-900.woff2` (`SHA-256: 7152a6933ee3d690ec2af3d09da9d701723d16aa3410a6d80f28ff8866f3b880`)
  - `wwwroot/vendor/fontawesome/webfonts/fa-regular-400.woff2` (`SHA-256: 8e7e5ea1b15f62ab14dbd41768e8fbcd21cc859a4ea5da812457ee714299fb35`)
  - `wwwroot/vendor/fontawesome/webfonts/fa-brands-400.woff2` (`SHA-256: 748332090c4b8e20f95d0ff59f0be20fa9c889359d3b36d4b886d73376054207`)
  - `wwwroot/vendor/fontawesome/webfonts/fa-v4compatibility.woff2` (`SHA-256: 694a17c3d9d6c05f8aac63c544615552a4b220e9a4de863d87341a6bcfc1bc8d`)
- **License**: Font Awesome Free License (https://fontawesome.com/license/free)
  - **Icons**: Creative Commons Attribution 4.0 International (`CC BY 4.0`, https://creativecommons.org/licenses/by/4.0/) — Attribution required when distributed or displayed.
  - **Fonts**: SIL Open Font License 1.1 (`OFL-1.1`, https://scripts.sil.org/OFL)
  - **Code**: MIT License (`https://opensource.org/licenses/MIT`)
- **Attribution**: Icons provided by Fonticons, Inc. (Font Awesome Free 6.4.0).

### 2.2 Tailwind CSS (`3.4.17` — Bundled Locally in `wwwroot/vendor/tailwindcss/`)
- **Bundled File**: `wwwroot/vendor/tailwindcss/tailwind.min.js` (`SHA-256: 176e894661aa9cdc9a5cba6c720044cbbf7b8bd80d1c9a142a7c24b1b6c50d15`) — *re-measured 2027-01-01 (delivery reconciliation): the shipped bytes are LF-normalized (83 bare LF, 0 CRLF) per `src/AegisDashboard/.gitattributes` and hash to this value, which equals the originally recorded value. The intermediate value `f095de8d799a0281a19b0e349553ecb105c4b16dd4b94a2d568ad5fbd172cd79` recorded by SBOM v4 was a CRLF-form measurement artifact and does not match the shipped bytes; SBOM v5 restores this value. Repository file and publish copy are byte-identical.*
- **Copyright**: Copyright (c) Tailwind Labs, Inc.
- **License**: MIT License

---

## 3. Standard MIT License Text (Applicable to MIT-Licensed Components Above)

```text
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
