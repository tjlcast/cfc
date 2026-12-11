# Windows 本地构建 Android APK 手册

本手册根据 2026-12-12 在本机成功构建、签名校验和增量重建的记录编写。验证的仓库提交为 `e143ebd16154f3db17fbfdf8d0da71b1b50678a4`，并包含下述本机路径与 Maven Central 配置调整。

## 1. 固定版本和源码关系

| 组件 | 本次成功使用的版本 |
| --- | --- |
| JDK | **17**，本机为 Temurin `17.0.18+8` |
| Gradle | **8.2**，由仓库 `gradlew.bat` 下载和启动 |
| Android Gradle Plugin | **8.2.2**，见根目录 `build.gradle` |
| compileSdk | **34** |
| Build Tools | **35.0.1** |
| NDK | **29.0.14206865** |
| CMake | **3.22.1**，满足 app 中的 `3.16.3+` |
| OpenCV Android SDK | **4.12.0** |
| APK | `CameraFileCopy` **0.6.8**，versionCode **27**，debug，**arm64-v8a** |
| 应用声明 | minSdk 21、targetSdk 36；这次仍按仓库设置使用 compileSdk 34 |

使用仓库 wrapper，避免直接调用系统 Gradle。不要因本机已有较新的 SDK/NDK 就假定它们能满足固定版本要求。本次没有升级 AGP、Gradle 或应用的 SDK 声明。

`app/src/cpp/libcimbar` 是 **git subtree 带入的源码**，随本仓库存在；它不是旁边 `../libcimbar` 仓库的自动引用。`app/src/main/assets` 则是 **git submodule**，需要初始化。构建 APK 不需要先编译旁边的 HTML 仓库。

## 2. 当前电脑快速重建

在同一个 PowerShell 会话执行，JDK 必须设置到包含 `bin/java.exe` 的目录：

```powershell
Set-Location C:\Users\phx10\code\aimbar\cfc
$env:JAVA_HOME = 'C:\Users\phx10\tools\OpenJDK17U-jdk_x64_windows_hotspot_17.0.18_8\jdk-17.0.18+8'
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
java -version
.\gradlew.bat --version
git submodule update --init --recursive
if ($LASTEXITCODE -ne 0) { throw '资源子模块初始化失败' }
.\gradlew.bat assembleDebug --console=plain --max-workers=6
if ($LASTEXITCODE -ne 0) { throw 'APK 构建失败' }
```

如果 Gradle 下载需要本机代理，把最后一条 Gradle 命令改为：

```powershell
.\gradlew.bat assembleDebug --console=plain --max-workers=6 `
  '-Dhttps.proxyHost=127.0.0.1' '-Dhttps.proxyPort=7897' `
  '-Dhttp.proxyHost=127.0.0.1' '-Dhttp.proxyPort=7897'
if ($LASTEXITCODE -ne 0) { throw 'APK 构建失败' }
```

成功标志是 Gradle 输出 **`BUILD SUCCESSFUL`**、退出码为 0，以及下面文件由本次构建生成或确认 up-to-date：

```text
app/build/outputs/apk/debug/CameraFileCopy-debug.apk
app/build/outputs/apk/debug/output-metadata.json
```

本次首次成功构建的最终一轮用时约 6 分钟，缓存就绪后重建约 3 秒；此前首次依赖下载另花了较长时间。这不是对其他机器耗时的保证。

## 3. 新环境首次配置

以下各代码块在**仓库根目录、同一个 PowerShell 会话**顺序执行。先设置这四类路径；换电脑只需相应调整：

```powershell
$repositoryDirectory = (Get-Location).Path
$dependencyDirectory = Join-Path (Split-Path $repositoryDirectory -Parent) 'build-tools'
$jdkDirectory = 'C:\Users\phx10\tools\OpenJDK17U-jdk_x64_windows_hotspot_17.0.18_8\jdk-17.0.18+8'
$sdkDirectory = Join-Path $env:LOCALAPPDATA 'Android\Sdk'
$openCvDirectory = Join-Path $dependencyDirectory 'OpenCV-android-sdk'
New-Item -ItemType Directory -Path $dependencyDirectory -Force | Out-Null
$env:JAVA_HOME = $jdkDirectory
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
$env:ANDROID_HOME = $sdkDirectory
if (-not (Test-Path (Join-Path $jdkDirectory 'bin\javac.exe'))) { throw 'JDK 路径错误' }
java -version
```

必须是 **JDK 17**。本机原来的 `JAVA_HOME` 指向 Java 8；仅仅安装 JDK 17，不会自动让 Gradle wrapper 改用它。上述修改只作用于当前进程及其子进程。

### 3.1 安装精确的 Android SDK 包

可通过 Android Studio 的 SDK Manager 安装，开启显示包详情，选择上表中的版本。使用命令行时，本次可用的 Command-Line Tools ZIP 如下：

```powershell
$commandLineZip = Join-Path $dependencyDirectory 'commandlinetools.zip'
$commandLineDirectory = Join-Path $dependencyDirectory 'android-cli'
$sdkManager = Join-Path $commandLineDirectory 'cmdline-tools\bin\sdkmanager.bat'
if (-not (Test-Path $sdkManager)) {
    curl.exe --fail --location --retry 3 --max-time 1800 `
      --output $commandLineZip `
      https://dl.google.com/android/repository/commandlinetools-win-13114758_latest.zip
    if ($LASTEXITCODE -ne 0) { throw 'Android 命令行工具下载失败' }
    Expand-Archive -LiteralPath $commandLineZip -DestinationPath $commandLineDirectory -Force
}
& $sdkManager "--sdk_root=$sdkDirectory" --licenses
& $sdkManager "--sdk_root=$sdkDirectory" `
  'platforms;android-34' 'build-tools;35.0.1' `
  'ndk;29.0.14206865' 'cmake;3.22.1'
if ($LASTEXITCODE -ne 0) { throw 'Android SDK 包安装失败' }
& $sdkManager "--sdk_root=$sdkDirectory" --list_installed
```

按提示阅读、接受所需 SDK 许可。需要代理时，为 `sdkmanager` 添加 `--proxy=http --proxy_host=127.0.0.1 --proxy_port=7897`。代理端口按实际环境填写。SDK Manager、Gradle、curl 分别有自己的代理参数。

确认以下文件存在，再开始 Gradle 构建，避免安装和构建同时争用同一版本目录：

```powershell
$requiredFiles = @(
    'platforms\android-34\android.jar',
    'build-tools\35.0.1\aapt2.exe',
    'ndk\29.0.14206865\source.properties',
    'ndk\29.0.14206865\build\cmake\android.toolchain.cmake',
    'cmake\3.22.1\bin\cmake.exe',
    'cmake\3.22.1\bin\ninja.exe'
)
foreach ($relativePath in $requiredFiles) {
    if (-not (Test-Path (Join-Path $sdkDirectory $relativePath))) { throw "缺少 SDK 文件：$relativePath" }
}
Get-Content (Join-Path $sdkDirectory 'ndk\29.0.14206865\source.properties')
```

本次 API 34 曾从本机已有 SDK 复用；新环境直接使用 SDK Manager 安装即可，不必寻找那份旧 SDK。旧版命令行工具出现“不理解 SDK XML version 4”时，应使用上述较新的工具。

### 3.2 下载并配置 OpenCV Android SDK 4.12.0

README 中的旧 OpenCV 4.5.0 示例不是本次验证配方；本次使用 **4.12.0 的 Android SDK ZIP**：

```powershell
if (-not (Test-Path (Join-Path $openCvDirectory 'sdk\build.gradle'))) {
    $openCvZip = Join-Path $dependencyDirectory 'opencv-4.12.0-android-sdk.zip'
    curl.exe --fail --location --retry 3 --max-time 3600 `
      --output $openCvZip `
      https://github.com/opencv/opencv/releases/download/4.12.0/opencv-4.12.0-android-sdk.zip
    if ($LASTEXITCODE -ne 0) { throw 'OpenCV Android SDK 下载失败' }
    Expand-Archive -LiteralPath $openCvZip -DestinationPath $dependencyDirectory -Force
}
if (-not (Test-Path (Join-Path $openCvDirectory 'sdk\native\libs\arm64-v8a\libopencv_java4.so'))) {
    throw 'OpenCV SDK 目录层级错误或解压未完成'
}
```

本次完整 ZIP 大小为 **313,726,902 字节**，解压时必须能通过 ZIP 自身的完整性检查。`opencvsdk` 应指向 **包含 `sdk/` 的 `OpenCV-android-sdk` 根目录**，不能指到 `sdk/` 或 `sdk/native/`。

OpenCV 被作为 Gradle library module 引入，也有自己的 NDK 和 Build Tools 默认值。必须将其与 app 对齐；下面的代码可重复执行：

```powershell
$openCvBuildFile = Join-Path $openCvDirectory 'sdk\build.gradle'
$openCvBuild = [IO.File]::ReadAllText($openCvBuildFile)
$openCvBuild = [regex]::Replace($openCvBuild, '(?m)^\s*ndkVersion[^\r\n]*\r?\n', '')
$openCvBuild = [regex]::Replace($openCvBuild, '(?m)^\s*buildToolsVersion[^\r\n]*\r?\n', '')
if (-not $openCvBuild.Contains("namespace 'org.opencv'")) { throw 'OpenCV SDK 版本或脚本布局不匹配' }
$openCvBuild = $openCvBuild.Replace("namespace 'org.opencv'", "namespace 'org.opencv'`n    ndkVersion `"29.0.14206865`"`n    buildToolsVersion `"35.0.1`"")
[IO.File]::WriteAllText($openCvBuildFile, $openCvBuild)
```

这项修改发生在下载的 OpenCV SDK 中。重新解压覆盖 SDK 后，要重新执行该步骤。

### 3.3 写入 Java、SDK 和 OpenCV 路径

仓库原来的 Java 路径是 Linux 路径，OpenCV 路径也属于另一台机器；不能直接用于当前 Windows 环境。以下代码更新既有键并生成被 Git 忽略的 `local.properties`：

```powershell
$propertiesFile = Join-Path $repositoryDirectory 'gradle.properties'
$properties = [IO.File]::ReadAllText($propertiesFile)
$javaPath = $jdkDirectory.Replace('\', '/')
$cvPath = $openCvDirectory.Replace('\', '/')
$properties = [regex]::Replace($properties, '(?m)^opencvsdk=[^\r\n]*', "opencvsdk=$cvPath")
$properties = [regex]::Replace($properties, '(?m)^org.gradle.java.home=[^\r\n]*', "org.gradle.java.home=$javaPath")
$properties = [regex]::Replace($properties, '(?m)^org.gradle.java.installations.paths=[^\r\n]*', "org.gradle.java.installations.paths=$javaPath")
[IO.File]::WriteAllText($propertiesFile, $properties)
[IO.File]::WriteAllText((Join-Path $repositoryDirectory 'local.properties'), "sdk.dir=$($sdkDirectory.Replace('\', '/'))`n")

$rootBuildFile = Join-Path $repositoryDirectory 'build.gradle'
$rootBuild = [IO.File]::ReadAllText($rootBuildFile).Replace('jcenter()', 'mavenCentral()')
[IO.File]::WriteAllText($rootBuildFile, $rootBuild)
```

将两处 `jcenter()` 都改为 `mavenCentral()`，保留 `google()`。本次 JCenter 请求会重定向到 Maven Central，增加了下载等待。

### 本机路径与 Git 提交的关系

`gradle.properties` **已经由 Git 跟踪**，其中仍包含通用的项目设置。此次没有提交的是三项本机路径的修改：`opencvsdk`、`org.gradle.java.home`、`org.gradle.java.installations.paths`。它们在当前工作区指向 `C:/Users/phx10/...`，会被 Gradle 直接读取；提交这些值会让其他电脑也使用本机路径。

原仓库提交中同样存在另一台机器的 OpenCV 和 Linux Java 绝对路径。这是已有的可移植性问题，目前尚未改成环境变量或独立本地配置。因此：

- **当前电脑**：保留这些未提交的路径修改即可构建；`git status` 显示 `M gradle.properties` 是预期状态。不要为了让工作区干净而直接还原它，否则会恢复旧机器的路径。
- **新克隆、换电脑或还原了该文件后**：必须先执行本节的路径配置，再执行快速重建命令。仅克隆仓库并运行 `assembleDebug` 不足以完成环境配置。
- **提交范围**：可提交构建手册、通用构建脚本、Maven Central 等共享配置；本次 `C:/Users/phx10/...` 三项路径修改保留在本地。若以后同时修改了该文件的通用设置，应检查差异并分块暂存，避免一并提交本机路径。
- **`local.properties`**：保存本机 Android SDK 路径，已被 `.gitignore` 忽略，不提交。当前项目没有自动从此文件读取 Java 和 `opencvsdk` 的自定义逻辑，不能直接把三项配置搬进去并期待生效。

将来若实现环境变量或独立本地配置的读取逻辑，应提交那套通用逻辑与示例，并同步更新本手册。本次尚未实施该改造。

检查路径配置后初始化资源子模块：

```powershell
Get-Content .\gradle.properties | Select-String 'opencvsdk|org.gradle.java'
Get-Content .\local.properties
git submodule update --init --recursive
if ($LASTEXITCODE -ne 0) { throw '资源子模块初始化失败' }
git submodule status
Get-ChildItem .\app\src\main\assets\cimbar_js.*.wasm
```

本次资源子模块提交为 `d617b9027670f23d35777501f630e49e8cf14476`。应恢复主仓库记录的提交，避免使用 `git submodule update --remote` 随意升级资源。

然后执行第 2 节的 `assembleDebug` 命令。

## 4. 验证 APK

保持前面的 JDK 17 环境。下面先定义路径，因此只运行了第 2 节快速重建也可以直接执行：

```powershell
$repositoryDirectory = (Get-Location).Path
$sdkDirectory = if ($env:ANDROID_HOME) { $env:ANDROID_HOME } else { Join-Path $env:LOCALAPPDATA 'Android\Sdk' }
$apkPath = Join-Path $repositoryDirectory 'app\build\outputs\apk\debug\CameraFileCopy-debug.apk'
Get-Item $apkPath
& (Join-Path $sdkDirectory 'build-tools\35.0.1\apksigner.bat') verify --verbose $apkPath
if ($LASTEXITCODE -ne 0) { throw 'APK 签名验证失败' }
& (Join-Path $sdkDirectory 'build-tools\35.0.1\aapt.exe') dump badging $apkPath |
    Select-String '^package:|^sdkVersion|^targetSdkVersion|^native-code'
if ($LASTEXITCODE -ne 0) { throw 'APK 元数据读取失败' }
Get-FileHash $apkPath -Algorithm SHA256
```

本次 APK 大小为 **15,847,219 字节**，包名 `org.cimbar.camerafilecopy`，ABI `arm64-v8a`，v1/v2 签名验证通过。`META-INF` 中部分元数据的签名提示要与总体结果 `Verifies` 和退出码区分，不能仅凭出现 WARNING 就判定失败。

本次 SHA-256 为 `89543fc7d325e230e62960e6db5d30adf43fe0fa98acc055351471c02ad9e020`。它只标识这次 APK；不同源码、调试签名密钥或构建环境的输出可以不同。debug APK 使用调试签名，本次没有配置 release 发布密钥，也没有验证 release 发布流程。

本手册落库后，已再次按快速重建命令执行 `assembleDebug`，得到 `BUILD SUCCESSFUL in 3s`，APK 的 SHA-256 与上述签名验证过的产物一致。

实际接收能力还需在 arm64 Android 真机上安装 APK，授权相机，扫描编码器屏幕，最后比对接收文件与原文件的 SHA-256。本次完成了编译、打包、签名与元数据检查，**尚未完成真机扫码传输测试**。

## 5. 本次踩坑与排查顺序

| 现象 | 原因与处理 |
| --- | --- |
| JDK 已安装，但 Gradle 仍用 Java 8 或报 Java home 无效 | 同时检查当前进程 `JAVA_HOME`、`java -version`、`gradlew --version` 和 `gradle.properties` 中两处 Java 路径；原仓库写死了 Linux 路径。 |
| 已有 SDK 36、NDK 27/30，仍要求下载其他版本 | app 固定使用 API 34、Build Tools 35.0.1、NDK 29.0.14206865；先按精确版本装齐。 |
| `Failed to find Build Tools revision 34.0.0` | 本次是 **OpenCV 模块**默认寻找 34.0.0；app 的 35.0.1 设置不会自动传给它。按第 3.2 节配置 OpenCV SDK 模块。 |
| Gradle 又开始下载 NDK，甚至安装到 `29.0.14206865-2` | 本次在手工解压尚未完成时启动了 Gradle，触发自动安装竞争。停止重复安装，待 NDK 完整就绪再构建；不要同时往同一目录写入。 |
| `Missing cimbar-js-bits submodule? (index.html)` | 执行 `git submodule update --init --recursive`，确认 assets 目录真实有文件。 |
| `cimbar-js-bits SHA-256 mismatch` 或匹配到零个/多个 wasm | app 的 `preBuild` 对资源做完整性检查。恢复锁定的子模块提交并检查目录，不要删除校验或任意改 expected 值来绕过。 |
| CMake 找不到 OpenCV 头文件或 `.so` | `opencvsdk` 指错层级、下载成源码包，或 ZIP 解压不完整。确认 `sdk/native/jni/include` 和 `sdk/native/libs/arm64-v8a/libopencv_java4.so`。 |
| 下载久久没输出 | 首次 wrapper、AGP、AndroidX、AAPT2、OpenCV 注解提取等都会下载依赖。加 `--info --stacktrace` 查看具体阶段；中止前先确认进程、日志更新时间和下载字节是否仍在变化。 |
| 有 Gradle 9 弃用提示、第三方 C++ 弃用警告、D8 局部变量信息提示 | 本次成功构建也出现过。依据首个致命错误、最终 `BUILD SUCCESSFUL` 和退出码判断；不要为消除这些提示临时升级整套工具链。 |

诊断时可使用：

```powershell
.\gradlew.bat assembleDebug --console=plain --info --stacktrace --max-workers=6
# 若需要代理，同样追加第 2 节的四个 -D 参数。
```

已确认全部 SDK 包存在、希望让缺失包直接报错而不再自动下载时，可追加 `-Pandroid.builder.sdkDownload=false`。这不能替代安装依赖。

SDK 大文件直连曾非常慢。本次通过既有代理和支持 Range 的地址分块下载，并在解压前比对官方元数据中的精确长度和 SHA-1。版本对应的记录为：

| 包 | 字节数 | 官方元数据 SHA-1 |
| --- | --- | --- |
| `android-ndk-r29-windows.zip` | 833850862 | `ab3bb30fbb9e6903666d60c55d11e78b04e07472` |
| `build-tools_r35.0.1_windows.zip` | 59876477 | `1cbfa5564b62504a1111352edda35914cf723a20` |

这些值可用于核对本次版本的缓存。常规安装优先交给 SDK Manager；手工安装 ZIP 时，必须移除 ZIP 自带的顶层包目录后放入精确版本目录。本次 Build Tools 曾误放成 `build-tools/35.0.1/android-15/...`，SDK Manager 无法识别；正确路径应直接包含 `aapt2.exe` 和 `source.properties`。

## 6. 保存与复现

本机原有便捷入口 `../build-cfc.ps1 -UseProxy` 会将 APK 复制到 `../artifacts/`。它包含本机 JDK 路径；迁移电脑时应依据本手册执行，不能只复制该外置脚本。

最终日志保存在当前电脑 `../build-tools/cfc-build5.log` 和 `cfc-rebuild.log`；`../artifacts/build-report.json` 记录提交与摘要。Gradle 用户缓存、Android SDK、OpenCV SDK 应保留，以避免下次重复下载。

路径变更后，先重新执行第 3.2、3.3 节。只有怀疑旧 CMake 配置仍引用旧路径时，才使用 `gradlew.bat clean` 后重新构建；常规增量重建不需要先 clean。修改本仓库的嵌入式 libcimbar 源码会影响 APK，修改旁边单独的 libcimbar 仓库不会自动同步进来。
