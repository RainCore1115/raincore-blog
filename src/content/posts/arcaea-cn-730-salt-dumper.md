---
title: 国服 Arcaea 7.3.0 的 salt 为什么一直算不对
description: "给 invtwd_dumper 适配国服 7.3.0 的记录：URL 正则、auth host 混淆、停止点漂移导致 salt 算错，以及最后卡在服务器 404 的排查过程。"
tags: [Arcaea, 逆向, Android, Unicorn]
category: 技术
draft: false
published: 2026-12-20
updated: 2026-12-20
---

# 国服 Arcaea 7.3.0 的 salt 为什么一直算不对

我有个小工具 `invtwd_dumper.py`，用来从 Arcaea 的 `libcocos2dcpp.so` 里把请求签名要用的参数抠出来：auth host、arc host、API 前缀、HAVAL 常量，还有最关键的 salt。国际服一直能跑，国服升到 7.3.0 之后就开始各种不对。这篇记一下排查过程，结论先说：salt 最后算出来了，但服务器那头还没通。

## 第一个坑：URL 明明解出来了，正则说没有

跑 `--trace` 的时候，动态追踪器其实已经把完整 URL 还原出来了，三个 16 字节的 EOR 块拼起来就是国服的 arc 地址，内存扫描候选里也有整串。结果程序最后抛了个 `Arm64ExtractionError: Request URL was not recovered from the decoder`。

看代码才发现是正则太死。原来写的是：

```python
URL_RE = re.compile(rb"https://([A-Za-z0-9.-]+)(/[A-Za-z0-9_-]+/\d+)")
```

它假设 path 只有一级目录加数字，比如 `/xxx/42`。国际服是这个形状，所以一直没事。国服的 path 是 `/arcapi/coordinatedballetclock/42`，三级。改成可重复的 `(?:/[A-Za-z0-9_-]+)+/\d+` 就好了，顺手把后面的 fullmatch 校验一起改掉。

这种 bug 最气人：数据就在眼前，程序说没找到。

## 第二个坑：auth host 不是明文了

URL 修好之后，下一步找 auth host。国服旧版本里它在 `.rodata` 里是明文，这次搜遍了整个 SO 都没有，追踪器也没还原出来。后来确认这一版把 auth host 也做了 XOR 混淆，要和 arc host 一样走解码路径才能拿到。补上之后能正确得到国服的 `arcauth` 地址。

中间还差点把国际服的 `arcapi-v4.lowiro.com` / `auth-v2.lowiro.com` 当成国服的结果——SO 是国服的，工具里残留的国际服默认值很容易误导。改完之后特意回头验证了一遍国际服的输出，确认没把原来能跑的弄坏。

## 第三个坑：salt 算出来了，但是错的

参数凑齐之后 salt 也"算出来"了，拿去请求测试，服务器回 `error_code: 1`，参数错误。请求体是拿已经实战验证过的 TapTap 登录代码对照的，`build_challenge` 和 NativeXrc 都没问题，所以只能是 salt 本身错了。

这里绕了很久。7.3.0 的请求构造代码被完全内联了，没有旧版本那种独立的 builder 函数，旧的字节签名对不上；SO 里还有 34 份几乎一样的、约 89KB 的构造模板。中间一度以为某个常量是 salt 的哈希，后来发现那是 OpenSSL 的 Blowfish 初始化状态，纯属误报。

最后定位到的原因很小：C2 是由 pre2 里一条 `ldp q0,q1,[sp,#0x3f0]` 载入的。旧版本里这条指令在模拟的停止点之前，会正常执行；7.3.0 里它正好漂移到了停止点的位置，不执行。于是读到的 Q0/Q1 只是 URL 解密剩下的密钥流残值，算出来的 salt 自然是错的，而且错得很"像样"，光看格式完全看不出来。

修法是按指令字节精确定位这条 `ldp`，把停止点放到它之后。验证方法也简单：拿同样的推导去跑已知正确值的国际服版本，逐字节一致，才敢说国服这个新值是对的。另外确认了 c1 和 salt 本身在两个版本里都不落地到内存，所以在内存里搜不到 salt 是正常的，不是没算对。

## 还没通：服务器在校验之前就把请求拒了

salt 有了之后想连服务器实测，结果国服 arcapi 对请求一律回 404、`error_code: 1`。试了几种组合：正确 salt 的 challenge、乱写的 challenge、干脆不带 challenge 头，返回完全一样。也就是说请求在 challenge 校验之前就被应用层拒了，这时候 salt 对不对根本轮不到服务器判断。

OAuth 那边倒是通的：7.2.0 回 `error_code: 5`（版本不支持），7.3.0 能正常换到 access token。所以账号和版本没问题，卡的是 arcapi 这一层。换票端点当时还 504，雪上加霜。

我暂时没抓包的打算，所以这一步先放着。等哪天有空抓一次真机请求对一下，看看 arcapi 到底还缺什么。

## 总结

这次三个坑分别是：正则假设了国际服的 URL 形状、auth host 改成了混淆存放、一条指令漂移到了模拟停止点上。最后一个最难查，因为所有输出看起来都正常，只有拿已知正确值对拍才能发现。

工具本身现在对国服 7.3.0 能输出完整参数，salt 的推导也用国际服验证过。剩下的是服务器为什么拒绝请求，这个还没解决，解决了再补一篇。
