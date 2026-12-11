# u32-earth-official-assets

u32-earth 官方资源库：普通目录树组织 3D Tiles、地形、影像、GeoJSON、模型、图标等资源；目录发现走标准清单 `.u32-dir.json`（u32-dir-listing），资源语义走资源自述 `.u32-earth-assets.json`（u32-earth-assets），供 u32-earth 三维地球加载。

库根下有两个并列目录，语义不同：

- `default/` —— **默认资源集**：地形、影像、3D Tiles（含自述的配置型资源）与通用图标/特效/模型/视频
- `cesium-samples/` —— **第三方示例集**：Cesium 官方示例数据（`SampleData`，142 文件 / 41.79MB），整体原样存放、不做裁剪，只补各级清单

## 快速使用

```text
GET https://u32-earth-official-assets.u32.cn/assets/.u32-dir.json
→ 逐级取子目录的 .u32-dir.json 下钻
→ 子目录内有 .u32-earth-assets.json = u32-earth 资源（entries 给出挂接对象的类型与配置）
→ 无自述文件的目录 = 普通导航目录；清单里的 file 条目 = 普通文件资源
```

关键点：**资源目录是黑盒**——库内不给它生成 `.u32-dir.json`，其内部结构不对外暴露，读取端也不下钻。

格式规范全文：u32-earth 仓库 `docs/dev/data-formats/asset-library.md`。

浏览页 `docs/index.html` 渲染目录树（数据来自 `.u32-dir.json`，需经静态服务访问，`file://` 双击会被浏览器拦 fetch）。

## 特性

- **无索引文件**：没有 index.json，目录即结构；清单与自述都是点开头约定文件，不与资源文件混
- 覆盖 3D Tiles / 影像 / 地形 / GeoJSON / 模型 / 图标 / 特效 / 视频，以及 Cesium 官方示例集（`cesium-samples/`）；并记录不托管在本库的在线影像与地形源
- 静态发布，无构建、无后端；资源按原路径发布

## 目录与文件规则

```text
docs/assets/
├── .u32-dir.json                        # 静态目录清单（u32-ls gen-dir-listing 生成）
├── cesium-samples/                      # 第三方示例集（普通导航目录）
│   ├── .u32-dir.json
│   └── SampleData/                      # Cesium 官方示例数据，原样存放
│       ├── .u32-dir.json
│       └── models/ kml/ gpx/ Cesium3DTiles/ …
└── default/                             # 默认资源集（普通导航目录）
    ├── .u32-dir.json
    ├── 3dtiles/                         # 普通导航目录
    │   ├── .u32-dir.json
    │   └── dayanta_3dtiles_20241202/    # 资源目录（黑盒：无自身清单）
    │       ├── .u32-earth-assets.json   # 资源自述（本资源挂接的对象）
    │       └── tileset.json …
    └── imageries/                       # 普通导航目录
        ├── .u32-dir.json
        └── tianditu_geo/                # 配置型资源目录（无实体数据）
            └── .u32-earth-assets.json
```

- `.u32-dir.json`：`u32-ls gen-dir-listing docs/assets --deep --prune-if .u32-earth-assets.json` 生成/更新（覆盖时保留 `created`、刷新 `updated`）；**新增资源后必须重新执行**
  - `--prune-if` = 边界文件机制：含 `.u32-earth-assets.json` 的目录**整体跳过**——不生成其清单、不递归其子目录、资源内部结构不对外暴露
- `.u32-earth-assets.json`：手工维护，单一事实源；**只针对地形 / 影像 / 3D Tiles**（glb、geojson 等普通文件资源不需要，靠扩展名判型）
  - 因资源目录是黑盒，父级清单只把它记为一条 `dir` 条目；改自述内容无需重新生成清单

## 资源自述要点（`.u32-earth-assets.json`）

- 信封：`magic: "u32-earth-assets"`、`version: 1`，`data.entries` 为挂接对象数组，每条 `{ name, description, type, objJson }`
- `type` = u32-earth 场景对象类型名；`objJson` = 该对象序列化 JSON，**与场景序列化结果字段完全一致，不增不减**
- `objJson` 内地址填相对路径（相对本文件所在目录）或在线源绝对地址，如 `{z}/{x}/{y}.png`、`tileset.json`

## 资源概览

| 目录 | 内容 |
|---|---|
| 3dtiles | 大雁塔、Revit 学校 2 个 3D Tiles 资源（CzmTileset，有自述文件指 tileset.json 入口） |
| cesium-samples | Cesium 官方示例集 `SampleData`（142 文件 / 41.79MB）：GLTF 模型、3D Tiles 示例、TopoJSON/GeoJSON、CZML/KML/GPX 示例文档、粒子贴图。原样存放，按扩展名判型，无自述文件 |
| geojson | 天地图 GS 审图号省市县 3 份 GeoJSON 文件（CzmGeoJson，按扩展名判型） |
| gltfs | running_jerry.glb 模型文件；`mltr/` 军事题材模型集合 12 个文件 / 10.40MB（歼-15、导弹、预警机、卫星、舰船、接收站、指挥所等，glb/gltf，按扩展名判型） |
| imageries | 台湾影像瓦片（库内实体）+ 10 个在线/程序化影像源（CzmImagery 配置型） |
| terrains | 台湾地形（库内实体）+ 平球/ion/ArcGIS/Google 4 个配置型（CzmTerrain） |
| misc | `world.jpg`、`czm-wind-jsons/` 风场数据（`wind.json` 全球 4.03MB、`wind-3ms-east.json` / `wind-3ms-east2.json` 台南小区域，CzmWind 的 `windDataUrl` 默认值） |
| effects / icons / videos | 普通文件资源（gif/png/jpg/mp4 等，靠 dir-listing 发现） |

## 站点

- `/` —— 目录结构浏览页（单文件 HTML，fetch 各级 `.u32-dir.json`）
- `/assets/.u32-dir.json` —— 根目录清单，逐级下钻入口
- `/llms.txt` —— 给 AI 读的站点索引与资源库接入指引

## License

仓库自身的清单 / 自述 / 浏览页代码适用 MIT，详见 [LICENSE](LICENSE)。

**第三方资源不适用本仓库的 MIT**，其来源与许可就写在资源自身文件里：

| 资源 | 归属 / 许可位置 |
|---|---|
| 3dtiles | `tileset.json` 的 `asset.generatetool`（osgb2tiles5 / cesiumlab3 @ www.cesiumlab.com） |
| terrains/taiwan | `layer.json` 的 `attribution`（http://www.cesiumlab.com） |
| gltfs/running_jerry.glb | glb 内嵌 `asset.extras`（author / license CC-BY-4.0 / source sketchfab） |
| gltfs/mltr | 项目自制军事题材模型（歼-15、导弹、预警机、卫星、舰船、各站点等），文件内无第三方许可声明 |
| cesium-samples/SampleData | 取自 CesiumGS/cesium 的 `Apps/SampleData`，上游以 Apache-2.0 发布（本库未随附 LICENSE，故此处登记）；其中 `models/Mars/*`（Curiosity / Ingenuity / Perseverance）来源为 NASA/JPL-Caltech |
| geojson | 目录名带审图号（tianditu_GS_2024_0650）；同目录审图号说明文件当前为空文件 |
