# Dirty2Adb

用 **DirtyFrag** 漏洞在 init 上下文临时开启 **ADB TCP 5555**，供 Shizuku 启动使用。**重启后失效。**

## 这是什么
本工具无需电脑、无需 root，通过内核漏洞（CVE-2026-43284，DirtyFrag / DirtyInit 的 init 注入思路）在 init 特权上下文里临时把 `adbd` 切到 `127.0.0.1:5555`（root），让 Shizuku 走 ADB 模式直接拉起。每次重启后失效，需重新运行。

## 系统要求
- **仅 arm64**（64 位）
- **Android 12+**（API 31）；当前目标 Android 17（API 37）
- 内核需命中目标漏洞；**未命中目标内核/机型、或内核已补丁时不生效**

## 安装与使用
1. 下载 [Releases](https://github.com/songxun325/Dirty2Adb/releases) 里的 APK（或本仓库 `Dirty2Adb_4.7.apk`）
2. 系统允许「未知来源」后安装
3. 运行，临时开放 5555；Shizuku 即可走 ADB 模式启动
4. 重启后失效，需重新运行

## 校验
`Dirty2Adb_4.7.apk` 的 SHA-256：

```
fe6032aea65aecb6499917c9de8931ad3e011883c370b06922fb9b81f95eed47
```

## 作者
- **作者**：青
- **原 DFRoot 作者**：[diabl0w](https://github.com/diabl0w)（[diabl0w/DFRoot](https://github.com/diabl0w/DFRoot)）
- **视频 / Dirty2Adb 参考**：抖音「靠脸吃饭差点饿死」（日志署名：阡绮）

## 用到的工具
- **开发**：Android Studio、Gradle 9.7.1、Android NDK、CMake、JDK 25
- **利用链**：DFRoot / [DirtyFrag](https://github.com/mitschud/DirtyFrag)（CVE-2026-43284）+ [DirtyInit](https://github.com/combeng6th/DirtyInit) 的 init 注入思路
- **Shizuku**：[Shizuku](https://github.com/RikkaApps/Shizuku) / [Shizuku-Next](https://github.com/rushirampise/Shizuku-Next) / [shizuku-termux](https://github.com/Order52/shizuku-termux)
- **内核与属性**：IpSecManager + XFRM ESP、`splice`、`property_service`

## 用到的 GitHub 文件
- **[diabl0w/DFRoot](https://github.com/diabl0w/DFRoot)**：`app`、`exp.c`（已改）、`libcxx.S`（已改）、`elf_parser.c`、`splicehelper.c`、`aes256.h`、`include.inc`、Gradle/CMake 工程
- **[mitschud/DirtyFrag](https://github.com/mitschud/DirtyFrag)**：`ko/droot-android*.ko`（本版不加载，仅用于构建）
- **[combeng6th/DirtyInit](https://github.com/combeng6th/DirtyInit)**：`property_service` setprop 协议 / init relay 参考
- **[RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku)**：Shizuku 本体（未修改）
- **[rushirampise/Shizuku-Next](https://github.com/rushirampise/Shizuku-Next)**：经典 ADB 5555 启动参考
- **[Order52/shizuku-termux](https://github.com/Order52/shizuku-termux)**：免电脑启动 Shizuku 参考
- **[Lsposed/Lspromise](https://github.com/Lsposed/Lspromise)**：DFRoot 的原始 PoC 参考

## 注意事项
- 当前发行版使用 Android **默认 debug keystore** 签名（APK 方案 v2），非发行级密钥，请仅自行测试安装，勿投放需要正式签名的分发渠道
- 依赖内核漏洞，命中目标内核/机型才生效；运行失败多因内核已补丁或机型不匹配
- 仅临时开放 5555 供 Shizuku 使用，重启即失效，不建议长期驻留
