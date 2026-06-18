# QGIS + OSM 免费方案 — 粤港澳大湾区青铜遗址项目

> **适合场景**:Mac / Linux / Windows 任意平台用户、零预算、要做严肃学术配图、需要叠加多个开源数据层
> **不输于水经微图的地方**:数据更新快、坐标系透明(WGS84 一致)、免费、可脚本化(批量处理上千个点)
> **输于水经微图的地方**:无国内高德/百度高清影像(用 Google Earth / Bing 卫星补)、无历史影像时间轴、无工程 DXF 智能聚合

---

## 0. 前置知识速览

| 术语 | 一句话解释 |
|---|---|
| **QGIS** | 开源免费桌面 GIS 软件,前身是 Quantum GIS,现在叫 QGIS。功能对标 ArcGIS(基础功能 80% 持平,高级分析 50% 持平),完全免费,Mac/Windows/Linux 都有 |
| **OpenStreetMap (OSM)** | 维基百科式的地图协作项目,全球志愿者编辑。数据免费、可下载、商业友好(ODbL 协议)。**官方坐标系是 WGS84**,全球一致 |
| **Overpass API** | OSM 的查询接口,可以"问"OSM 服务器"给我粤港澳大湾区所有河流"然后拿到原始数据,代替手动框选下载 |
| **QuickOSM 插件** | QGIS 里的图形界面 Overpass 客户端,输入关键词就能拿数据 |
| **XYZ Tiles** | QGIS 直接加载网络瓦片地图作为底图,不需要下载 — 比如直接显示 OSM、Google Earth、Bing |
| **CRS / 坐标系** | 见水经注手册第 0 节。QGIS 默认项目坐标系是 WGS84,跟你下载的 OSM 数据一致,**免坐标转换** |
| **Geopackage (GPKG)** | 比 SHP 更现代的格式,SQLite 内核,所有图层可放一个文件,QGIS 3.0+ 推荐使用 |

---

## 1. 安装 QGIS

### 1.1 Mac 用户(你主力平台)

**推荐:官方安装包(独立 dmg,稳定)**
```
下载: https://qgis.org/downloads/macos/
→ 选 "QGIS macOS Installer" (约 1.5 GB)
→ 下载 .dmg → 双击 → 拖到 Applications
→ 首次启动会要求装 "Additional Python packages",同意
```

**或:Homebrew 安装(开发者更顺)**
```bash
brew install --cask qgis
```
> Homebrew 路径更省心,但版本可能比官网慢一拍。

### 1.2 启动后设置中文
```
Settings → Options → General
→ 勾选 "Override system locale"
→ 选 "简体中文" 或 "zh_CN"
→ OK → 重启 QGIS
```

### 1.3 安装必备插件
```
菜单 → Plugins → Manage and Install Plugins
→ 搜 "QuickOSM" → Install (一键 OSM 数据下载)
→ 搜 "OSM Tools" → Install (OSM 数据处理工具集)
→ 搜 "QuickMapServices" → Install (一键加 XYZ 底图)
→ 搜 "qgis2web" → Install (一键导出 Web 地图,后续接 HiAgent 用)
→ 搜 "TimeManager" → Install (动画时间轴,后期做"考古年代时间动画"用)
```

---

## 2. 加载底图(XYZ Tiles)

### 2.1 QuickMapServices 加卫星图
```
菜单 → Web → QuickMapServices → Settings
→ 切到 "More services" 标签 → 勾 "Enable contrib + extra"
→ Get contributed pack (下载预设的服务列表)
→ 关闭
```

回到主界面:
```
菜单 → Web → QuickMapServices → 选底图
→ Google → Google Satellite (高清卫星)
→ OSM → OSM Standard (标准地图)
→ Bing → Bing Aerial (备选)
```

> ⚠️ Google 卫星图在 QGIS 里加载违反 Google ToS,只是个人学术用没关系;正式发表建议用 Bing 或 ESRI World Imagery(后者免费商用)。

### 2.2 推荐学术底图组合
- **底图**:ESRI World Imagery (QuickMapServices 里有)
- **叠加**:OSM 标注(街道名)半透明
- **重要地标**:手动画箭头/标签

---

## 3. 下载粤港澳大湾区行政边界 + 珠江水系

### 3.1 方法 A:QuickOSM 插件(图形界面,推荐新手)

#### 下载 9+2 城市边界
```
菜单 → Vector → QuickOSM → QuickOSM
→ Key: "admin_level"
→ Value: "6"   (中国:6 级 = 地级市;8 级 = 县区)
→ 区域框选: 在主地图用矩形工具框选粤港澳大湾区
   (范围 21.8-24.0°N, 113.0-115.0°E)
→ Run query
→ 自动加载为临时图层 → 右键 "Make Permanent" 存到硬盘
```

#### 下载河流
```
QuickOSM → Key: "waterway"
→ Value: "river" 或留空 (拿所有水系)
→ 框选范围 → Run query
→ 导出 SHP
```

#### 下载海岸线
```
QuickOSM → Key: "natural"
→ Value: "coastline"
→ 框选 → Run
```

### 3.2 方法 B:Overpass API 直接拉(批量,适合想脚本化)

打开浏览器,直接访问这个 URL(替换坐标范围):
```
https://overpass-api.de/api/map?bbox=113.0,21.8,115.0,24.0
```
会下载一个 OSM XML 文件,巨大(粤港澳大湾区完整 OSM 约 500MB),一般不用。

更好的方式 — 用 Overpass QL 查询具体要素:
```
[out:json][timeout:60];
(
  relation["admin_level"="6"]["boundary"="administrative"](21.8,113.0,24.0,115.0);
  way["waterway"="river"](21.8,113.0,24.0,115.0);
  way["natural"="coastline"](21.8,113.0,24.0,115.0);
);
out body;
>;
out skel qt;
```

粘贴到 https://overpass-turbo.eu → Run → Export → GeoJSON。

### 3.3 方法 C:Geofabrik 预下载(最简单,无 API 折腾)
```
下载: https://download.geofabrik.de/asia/china.html
→ guangdong-latest-free.shp.zip (1.1 GB SHP,解压后约 3 GB)
→ 或 china-latest-free.shp.zip (10 GB,全集)
```

解压后,在 QGIS 里:
```
Layer → Add Layer → Add Vector Layer
→ 选 guangdong-latest-free.shp/gis_osm_waterways_free_1.shp
→ 自动按属性筛选 "fclass = 'river'"
```

> Geofabrik 数据**已经做过坐标投影**(WGS84 / EPSG:4326),直接可用。

---

## 4. 加载青铜遗址数据(本数据集)

### 4.1 加载 SHP
```
Layer → Add Layer → Add Vector Layer
→ 选 /root/gba-bronze-sites/gba_bronze_sites.shp (Wen 的 mac 上: ~/Downloads/gba-bronze-sites/...)
→ OK
```
加载后地图上会出现 25 个彩色点,默认是 QGIS 自动配色。

### 4.2 按文化分组配色
```
右键图层 → Properties → Symbology
→ 顶部下拉: Categorized
→ Column: culture  (字段)
→ Classify → 自动生成 6 类
→ 双击色块选配色:
   石峡文化      → 红 (#E63946)
   浮滨文化      → 橙 (#F4A261)
   咸头岭文化    → 蓝 (#2A9D8F)
   环珠江口      → 青 (#264653)
   独立(岭南)   → 紫 (#6A4C93)
   青铜时代(香港)→ 金 (#E9C46A)
→ OK
```

### 4.3 按时代(早晚)做渐变色
```
Symbology → Graduated
→ Column: BCE_S  (era_bce_start, 公元前起)
→ Mode: Natural Breaks (Jenks)
→ Classes: 5
→ Color ramp: RdYlBu 反向(红=早,蓝=晚)
→ OK
```
效果:**越红越早**(石峡、咸头岭)、**越蓝越晚**(战国、汉)。一眼能看出时空分布。

### 4.4 显示标签(只显示重要遗址)
```
Labels 标签 → Single Labels
→ Value: name_zh
→ 勾 "Show all labels" 但 Size: 8, Buffer: 白色描边
→ 进阶: Rule-based labeling → 加规则 "全国重点文物保护单位" 才显示,其他点浮动显示
```

---

## 5. 缓冲区分析(5km 文化辐射)

学术上常见:青铜遗址周围 5km 是"日常活动圈",做缓冲区叠加可看文化影响范围。

```
菜单 → Processing → Toolbox
→ 搜 "buffer" → 双击 "Buffer"
→ Input layer: gba_bronze_sites
→ Distance: 5000  (米,5 km)
→ Segments: 16
→ Dissolve: 勾选(合并重叠的)
→ Run
```

得到一个 5km 缓冲区多边形图层,**叠加到地图上能看到遗址群分布热点**(粤东浮滨、珠三角中北部、深圳-香港海岸线)。

---

## 6. 出图(论文用)

### 6.1 新建版面
```
Project → New Print Layout
→ 名字: 大湾区青铜遗址分布图
→ 加页: A3 横向(420 × 297 mm)或自定义 16:9
```

### 6.2 添加地图
```
左侧工具栏 → Add Map
→ 框出地图区域
→ 在右侧 Item Properties:
   - Scale: 1:2000000 (湾区)
   - 勾选 "Lock layers" (锁住图层状态)
   - 勾 "Draw map grid" 加经纬度网格
```

### 6.3 添加图例 + 比例尺 + 指北针
```
Add Legend → 在地图下方放
→ 勾 "Auto update" → 显示当前可见图层
Add Scale Bar → 右下角
→ 选 "Single Box",单位 km
Add North Arrow → 右上角
Add Label → 标题 "粤港澳大湾区青铜时代遗址分布图(公元前 5000 - 221 年)"
```

### 6.4 导出
```
Layout → Export as Image (PNG, 300 dpi)
Layout → Export as PDF (矢量,论文用)
Layout → Export as SVG (Illustrator 可继续编辑)
```

---

## 7. 进阶(可选):做时间动画

青铜遗址有 `era_bce_start` 字段,可以做"时空演化动画":
```
菜单 → Plugins → TimeManager → Toggle
→ Add Layer → 选 gba_bronze_sites
→ Start: BCE_S
→ End: BCE_E
→ Time frame size: 500 years
→ Play → 看动画效果
→ Export Video → MP4
```

答辩时放这个动画,讲"3 万年前 → 浮滨 → 屋背岭 → 战国"时空演变,效果很炸。

---

## 8. 进阶(可选):导出 Web 地图,接 HiAgent

### 8.1 qgis2web 一键导出
```
菜单 → Web → qgis2web → Create web map
→ 选 OpenLayers 3 / Leaflet
→ 勾 "Export to folder"
→ Run
```

输出一个 HTML + JS 包,直接可以部署到任何 web 服务器:
```
Wen 的 VPS:~/gba-map/index.html
→ 用之前的水经注数据上传方法把目录传上去
→ 或用 cloudflared tunnel 临时公开:
   cloudflared tunnel --url http://localhost:8000
```

### 8.2 接 HiAgent 插件
火山引擎 HiAgent 平台可以加 HTTP 端点工具:
- 工具名:`get_nearby_sites`
- 端点:`https://your-tunnel.trycloudflare.com/api/sites?lat=X&lon=Y&radius=10`
- 参数:用户输入文物名 → 工具 → 返回最近 5 处遗址 + 简介
- HiAgent 配置详见火山平台官方文档(任务 4)

---

## 9. QGIS 项目文件存档

把整个工程打包:
```
Project → Save As → gba-bronze-sites.qgz
→ 包含所有图层路径、数据源链接、样式
→ 提交到 GitHub: 私有仓库 hermes-agent-lab
```

下次打开,所有图层自动重新加载,不用重新配置。

---

## 10. 常见坑

| 坑 | 表现 | 解决 |
|---|---|---|
| QuickOSM 框选没数据 | OSM 在中国区域数据稀疏 | 改用 Geofabrik 下载 + 筛选 |
| 中文标注乱码 | OSM 文件编码问题 | Layer → Properties → Source → 编码选 UTF-8 |
| 加载 SHP 提示"缺少 .prj 文件" | 坐标系未知 | Layer → Properties → Source → Assign CRS 选 WGS84 |
| 导出 PDF 字体丢失 | 中文显示方框 | Layout → 字体全部换 "Source Han Sans CN" 或 "Noto Sans CJK" |
| 缓冲区不出现 | 距离单位错了 | 确认 Project CRS 是 EPSG:4326 (用度) 或改用 Projected CRS (米) |
| 性能卡顿 | 同时加载几十个图层 | Layer → Group → 折叠不用的图层;关掉实时渲染 |

---

## 11. 资源链接

- QGIS 官网:https://qgis.org
- QGIS 文档(中文):https://docs.qgis.org/3.34/zh-Hans/docs/index.html
- QuickOSM 文档:https://docs.3liz.org/QuickOSM/
- Overpass API 文档:https://wiki.openstreetmap.org/wiki/Overpass_API
- Geofabrik 下载:https://download.geofabrik.de
- QGIS 中文社区:https://www.osgeo.cn
- YouTube 教程:搜 "QGIS tutorial 中文" 大量实战

---

## 12. 输出物清单(本项目)

| 文件 | 工具 | 用途 |
|---|---|---|
| `gba-bronze-sites.qgz` | QGIS 项目 | 工程存档,GitHub 提交 |
| `大湾区遗址分布图.pdf` | Print Layout | 论文配图 |
| `大湾区遗址分布图.png` | Print Layout 300dpi | 答辩 PPT |
| `大湾区遗址时间动画.mp4` | TimeManager | 答辩动画 |
| `web-map/` | qgis2web | 后续接 HiAgent demo |

---
