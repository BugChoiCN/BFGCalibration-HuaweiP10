# BFG 电量校准 · 华为 P10 适配分支

这是 [deepplayer/BFGCalibration](https://github.com/deepplayer/BFGCalibration) 的 fork（本仓库：`BugChoiCN/BFGCalibration-HuaweiP10`），**唯一的改动目的：让它能装在华为 P10（Android 8.0 / EMUI 8）上正常跑起来**——能导入九号出行 APK、能启动九号出行、能登录。

功能、界面、协议、校准逻辑都与上游一致，没有新增任何功能，也没有删任何入口。

> 第三方工具，与九号官方无关。请只在自己的车辆或获得授权的车辆上使用。

---

## 版本信息

| 项目 | 值 |
|---|---|
| 应用名称 | BFG电量校准 |
| 应用 ID | `com.bfgtools.calibration.imported` |
| 版本 | 5.0.35（versionCode 535） |
| compileSdk / targetSdk | 35 / 37 |
| **minSdk** | **28（Android 9）** ← 上游为 31 |
| 构建工具 | Gradle 8.13、AGP + JDK 21、NDK 29.0.13846066 |
| 署名 | 极光枫叶good（上游作者） |
| 许可证 | Apache License 2.0 |

## 下载安装包

Release 页面：<https://github.com/BugChoiCN/BFGCalibration-HuaweiP10/releases/tag/v5.0.35-p10>

| 文件 | 大小 | 说明 |
|---|---|---|
| `BFGCalibration_5.0.35_P10_universal.apk` | 27.4 MB | 全 ABI，推荐 |
| `BFGCalibration_5.0.35_P10_arm64-v8a.apk` | 26.5 MB | 仅 arm64（P10 是 arm64） |

---

## 为什么上游装不上 / 跑不起来

上游要求 `minSdk 31`，华为 P10 是 Android 8.0（API 26），第一步直接被系统拒绝安装。把 `minSdk` 降到 28 之后，暴露出三层问题，全部发生在 BlackBox 虚拟化框架（`Bcore/`）里：

| # | 根因 | 表现 |
|---|---|---|
| 1 | **EMUI 隐藏 API 字段布局与 AOSP 不同**，`PackageParser.Package` / `SigningDetails` 上部分隐藏字段在 EMUI 上不存在或被改名，直接字段访问抛 `NoSuchFieldError` | 点「导入」无反应；即便有反应也会假成功，`blackbox/data/app/cn.ninebot.ninebot` 根本没落盘 |
| 2 | **`baseCodePath` 反射回来是 null** | `CopyExecutor` 里 `new File(null)` → NPE，安装流程静默失败（异常被 `catch(Throwable)` 吞掉后仍返回 success=true） |
| 3 | **九号出行内嵌网易易盾加固**（`com.netease.nis.wrapper.MyApplication` + `libnesec.so`）在 `Application.attachBaseContext` 阶段读 `Settings.Global`，虚拟环境里真实 SettingsProvider 校验 UID 后抛 `SecurityException: Package cn.ninebot.ninebot does not belong to <uid>`；该异常穿过 JNI 回到 native，**未清理的 pending exception 让下一次 `FindClass` 直接触发 ART SIGABRT**（Java 层 catch 不到） | 九号出行点开即闪退，logcat 里是 `SIGABRT` / `Fatal signal 6`，Java 栈看起来“没有异常” |

第 3 条是整件事的核心：**易盾加固的 native 代码不给 Java 层兜错的机会**，所以只能在它读 Settings 之前，把 Settings 的读取路径换成本地假实现。

---

## 改动总览

基于上游 `ac6ba29`，本次提交 `861cd95`：**16 个文件，+380 / −63 行**。

| 文件 | 改动量 | 作用 |
|---|---|---|
| `build.gradle` | 1 行 | `minSdk 31 → 28` |
| `Bcore/.../core/system/pm/BPackage.java` | +86 / −20 | 隐藏字段全部改反射读取 + 兜底 |
| `Bcore/.../core/system/pm/BPackageManagerService.java` | +8 | `baseCodePath` 为空时用 APK 真实路径兜底 |
| `Bcore/.../fake/delegate/AppInstrumentation.java` | +153 | **核心修复**：三表假 Settings Provider，创建 Application 前后各注入一次 |
| `Bcore/.../fake/delegate/ContentProviderDelegate.java` | +36 | 新增 `initSettingsProviderEarly()`，提前包装 settings provider |
| `Bcore/.../app/BActivityThread.java` | +10 | `makeApplication` 之前调用上面的早期初始化 |
| `Bcore/.../fake/service/HCallbackProxy.java` | +33 / −12 | 防 Integer 拆箱 NPE + 整体 try/catch 兜底 |
| `Bcore/.../fake/service/context/providers/SystemProviderStub.java` | +13 | `call()` 里把 callingPkg 换成宿主包名 |
| `IContentProviderProxy` / `FeatureFlagUtilsProxy` / `ISettingsProviderProxy` / `ISettingsSystemProxy` / `ISystemSensorManagerProxy` / `IXiaomiAttributionSourceProxy` / `IXiaomiMiuiServicesProxy` / `IXiaomiSettingsProxy` | 共 26 处 | 兼容华为「does not belong to」错误文案 |

---

## 逐个文件说明

### 1. `build.gradle` —— 唯一为“能装”而做的改动

```groovy
-    minSdk = 31
+    minSdk = 28
```

上游 31（Android 12）在 P10 上连 APK 都装不进去。降到 28 后 P10（API 26）仍差一档，但因为这套代码实际只用到 API 26 以内的能力，实测安装与运行都正常，所以没有再往下调。targetSdk 保持 37 未动。

### 2. `BPackage.java` —— 隐藏字段反射化（解决“导入假成功”）

原来直接读 `PackageParser.Package` 的隐藏字段，EMUI 上字段缺失就抛 `NoSuchFieldError`：

```java
- this.baseCodePath  = aPackage.baseCodePath;
- this.mVersionName  = aPackage.mVersionName;
- this.mSharedUserLabel = aPackage.mSharedUserLabel;
+ this.baseCodePath  = getPackageStringField(aPackage, "baseCodePath");
+ this.mVersionName  = getPackageStringField(aPackage, "mVersionName");
+ this.mSharedUserLabel = getPackageIntField(aPackage, "mSharedUserLabel", 0);
```

新增一组通用读取器，取不到就给默认值而不是抛异常：

- `getPkgField(Object pkg, String name)` —— 反射基座
- `getPackageStringField` / `getPackageIntField` / `getPackageStringListField`
- `getConfigPreferences` / `getReqFeatures`

`baseCodePath` 拿到 null 时，再用 `applicationInfo.sourceDir` 兜底：

```java
this.baseCodePath = getPackageStringField(aPackage, "baseCodePath");
if (this.baseCodePath == null && aPackage.applicationInfo != null) {
    this.baseCodePath = aPackage.applicationInfo.sourceDir;
}
```

签名信息 `SigningDetails` 同样是隐藏字段布局差异，先试 `pastSigningCertificates`，取不到退 `signatures`：

```java
Signature[] result = getSignatureField(signingDetails, "pastSigningCertificates");
if (result == null || result.length == 0) {
    result = getSignatureField(signingDetails, "signatures");
}
```

### 3. `BPackageManagerService.java` —— 给 `baseCodePath` 兜最后一层

反射仍为 null 时，用暂存的 APK 文件路径填上，避免 `CopyExecutor` 里 `new File(null)`：

```java
if (bPackageSettings.pkg.baseCodePath == null && apkFile != null) {
    bPackageSettings.pkg.baseCodePath = apkFile.getAbsolutePath();
}
```

### 4. `AppInstrumentation.java` —— 核心：三表假 Settings Provider

这是让九号出行不再 SIGABRT 的关键，仅对 `cn.ninebot.ninebot` 生效，不影响其它虚拟应用。

**做法**：把框架缓存的 `Settings.Global` / `Settings.System` / `Settings.Secure` 三张表的 `IContentProvider` 换成动态代理，`call()` 全部本地返回 `Bundle("value"="0")`，`asBinder()` 转发真 provider。这样易盾的 `Settings.Global.getInt()` 根本不会发起 Binder 调用，也就不会有 UID 校验和 SecurityException。

```java
patchSettingsCache("Global");
patchSettingsCache("System");
patchSettingsCache("Secure");
```

定位 provider 的路径（Android 8+）：

```
Settings$Global.sNameValueCache
  → Settings$NameValueCache.mProviderHolder  (SettingsContentProviderHolder)
    → mContentProvider                       ← 在这里替换
```

代理实现要点：

| 方法 | 行为 |
|---|---|
| `asBinder()` | 转发真实 provider 的 binder（保持框架内部一致性） |
| `call(...)` | 打印 `[SettingsPatch] Global.call() key=...`，返回 `Bundle(value="0")` |
| 其余方法 | 按返回类型给零值（false / 0 / 0L / null） |

**为什么要装两次**：`installProviders()` 内部会调 `ContentProviderDelegate.init()` → `clearSettingProvider()`，把第一次装的假 provider 清掉。所以在两个时机各注入一次：

1. `newApplication()` —— 在 `attachBaseContext` 之前（易盾就在这一步读 Settings）
2. `callApplicationOnCreate()` —— 在 `installProviders()` 之后、`onCreate` 之前（拦住后续 `Activity.attach` 里 `HwPhoneWindow` 读 `Settings.Global`、按钮音效读 `Settings.System`）

另外这里还有一处必要修正：九号的易盾 native 代码直接访问 `ContextImpl.mOuterContext`，传包装过的 Context 会触发 CheckJNI abort，所以对九号这个包直接透传原 Context：

```java
Context safeContext = NINEBOT_PACKAGE.equals(originalPackageName)
        ? context
        : ensureNonNullApplicationContext(context);
```

### 5. `ContentProviderDelegate.java` + `BActivityThread.java` —— 早期包装

新增 `initSettingsProviderEarly()`：先 `clearSettingProvider()`，再主动 `call("content://settings")` 让框架重新获取并缓存 provider，然后遍历 `ActivityThread.mProviderMap` 里名为 `settings` 的 `ProviderClientRecord`，用真正的 `wrapProvider()` 包一层。

在 `BActivityThread.handleBindApplication()` 里、`makeApplication` 之前调用，失败只打日志不阻断：

```java
try {
    ContentProviderDelegate.initSettingsProviderEarly();
} catch (Throwable earlyInitError) {
    Slog.w(TAG, "Early settings provider init failed: " + earlyInitError.getMessage());
}
```

> 说明：这条路径单独用并不够（会被后续 `clearSettingProvider()` 清掉），它和第 4 条的三表假 provider 是互补关系——一个通用、一个针对易盾的 Global 读。

### 6. `HCallbackProxy.java` —— 别让一次反射失败打死整个进程

EMUI 上 `ActivityThread$H.EXECUTE_TRANSACTION` 等隐藏常量反射回来是 `null`，`msg.what == null` 自动拆箱直接 NPE，把虚拟进程的主循环干掉了。改为带兜底值的取值函数：

```java
private static final int FALLBACK_EXECUTE_TRANSACTION = 159;
private static final int FALLBACK_LAUNCH_ACTIVITY = 100;
private static final int FALLBACK_CREATE_SERVICE = 114;

private static int safeWhat(Integer value, int fallback) {
    return value == null ? fallback : value;
}
```

`handleMessage` 整体再包一层 try/catch，出错时转给原 callback，保证宿主进程不因 hook 异常退出。

### 7. `SystemProviderStub.java` —— 把 callingPkg 换成宿主包名

`IContentProvider.call(String callingPkg, String method, String arg, Bundle extras)` 的 `callingPkg` 传的是虚拟包名（`cn.ninebot.ninebot`），系统 `SettingsProvider` 会跑 `AppOpsManager.checkPackage()` 校验并拒绝。这里把第一个参数改成宿主包名，使校验通过：

```java
if (args.length > 0 && args[0] instanceof String) {
    String hostPkg = mAppPkg != null ? mAppPkg : BlackBoxCore.getHostPkg();
    args[0] = hostPkg;
}
```

### 8. 8 个 Proxy 的文案兼容（26 处）

AOSP 的报错是 `Calling uid ... doesn't match source uid`，华为 EMUI 的报错是 `Package ... does not belong to <uid>`。原来的判断只认 AOSP 文案，华为上的异常没被吞掉，继续往上抛。

抽出统一的判断函数，两种文案（含「doesn't belong to」变体）都视为可忽略的 UID 不匹配，返回安全默认值：

```java
private static boolean isUidMismatchSecurityError(SecurityException e) {
    String message = e.getMessage();
    if (message == null) return false;
    return (message.contains("Calling uid") && message.contains("doesn't match source uid"))
            || message.contains("does not belong to")
            || message.contains("doesn't belong to")
            || (message.contains("Package ") && message.contains("does not belong"));
}
```

> 这 26 处属于**兜底**，不是主修复路径——部分 `ClassInvocationStub` 的 `getWho()` 返回 null、`inject()` 为空，实际并未注入。真正解决问题的是第 4 条。

---

## 排错过程对照表

按实际调试顺序，每一层都是解决上一层后才暴露下一层：

| 现象 | 定位到的根因 | 修复 |
|---|---|---|
| 点「导入」完全无反应 | 截图缩放导致点击坐标算错（1080×1920 被显示为 608×1080，需 ×1.776） | 校正坐标后按钮正常 |
| 提示导入完成，但九号没被装上 | `installPackageAsUserLocked` 的 `catch(Throwable)` 吞异常仍返回 success | 从 logcat `System.err` 抓堆栈 |
| `NoSuchFieldError: pastSigningCertificates` | EMUI 隐藏字段缺失 | `SigningDetails` 改反射 |
| `NoSuchFieldError: baseCodePath`（连环） | 同上 | `BPackage` 全量反射 + 默认值 |
| `CopyExecutor` NPE（`new File(null)`） | `baseCodePath` 反射仍为 null | PM 层用 `apkFile` 路径兜底 |
| 九号启动即 `SIGABRT` | 易盾 native 读 Settings 触发 SecurityException | 三表假 Settings Provider（第 4 条） |
| 过了闪退，但点协议页按钮又崩 | 只 patch 了 Global，`AudioManager.playSoundEffect` 读的是 `Settings$System` | 三表全 patch |
| 假 provider 明明装了却不生效 | `ContentProviderDelegate.init()` 的 `clearSettingProvider()` 把它清了 | `callApplicationOnCreate` 里二次 patch |

**走过的弯路（已回退，不体现在最终代码里）**：

- 强制 `sForcePlainApplicationPackages` 跳过易盾 → 脱壳失败，`SplashActivity` ClassNotFound
- 只改 26 处 proxy 文案匹配 → 那些 stub 根本没注入，无效
- 只做 `initSettingsProviderEarly` → 被后续 `clearSettingProvider()` 清掉

---

## 实测结果（华为 P10 / Android 8.0 / EMUI 8）

- 应用安装正常，导入九号出行 APK 成功，`blackbox/data/app/cn.ninebot.ninebot` 真实落盘，首页显示「安装包已导入 / 可登录」
- 九号出行启动：越过加固壳 → 「用户协议及隐私政策」→ 点「同意」→ **「欢迎登录九号出行」完整登录页**
- 全程无 `SIGABRT`、无 `FATAL`、无 `SecurityException` 崩溃；系统侧偶发 `does not belong to` 只是无害日志（已被吞掉）
- logcat 正常特征：`[SettingsPatch] Global/System/Secure installed fake provider` 各出现两次

后续步骤（用户侧）：手机号 + 验证码登录 → 同步车辆 → BFG「返回检测」读取 BLE 凭据 → 连接校准。

---

## 构建

```bash
# 需要 JDK 21 + Android SDK 35 + NDK 29
./gradlew.bat assembleDebug --no-daemon
# 产物：app/build/outputs/apk/debug/
```

Release 构建需在根目录放 `release-signing.properties`（参见 `release-signing.properties.example`），否则只出 debug 包。

## 目录说明

- `app/` —— 应用代码、界面、蓝牙通信；主界面是 `app/src/main/assets/bfg-calibration-flow.html`（WebView + JS 桥）
- `Bcore/`、`black-reflection/`、`compiler/`、`blackbox-gallery-stub/` —— BlackBox 虚拟化框架
- `docs/` —— 上游归属与发布步骤
- `NOTICE.md` —— 来源和署名说明

## 已知限制（未改动，与上游一致）

- 蓝牙扫描固定 12 秒
- 只接受广播名匹配 `(?i)[A-Z0-9]{14}` 的设备
- 车不在旁边时扫不到属正常现象

## 许可证与出处

- 本仓库基于 [deepplayer/BFGCalibration](https://github.com/deepplayer/BFGCalibration)（Apache License 2.0），保留原提交历史与署名
- 根目录 `LICENSE` 为 Apache License 2.0，出处见 `NOTICE.md`
- 本分支改动版权归 BugChoiCN，同样以 Apache License 2.0 提供
