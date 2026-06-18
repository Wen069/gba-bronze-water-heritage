# 粤港澳大湾区青铜时代遗址数据集

> 配套 **《粤港澳大湾区青铜文物数据化管理展示与文化价值研究》** 数字人文 + GIS 项目
> 数据汇编:2026-06-18

---

## 1. 文件清单

| 文件 | 用途 | 工具 |
|---|---|---|
| `gba_bronze_sites.csv` | Excel 直接打开(UTF-8 with BOM) | Excel / Numbers / Google Sheets |
| `gba_bronze_sites.shp` (+ .shx + .dbf + .prj) | ArcGIS / QGIS 拖入即用 | ArcGIS, QGIS, MapInfo |
| `gba_bronze_sites.geojson` | Web 地图 / Mapbox / QGIS / Kepler.gl | Mapbox, Leaflet, Kepler.gl, QGIS |
| `README.md` | 本文档 | 任意文本编辑器 |

坐标系:**WGS84** (EPSG:4326) — 通用坐标系,不是 GCJ-02 火星坐标也不是百度 BD-09。
国内正式出版/学术用 WGS84,跟 OSM/Google Maps 一致;如果要换 GCJ-02 火星坐标或 BD-09,可直接用 [coordtransform](https://github.com/wandergis/coordtransform) 库批量转。

---

## 2. 数据规模

| 范围 | 数量 |
|---|---|
| 大湾区 9+2 城市内 | **22 处** (含香港 9 处、深圳 3 处、珠海 2 处、广州 1 处、惠州 1 处、东莞 3 处、佛山 3 处) |
| 大湾区外参考点 | **3 处** (韶关石峡、揭阳虎头埔、潮州联饶) |
| **合计** | **25 处** |

**注**:中山 / 江门 / 肇庆 / 澳门暂未列入代表性遗址 — 这几地的青铜时代遗址公开资料较少,需后续补充(详见 §5)。

---

## 3. 字段说明

| 字段 | 含义 |
|---|---|
| `sid` | 站点 ID。格式 `<城市代号><序号>`,代号含义: SZ=深圳 GZ=广州 HZ=惠州 DG=东莞 FS=佛山 ZH=珠海 HK=香港 SG=韶关 JY=揭阳 CZ=潮州 |
| `name_zh` / `name_en` | 中文 / 英文名 |
| `era` | 时代(商代 / 西周 / 春秋 / 战国 / 青铜时代 / 新石器晚 等) |
| `era_bce_start` / `era_bce_end` | 公元前起止年。`-1` 表示不确定 |
| `culture` | 所属考古学文化(石峡文化 / 浮滨文化 / 咸头岭文化 / 独立) |
| `site_type` | 遗址类型:沙丘遗址 / 山岗遗址 / 贝丘遗址 / 墓地 / 窑址 |
| `province / city / district` | 行政区 |
| `lat / lon` | WGS84 经纬度 |
| `coord_source` | 坐标来源。`Wikipedia` = 维基百科直接抓取的精确坐标;`Nominatim` = OSM 公开 geocoder 自动定位;`估算` = OSM 无该具体地名,按乡级行政中心估算 |
| `coord_accuracy_m` | 坐标估算精度(米)。50m ≈ 维基精确;300-800m ≈ Nominatim 乡级;1500-2000m ≈ 估算 |
| `has_bronze` | 是否出土青铜器: `是` / `否` / `少量` / `待考` / `关联`(指关联文化其他遗址有出土) |
| `bronze_artifacts` | 已知的青铜器种类 |
| `protection_level` | 保护级别:全国重点 / 省级 / 市级 / 法定古迹(港) |
| `discovery_year` / `excavation_year` | 发现 / 发掘年份,`-1` 表示不详 |
| `is_gba` | 是否在大湾区内: `Y` / `N` |
| `significance` | 学术意义 |
| `source_url` | 数据源链接 |

---

## 4. 已知数据局限 & 改进方向

### 4.1 缺数据的城市

| 城市 | 现状 | 建议补充方向 |
|---|---|---|
| **中山** | 暂无突出遗址公开坐标 | 五桂山新石器-青铜早期遗址需查 |
| **江门** | 零星遗址,缺坐标 | 台山 / 新会 / 恩平考古报告 |
| **肇庆** | 暂无 | 端溪 / 松山墓葬等 |
| **澳门** | 暂无 | 黑沙(Coloane)、路环相关遗址 |

### 4.2 坐标精度参差

- **高精度**(≤ 100m):屋背岭 — 来自维基百科 Wikidata
- **中等精度**(300-500m):咸头岭、石峡、宝镜湾、横岭山、香港系列 — 来自 Nominatim 乡级定位
- **低精度**(1500-2000m):浮扶岭、鹤地山 — OSM 无该具体地名

如要做严肃学术地图,**所有"估算"标记的坐标建议回查考古简报原文**或用高德/百度地图拾取后做坐标系转换(WGS84 → GCJ-02 / BD-09)。

### 4.3 未涵盖的字段

后续可以加入:
- C14 测年数据(实验室、年代区间、校正值)
- 出土文物图片(GitHub LFS 托管)
- 3D 扫描 / 多视角照片
- 参考文献(考古简报、报告、论文)
- 现存博物馆(藏品归属、收藏地)

---

## 5. 学术资源(查证用)

| 类型 | 入口 |
|---|---|
| 香港考古资料系统 | https://hkaas.amo.gov.hk |
| 香港古物古迹办事处 | https://www.amo.gov.hk |
| 广东省文物考古研究所 | 历年《广东省文物考古研究所集刊》 |
| 国家文物局 不可移动文物数据 | http://www.ncha.gov.cn |
| 中文权威 | 维基百科 + 百度百科 + 各遗址地方志 |

---

## 6. 引用方式

如在论文 / 报告 / 项目中使用本数据集,请注明:

> 青铜遗址坐标汇编自公开考古资料(百度百科、维基百科、香港 AMO、各地文物局)及 OpenStreetMap Nominatim 公开地理编码服务,数据汇编日期 2026-06-18。
> 坐标系:WGS84 (EPSG:4326)。
> 数据共 25 处,其中 22 处位于粤港澳大湾区内。

---

## 7. 数据样例

```csv
sid,name_zh,era,culture,lat,lon,is_gba
HK01,南丫岛深湾遗址,青铜时代,青铜时代(香港),22.21667,114.13333,Y
SZ01,屋背岭遗址,商周,独立(岭南商时期文化),22.599775,113.993744,Y
HZ01,横岭山先秦墓地,商周,岭南青铜(缚娄古国关联),23.16379,114.27976,Y
SG01,石峡遗址,新石器-青铜(4叠层),石峡文化(命名地),24.67054,113.57906,N
```

---

## 8. 在 QGIS 里加载步骤(简要)

1. 打开 QGIS → Layer → Add Layer → Add Vector Layer
2. 选择 `gba_bronze_sites.shp` (注意 .shp + .dbf + .shx + .prj 必须在同一目录)
3. 右键图层 → Properties → Symbology → Graduated,按 `BCE_S` 字段配色(越早越红/越晚越蓝)
4. 在底图菜单加载 OSM Standard 或 Google Satellite,叠加查看
5. 加一个缓冲圈(Buffer):Processing Toolbox → Buffer → distance 5km,显示 5km 文化辐射范围

完整图文操作手册见同目录的 `qgis_manual.md`(对应任务 3)。
