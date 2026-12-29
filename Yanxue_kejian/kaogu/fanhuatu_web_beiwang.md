# 长卷深缩放网页（两卷同站）· 链接与兜底备忘

> 2026-09-30 起，《姑苏繁华图》与《南巡苏州虎丘行宫图》**共用一个站点**（平台规则：
> 一个工作区只挂一个网页应用，反复试验确认无法开出第二个），行宫图为子页。

## 一、线上地址
| 页面 | 链接 |
|---|---|
| 《姑苏繁华图》全卷 | https://gusu-fanhua-scroll.app.workbuddy.host/ |
| 清·焦秉贞《南巡苏州虎丘行宫图》全卷 | https://gusu-fanhua-scroll.app.workbuddy.host/xinggong/ |

## 二、链接性质（不是临时预览）
- 正式**发布托管**：HTTPS、无端口、腾讯云 EdgeOne CDN，微信内扫码可直开
  （繁华图 2026-09-30 用户已实测；行宫图同域同架构）。
- 微信首次打开若提示「继续访问」→ 点一下即可，属常规确认非风险告警。

## 三、管理入口
WorkBuddy →「**设置—数据管理—应用**」——查看状态、下线或删除。
（重要教训：**不要**试图把别的目录发布成"第二个应用"——平台会把同工作区的
所有发布都归并到这一个应用上，造成覆盖。行宫图上线当晚曾因此短暂覆盖过
繁华图，已恢复并验证。）

## 四、会什么情况下失效
1. 自己在管理入口把应用下线/删除；
2. 平台侧托管策略调整（平台级事件，非个例）；
3. 更新内容 → 重新发布即覆盖，链接不变。

**只要源文件在本地，链接失效也不是损失——几分钟可重发。**

## 五、源文件清单（全部在项目本地）
| 用途 | 路径 |
|---|---|
| 站点目录（**发布这个目录**） | `姑苏繁华图_全卷深缩放网页/`：index.html · tiles/（97 瓦片）· meta.js · minimap.jpg · preview.jpg · share.jpg · **xinggong/**（行宫图整套：index.html · tiles/ 75 瓦片 · meta.js · share.jpg） |
| 繁华图构建脚本 | `_build_繁华图全卷网页.py`（底图→金字塔切片→页面） |
| 行宫图构建脚本 | `_build_行宫图全卷网页.py`（切片后**自动同步**到站点 `xinggong/` 子目录） |
| 繁华图底图（11.5MB） | `姑苏繁华图素材/姑苏繁华图_一版_36583x1000.jpg` |
| 行宫图底图（54.3MB） | `焦秉贞行宫图素材/南巡苏州虎丘行宫图_27247x3090.jpg`（240MB TIF 母图不碰） |
| 繁华图发群二维码卡 | `姑苏繁华图_扫码看全卷_二维码卡.jpg` |
| 行宫图发群二维码卡 | `行宫图_扫码看全卷_二维码卡.jpg` |

## 六、重新发布步骤（约 5 分钟）
1. 只改繁华图 → 跑 `_build_繁华图全卷网页.py`（或不动）→ 发布 `姑苏繁华图_全卷深缩放网页/`；
2. 只改行宫图 → 跑 `_build_行宫图全卷网页.py`（**末步自动同步进 xinggong/**）→ 发布同一目录；
3. 发布对象**始终是** `姑苏繁华图_全卷深缩放网页/` 这一个目录，两页都在里面；
4. 域名词若被占用换一个即可，链接与二维码同步重做。

## 七、行宫图考据口径（讲解勿错）
- 清·焦秉贞《南巡苏州虎丘行宫图》，**绢本设色 58.5 × 544 厘米**，故宫博物院藏；
- 为**康熙南巡图第十一卷**——画的是**康熙**南巡（非乾隆），向学员介绍时注意；
- 画面自阊门经山塘街至虎丘，山塘线全程参照；手机看不清的桥名、店铺招幌
  靠本网页捏合放大解决。

## 八、和以前打不开的那些链接，本质区别
以前是 `http://127.0.0.1:端口号` 的本机预览，只有自己电脑有效；
现在是 https 正规域名＋CDN 的公网托管，扫码即开。

## 九、阊门至虎丘段子页（2026-10-01 新增）
| 页面 | 链接 |
|---|---|
| 《姑苏繁华图》阊门至虎丘段 | https://gusu-fanhua-scroll.app.workbuddy.host/changmenhuqiu/ |

- 裁剪窗口（一版整卷 36583×1000 内）：**x ∈ [2452, 10800]**，全高 1000；成品 8348×1000，24 瓦片 4.6MB。
- **坐标三方核定**：12 段概览＋8 轮放大目检＋昨阊门段 PNG 模板匹配（off=8780）。
- **全卷方向铁律（本版扫描）**：x=0 端＝卷尾（徐扬自跋+玺印），x=36583 端＝卷首（灵岩山）——**x 递减＝画序递进**。
  各段坐标：徐扬自跋 2380-2930（乾隆御览印 2570-2650）｜虎丘塔+云岩寺 2950-3100｜山塘街 6100-8900｜
  **阊门 9270-9950**（门洞 9270-9420 · 城楼 9230-9460 · 瓮城右门 9800-9900 · 吊桥 9250-9700 · 北寺塔远景 9600-9720+塔下练兵场）｜
  胥门万年桥一带 11000-12500｜文庙/藩司 12500-24400｜石湖上方山 24400-29000｜木渎 29000-34500｜灵岩山 34500-36583。
- **两端都无"截一半"**：右端＝南濠绿岸（打开默认视口停右端＝阊门第一屏，手卷右起原味）；左端＝自跋纸左装裱线 2452（跋文含"阊门外将山塘……至虎丘"，与主题互证）。
- 构建脚本 `_build_阊门虎丘段网页.py`（裁剪→切片→页面→share.jpg 一体；中间底图 `姑苏繁华图素材/阊门至虎丘段_8348x1000.jpg`）。
- ⚠️ 曾误判：x≈9400-10400 的瓮城水陆城门一度疑为盘门——经画序核对（盘门/胥门/文庙在 x>11000 更右侧）确认为**阊门**，与昨天"阊门吊桥·远望北寺塔"竖版卡口径一致。

## 十、南宋《平江图》子页（2026-10-01 新增 · 竖幅 2D 版）
| 页面 | 链接 |
|---|---|
| 南宋《平江图》碑刻（可放大细看） | https://gusu-fanhua-scroll.app.workbuddy.host/pingjiangtu/ |

- **底图考据（重要）**：源用共享 `▶苏州地图/◆《平江图》高清版.jpg`（9.4MB，6088×4139 横放）→ **旋转转正 4139×6088**。同目录"超高清版"(35MB，12540×18448) 经同区 1:1 对比验证＝高清版 **3.029 倍插值放大，无真实细节增益**（12540/4139=18448/6088=3.029，同一扫描），故弃用——用真实分辨率，瓦片总量从约 600 块降到 152 块。
- 处理：转正＋UnsharpMask(r1.6,p90,t3) 轻锐化（碑面街巷桥名明显更清晰）；成品 5 层 152 块瓦片共 10.2MB。
- **页面为 2D 双向拖动版**（与长卷横移不同）：拖动平移＋双指捏合＋双击放大＋滚轮；右下角总览小图点按跳转；默认打开＝看全图；顶部"适宽"按钮；底部注"丁巳秋八月郡人叶德辉朱锡梁督工深刻＝1917 年深刻本"。
- 考据口径沿用项目既有：绍定二年（1229）李寿朋主持刻立 · 碑高 248×宽 146cm · 现存苏州文庙 · 桥梁 359 座（源 deepseek_data/export/581_四大宋碑讲解.md）。
- 构建脚本 `_build_平江图网页.py`（底图缓存于 `平江图素材/平江图_转正底图_4139x6088.jpg`，幂等可重跑）。

### 扫码卡与二维码（2026-10-01 补）
- **实体扫码卡**：`平江图_扫码看碑刻_二维码卡.jpg`（1080×1420，体例与三卷卡统一：标题→子城画心→二维码→扫码提示）——已同步桌面 `苏州长卷扫码卡\` 与 `临时\苏州长卷扫码卡\`（至此四张卡齐）。
- **独立二维码文件**：项目根 `平江图_二维码.png`（429×429）；生成脚本 `_make_平江图扫码卡.py`。
- 二维码内嵌如下（手机扫此码即达本页，备忘录本身即存档）：

![平江图二维码](data:image/png;base64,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)

- 二维码指向：`https://gusu-fanhua-scroll.app.workbuddy.host/pingjiangtu/`
