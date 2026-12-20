---
title: 给没有 GMS 的 Redmi Note 10 5G 硬塞谷歌三件套
description: "国行 Redmi Note 10 5G（Android 13）无 root 装 Google Play 服务、GSF 和 Play 商店，卡在 GSF 权限重名和 Play 商店的系统权限检查上，最后靠改包重签名绕过去，商店能打开到登录页。"
tags: [Android, GMS, Google Play, Redmi, MIUI, ADB, APK]
category: 技术
draft: false
published: 2026-12-20
updated: 2026-12-20
---

# 给没有 GMS 的 Redmi Note 10 5G 硬塞谷歌三件套

手机是 Redmi Note 10 5G（M2103K19C），Android 13，arm64。国行系统，之前没有能用的 GMS，也没有 Play 商店。我想在不 root、不刷机的情况下把谷歌三件套装上。听起来就是下三个 APK 依次装，实际折腾了快一个半小时。

先说结果：最后装上的是 Google Play 服务 26.50.31、Google 服务框架（GSF）13，以及一个改过的旧版 Play 商店 30.4.17。商店能正常打开到 Google Play 登录页。GSF 和商店都不是原版签名，这点先讲清楚，后面会说为什么。

## 第一个坑：MIUI 不让 ADB 装

ADB 能认到手机，但一开始安装被 MIUI 的「USB 安装」开关拦了。把开发者选项里那个开关打开之后，Play 服务和 Play 商店都顺利装了进去：

- Google Play 服务：26.50.31，arm64 单包
- Play 商店：一开始装的是 55.1.15-31，这是当时能找到的、兼容 Android 13 的最新单包

APK 都校验了包名、版本、minSdk、ABI 和签名证书，确认是 Google 官方签名才装。来源不明的「谷歌安装器」我不想用。

然后打开商店，闪退。原因不难猜：第三件 GSF 还没装上。

## 第二个坑：GSF 和小米系统组件权限重名

GSF 装不上，报错很明确：

```
INSTALL_FAILED_DUPLICATE_PERMISSION: Package com.google.android.gsf
attempting to redeclare permission
androidx.core.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION
already owned by com.android.htmlviewer
```

GSF 13 的清单里声明了一堆 `androidx.*.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`，而小米系统自带的 HTML 查看器（`com.android.htmlviewer`）已经先把 `androidx.core` 那个名字占了。Android 不允许两个不同签名的包声明同一个权限，所以直接拒绝安装。

我把能试的都试了一遍：

- GSF 13 的早期版本：最早的几个构建也都声明了同样的权限，没有干净的。
- GSF 14：minSdk 34，Android 13 装不了，而且权限问题还在。
- GSF 15 及以后：权限改成了 `com.google.android.gsf.*` 命名空间，不再冲突，但 minSdk 涨到了 35 起，同样装不了。强行 `--force-sdk` 装进去，资源格式和 Android 13 不兼容，跑不起来。

结论是：官方 GSF 没有「既能在 Android 13 上装、又不和小米冲突」的版本。只能改包。

改法是把 GSF 13 清单里那几个冲突的权限声明删掉，重新签名再装。中间还踩了一脚：删完第一批，又冒出一个 `WRITE_GSERVICES` 和 Play 服务重名，继续删。最后 GSF 装上了，`com.google.process.gservices` 进程能正常跑。

代价也很明显：GSF 不再是 Google 签名。以后它没法通过官方渠道更新，Play 保护之类依赖签名的检查也可能不认。这个方案是「能用」，不是「完美」。

## 第三个坑：新版 Play 商店要系统权限

GSF 好了之后打开商店，还是闪退。看日志，死因是：

```
java.lang.SecurityException: You either need MANAGE_USERS or
CREATE_USERS permission to: query users
```

Play 商店启动时要查设备上的用户列表，这需要 `MANAGE_USERS` 或 `CREATE_USERS` 权限。这俩都是系统级权限，正常情况下 Play 商店是预装在系统分区里的，以特权应用身份运行，所以拿得到。我这是手动装到 `/data/app` 的普通应用，拿不到，`pm grant` 也授不了——系统直接说这不是可变更的权限类型。

新版商店（55.x）这处检查在启动主流程里，绕不过去。最后换了个思路：用旧版 Play 商店 30.4.17，它的体积小、结构简单，把启动时那几处依赖系统权限的检查改掉：

1. 查用户数的调用直接返回固定值，不再真去查；
2. 查设备所有者（device owner）的两处调用直接返回空。

改完重签名装上，商店终于打开了，停在 Google Play 登录页。日志里还有读 IMSI、设备 ID 失败的警告，那些不致命，商店自己会跳过。

同样，商店也不是官方签名了，自动更新大概率会断。真要长期用，得接受手动维护。

## 最后的状态

| 组件 | 版本 | 状态 |
|---|---|---|
| Google Play 服务 | 26.50.31 | 官方签名，正常 |
| Google 服务框架 | 13 | 改包重签名，进程正常 |
| Play 商店 | 30.4.17 | 改包重签名，能打开到登录页 |

几个提醒：

- 这套东西装在 `/data/app`，重启不会丢，但恢复出厂就没了。
- GSF 和商店是重签名的，Play Integrity 这类完整性检查别指望能过，银行类应用该拦还是拦。
- 登录账号是另一回事，商店能打开到登录页不等于账号一定能顺利登录、下载应用，风控可能还有话说。

说实话，国行机硬塞 GMS 就是这样：三个包里两个要改，改完还得接受签名不对、不能自动更新。如果只是偶尔需要 Play 商店下个应用，这个方案够用；要是重度依赖谷歌服务，还是换一台原生带 GMS 的机器省心。
