# lx-music-source-latest

## 源合集（单链接清单）

```text
https://gh-proxy.org/raw.githubusercontent.com/zhangzong1314/lx-music-source-latest/main/sources.json
```

- 返回 9 个音源的名称 + 地址（2026-12-29 实测更新）
- 字段：`name` / `updated` / `list[].name` / `list[].url`
- 手机访问受限时，给 `url` 加前缀 `https://gh-proxy.org/` 即可

## 本次更新说明

已剔除实测不可用的源（后端 404/403/502/超时或只返回试听片段）：

- QDY 全豆要、长青 ChangQing、幻音 HuanYin、HelloWorld、非常道 FeiChangDao、星海 XingHai

新增实测可用的源：

- 仓库音源整合 All in One（kw/kg/tx/wy 全部出完整音频）
- 豆包定制 DouBao（kw 可用）、HYWmusic（wy 可用）、BeYourDreams 融合源（kw 可用）

## 注意

- 酷我等平台对部分 VIP 曲目只返回 11 秒引导音频，属于平台限制，与音源无关。
- 请勿导入来源不明的脚本（部分脚本被作者标注含恶意逻辑）。