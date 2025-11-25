## 動作要件

### 対応プラットフォーム
- Windows 10 / 11 (Visual Studio + MSVC + vcpkg + VSCode)
- Linux (GCC / Clang + pkg-config + VSCode)
- macOS (Intel または Apple Silicon、Homebrew + VSCode)


### 必須ソフトウェア / 開発環境

#### Windows
- Visual Studio 2022/2026（C++ 開発ツール含む）
- CMake 3.15 以上
- vcpkg
- VSCode（C++拡張機能）
- PowerShell または CMD（管理者権限推奨）

#### Linux
- CMake 3.15 以上
- GCC または Clang
- pkg-config
- VSCode（C++拡張機能）

#### macOS
- Xcode コマンドラインツール
- CMake 3.15 以上
- Homebrew
- VSCode（C++拡張機能）

### 必須ライブラリ
#### 概要
- OpenGL 4.1以降(各OSで利用可能なもの)
- GLEW
- SDL2
- Assimp

### 必須ライブラリのインストール
#### Windows（vcpkg でインストール）
```
# 基本ライブラリ
vcpkg install sdl2:x64-windows
vcpkg install sdl2-ttf:x64-windows
vcpkg install glew:x64-windows
vcpkg install assimp:x64-windows

# JPEG対応のSDL_image
vcpkg install libjpeg-turbo:x64-windows
vcpkg install sdl2-image[jpeg-turbo]:x64-windows

# MP3対応のSDL2_mixer
vcpkg install mpg123:x64-windows
vcpkg install sdl2-mixer[mpg123]:x64-windows

```
- JPEG形式のテクスチャを扱うためには、SDL2_imageのインストール時にlibjpeg-turboを有効化する必要があります。
 
#### Linux（apt 例）
```
sudo apt install libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev libglew-dev libassimp-dev
```

#### macOS（Homebrew 例）
```
brew install sdl2 sdl2_image sdl2_ttf sdl2_mixer glew assimp
```

### 実行要件
- OpenGL 4.1 以上が動作する GPU ドライバ
- SDL2 対応環境

### 注意事項
- Windows では DLL がビルド後に `build/` または `build/Debug/` にコピーされます
- Linux / macOS ではライブラリパスや環境変数設定を適切に行う必要があります
- Assimp は GitHub カレントブランチから clone し `-DASSIMP_INSTALL_CMAKE_CONFIG=ON` を指定してビルド・インストールを行ってください

