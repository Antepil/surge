# Surge 精选 App 模块

本仓库保存从社区 Surge 规则中筛选出的 12 个 App 模块及对应脚本：
百度网盘、WPS Office、flomo、iLovePDF、Cubox、极简汇率、Trancy、
Gentler Streak、Tripsy、Endel、Wallcraft、PDF Expert。

## 仓库结构

- 仓库根目录的 `*.sgmodule` 是各 App 对应的 Surge 模块。
- `scripts/` 保存模块引用的 JavaScript 脚本。
- 每个模块只保留目标 App 的请求规则和所需 MITM 主机名。
- 脚本均按上游文件原样保存，模块只把 `script-path` 改为本仓库中的相对路径。

由于脚本路径采用 `scripts/xxx.js`，部署时需要把所需的 `.sgmodule` 和整个
`scripts/` 目录一起放到 Surge 的 profile 目录中。Surge 会把相对脚本路径按
profile 目录解析。私有仓库的 Raw 地址不能直接作为免认证的远程脚本地址。

## 模块与脚本

| App | 模块 | 脚本 | 来源 |
| --- | --- | --- | --- |
| 百度网盘 | `baidunetdisk.sgmodule` | `scripts/bdcloud.js` | `chxm1023` 合集 |
| WPS Office | `wps-office.sgmodule` | `scripts/WPS.js` | `chxm1023` 合集 |
| flomo | `flomo.sgmodule` | `scripts/lofo.js` | `chxm1023` 合集 |
| iLovePDF | `ilovepdf.sgmodule` | `scripts/ilove.js` | `chxm1023` 合集 |
| Cubox | `cubox.sgmodule` | `scripts/Cb.js` | `chxm1023` 合集 |
| 极简汇率 | `jijianhuilv.sgmodule` | `scripts/jijianhuilv.js` | `chxm1023` 合集 |
| Trancy | `trancy.sgmodule` | `scripts/trancy.js` | `chxm1023` 合集 |
| Gentler Streak | `gentler-streak.sgmodule` | `scripts/Reheji.js` | `chxm1023` 合集中的 RevenueCat 共享规则 |
| Tripsy | `tripsy.sgmodule` | `scripts/Tripsy.js` | `chxm1023` 合集 |
| Endel | `endel.sgmodule` | `scripts/Endel.js` | `chxm1023` 合集 |
| Wallcraft | `wallcraft.sgmodule` | `scripts/Wall.js` | `chxm1023` 合集 |
| PDF Expert | `pdf-expert.sgmodule` | `scripts/pdfexpert.js` | `Apocalypsor/Rules` |

## 上游来源

- 模块规则：`chxm1023/Script_X`，提交
  `4b1c7bdc209bff68339f5f7f0dc64b25e228f825`，文件 `Collections.sgmodule`。
- 前 11 个脚本：`chxm1023/Rewrite`，提交
  `6f2f319c005ff1ab3eb434ff34849e019269a662`，对应文件已逐字节校验一致。
- PDF Expert：原合集没有该 App 的规则，因此采用独立的
  `Apocalypsor/Rules`，提交 `80adaf21973a4cb5552e5952b5fe22a1d1dcc6d5`，
  文件 `Surge/Script/pdfexpert.js`。

原合集中的 `Calendars` 规则面向 Calendars 日历/计划，不能作为 PDF Expert
规则使用。

## 特别说明

Gentler Streak 使用 RevenueCat 系列共用的 `Reheji.js`。该脚本保持原样，
其中包含多个 RevenueCat App 的映射，Gentler Streak 的映射位于脚本中的
`'Gentler'` 条目。模块保留原合集的两条 RevenueCat 请求规则。

PDF Expert 模块使用 `license.pdfexpert.com` 主机名，并对应独立的
`pdfexpert.js`。这是本次整理中唯一未出现在原合集里的 App。
