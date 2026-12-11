# Tauri v2 打包指南(桌面 macOS / Windows + Android)
注意:如果总是卡住:需要:pkill -f GradleDaemon 彻底关闭之前的服务,否则出现错误
> 可直接复制到其他 Tauri v2 项目使用的通用指南。命令假设使用 bun,把 `bun` 换成 `npm run` / `pnpm` 同样适用。

## 0.缓存清理说明
### tauri构建清理说明: android构建说明(其他的蕾丝)

常用清理方式参考


#### 彻底清空所有 Rust 编译产物（释放 16 GB，下次编译需重新全量构建）：

```
cd src-tauri && cargo clean
```

#### 仅清理 Android 交叉编译产物，保留桌面端开发缓存（释放约 5.5 GB）：
```
rm -rf src-tauri/target/*-android*
```

#### 仅清理 release 包缓存（释放 1.6 GB，不影响日常 tauri dev 热启动）：

```
rm -rf src-tauri/target/release
```


### 清理说明: debug包很大

rm -rf src-tauri/target/debug
#### 避免下次这么大,修改配置,不生成这么多

进一步减小 Debug 体积（可选）： 如果平时不需要用 LLDB/GDB 做逐行源码断点调试，可以在Cargo.toml 的 [profile.dev] 下加上 debug = "line-tables-only" 或 debug = 0，能大幅压缩 deps/ 和 .a/.rlib 体积。

增加一行配置: debug = 0

#### 定期自动瘦身
cargo install cargo-sweep
cd src-tauri && cargo sweep -t 14

这里14: 表示默认超过14天的旧哈希缓存,可以改小一些.



平时定期自动瘦身（可选）： 如果不想每次全量重删，可以安装 cargo-sweep，定期清理超过 N 天未使用的旧哈希缓存：


## 0. 打包前必查:版本对齐陷阱(最常见的坑)

Tauri CLI 在每次 `tauri build` / `tauri android build` 前会校验:**npm 包与 Rust crate 必须同主/次版本**,否则直接报错退出:

```text
Found version mismatched Tauri packages. Make sure the NPM package and
Rust crate versions are on the same major/minor releases:
tauri-plugin-notification (v2.4.0) : @tauri-apps/plugin-notification (v2.8.1)
```

需要成对核对的组件(Cargo.toml / Cargo.lock ↔ package.json):

| Rust 侧(src-tauri/Cargo.lock) | npm 侧(package.json) |
|---|---|
| `tauri` | `@tauri-apps/api` |
| `tauri-plugin-notification` | `@tauri-apps/plugin-notification` |
| 其他 `tauri-plugin-*` | 对应 `@tauri-apps/plugin-*` |

对齐方法(任选一侧升级,通常升 Rust 侧到最新):

```bash
# 1. 升 Rust 侧(在项目根目录执行)
cargo update --manifest-path src-tauri/Cargo.toml -p tauri-plugin-notification --precise 2.8.1

# 2. 升 npm 侧
bun add @tauri-apps/api@^2.12.5

# 3. 验证 Rust 侧可编译(改完 lock 后必做)
cargo check --manifest-path src-tauri/Cargo.toml
```

注意:`cargo update -p <包>` 可能连带升级 wry 等底层依赖(属正常的 semver 范围解析),改完务必 `cargo check`;网络对 crates.io 不稳时多试几次。

## 1. 桌面打包

### 1.1 产物名称

`src-tauri/tauri.conf.json` 的 `productName` 决定一切产物命名:

```json
{
  "productName": "todo-everything"
}
```

改这里即可,macOS 出 `todo-everything.app`,Windows 出 `todo-everything.exe`。注意:`identifier`(如 `com.xxx.todo`)是应用身份,**不要随意改**——改了系统会当成全新应用,数据目录随之分离。

### 1.2 macOS

```bash
bun run build:tauri        # 即 tauri build
```

产物:

```text
src-tauri/target/release/bundle/macos/<productName>.app      # 直接可跑
src-tauri/target/release/bundle/dmg/<productName>_<版本号>_aarch64.dmg
```

- 未签名/未公证的 dmg:首次打开需**右键 → 打开**,否则被 Gatekeeper 拦截;
- Apple Silicon 出 `aarch64` 包,要给 Intel 机器分发需另加 `--target x86_64-apple-darwin`(需先 `rustup target add x86_64-apple-darwin`)。

### 1.3 Windows(.exe)

**macOS 不能交叉编译出 Windows 产物**,需要一台 Windows 机器(或 CI):

```powershell
# Windows 机器上,装好 Rust(MSVC 工具链)与 Node/bun 后:
bun install
bun run build:tauri
```

产物:

```text
src-tauri\target\release\bundle\nsis\<productName>_<版本号>_x64-setup.exe   # 安装向导
src-tauri\target\release\bundle\msi\<productName>_<版本号>_x64_en-US.msi    # MSI 安装包
```

没有 Windows 机器时用 GitHub Actions:`windows-latest` runner 上 `bun install && bun run build:tauri`,再把 `src-tauri/target/release/bundle/` 作为 artifact 上传。

## 2. Android 打包

### 2.1 前置环境(一次性)

```bash
# ① JDK 17+(JDK 8 会构建失败;推荐 Zulu)
brew install --cask zulu@17
export JAVA_HOME=$(/usr/libexec/java_home -v 17)

# ② Android SDK + NDK(装 Android Studio,SDK Manager 勾选 NDK Side by side)
export ANDROID_HOME=~/Library/Android/sdk
export NDK_HOME=$ANDROID_HOME/ndk/<版本号>        # 具体版本号看 ~/Library/Android/sdk/ndk/ 目录

# ③ Rust 安卓编译目标(真机主流 aarch64,模拟器加 x86_64)
rustup target add aarch64-linux-android x86_64-linux-android
```

建议把三个 `export` 写进 `~/.zshrc`。

### 2.2 推荐脚本(package.json)

本仓库已内置环境自检脚本 `scripts/check-android-env.mjs`(检查 JDK ≥ 17、ANDROID_HOME、NDK_HOME、Rust 安卓 target、gen/android 是否初始化),并作为 `dev:android` / `build:android*` 的前置自动执行——环境有问题会打印中文修复说明并阻止构建;也可手动运行 `bun run check:android`。其他项目可直接复制该脚本并同样挂入。

```json
{
  "scripts": {
    "init:android": "tauri android init",
    "check:android": "bun scripts/check-android-env.mjs",
    "dev:android": "bun scripts/check-android-env.mjs && tauri android dev",
    "build:android": "bun scripts/check-android-env.mjs && tauri android build",
    "build:android:apk": "bun scripts/check-android-env.mjs && tauri android build --apk",
    "build:android:aab": "bun scripts/check-android-env.mjs && tauri android build --aab"
  }
}
```

### 2.3 构建流程

```bash
bun run init:android        # 仅首次:生成 src-tauri/gen/android 工程,会提示补装缺失的 rust target
bun run dev:android         # 连接真机/模拟器,热更新调试
bun run build:android:apk           # 出 release APK(未签名,不能直接安装)
bun run build:android:apk -- --debug  # 出 debug 签名 APK,可直接安装到手机调试
bun run build:android:aab   # 出 AAB,上架 Google Play 用
```

产物:

```text
src-tauri/target/<模式>/bundle/android/
├── app-universal-release.apk / app-arm64-v8a-release.apk   # apk 模式
└── app-universal-release.aab                               # aab 模式
```

注意:`--apk` 默认是 **release 且未签名**(文件名带 `unsigned`),Android 拒绝安装未签名包。想直接装机:加 `-- --debug`(debug 签名)或按 2.5 节配置正式签名;gradle 的原始产物在 `src-tauri/gen/android/app/build/outputs/apk/` 下,tauri 会再拷贝到上面的 bundle 目录。

### 2.4 代码侧检查清单

- Rust 入口 `src-tauri/src/lib.rs` 的 `run()` 上必须有移动端入口宏:
  ```rust
  #[cfg_attr(mobile, tauri::mobile_entry_point)]
  pub fn run() { ... }
  ```
- `tauri.conf.json` 里 `build.beforeBuildCommand` 会照常执行(先打前端),无需为安卓单独配置;
- 用到的 tauri 插件(如 notification)需同时具备 Rust crate 与 npm 包,且满足第 0 节的版本对齐。

### 2.5 签名(不签名装不上!)

**release APK 默认未签名**(文件名带 `unsigned`),安装时手机报「解析包出现错误 / packageInfo is null」——Android 拒绝安装未签名包。三档方案:

**① 个人自用(最省事):release 复用 debug 证书。** 在 `src-tauri/gen/android/app/build.gradle.kts` 的 release 构建块中加一行:

```kotlin
getByName("release") {
    // ...
    signingConfig = signingConfigs.getByName("debug")
}
```

debug keystore(`~/.android/debug.keystore`,gradle 首次构建自动生成,缺失可手动生成):

```bash
keytool -genkeypair -keystore ~/.android/debug.keystore -storepass android -keypass android \
  -alias androiddebugkey -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
```

同一台机器上签名一致,应用可覆盖升级。**上架 Google Play 前必须换成独立 keystore**。

**② 正式分发:独立 keystore + keystore.properties。**

```bash
keytool -genkey -v -keystore release.keystore -alias todo -keyalg RSA -keysize 2048 -validity 10000
```

然后按 Tauri 官方文档在 `src-tauri/gen/android/keystore.properties` 配置签名信息(该目录由 init 生成,**不要提交进 git** 时包含本地签名文件)。

**③ 只为装机调试:直接出 debug 变体**,无需任何配置:`bun run build:android:apk -- --debug`(产物 `app-universal-release-debug.apk`,isDebuggable,性能略低于 release)。

### 2.6 国内网络:阿里云镜像与代理

Gradle 构建需从 `dl.google.com` / `repo.maven.apache.org` 下载 AGP、Kotlin 等依赖,国内无代理时常超时或被墙。两种方案任选其一:

**方案 A(推荐):项目内阿里云镜像,不依赖代理。** 在 `src-tauri/gen/android/build.gradle.kts` 的 `buildscript` 与 `allprojects` 两处 repositories、以及 `buildSrc/build.gradle.kts` 的 repositories 中,**镜像放最前,保留官方源兜底**:

```kotlin
repositories {
    maven("https://maven.aliyun.com/repository/google")
    maven("https://maven.aliyun.com/repository/central")
    google()
    mavenCentral()
}
```

**方案 B:Gradle 走本地代理(Clash 等)。** `~/.gradle/gradle.properties`:

```properties
systemProp.http.proxyHost=127.0.0.1
systemProp.http.proxyPort=7890
systemProp.https.proxyHost=127.0.0.1
systemProp.https.proxyPort=7890
```

注意两点:① Gradle 用户级配置优先于项目级,项目里覆盖不掉,只能改 `~/.gradle/gradle.properties` 本身;② **代理软件没启动时会 Connection refused,所有依赖下载全部失败**——不用代理时务必注释掉这几行。报错特征:`Connect to 127.0.0.1:xxxx failed: Connection refused`。本仓库的环境自检会扫描这两处 gradle.properties 并对代理端口做 TCP 探活,不可达即报错拦截。

## 3. 常见问题速查

| 现象 | 原因 / 处理 |
|---|---|
| `Found version mismatched Tauri packages` | 见第 0 节,npm 包与 Rust crate 对齐主/次版本 |
| `cargo update` 后编译失败 | 连带升级的依赖不兼容,`cargo check` 看报错;必要时 `cargo update -p <包> --precise <旧版>` 回退个别依赖 |
| Android 构建 `Unsupported class file major version` / Gradle 报 JDK 版本 | JAVA_HOME 指向了 JDK 8,切到 17+ |
| Android 构建 `NDK not located` / `NDK_HOME` | NDK 未装或环境变量未指向 `ndk/<版本号>` 目录 |
| `error: target is not installed` (aarch64-linux-android) | `rustup target add aarch64-linux-android` |
| 产出 `app-universal-release-unsigned.apk`,安装报「解析包出现错误 / packageInfo is null」 | release APK 未签名,Android 拒绝解析:按 2.5 节配置签名(个人自用可让 release 复用 debug 证书) |
| 构建提示 `Blocking waiting for file lock` | 另一个 Gradle 构建进程持有工程锁,排队等待即可;长时间不动时 `gradlew --stop` 后重试 |
| gradle 依赖下载失败:`Could not GET dl.google.com/...` 超时,或 `Connect to 127.0.0.1:xxxx failed: Connection refused` | Gradle 代理失效或网络不通:启动代理软件,或按 2.6 节加阿里云镜像并注释掉 `~/.gradle/gradle.properties` 里的死代理 |
| macOS 下载后「已损坏,无法打开」 | 未签名产物被 Gatekeeper 拦:`xattr -cr <应用路径>` 或右键打开 |
| 改了 `productName` 后找不到旧数据 | 正常:数据目录跟随 identifier/productName,老应用的数据不会自动迁移 |
| 想出纯 H5(不套壳) | 直接 `bun run build`(vite build),产物 `dist/` 部署到任意静态服务器即可 |
