# 开源 IPA 合集（全能签版）

全能签软件源，共 588 个免费开源 iOS 应用（2026-12-28 更新，48 个 App 更新到新版本，Marble Blast Ultra 上游改名 Marble Blast Platinum 并同步新包名，简介全部汉化，更新下载链接逐个 HEAD 实测，全量 588 条无死链）。

添加链接（全能签 → 资源 → 软件源 → 右上角 + → 粘贴）：

```
https://raw.githubusercontent.com/zaile520/quannengqian-source/main/altgallery-quannengqian.json
```

## 来源

聚合以下正规开源源，转换成全能签扁平格式，按包名去重：

- AltGallery（bebound/AltGallery）、AltMaker（RipeStore/altmaker，本轮新增主要来源）
- ztoooooo/sidestore 聚合源（下载链接已去掉 gh-proxy 加速前缀，直连 GitHub）
- KB01111/Sideload-Sources
- SideStore 社区源（SideStore/Community-Source）
- kkkpc/IOSipa-AltGallery、DanielTheManiel/IOS-Repo、Laincat 工具箱（laincat/AltStore，121 条过滤后）、Kahris 游戏移植源、Emily 源及 Nobuyomi、Quill、gterm 等官方单应用源
- 官方单源：AltStore 官方、Provenance、PojavLauncher/Amethyst、iSH、Stremio、PokeMMO、RetroArch、红果独立版、轻松签、Pocket8、Henge、Bluebox、Asabunko、Vessel、Burrito、RandomBlock、DolphiniOS

IPA 下载链接绝大多数直连各项目 GitHub 官方 Release，个别为项目官方 CDN（RetroArch buildbot、ScummVM、Stremio、PokeMMO、Clip、Angel Aura Amethyst、音多、轻松签）。未签名，安装需自备证书。

## 过滤规则

剔除破解/修改版/解锁版（如 Apollo、NeoFreeBird、Unbound、YouProEXTRA、Opaline、Discord/Twitch/Instagram/Twitter 修改版）、改系统配置与沙盒越权工具（Erosion-CN、GestaltX、Facet 等，Facet 剔除是怕覆盖已装的）、虚拟定位、IPA 下载/解密/注入工具、越狱工具、成人内容源。新增条目下载链接已逐个 HEAD 实测可达（失效的 Mangayomi 已剔除）。

## 注意

证书是具体包名型时，签名包名要和证书一致，装之前确认不会覆盖全能签本体。源免费 ≠ 签名免费，掉签照样打不开。部分模拟器需要 JIT 或自备游戏文件。
