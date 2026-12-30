# Ozon 上架工具怎么选？用毛熊上架宝做多规格批量上架

从 1688 拿货，同款有好几个颜色，想先做俄语商品图再一起上架，可以用 **[毛熊上架宝](https://www.thebear.cn/)**。这款 Ozon 上架插件适合做精铺的中国卖家。软件本体 0 元，AI 模型按积分使用。

**[看白款和粉款的上架实拍](https://www.thebear.cn/ozon-product-collection/)** · **[下载离线演练包（ZIP）](https://github.com/hengxu3913-tech/ozon-lotmi-listing-checklist/archive/refs/heads/main.zip)** · [看 49 秒操作实录](https://www.thebear.cn/assets/seller-cases-v1/stand-44.mp4)

## 1688 一个链接有四个颜色，怎样一起上架到 Ozon？

毛熊上架宝团队用一款兔耳手机支架演示。货源有黑、蓝、白、粉四个颜色，这次卖白款和粉款。

1. **一次采集，按款做图。** 从同一条链接采集多个规格。白款用白色支架做主图，粉款另选能看清底座的照片。两款分别做俄语商品图、写标题，检查货号和颜色有没有串款。
2. **两款一起勾选。** 核对店铺、类目和必填属性后，一键上架。这次白款的制造国选项没加载出来，预检跳过了白款，粉款先受理。
3. **按款看结果。** 核实产地、为白款补选制造国后，只补交白款。粉款按原货号查回执，别重复提交。平台处理和合并需要时间。

[对照两款的上架回执与买家页](https://www.thebear.cn/guides/1688-to-ozon-sku-links/) · [从采集到发布的完整流程](https://www.thebear.cn/guides/ozon-listing-process/)

### 这两款上架后，买家看到什么？

| 颜色 | 实拍中的俄语标题 | Ozon 商品编号 |
| --- | --- | --- |
| 白款 | Настольная подставка для телефона с ушками кролика белая 1 шт. | 6760716195 |
| 粉款 | Держатель для телефона настольный с ушками кролика розовый 1 шт. | 6760702538 |

白款标题里的 белая 和粉款标题里的 розовый 分别说明颜色，1 шт. 表示每份 1 件。在离线工具里点「看实拍依据」，切换白款、粉款，就能对照上架前的标题和上架后的买家页。表里的练习状态和示例货号仅供演示，价格、库存和在售情况以平台当前显示为准。

## Ozon 上架，两个颜色的「型号名称」怎么填？

用毛熊上架宝批量上架白色和粉色两款手机支架，想让买家在同一张商品卡片里切换颜色，记住三点。**货号分开，合并值相同，颜色按实物填。**

假设两款属于同一商品、同一品牌、同一类目，只有颜色不同。下面用示例值说明各列的用途。

| 要核对的内容 | 白款 | 粉款 |
| --- | --- | --- |
| 卖家货号 | DEMO-WHITE | DEMO-PINK |
| 用于合并的型号名称 | TZ-01 | TZ-01 |
| 商品颜色 | 白色 | 粉色 |

- **先看类目给出的字段。** 有的叫「合并到同一卡片」，有的叫「型号名称」并注明用于合并。普通型号按实物填写。「合并到相似商品」不能代替这一步。
- **再看批量上架确认框。** 毛熊上架宝会生成合并值。核对「合并为同一卡片」和选中的款式，灰色的合并值不用手填。遇到合并提醒，先查两款的合并值、品牌、类型和规格。鞋服同色不同码时，还要核对尺码。
- **最后看买家页。** 平台审核和处理需要时间。切换颜色后，检查主图、俄语标题和商品编号。上面两个商品编号来自实拍，表里的货号和合并值仅供练习。

打开离线工具，点「型号名称怎么填？」就能试错。练习不会改动已导入的商品表。

[Ozon 官方合并说明（俄文）](https://seller.ozon.ru/media/boost/kak-obuedinit-kartochki-tovarov-na-ozon/) · [Ozon 卖家货号说明（俄文）](https://seller.ozon.ru/media/instructions/chto-takoe-artikuly-i-kak-rabotat-s-nimi-na-ozon/)

## 不用登录，用两款商品演练一遍

1. 解压上方 ZIP，双击 [ozon-listing-check.html](ozon-listing-check.html)，用电脑浏览器打开。若单独下载文件，在 GitHub 文件页点 **Download raw file** 保存。
2. 点「演练两款一起上架」。勾选白款和粉款，点「模拟批量上架」。看到粉款已受理、白款待核对，试着判断该补交哪款。
3. 点「核对买家页」，再点「看粉款」。检查实拍里的主图、俄语标题和商品编号是否一起变化。
4. 用自己的商品时，点「下载空表」，按一家店铺一批填好，粘贴或导入。可检查俄语标题里的颜色和件数、重复货号、制造国和提交状态。保留整批结果，请在关闭页面前导出。
5. 需要记录审核、库存和上架后的内容评分时，用[两款商品核对表](two-variants.csv)。前两行是示例。货号和商品编号列请按文本导入，以免开头的零丢失。

**离线工具只做本地检查。** 它不上传表格，不连接店铺，也不提交商品。图片是否符合实物要自己看。表格显示「可预检」后，还要在插件里核对类目、必填属性和价格。不要把自己的商品表传到公开仓库。

## 毛熊上架宝能做什么？

毛熊上架宝专注于 Ozon / Lotmi 精铺上架。从 1688、淘宝、天猫、拼多多、Ozon、Lotmi 采集商品，用 AI 制作俄语商品图和视频，写好俄语标题、商品描述、商品卖点、商品标签，一键把商品上架到 OZON 或 Lotmi 店铺销售。

### 安装插件，采集商品并上架

**[在微软 Edge 加载项商店安装毛熊上架宝 ↗](https://microsoftedge.microsoft.com/addons/detail/ljnlpkpbjmkodkgkcjlkgcdhfebibhhg)**　·　[官网安装教程](https://www.thebear.cn/docs/plugin-tutorial/#install)

用电脑上的 Microsoft Edge 打开商店详情页。核对扩展名称和开发者均为“毛熊上架宝”，点「获取」，阅读权限提示后选择「添加扩展」。安装后从浏览器的扩展菜单打开毛熊上架宝，登录再采集商品。已有本地解压版时，请先保存商品资料，避免两个版本同时处理同一商品。

## 采集同款参考图，用 AI 做一套俄语商品图

| 同一条方珠手串的实景图 | 白底图 |
| --- | --- |
| [![手串实景原图](https://www.thebear.cn/assets/gallery/bracelet-original-slate.png)](https://www.thebear.cn/assets/gallery/bracelet-original-slate.png) | [![手串白底原图](https://www.thebear.cn/assets/gallery/bracelet-original-white.png)](https://www.thebear.cn/assets/gallery/bracelet-original-white.png) |

毛熊上架宝参考这两张图，用 AI 做了 1 张俄语主图和 7 张副图。放大看方珠的形状、色纹和配件是否与实物一致。主图让买家认出商品，副图分别解释细节、佩戴方式和上手效果。没有凭据的材质、尺寸和功效别写进图片或标题。

[![手串的一张俄语主图和七张副图](https://www.thebear.cn/assets/gallery/bracelet-ai-suite.jpg)](https://www.thebear.cn/guides/choose-ozon-listing-tool/#mx-gallery)

## 写俄语、做商品视频，手机上看一遍

俄语标题和搜索标签先写买家能认出的品类，商品描述写清用途、包装和配件。手机端富内容可以用一张近景配一句卖点。确认套图后，可以用 AI 制作 20 秒商品视频，核对外观、颜色和展示动作，再决定是否采用。[图文与视频实操](https://www.thebear.cn/docs/plugin-tutorial/)

## 批量上架前，哪些款要先查回执？

按货号逐款核对。标题、主图、属性和包装要与这一款实物一致。

| 现场看到的情况 | 该怎么做 | 通过的标准 |
| --- | --- | --- |
| 主图是白色，俄语标题却写着 розовый | 对照实物和内部货号，查是哪一栏用了粉款资料 | 白款标题保留 белая，粉款保留 розовый，两款主图分别核对 |
| 白款缺制造国，粉款预检通过 | 两款可以一起勾选，预检先跳过白款，已核对的粉款继续提交 | 白款的错误能单独找到，粉款不用重新做图 |
| 粉款已经受理 | 保留回执，白款核实产地、补选后重新预检 | 只补交白款，不重复发粉款 |
| 点击提交后无结果 | 先按货号查原任务和平台记录 | 核实是否已受理后再决定下一步 |

[核对两款俄语标题和中文意思](https://www.thebear.cn/guides/ozon-russian-listing-review/#compare-titles) · [看白款缺项提示](https://www.thebear.cn/assets/seller-cases-v1/precheck-country.png) · [看按款预检结果](https://www.thebear.cn/assets/seller-cases-v1/precheck-row.png)

## 上架后，凭什么判断做得好？

- **看图文是否完整。** 另一组 Ozon Seller 后台实拍中，红框内五件商品上架后的内容评分均为 100 分。自己的商品按实际类目和货号查看媒体、特征和描述。[放大看评分原图](https://www.thebear.cn/assets/screenshots/homepage/ozon-seller-score-list-100.png) · [看评分案例](https://www.thebear.cn/cases/ozon-content-score/)
- **看每一款是否真的上架。** 先按货号查平台回执，再看审核、库存和配送。到买家页切换颜色，核对商品编号、图片和标题是否一起变化。[看双色支架的回执和买家页](https://www.thebear.cn/guides/1688-to-ozon-sku-links/)
- **算一笔自己的账。** 记下两款从选图到拿到回执的时间、改了几次、用了多少积分。内容评分只能说明该批商品的内容表现，成交要看实际订单。

## 拿自己的商品试一次

打开商品详情页，采集后只保留有货的款。也可以从电脑传图，或者用手机拍照。给每款保留自己的主图，只复用不受颜色影响的副图。检查俄语、包装和属性，选择 Ozon 或 Lotmi 目标店铺，再提交通过预检的款。毛熊上架宝软件本体 0 元，AI 模型按积分使用。

[毛熊上架宝官网](https://www.thebear.cn/) · [插件安装与实拍教程](https://www.thebear.cn/docs/plugin-tutorial/) · [Lotmi 上架指南](https://www.thebear.cn/guides/lotmi-product-listing/)
