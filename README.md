# 临沂市技师学院 · 可步行的新校区

[南门起步](https://2292576833.github.io/linyi-campus-tour/?v=walk30)　·　[走入信息工程系](https://2292576833.github.io/linyi-campus-tour/?place=computing&door=1&walkin=1)　·　[西区餐厅东侧二楼入口](https://2292576833.github.io/linyi-campus-tour/?place=canteen&door=2)　·　[南门航拍](https://2292576833.github.io/linyi-campus-tour/?scan=flyin)　·　[体育馆内](https://2292576833.github.io/linyi-campus-tour/?scan=sportin)

从南门开始，按 W 前行，鼠标拖动环视，手机用左下摇杆。也可按「走进校园」和「步行去信息工程系」跟随路线。到楼内可以沿楼梯上行，也可点「上楼」「下楼」或按 PageUp / PageDown。沿楼层走廊穿过打开的教室门，就能在座位间自由走动。「楼宇导览」中点「到门口」可快速换到其他建筑。

## 实景与空间

共 31 处高斯模型。[建模出处、尺寸和待核项](https://2292576833.github.io/linyi-campus-tour/evidence.html)　·　[逐段训练记录](https://2292576833.github.io/linyi-campus-tour/evidence.html#scans)　·　[短视频时间点](https://2292576833.github.io/linyi-campus-tour/evidence.html#clips)

其中 21 段用校方影片做多视角训练，来自学院发布的[新校区实景影像](https://www.lyjsxy.com/a/4033/248/2044954940740755457.html)。另有两组航拍辅助训练。南门组使用四个机位，北庭组使用两个机位。片中有定帧，已按实际视角去重。南门组有 3,049 个跨机位匹配点，北庭组仅 8 个，深度很大程度上依赖建筑尺寸和地面估算。其余模型来自现场照片投影和几何表面采样。

在「校园地图」选择[南门上空](https://2292576833.github.io/linyi-campus-tour/?scan=flyin)、[校训广场](https://2292576833.github.io/linyi-campus-tour/?scan=plazaair)、[图书馆北庭](https://2292576833.github.io/linyi-campus-tour/?scan=airnorth)或[西北教学区](https://2292576833.github.io/linyi-campus-tour/?scan=quad)，点「步行漫游」落到步道。接近取景位置并看向拍摄方向时，实拍训练结果自动进入画面。离开有效范围后可继续行走，几何和未拍到的室内依据资料估算。「调机位」可查看附近的实拍位置和下载已加载的模型。

本页为非官方三维导览。16 栋教学、实训和餐饮建筑开设了 20 个可直接跨入的入口，另有 22 个入口连接独立室内场景。室内示意、楼层细分、机位、个别建筑对应关系和部分尺度依据公开建设记录、校方影像及现场观察估算。信息工程系两翼同属一系，教学楼按五层处理，西区餐厅主入口与外楼梯位于东侧，二楼售餐窗口位于北侧。楼间未设置已否认的玻璃连廊。请以校园现场和学校公布的资料为准。

步行场景将可见物体转换为带纹理和方向的高斯表面单元，碰撞边界单独计算。实拍训练的高斯椭球和步行场景共用相机，按深度排序并读取同一深度缓冲，可导出 PLY。浏览器使用 WebGL 2。首次打开按段下载程序、几何和材质，之后只会按需获取实景。高斯点数据不含原视频、声音或个人拍摄的原始文件。学校名称和标识仅用于辨识，相关权益归原权利人所有。

## 逐楼导览与室内研究

[打开三维总图](https://2292576833.github.io/linyi-campus-tour/district.html)　·　[查看教室对照](https://2292576833.github.io/linyi-campus-tour/district.html#tab=detail)　·　[走进六人间全景](https://2292576833.github.io/linyi-campus-tour/room.html)

从楼宇导览或校园地图选择「逐楼剖视」。点楼层查看模型，在剖视图点房间或选择「走进本层」进入步行模式。按住鼠标左键拖动环顾，WASD 行走，Q 隐藏或恢复鼠标，Esc 回到剖面。手机单指拖动环顾，左下方摇杆移动。六人间是独立的四点全景，可以自动参观。

- 33 项建设记录，另附 1 条待核线索。分区图与建设编号只作为图面参考，校内名称和原漫游编号单独处理。
- 31 栋可切换楼层的建筑，共 137 个地上层位。4 栋层数来自[规划许可原件](https://xzsp.linyi.gov.cn/info/1525/13564.htm)，2 栋采用早期方案，25 栋层数为图面估读。地下车库、换热站和待核附记未推定室内层数。
- 行政楼、图书馆、礼堂和西区餐厅外包长、宽、高按规划尺寸校准。立面、景观和标高为模型推定。室内房号、分隔与布置未按竣工图实测，不用于实地定位。教室和六人间是独立样例，未确定楼栋和实际楼层。
- 新增四组 Blender 原生场景。图面用 Three.js 交互展示，细节图和全景由 Cycles 渲染。个人投稿仅作造型参考，公开版不附原片。

## Blender 图册与日照

[场景图册](https://2292576833.github.io/linyi-campus-tour/gallery.html)　｜　[教室与南门的五时段对照](https://2292576833.github.io/linyi-campus-tour/lighting.html)

点地点名称旁的介绍按钮，选择图片右下角的“查看 Blender 渲染”。图册按地点打开。在室内可切换主视角、侧视角和近景。画面旁的场景号和帧号对应 Blender 工程，支持放大、左右键和滑动切图。也可以从操作指南进入图册或光影对照。

室外、室内和可驾驶轿跑的几何体、曲线、材质和实例均在 Blender 中处理过。主体结构由 Three.js 程序化生成后转入 Blender，车辆和细部使用 Blender Python 创建，局部陈设使用下文列明的开放素材。图册由 Cycles 渲染。网页以适合浏览器的网格、纹理和着色器实时显示同一校园，光照和细节精度会有差异。

## 校园试驾

[直接开车](https://2292576833.github.io/linyi-campus-tour/?v=campus12&drive=1)　·　[观察车身](https://2292576833.github.io/linyi-campus-tour/?v=campus12&drive=6&view=car&light=afternoon)　·　[进入驾驶舱](https://2292576833.github.io/linyi-campus-tour/?v=campus12&drive=1&view=cabin)　·　[夜间开灯](https://2292576833.github.io/linyi-campus-tour/?v=campus12&drive=3&light=night)

在室外点「校园试驾」或按 C 上车。W 前进，S 制动后倒车，A 和 D 转向，空格刹车。V 在跟车、驾驶舱和外观间切换。鼠标按住左键拖动环视，滚轮调整距离，X 恢复当前机位。J 切换灯光，N 换一条路，R 回到本段起点，E 或 Esc 停车下车。手机可以同时按住方向键和前进或倒车键。选「换路」可切换六处起点。路线、车速与灯光为交互演示设定。

车辆在 Blender 中按[2024 款小米 SU7 的车身尺寸](https://www.autohome.com.cn/6962/20452/44/Section.html?pvareaid=101504)和[小米对外观与座舱的介绍](https://www.mi.com/uk/discover/article/?id=4042)建立曲面。另参照汽车之家[前脸](https://www.autohome.com.cn/cars/imgs-6962-59881-1-11974/10433730.html)、[正侧面](https://www.autohome.com.cn/cars/imgs-6962-59881-1-11974/10433728.html)、[车尾](https://www.autohome.com.cn/cars/imgs-6962-65768-1-11974/10905658.html)及[驾驶位](https://www.autohome.com.cn/cars/imgs-6962-59881-10-4005/10116901.html)的实拍。网页中的车辆为自行建模的非官方示意，使用虚构的 LY-01 标识。车辆仅供虚拟校园内体验，并不表示学院实际配车、道路开放状况或品牌合作。

## 观察光线与造型

用右上角的太阳按钮切换光照。建议将[教室晴昼](https://2292576833.github.io/linyi-campus-tour/?v=campus12&place=foundation&inside=1&view=close&light=day)和[教室斜阳](https://2292576833.github.io/linyi-campus-tour/?v=campus12&place=foundation&inside=1&view=close&light=afternoon)放在同一机位对照，查看高窗投影、桌面木纹与坐垫包边。

[南门校名石](https://2292576833.github.io/linyi-campus-tour/?v=campus12&place=gate&view=close&light=afternoon)和[广场长椅](https://2292576833.github.io/linyi-campus-tour/?v=campus12&place=axis&view=close)也提供了近景。校名立体字、弯曲的扶手和椅架、轮毂及绿篱叶簇在 Blender 5.3 中制作后导回 Three.js。网页使用实时渲染，灯光方向与色温为美术设定。

[查看全部楼宇](https://2292576833.github.io/linyi-campus-tour/?v=campus12&buildings=1)　·　[循环参观室内](https://2292576833.github.io/linyi-campus-tour/?v=campus12&rooms=1&loop=1)

## 近看室内

进入房间后按 V，在“调机位”里选“近看细节”。40 个室内场景都留出了近景机位，画面停稳后仍可自由走动。选择下面的链接也可直接进入。

[教室桌椅](https://2292576833.github.io/linyi-campus-tour/?place=foundation&inside=1&view=close) · [车身与举升架](https://2292576833.github.io/linyi-campus-tour/?place=auto&inside=1&view=close) · [宿舍床铺](https://2292576833.github.io/linyi-campus-tour/?place=dorm08&inside=1&view=close) · [公寓会客区](https://2292576833.github.io/linyi-campus-tour/?place=dorm05&inside=1&view=close) · [实训工位](https://2292576833.github.io/linyi-campus-tour/?place=maker&inside=1&view=close) · [音乐教室](https://2292576833.github.io/linyi-campus-tour/?place=music&inside=1&view=close)

- 鼠标移到按钮和屏幕边缘时视角保持不动。只有按住左键拖动或主动开启连续环视才会转头。连续环视时用中心点瞄准，左键互动，右键、Esc 或 Alt 释放。浏览器不支持指针锁定时可以按住左键反复拖动。
- 进入房间或按 G 切入步行后，可点击地面自动绕开桌椅、花坛等障碍，按 Esc、移动键或轻点“停止行走”可停下。转头灵敏度、移动速度、手机拖动方向都能在“调机位”中修改。
- 按 X 或在“调机位”中选择“扶正画面”恢复水平。需要保持地面朝下时选择“保持直立”。按 L 恢复左键自由转头。视角翻转不改变建筑、家具和地面的通行边界。
- 参考[基础部阅卷现场](https://www.lyjsxy.com/a/4033/318/2070333203122057218.html)调整了单侧高窗、木框椅和明装管线。[礼堂活动照片](https://www.lyjsxy.com/a/4033/455/2120033634064277505.html)用于比对座椅、浅色椅套和舞台侧幕。[技能月影像](https://www.lyjsxy.com/a/4033/479/2128743880035262466.html)用于比对中餐摆台室的桌布与椅套。
- 压弯椅背、软包坐面、床品、窗帘、器皿、车身和轮胎采用曲面模型。木饰面、棉织物、皮革、石材等按表面尺寸铺贴，并结合粗糙度、凹凸和室内灯光计算高光。室内窗景由模型渲染，在切换场景或光线时更新，使用近似视差。室内装修、窗外景观与楼层为美术示意。

## 建筑材质与光照

点右上角的太阳图标，在 06:00 至 21:00 之间拖动时间条，或轻触晨光、晴昼、斜阳、晚霞、夜景。日照与开灯时间为演示效果，适合比较同一机位在不同光线下的样貌。机位收藏也会保留所选时间。

- [主楼斜阳](https://2292576833.github.io/linyi-campus-tour/?place=admin&light=afternoon) · [教学楼幕墙](https://2292576833.github.io/linyi-campus-tour/?place=maker&time=16:10) · [公寓栏杆](https://2292576833.github.io/linyi-campus-tour/?place=dorm&light=morning) · [教室窗影](https://2292576833.github.io/linyi-campus-tour/?place=foundation&inside=1&time=16:30) · [图书馆夜景](https://2292576833.github.io/linyi-campus-tour/?place=library&light=night)
- 近看可见石材分缝、门套、檐下格栅、排水沟、台阶止滑条和窗扇。均衡及以上画质会在近处为视野中主要的玻璃立面计算校园倒影。高清与超清还会渲染部分室内地面的反射。流畅模式使用简化反射，缩短细部显示距离。
- 光影取材于[校园影像](https://www.lyjsxy.com/a/4033/248/2044954940740755457.html)中的横向窗带、浅色外墙与门廊照片。夜间照明、材质纹理和近景构造由程序模拟。

## 从门口走进校园

打开 [楼宇导览](https://2292576833.github.io/linyi-campus-tour/?buildings=1) 或按 B。选择“到门口”后，用 W、方向键或手机摇杆向前走。靠近时自动门打开，可以直接从门外看到室内。转身走出即可回到同一个入口。轻点入口标记也能朝门口走。点楼宇图片可以直接进屋，点下方楼名可以看建筑外观。

- 模型有 36 处可进入的楼宇、侧楼与服务亭，设置 41 个室外入口和 4 条楼内通道，共 40 个室内场景。教学侧楼、学生公寓、东西区餐厅和南门服务亭均设有入口。图书馆有南北门，礼堂和西区餐厅也设有侧门。
- 可在室内尝试 82 项操作。点金色标记或下方按钮，也可用数字键 1 到 3。打开“自由弹奏”后，数字键 1 到 8 对应琴键。已到访的楼宇保存在本机浏览器里。
- [室内巡游](https://2292576833.github.io/linyi-campus-tour/?rooms=1&loop=1) 用 4 分 30 秒展示 40 个空间。[校园宣传路线](https://2292576833.github.io/linyi-campus-tour/?tour=1&loop=1) 用 100 秒展示 17 段镜头。
- 可直接从 [基础教学楼门口](https://2292576833.github.io/linyi-campus-tour/?place=foundation&door=1)、[音乐教室](https://2292576833.github.io/linyi-campus-tour/?place=music&inside=1)、[鲁菜工坊](https://2292576833.github.io/linyi-campus-tour/?place=cook&inside=1) 或 [新能源展台](https://2292576833.github.io/linyi-campus-tour/?place=energy&inside=1) 开始。

从基础课教室、家庭服务室、中餐摆台室和电商实训室的标记门还可分别走进 [厚德楼 402](https://2292576833.github.io/linyi-campus-tour/?place=de402&inside=1)、[A8 音乐厅](https://2292576833.github.io/linyi-campus-tour/?place=a8&inside=1)、[尚美工社](https://2292576833.github.io/linyi-campus-tour/?place=teahouse&inside=1) 和 [电商实训大厅](https://2292576833.github.io/linyi-campus-tour/?place=commerce&inside=1)。参考了[基础部报道](https://www.lyjsxy.com/a/4033/318/2070333203122057218.html)、[音乐会现场](https://www.lyjsxy.com/a/4033/408/2103108088713822209.html)和[校园参观图集](https://www.lyjsxy.com/a/4033/442/2115288183796670465.html)。

每个入口连接一个代表性室内场景，楼号、分区、床位和场景功能为创作示意。漫游范围为模型中的校园楼宇，不含远景城市建筑，未逐层复原。实景和活动原图的权利属于原发布者。

## 六处细节机位

在校园地图下方选择照片进入细节机位，用前后箭头顺序切换。点击地图中的编号或地点列表，可返回主路线。

[技能作品展](https://2292576833.github.io/linyi-campus-tour/?place=exhibit) · [镜池荷影](https://2292576833.github.io/linyi-campus-tour/?place=lotus) · [图书馆北庭](https://2292576833.github.io/linyi-campus-tour/?place=courtGarden) · [滨水步道](https://2292576833.github.io/linyi-campus-tour/?place=riverside) · [林荫车棚](https://2292576833.github.io/linyi-campus-tour/?place=bikes) · [东区篮球场](https://2292576833.github.io/linyi-campus-tour/?place=basket)

在技能展点击金色互动按钮或按 E，启动展台和成对齿轮，再次操作即可停止。手机单指拖动环视，双指捏合缩放，步行时可同时拖动左侧摇杆。

## 参考资料与资源

- [学院官网](https://www.lyjsxy.com/) · [学院简介](https://www.lyjsxy.com/a/4032/376/1948185596254515201.html) · [校园文化](https://www.lyjsxy.com/a/4024/505/1948185595822501890.html) · [新校区实景](https://www.lyjsxy.com/a/4033/248/2044954940740755457.html)
- [建设工程规划](https://xzsp.linyi.gov.cn/info/1525/13564.htm) · [规划公示](https://www.thepaper.cn/newsDetail_forward_27463489) · [体育馆赛事](https://www.lyjsxy.com/a/4033/379/2092454843372867586.html)
- [学院报到指南中的实景](https://www.lyjsxy.com/a/4033/375/2091085079425650689.html) 与 [校园影像](https://www.lyjsxy.com/a/4033/248/2044954940740755457.html) 用于核对礼堂、餐厅、图书馆和广场。
- [河东融媒公布的总平图](https://www.thepaper.cn/newsDetail_forward_27463489)、[地块现状与区位](https://xzsp.linyi.gov.cn/info/1462/15623.htm) 与 [招生简章中的建筑效果图](https://linyi.dzwww.com/edu/news/hot/202506/t20250612_16070033.htm) 为分区、水道、东侧斜边和建筑轮廓提供参考。未采用实测地形高程。
- [基础部新址教学活动](https://www.lyjsxy.com/a/4033/318/2070333203122057218.html)、[智能制造实训工位](https://www.lyjsxy.com/a/4033/437/2113561996221227009.html)、[企业第一课](https://www.lyjsxy.com/a/4033/448/2117420837975486466.html) 提供采光、管线、隔板、地面标线和讲台参考。
- [商务管理系校园远景](https://www.lyjsxy.com/a/4033/402/2100838648076845058.html)、[学院礼堂讲座](https://www.lyjsxy.com/a/4033/455/2120033634064277505.html) 和 [鲁网运动会图集](https://linyi.sdnews.com.cn/zwdt/202610/t20261004_4748262.htm) 提供中轴、舞台和运动场参考。
- [技能月活动](https://www.lyjsxy.com/a/4033/479/2128743880035262466.html)、[赛事照片](https://linyi.dzwww.com/edu/news/hot/202608/t20260826_18055786.htm) 及 [校园开放日](https://www.lyjsxy.com/a/4033/442/2115288183796670465.html) 用于构思展车、场馆、实训空间。展示中的转台和齿轮传动是为互动设计的场景。
- Three.js 0.180.0，MIT 许可。Noto Serif SC 子集，SIL Open Font License 1.1。许可全文随网页内嵌。
- 天空与地表使用 Poly Haven 的 [Kloofendal](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky)、[Kloppenheim 06](https://polyhaven.com/a/kloppenheim_06_puresky)、[Aerial Grass Rock](https://polyhaven.com/a/aerial_grass_rock)，采用 [CC0](https://polyhaven.com/license)。

## 材质来源

室内外表面的颜色、法线和粗糙度贴图由下列 [Poly Haven 的 CC0 资源](https://polyhaven.com/license)压缩打包。纹理根据模型尺度调色，用于表现材质类别。学院的实际施工选材以现场为准。

- [Oak Veneer 01](https://polyhaven.com/a/oak_veneer_01) · Jenelle van Heerden
- [American Walnut Veneer](https://polyhaven.com/a/american_walnut_veneer) · Jenelle van Heerden
- [Cotton Jersey](https://polyhaven.com/a/cotton_jersey) · colormass、Rico Cilliers
- [Waffle Pique Cotton](https://polyhaven.com/a/waffle_pique_cotton) · colormass、Rico Cilliers
- [Leather White](https://polyhaven.com/a/leather_white) · Rob Tuytel
- [Terrazzo Tiles](https://polyhaven.com/a/terrazzo_tiles) · Amal Kumar
- [Smooth Concrete Floor](https://polyhaven.com/a/smooth_concrete_floor) · Dimitrios Savva
- [Metal Plate](https://polyhaven.com/a/metal_plate) · Rob Tuytel
- [Granite Tile 03](https://polyhaven.com/a/granite_tile_03) · Charlotte Baglioni
- [Clean Asphalt](https://polyhaven.com/a/clean_asphalt) · Dimitrios Savva
- [White Plaster 02](https://polyhaven.com/a/white_plaster_02) · Rob Tuytel
- [Brushed Concrete](https://polyhaven.com/a/brushed_concrete) · Dario Barresi、Dimitrios Savva

## Blender 优化与细节机位

[桌上摊开的制图课本](https://2292576833.github.io/linyi-campus-tour/?v=campus12&view=page&light=afternoon)　·　[基础课教室书架](https://2292576833.github.io/linyi-campus-tour/?v=campus12&view=shelf)　·　[图书馆藏书](https://2292576833.github.io/linyi-campus-tour/?v=campus12&view=cabinet)　·　[南门地灯与草叶](https://2292576833.github.io/linyi-campus-tour/?v=campus12&view=grass&light=afternoon)

校园主体、道路、室内布置最初以 Three.js 生成。完整的室外与 40 个代表性室内在 Blender 中按构件处理，保留弧边、材质分区、可调整的硬边倒角、按米展开的表面与关联实例。日照演示、展台与行驶镜头使用 Cycles。网页沿用实时交互场景，使用适合浏览器的模型、贴图和着色方式。工程中的修改器、全局照明与机位景深以离线渲染为准。

课本示意页与书架排版为本项目自制。地灯、短草和试驾车辆在 Blender 中生成。下列 [Poly Haven CC0 资源](https://polyhaven.com/license)经裁切、重组、定标和简化后用于陈设、绿化与细节材质。

- [Potted Plant 04](https://polyhaven.com/a/potted_plant_04) · James Ray Cock
- [Binder Notebook](https://polyhaven.com/a/binder_notebook) · DaDrood
- [Book Encyclopedia Set 01](https://polyhaven.com/a/book_encyclopedia_set_01) · John Malcolm
- [Grass Bermuda 01](https://polyhaven.com/a/grass_bermuda_01) · Rico Cilliers
- [Island Tree 02](https://polyhaven.com/a/island_tree_02) · Rob Tuytel、Rico Cilliers。使用树叶漫反射及透明遮罩。
- [Japanese Zelkova Bark](https://polyhaven.com/a/japanese_zelkova_bark)、[Marble Tiles](https://polyhaven.com/a/marble_tiles)、[Concrete Tile Facade](https://polyhaven.com/a/concrete_tile_facade) · Charlotte Baglioni
- [Mocha Oak Veneer](https://polyhaven.com/a/mocha_oak_veneer)、[White Oak Veneer](https://polyhaven.com/a/white_oak_veneer) · Jenelle van Heerden
- [Leafy Grass](https://polyhaven.com/a/leafy_grass) · Charlotte Baglioni。近景草地的底色、法线和粗糙度参考。
