# 北京地铁18号线｜三维图件和行人视角

第3页用真实轨道、11站和OSM建筑轮廓定位廊道。第9页把文华路相同坐标拆成用地和建筑、站口与步行网、公园与核查区。第12页定位两个改造片组，第13页把镜头降到1.65米并配局部鸟瞰。第20页把行人视图和原QGIS证据并排。

几何来自EPSG:32650的项目QGIS工程和30块冻结OpenStreetMap快照。全线鸟瞰提取4656个建筑轮廓要素，文华路模型范围提取358个，重点区间提取328个。三维建筑统一展高，层距和宽度是制图表达。厂房、地物、道路的实际高程、材质、街景与公园入口需依据现场。地图计算距离和数量均在原平面GIS中获得。

文华路约32秒动画包含766帧镜头渲染，按全线推进、同址图层升降、候选出口、步行网穿行、文体场地核查顺序生成。人视段采用1.65米镜头，右上角红点对应镜头位置。橙线是基于已入库步行网的核查线，终点为文体场地附近路网代理位置。片中中文采用合成旁白，附中英字幕和独立音轨。

## 编辑与复现

- `line18-spatial-scenes.blend` 为3个可编辑的Blender轴测源场景。各场景保留建筑、步网、地类和案例点位的独立集合。
- `scene-data.json` 是QGIS导出的EPSG:32650坐标、分类和已知点位。`geometry-check.json`记录范围及要素数。
- `render_axo.py` 使用Blender 4.3。其目录下放置 `scene-data.json`，设置 `LINE18_RENDER_CPU=1` 后运行 `blender --background --python render_axo.py`。
- `motion.py` 采用ModernGL透视渲染。将 `scene-data.json`、`motion-narration.wav`、`motion-narration.json` 放在脚本同一目录，建立上一级 `publish`。环境安装ModernGL、NumPy、Pillow、mapbox-earcut、FFmpeg与Noto CJK后可重做动态画面。
- `export_gis.py` 为GIS导出记录。项目原始结构中的输入为 `acceptance/v5/QGIS/line18.gpkg`、`acceptance/v5/复现`、`release/QGIS/文华路站域.gpkg` 及 `story/v8/deliver` 中的重点区间结果。开放地图须保留 © OpenStreetMap contributors 署名。

[OSM资料及许可](https://www.openstreetmap.org/copyright) · [TCULU数据发布页](https://zenodo.org/records/19042096) · [文华路公园项目依据](https://fgw.beijing.gov.cn/gzdt/fgzs/mtbdx/bzwlxw/202410/t20241021_3924340.htm)
