# MuseScore 3.X (Latest) ビルドガイド

MuseScore 3.X系の最新ブランチ（`3.x`）をWindows環境（MSVC）でビルドするための手順書です。

---

## 1. 対象ブランチ

MuseScore 3.X系の最新開発・保守ブランチは `3.x`（`origin/3.x`）です。

```powershell
git checkout 3.x
# または
git checkout -b 3.x origin/3.x
```

---

## 2. 必要要件・前提ツール

| ツール / ライブラリ | 推奨バージョン / 備考 |
|---|---|
| **OS** | Windows 10 / 11 (x64) |
| **C++ コンパイラ** | Visual Studio 2017 / 2019 / 2022 / 2026 (MSVC / C++デスクトップ開発ワークロード) |
| **CMake** | 3.5 以上 (CMake 4.x にも対応済み) |
| **7-Zip** | `7z.exe` (winget: `7zip.7zip`) |
| **Qt** | Qt 5.9.9 MSVC 64-bit (`qt599_msvc2017_64.7z`) |
| **依存ライブラリ** | MuseScore 3.x 依存パッケージ (`dependencies.7z`, `musescore_dependencies_win32.7z`) |

---

## 3. 初回環境セットアップ手順 (PowerShell)

以下のPowerShellコマンドを実行して、Qtバイナリおよび依存ライブラリをダウンロード・展開します。

```powershell
# 1. 7-Zipのインストール (未導入の場合)
winget install --id 7zip.7zip -e --silent --accept-package-agreements --accept-source-agreements

# 2. 一時ディレクトリと配置先ディレクトリの作成
New-Item -ItemType Directory -Path "C:\TEMP\musescore", "C:\Qt\5.9.9", "C:\musescore_dependencies" -Force

# 3. Qt 5.9.9 および依存アーカイブのダウンロード
$ProgressPreference = 'SilentlyContinue'
Invoke-WebRequest -Uri "https://s3.amazonaws.com/utils.musescore.org/qt599_msvc2017_64.7z" -OutFile "C:\TEMP\musescore\qt599_msvc2017_64.7z"
Invoke-WebRequest -Uri "https://s3.amazonaws.com/utils.musescore.org/dependencies.7z" -OutFile "C:\TEMP\musescore\dependencies.7z"
Invoke-WebRequest -Uri "https://s3.amazonaws.com/utils.musescore.org/musescore_dependencies_win32.7z" -OutFile "C:\TEMP\musescore\musescore_dependencies_win32.7z"

# 4. アーカイブの展開
& "C:\Program Files\7-Zip\7z.exe" x -y "C:\TEMP\musescore\qt599_msvc2017_64.7z" "-oC:\Qt\5.9.9"
& "C:\Program Files\7-Zip\7z.exe" x -y "C:\TEMP\musescore\dependencies.7z" "-oC:\musescore_dependencies"
& "C:\Program Files\7-Zip\7z.exe" x -y "C:\TEMP\musescore\musescore_dependencies_win32.7z" "-oC:\TEMP\musescore\musescore_dependencies_win32"

# 5. リポジトリルートへの dependencies および Jack ヘッダーの配置
Copy-Item -Path "C:\musescore_dependencies\dependencies" -Destination ".\dependencies" -Recurse -Force
Copy-Item -Path "C:\TEMP\musescore\musescore_dependencies_win32\dependencies\Jack" -Destination ".\dependencies\Jack" -Recurse -Force
```

---

## 4. ビルド手順

リポジトリルート（`msvc_build.bat` があるディレクトリ）でビルドを実行します。

### 4.1. バッチファイルによるビルド (`msvc_build.bat`)

`msvc_build.bat` はインストール済みの Visual Studio (2017 / 2019 / 2022 / 2026) および Qt / dependencies を自動検出します。

```cmd
:: 最適化+デバッグ情報付き 64bit ビルド (推奨)
msvc_build.bat relwithdebinfo

:: インストールパッケージの生成 (msvc.install_x64 に全DLL同梱のスタンドアロン配置)
msvc_build.bat installrelwithdebinfo

:: クリーン
msvc_build.bat clean
```

他のビルドタイプ:
- `msvc_build.bat release` : リリースビルド
- `msvc_build.bat debug` : デバッグビルド
- `msvc_build.bat install` : リリース版のインストール配置

---

### 4.2. CMake による直接ビルド手順

PowerShell から直接 CMake を使ってビルドする場合の手順です。

```powershell
# Qt の bin ディレクトリを PATH に設定
$env:PATH = "C:\Qt\5.9.9\msvc2017_64\bin;" + $env:PATH

# ビルドディレクトリ作成と CMake 構成
New-Item -ItemType Directory -Path "msvc.build_x64" -Force
cd msvc.build_x64

cmake -G "Visual Studio 18 2026" -A "x64" `
  -DCMAKE_INSTALL_PREFIX="../msvc.install_x64" `
  -DCMAKE_BUILD_TYPE=RelWithDebInfo `
  -DMUSESCORE_BUILD_CONFIG=dev `
  -DBUILD_FOR_WINSTORE=OFF `
  -DBUILD_64=ON `
  -DCMAKE_PREFIX_PATH="C:/Qt/5.9.9/msvc2017_64" ..

# ビルド実行 (並列ビルド)
cmake --build . --config RelWithDebInfo --target mscore -- /m

# インストールターゲット実行 (全リソース・DLLの配置)
cmake --build . --config RelWithDebInfo --target install
```

> **Note**: お使いの Visual Studio のバージョンに応じて `-G "Visual Studio 17 2022"` や `-G "Visual Studio 16 2019"` を指定してください。

---

## 5. 成果物の確認・実行

### スタンドアロン実行ファイル (推奨)
インストールターゲット実行後、必要な Qt DLL や依存ライブラリがすべて `msvc.install_x64\bin` に同梱されます。環境変数の設定なしで直接起動可能です。

```powershell
.\msvc.install_x64\bin\MuseScore3.exe
```

バージョン確認:
```powershell
.\msvc.install_x64\bin\MuseScore3.exe -v
# 出力例: MuseScore3Development 3.6.2-Development
```

### ビルドディレクトリ内の実行ファイル
`msvc.build_x64\main\RelWithDebInfo\MuseScore3.exe` を直接実行する場合は、Qt および依存 DLL を PATH に追加する必要があります。

```powershell
$env:PATH = "C:\Qt\5.9.9\msvc2017_64\bin;d:\files\repo\MuseScore\dependencies\libx64;" + $env:PATH
.\msvc.build_x64\main\RelWithDebInfo\MuseScore3.exe
```

---

## 6. 主要な修正点（3.Xブランチの現代的ビルド環境への対応）

1. **[CMakeLists.txt](file:///d:/files/repo/MuseScore/CMakeLists.txt)**:
   - CMake 4.x 以降の互換性のため `cmake_minimum_required(VERSION 3.5.0)` を `project()` 前に宣言。
   - `dependencies/Jack` に配置された Jack ヘッダーおよびライブラリを優先して検出するように設定。
2. **[msvc_build.bat](file:///d:/files/repo/MuseScore/msvc_build.bat)**:
   - Visual Studio 2022 (v17) および Visual Studio 2026 / Preview (v18) のジェネレーター自動検出に対応。
   - `qmake` や `dependencies` ディレクトリの自動検出・自動コピー処理を追加。
