# 数美智能文档识别产品API接口文档

- - - - -

***版权所有 翻版必究***

- - - - -

## 目录

- [检测接口](#检测接口)
  - [请求参数](#请求参数)
    - [请求URL](#请求url)
    - [字符编码格式](#字符编码格式)
    - [请求方法](#请求方法)
    - [建议超时时长](#建议超时时长)
    - [请求参数](#请求参数-1)
  - [OpenRTB 广告创意审核](#openrtb-广告创意审核)
  - [请求即时响应](#请求即时响应)
  - [回调返回结果](#回调返回结果)
  - [示例](#示例)
- [结果查询接口](#结果查询接口)
  - [请求参数](#请求参数-2)
    - [请求URL](#请求url-1)
    - [字符编码格式](#字符编码格式-1)
    - [请求方法](#请求方法-1)
    - [建议超时时长](#建议超时时长-1)
    - [请求参数](#请求参数-3)
  - [查询响应](#查询响应)
  - [示例](#示例-1)

---

## 检测接口

> **接口模式**：本接口为**异步检测**。调用后 HTTP 响应（见[请求即时响应](#请求即时响应)）仅返回受理结果（`code`/`message`/`requestId`），**不包含**审核详情；完整审核结果通过 `callback` 回调推送，也可通过[结果查询接口](#结果查询接口)主动获取。

### 请求参数

#### 请求URL：

| 集群 | URL |
| --- | --- |
| 北京 | `http://api-article-bj.fengkongcloud.com/document/v4` |
| 弗吉尼亚 | `http://api-article-fjny.fengkongcloud.com/document/v4` |
| 新加坡 | `http://api-article-xjp.fengkongcloud.com/document/v4` |

#### 字符编码格式：

`UTF-8`字符集编码

#### 请求方法：

`POST`

#### 建议超时时长：

15s

#### 请求参数：

放在HTTP Body中，采用Json格式，Body大小不可超过3.5M，具体参数如下：

| **请求参数名** | **类型** | **参数说明** | **是否必传** | **规范** |
| --- | --- | --- | --- | --- |
| accessKey | string | 接口认证密钥 | Y | 由数美提供，用于权限认证，开通服务时由数美提供 |
| appId | string | 应用标识 | Y | 用于区分应用，需要联系数美服务开通，请使用数美单独提供的传值为准 |
| eventId | string | 事件标识 | Y | 用于区分场景数据，需要联系数美服务开通，请使用数美单独提供的传值为准 |
| imgType | string | 图片识别类型 | Y | 可选值：<br/>`NONE`：不审核图片<br/>`POLITY`：涉政识别<br/>`EROTIC`：色情&性感违规识别<br/>`VIOLENT`：暴恐&违禁识别<br/>`QRCODE`：二维码识别<br/>`ADVERT`：广告识别<br/>`IMGTEXTRISK`：图片文字违规识别（如需要识别图片里文字的违规内容，务必传入图片文字违规识别功能）<br/>`BOCR`：OCR小语种识别支持和语种自动检测（仅限新加坡集群）<br/>组合说明：除`NONE`以外都可以通过下划线组合，如`POLITY_QRCODE_ADVERT`用于涉政、二维码和广告组合识别。`NONE`不可以和其他type拼接 |
| txtType | string | 文本识别类型 | Y | 可选值：<br/>`NONE`：不审核文本<br/>`POLITY`：涉政检测<br/>`VIOLENT`：暴恐检测<br/>`BAN`：违禁检测<br/>`EROTIC`：色情检测<br/>`DIRTY`：辱骂检测<br/>`ADVERT`：广告检测<br/>`PRIVACY`：隐私检测<br/>`ADLAW`：广告法检测<br/>`MEANINGLESS`：无意义检测<br/>`FRUAD`：网络诈骗检测<br/>`UNPOACH`：高价值用户防挖检测<br/>`TEXTMINOR`：未成年人内容检测<br/>`TEXTRISK`：常规风险检测（包含：涉政、暴恐、违禁、色情、辱骂、广告、隐私、广告法、无意义）<br/>组合说明：除`NONE`以外都可以通过下划线组合，如`TEXTRISK_FRUAD`。type间组合取并集，如`TEXTRISK_POLITY`按照常规风险检测处理。`NONE`不可以和其他type拼接 |
| audioType | string | 音频识别类型 | N | 可选值：<br/>`NONE`：不审核音频<br/>`AUDIOPOLITICAL`：声纹识别<br/>`POLITY`：涉政识别<br/>`EROTIC`：色情识别<br/>`ADVERT`：广告识别<br/>`ADLAW`：广告法识别<br/>`BAN`：违禁识别<br/>`VIOLENT`：暴恐识别<br/>`ANTHEN`：国歌识别<br/>`MOAN`：娇喘识别<br/>`DIRTY`：辱骂识别<br/>`BANEDAUDIO`：违禁歌曲<br/>`COPYRIGHTSONGS`：版权歌曲<br/>组合说明：如需做组合识别，通过下划线连接即可，例如`POLITY_EROTIC_MOAN`用于涉政、色情和娇喘识别。建议传入：`POLITY_EROTIC_MOAN_ADVERT`。`NONE`不可以和其他type拼接 |
| videoImgType | string | 视频图片识别类型 | N | 可选值：<br/>`NONE`：不审核视频图片<br/>`POLITY`：涉政识别<br/>`EROTIC`：色情&性感违规识别<br/>`VIOLENT`：暴恐&违禁识别<br/>`QRCODE`：二维码识别<br/>`ADVERT`：广告识别<br/>`IMGTEXTRISK`：图片文字违规识别<br/>组合说明：如需识别多个功能，通过下划线连接，如`POLITY_QRCODE_ADVERT`用于涉政、二维码和广告组合识别。`NONE`不可以和其他type拼接 |
| videoAudioType | string | 视频音频识别类型 | N | 可选值：<br/>`NONE`：不检测视频中的音频<br/>`POLITY`：涉政识别<br/>`EROTIC`：色情识别<br/>`ADVERT`：广告识别<br/>`BAN`：违禁识别<br/>`VIOLENT`：暴恐识别<br/>`DIRTY`：辱骂识别<br/>`ADLAW`：广告法识别<br/>`MOAN`：娇喘识别<br/>`AUDIOPOLITICAL`：声纹识别<br/>`ANTHEN`：国歌识别<br/>`BANEDAUDIO`：违禁歌曲<br/>组合说明：如需做组合识别，通过下划线连接即可，例如`POLITY_EROTIC`用于涉政和色情识别。`NONE`不可以和其他type拼接 |
| callback | string | 回调http接口 | Y | 指定回调url地址。当该字段非空时，服务将根据该字段回调通知用户审核结果（支持`http`/`https`） |
| data | json_object | 请求的数据内容 | Y | 最长1MB，[详见data参数](#data) |

其中，<span id="data">data</span>的内容如下：

| **请求参数名** | **类型** | **参数说明** | **是否必传** | **规范** |
| --- | --- | --- | --- | --- |
| url | string | 要检测的文档链接 | 条件必传 | 常规文档必传，文件大小 `500M` 以内，文本默认最多 50 万字，图片默认最多 500 张。3D 模型必传，文件大小默认上限为 50 MiB，[详见 3D 模型渲染说明](#modelRender)。RTB JSON 在未传入 `contents` 时读取此字段，文件最大 10 MiB。 |
| contents | string | 内联 RTB JSON | 条件必传 | 仅用于 `fileFormat=RTB_JSON`，最大 256 KiB，必须传入 JSON 字符串。[详见 OpenRTB 广告创意审核](#openrtb-广告创意审核) |
| fileFormat        | string  | 要检测的文档格式| Y   | 注意：值必须与文档实际格式一致，否则将返回参数错误。[详见fileFormat可选值](#fileFormat) |
| lang | string | 待检测的文本内容语种 | N | 可选值和对应语种如下：<br/>`zh`：中文<br/>`en`：英文<br/>`ar`：阿拉伯语<br/>`hi`：印地语<br/>`es`：西班牙语<br/>`fr`：法语<br/>`ru`：俄语<br/>`pt`：葡萄牙语<br/>`id`：印尼语<br/>`de`：德语<br/>`ja`：日语<br/>`tr`：土耳其语<br/>`vi`：越南语<br/>`it`：意大利语<br/>`th`：泰语<br/>`tl`：菲律宾语<br/>`ko`：韩语<br/>`ms`：马来语<br/>`auto`：自动识别语种类型<br/>注意：默认值为`zh`。国内集群客户可不传或传入`zh`；海外文本内容如无法确定语种，建议传入`auto`，系统将自动检测语种类型 |
| acceptLang | string | 返回标签的语种类型 | N | 选择返回标签的语种类型<br/>可选值：<br/>`zh`：中文<br/>`en`：英文<br/>不传入默认为返回中文标签 |
| returnAllImg | int | 返回图片的等级 | N | 可选值：<br/>`0`：返回风险等级为非pass的图片<br/>`1`：返回所有风险等级的图片<br/>默认值为`0` |
| returnAllText | int | 返回文本的等级| N  | 可选值：<br/>`0`：返回风险等级为非pass的文本<br/>`1`：返回所有风险等级的文本<br/>默认值为`0` |
| returnAllVideoImg | int | 返回视频里的图片的等级 | N | 可选值：<br/>`0`：返回风险等级为非pass的图片<br/>`1`：返回所有风险等级的图片<br/>默认值为`0` |
| returnAllVideoAudio | int | 返回视频里的音频的等级 | N | 可选值：<br/>`0`：返回风险等级为非pass的音频<br/>`1`：返回所有风险等级的音频<br/>默认值为`0` |
| returnAllAudio | int | 返回音频片段的等级 | N | 可选值：<br/>`0`：返回风险等级为非pass的音频<br/>`1`：返回所有风险等级的音频<br/>默认值为`0` |
| tokenId | string | 用户账号标识 | Y | 由数字、字母、下划线、短杠组成的长度小于等于64位的字符串。建议使用贵司用户UID（可加密）自行生成，标识用户唯一身份用作灌水和广告等行为维度风控。如无用户uid的场景建议使用唯一的数据标识传值 |
| receiveTokenId | string | 私聊场景下消息接收者的用户唯一标识 | N | 由数字、字母、下划线、短杠组成的字符串，长度小于等于64位 |
| level | int | 用户等级 | N | 针对不同等级的用户可配置不同拦截策略。可选值：<br/>`0`：最低级用户，典型如新注册、完全不活跃或等级为0的用户等<br/>`1`：较低级用户，典型如低活跃或低等级用户等<br/>`2`：中等级用户，典型如具备一定活跃或等级中等的用户等<br/>`3`：较高级用户，典型如高活跃或高等级用户等<br/>`4`：最高级用户，典型如付费用户、VIP用户等 |
| gender | string | 用户性别 | N | 可选值：<br/>`male`：男性<br/>`female`：女性 |
| nickname | string | 用户昵称 | N | 校验昵称内容风险 |
| ip | string | IP地址 | N | 发送该文本的用户公网IPv4或IPv6地址 |
| deviceId | string | 数美设备标识 | N | 数美设备指纹生成的设备唯一标识 |
| dataId | string | 数据标识 | N | 数据唯一标识，用于关联和追踪数据 |
| extra | json_object | 辅助参数 | N | 用于辅助文本检测的相关信息，[详见extra参数](#extra) |

其中，<span id="fileFormat">fileFormat</span>可选值如下：

| **可选值** | **含义** | **补充说明** |
| --- | --- | --- |
| `DOCX` | Word文档（新版） | |
| `PDF` | PDF文档 | |
| `DOC` | Word文档（旧版） | |
| `XLS` | Excel表格（旧版） | |
| `XLSX` | Excel表格（新版） | |
| `PPT` | PowerPoint演示文稿（旧版） | |
| `PPTX` | PowerPoint演示文稿（新版） | |
| `PPS` | PowerPoint幻灯片（旧版） | |
| `PPSX` | PowerPoint幻灯片（新版） | |
| `XLTX` | Excel模板（新版） | |
| `XLTM` | Excel宏模板 | |
| `XLSB` | Excel二进制工作簿 | |
| `XLSM` | Excel宏工作簿 | |
| `TXT` | 文本文件 | |
| `CSV` | 逗号分隔值文件 | |
| `EPUB` | 电子书格式 | |
| `MD` | Markdown文档 | |
| `HTML` | HTML静态页面文件 | 直接解析HTML源码，不执行JavaScript，[详见静态HTML解析说明](#staticHTML) |
| `HTM` | HTM静态页面文件 | 同`HTML` |
| `XHTML` | XHTML静态页面文件 | 同`HTML` |
| `SRT` | 字幕文件 | |
| `VTT` | WebVTT字幕文件 | |
| `SB2` | Scratch 2.0 项目文件 | 提取舞台脚本文本、角色名称及内置图片/音频资源送审 |
| `SB3` | Scratch 3.0 项目文件 | 提取积木脚本文本、角色/造型名称及内置图片/音频资源送审 |
| `RTB_JSON` | OpenRTB BidResponse JSON | 支持内联字符串和文件 URL，[详见 OpenRTB 广告创意审核](#openrtb-广告创意审核) |
| `GLB` | glTF 二进制模型 | [3D 模型渲染](#modelRender) |
| `FBX` | FBX 模型 | [3D 模型渲染](#modelRender) |
| `OBJ` | Wavefront OBJ 模型 | [3D 模型渲染](#modelRender) |
| `PLY` | Polygon File Format 模型 | [3D 模型渲染](#modelRender) |
| `STL` | STL 模型 | [3D 模型渲染](#modelRender) |
| `USDA` | USD 文本模型 | [3D 模型渲染](#modelRender) |
| `3MF` | 3D Manufacturing Format 模型 | [3D 模型渲染](#modelRender) |
| `AMF` | Additive Manufacturing File Format 模型 | [3D 模型渲染](#modelRender) |
| `STEP` | STEP CAD 模型（`.step`） | [3D 模型渲染](#modelRender) |
| `STP` | STEP CAD 模型（`.stp`） | [3D 模型渲染](#modelRender) |
| `ZIP` | ZIP压缩包 | 解压后逐文件送审，[详见压缩包内支持格式](#archiveInnerFileTypes)；嵌套解压需公司开通配置后可用（开通后默认最大嵌套层级2层、单请求最多处理3个子压缩包；未开通时包内压缩包按普通文件送审）；不支持加密压缩包；默认限制：解压后总大小100MB、最多500个文件、单文件最大50MB；解析失败返回`1904`，`message`可能为`archive corrupted`（文件损坏或无法打开）、`archive encrypted`（加密压缩包）、`archive unsupported file: {path}`（含白名单外格式） |
| `RAR` | RAR压缩包 | 同`ZIP` |
| `7Z` | 7-Zip压缩包 | 同`ZIP` |
| `TAR_GZ` | tar.gz压缩包 | 同`ZIP`，也支持`.tgz`后缀 |
| `GZ` | gzip单文件压缩包 | 同`ZIP` |

<span id="staticHTML">静态HTML解析说明</span>：

- 当`fileFormat`为`HTML`、`HTM`或`XHTML`时，服务直接解析`url`指向文件中的静态HTML源码，不启动浏览器，也不执行JavaScript。需要审核依赖JavaScript渲染的网页时，请使用智能网页识别接口的动态网页审核能力。
- 支持完整HTML/XHTML文档和包含HTML标签的片段；纯文本、JSON或其他不含HTML标签的内容不属于有效HTML，可能返回`code=1902`、`message=contents is not valid html`。
- 文本审核会忽略`script`、`style`和`noscript`标签中的内容。
- HTML中的图片、音频和视频仅处理绝对`http`或`https`地址；相对路径、`//`开头的协议相对地址及其他协议会被忽略。图片还支持有效的`data:image/...;base64,...`内联数据。
- 文件大小及文本、图片等数量限制与其他文档格式一致。

<span id="modelRender">3D 模型渲染说明</span>

- 通过 `data.url` 单独提交模型文件的 HTTP 或 HTTPS 下载链接，并在 `data.fileFormat` 中填入对应的格式。模型文件大小默认上限为 50 MiB。
- 在 `imgType` 中指定图片审核类型。服务渲染模型的 10 个固定视角，将生成的图片送审。图片审核详情见 [`imgDetails`](#imgDetails)，是否返回通过项由 `data.returnAllImg` 控制。

相机始终朝向模型中心。方位以模型导入后的渲染坐标为准，`+Z` 为上方，`-Y` 为正面。水平视角从 `-Y`（0°）朝 `+X`（90°）每隔 45° 取一张，另有正上方和正下方各一张。可根据 `imgDetails[].imgUrl` 中的图片文件名识别视角。

| **图片文件名** | **方位角** | **相机位置** |
| --- | --- | --- |
| `image1.png` | 0° | 正面（`-Y`） |
| `image2.png` | 45° | 右前方（`+X`、`-Y`） |
| `image3.png` | 90° | 右侧（`+X`） |
| `image4.png` | 135° | 右后方（`+X`、`+Y`） |
| `image5.png` | 180° | 背面（`+Y`） |
| `image6.png` | 225° | 左后方（`-X`、`+Y`） |
| `image7.png` | 270° | 左侧（`-X`） |
| `image8.png` | 315° | 左前方（`-X`、`-Y`） |
| `image9.png` | — | 正上方，俯视（`+Z`） |
| `image10.png` | — | 正下方，仰视（`-Z`） |

<span id="archiveInnerFileTypes">压缩包内支持识别的文件格式</span>（适用于 `ZIP`/`RAR`/`7Z`/`TAR_GZ`/`GZ`）：

解压后按文件后缀识别类型并逐文件送审。嵌套解压（包内 `ZIP`/`RAR`/`7Z`/`TAR_GZ`/`GZ` 继续解压送审）需公司在内部配置中开通；未开通时包内压缩包按普通文件送审。隐藏文件（`.` 开头）、`__MACOSX` 目录自动跳过。白名单外格式可能返回 `archive unsupported file: {path}`（取决于公司配置）。**注意**：压缩包内白名单与顶层 `fileFormat` 可选值不完全相同，如 `CSV`、`XLSB`、`PPS` 等顶层支持但包内不支持的格式，将视为白名单外文件。

| **分类** | **支持的后缀** |
| --- | --- |
| 文档（document） | `doc` `docx` `xls` `xlsx` `ppt` `pptx` `pdf` `txt` `md` `epub` `srt` `vtt` `sb2` `sb3` |
| 图片（image） | `jpg` `jpeg` `png` `webp` `gif` `tiff` `tif` `heif` `heic` `avif` `apng` `bmp` `svg` |
| 音频（audio） | `mp3` `aac` `ogg` `oga` `wma` `flac` `wav` `aiff` `aif` `pcm` |
| 视频（video） | `mp4` `mov` `avi` `mkv` `flv` `wmv` |
| 代码（code） | `go` `py` `java` `js` `jsx` `ts` `tsx` `c` `cpp` `h` `hpp` `cs` `php` `rb` `rs` `swift` `kt` `html` `css` `json` `xml` `yaml` `yml` `sh` `bat` `ps1` `sql` `vim` `lua` `pl` `r` `scala` `dart` |

<span id="extra">data 中 extra数组每个元素的内容如下：</span>

| **请求参数名** | **类型** | **参数说明** | **是否必传** | **规范** |
| --- | --- | --- | --- | --- |
| room | string | 直播间/游戏房间编号 | N | 传入的是直播间、聊天室等数据（eventId值为groupChat）时，开启上下文识别功能，建议传入，否则不能关联上下文 |
| passThrough | json_object | 透传字段 | N | 客户传入的透传字段，数美内部不会对该字段进行识别处理，随结果返回给用户 |

#### OpenRTB 广告创意审核

广告交易平台收到需求方平台（DSP）的 OpenRTB 竞价响应（`BidResponse`）后，以整份响应为单位提交异步审核。服务读取 `seatbid[].bid[].adm`，提取广告素材和点击落地页，并按 `bidId` 返回各竞价项的审核结果。

##### 广告素材与审核内容

| 业务场景 | `adm` 中传入的内容 | 审核内容 |
| --- | --- | --- |
| 文字广告 | 纯文本，例如商品促销文案 | 广告文案。 |
| 横幅广告 | 静态 HTML，包含文案、`<img src="...">` 和点击链接 `<a href="...">` | 可见文案、广告图片和点击后打开的落地页截图。 |
| 信息流原生广告 | OpenRTB Native JSON 字符串，在 `assets` 中提供标题、描述、图片等，在 `link` 中提供点击地址 | 标题、描述、图片和点击落地页截图。含 `assets[].video.vasttag` 时，服务解析其中的 VAST Inline 并提取音视频和点击落地页。 |
| 视频或音频广告 | VAST Inline XML，在 `MediaFile` 中提供媒体地址，在 `ClickThrough` 中提供点击地址 | 广告音视频和点击落地页截图。 |
| 只有落地页地址 | 一条 HTTP(S) URL，例如电商商品详情页 | 落地页截图。 |

请求顶层的 `txtType`、`imgType`、`audioType`、`videoImgType` 和 `videoAudioType` 分别指定文本、图片、音频、视频截帧和视频音频的审核类型。下方横幅示例使用 `txtType=TEXTRISK` 审核文案，使用 `imgType=IMGTEXTRISK` 审核广告图片和落地页截图中的文字。

音视频地址须使用绝对 HTTP(S) URL，图片还支持有效的 `data:image` 地址。Native 通过 `assetsurl` 或 `dcourl` 引用外部素材，以及 VAST 使用 Wrapper 时，返回 `1905`。

服务去除落地页 URL 的片段标识（`#fragment`）后按 URL 去重。多条竞价项引用同一地址时，截图审核结果关联到对应的各个 `bidId`。服务按出现顺序对去重后的前 5 个落地页发起截图审核。返回 `rtbDetails` 时，第 6 个及之后的落地页在 `landingDetails` 中标记为 `code=1905`。

##### 提交竞价响应

`POST /document/v4` 根据 `data.fileFormat=RTB_JSON` 识别竞价响应，请求顶层的 `callback` 为必传字段。一次请求处理一个 BidResponse JSON 对象。服务跳过缺失、`null`、空字符串或仅含空白字符的 `adm`。每次请求最多处理 100 个非空的 `adm` 字符串，每个最大 1 MiB。

| 请求字段 | 字段值与限制 |
| --- | --- |
| `data.contents` | 完整 BidResponse 的 UTF-8 JSON 字符串，最大 256 KiB。 |
| `data.url` | BidResponse JSON 文件的 HTTP(S) 下载地址，文件最大 10 MiB。 |

请求须包含 `data.contents` 或 `data.url`。同时传入两个字段时，服务读取 `data.contents`。

##### 受理与审核结果

`POST /document/v4` 的即时响应中，`code=1100` 表示请求已受理。服务向 `callback` 地址推送审核结果。查询接口 `POST /query_document/v4` 的 `requestIds` 接收检测接口返回的 `requestId`。

##### rtbDetails 字段

回调中的审核明细位于顶层 `rtbDetails`，查询响应中的审核明细位于 `contents[].machineResult.rtbDetails`。整单 `riskLevel` 表示整份 BidResponse 的审核风险等级。返回 `rtbDetails` 时，整单的 `textDetails` 和 `imgDetails` 为空数组，`audioDetails` 和 `videoDetails` 省略。素材和落地页明细按 `bidId` 分组。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| bidId | string | 对应输入的 `seatbid[].bid[].id`，服务去除 ID 首尾空白。缺失 ID 时返回空字符串，相同的 `bidId` 合并为同一组。 |
| riskLevel | string | 该竞价项的审核风险等级。该竞价项的素材和落地页均未审核成功时，返回空字符串。 |
| textDetails | json_array | [文本审核明细](#textDetails)，由 `returnAllText` 控制通过项是否返回。 |
| imgDetails | json_array | [图片审核明细](#imgDetails)，由 `returnAllImg` 控制通过项是否返回。 |
| audioDetails | json_array | [音频审核明细](#audioDetails)，由 `returnAllAudio` 控制通过片段是否返回。 |
| videoDetails | json_array | [视频审核明细](#videoDetails)，由 `returnAllVideoImg` 控制通过截帧是否返回。 |
| landingDetails | json_array | 落地页截图的审核明细，含 `url`。落地页失败时返回 `url`、`code`、`message` 和该落地页的 `requestId`。 |

整单审核成功时，审核失败的落地页仍列在对应竞价项的 `landingDetails` 中。通过解析并进入审核后，整单的素材和落地页均未审核成功时，整单返回 `1904`。

BidResponse JSON 或素材格式解析失败时，整单返回 `1904`。超过 RTB 输入大小或素材数量限制、使用不支持的素材类型，或整份响应没有待解析的 `adm` 时，整单返回 `1905`。

##### RTB JSON 请求与回调示例

某电商广告交易平台收到一份推广春季跑鞋的竞价响应，其中包含两条创意。`bid-spring-banner` 是带商品页链接的横幅，`bid-spring-outlet` 只提供折扣页地址。以下请求将完整的 BidResponse 作为字符串放入 `data.contents`。

```json
{
    "accessKey": "your_access_key",
    "appId": "your_app_id",
    "eventId": "your_document_event_id",
    "imgType": "IMGTEXTRISK",
    "txtType": "TEXTRISK",
    "callback": "https://exchange.example.com/callback/creative-audit",
    "data": {
        "fileFormat": "RTB_JSON",
        "tokenId": "merchant_001",
        "dataId": "auction-20261126-001",
        "contents": "{\"id\":\"auction-20261126-001\",\"seatbid\":[{\"seat\":\"dsp-001\",\"bid\":[{\"id\":\"bid-spring-banner\",\"impid\":\"imp-001\",\"price\":1.25,\"adm\":\"<p>春季跑鞋专场</p><a href=\\\"https://shop.example.com/spring-sale\\\"><img src=\\\"https://cdn.example.com/ads/spring-shoes.jpg\\\"></a>\"},{\"id\":\"bid-spring-outlet\",\"impid\":\"imp-002\",\"price\":1.1,\"adm\":\"https://shop.example.com/spring-outlet\"}]}]}"
    }
}
```

以文件链接提交同一份 BidResponse 时，请求中的 `data` 如下。

```json
{
    "fileFormat": "RTB_JSON",
    "tokenId": "merchant_001",
    "dataId": "auction-20261126-001",
    "url": "https://exchange.example.com/audit/auction-20261126-001.json"
}
```

以下为最终回调示例。示例中，横幅的文案、图片和商品页均为 `PASS`。在默认的 `returnAllText=0` 和 `returnAllImg=0` 下，通过的文案和图片明细被过滤，商品页截图结果仍位于 `landingDetails`。折扣页审核失败，返回 `landingDetails[].code=1904`，该竞价项的 `riskLevel` 为空字符串。

```json
{
    "code": 1100,
    "message": "success",
    "requestId": "example_request_001",
    "riskLevel": "PASS",
    "rtbDetails": [
        {
            "bidId": "bid-spring-banner",
            "riskLevel": "PASS",
            "textDetails": [],
            "imgDetails": [],
            "audioDetails": [],
            "videoDetails": [],
            "landingDetails": [
                {
                    "url": "https://shop.example.com/spring-sale",
                    "code": 1100,
                    "riskLevel": "PASS"
                }
            ]
        },
        {
            "bidId": "bid-spring-outlet",
            "riskLevel": "",
            "textDetails": [],
            "imgDetails": [],
            "audioDetails": [],
            "videoDetails": [],
            "landingDetails": [
                {
                    "url": "https://shop.example.com/spring-outlet",
                    "code": 1904,
                    "message": "RTB landing page audit returned no successful result",
                    "requestId": "rtb_example_request_001_1"
                }
            ]
        }
    ],
    "resultType": 0,
    "finalResult": 1
}
```

#### 请求即时响应

**说明**：调用检测接口后，服务端立即返回以下参数，表示请求是否受理成功。**此处不是审核结果**，不含 `riskLevel`、`textDetails` 等字段；审核结果请查看[回调返回结果](#回调返回结果)或使用[结果查询接口](#结果查询接口)。

放在HTTP Body中，采用Json格式，具体参数如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| code | int | 返回码 | Y | `1100`：成功<br/>`1901`：QPS超限<br/>`1902`：参数不合法<br/>`1903`：服务失败<br/>`9100`：余额不足<br/>`9101`：无权限操作 |
| message | string | 返回码描述 | Y | 和code对应：<br/>成功<br/>QPS超限<br/>参数不合法<br/>服务失败<br/>余额不足<br/>无权限操作 |
| requestId | string | 请求标识 | Y | 本次请求数据的唯一标识，用于问题排查和效果优化，强烈建议保存 |

#### 回调返回结果

**说明**：当请求参数中传入了`callback`回调地址时，完整的结果数据将通过回调接口异步返回。以下参数中，除code、message、requestId以外，其他必返参数仅在code返回1100时返回。

放在HTTP Body中，采用Json格式，具体参数如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| code | int | 返回码 | Y | `1100`：成功<br/>`1901`：QPS超限<br/>`1902`：参数不合法<br/>`1903`：服务失败<br/>`1904`：内容获取失败<br/>`1905`：内容格式错误<br/>`9100`：余额不足<br/>`9101`：无权限操作 |
| message | string | 返回码描述 | Y | 与 `code` 对应。`code` 为 `1904`/`1905` 时仅返回 `code`、`message`、`requestId` 三个字段。<br/>`1904`：可能为 `get content has errors`（URL 无法访问、下载失败等）；压缩包解析失败时可能为 `archive corrupted`（文件损坏）、`archive encrypted`（加密压缩包）、`archive unsupported file: {path}`（含不支持格式）、`archive extract size {size}MB exceeds limit {limit}MB`（解压超限）等。<br/>`1905`：可能为 `content format has errors`（文件超过 500MB、格式无法解析、无可审核内容等）；数量超限时可能为 `word count limit, quota: {quota}, current: {current}`（`image`/`audio`/`video` 同理）。<br/>其余 `code` 的 `message`：成功、QPS超限、参数不合法、服务失败、余额不足、无权限操作 |
| requestId | string | 请求标识 | Y | 本次请求数据的唯一标识，用于问题排查和效果优化，强烈建议保存 |
| riskLevel | string | 处置建议 | Y | 可能返回值：<br/>`PASS`：正常，建议直接放行<br/>`REVIEW`：可疑，建议人工审核<br/>`REJECT`：违规，建议直接拦截 |
| textDetails | json_array | 文本风险详情 | Y | 文档中文本的风险详情，[详见textDetails参数](#textDetails) |
| imgDetails | json_array | 图片风险详情 | Y | 文档中图片的风险详情，[详见imgDetails参数](#imgDetails) |
| audioDetails | json_array | 音频风险详情 | Y | 文档中音频的风险详情，[详见audioDetails参数](#audioDetails) |
| videoDetails | json_array | 视频风险详情 | Y | 文档中视频的风险详情，[详见videoDetails参数](#videoDetails) |
| rtbDetails | json_array | 按竞价项分组的审核详情 | N | `fileFormat=RTB_JSON` 且返回审核详情时提供。[详见 rtbDetails 字段](#rtbdetails-字段) |
| auxInfo | json_object | 辅助信息 | Y | [详见auxInfo参数](#auxInfo)  |
| resultType | int | 结果类型 | Y | 当前结果类型<br/>`0`：机审<br/>`1`：人审 |
| finalResult | int | 是否为最终审核结果 | Y | 是否为最终审核结果（如仅接入机审，则默认返回1）。<br/>`0`：非最终结果。说明该结果为数美风控的机审结果，还需要经过数美人审再次审核后回传贵司。<br/>`1`：最终结果。贵司可直接拿返回结果进行处置、分发等下游场景的使用。 |

其中，<span id="textDetails">textDetails</span>的内容如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| code | int | 返回码 | Y | `1100`：成功<br/>`1901`：QPS超限<br/>`1902`：参数不合法<br/>`1903`：服务失败 |
| message | string | 返回码描述 | Y | 和code对应：成功、QPS超限、参数不合法、服务失败、字数超限 |
| requestId | string | 请求标识 | Y | 本次请求数据的唯一标识，用于问题排查和效果优化，强烈建议保存 |
| riskLevel | string | 处置建议 | Y | 可能返回值：<br/>`PASS`：正常，建议直接放行<br/>`REVIEW`：可疑，建议人工审核<br/>`REJECT`：违规，建议直接拦截 |
| riskLabel1 | string | 一级风险标签 | Y | 一级风险标签，当riskLevel为`PASS`时返回`normal` |
| riskLabel2 | string | 二级风险标签 | Y | 二级风险标签，当riskLevel为`PASS`时为空 |
| riskLabel3 | string | 三级风险标签 | Y | 三级风险标签，当riskLevel为`PASS`时为空 |
| riskDescription | string | 风险原因 | Y | 当riskLevel为`PASS`时为"正常" |
| riskDetail | json_object | 风险详情 | Y | 风险详情，[详见riskDetail参数](#riskDetail) |
| tokenLabels | json_object | 账号风险画像标签信息 | Y | 账号风险画像标签信息，[详见tokenLabels参数](#tokenLabels) |
| auxInfo | json_object | 辅助信息 | Y | 辅助信息，[详见auxInfo参数](#textDetailsAuxInfo) |
| allLabels | json_array | 风险标签列表 | Y | 命中的所有风险标签以及详情信息，[详见allLabels参数](#allLabels) |
| businessLabels | json_array | 业务标签 | Y | 命中的所有业务标签以及详细信息，[详见businessLabels参数](#businessLabels) |
| tokenProfileLabels | json_array | 账号属性标签 | N | 属性账号类标签，仅在提供tokenId并开通标签服务时返回，[详见账号标签参数](#tokenProfileLabels) |
| tokenRiskLabels | json_array | 账号风险标签 | N | 风险账号类标签，仅在提供tokenId并开通标签服务时返回，[详见账号标签参数](#tokenProfileLabels) |
| langResult | json_object | 语种信息 | N | 语种识别和翻译结果，[详见langResult参数](#langResult) |

其中，<span id="riskDetail">textDetails的riskDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| matchedLists | json_array | 命中的客户自定义名单列表 | N | 仅在命中客户自定义名单时返回，[详见matchedLists参数](#matchedLists) |
| riskSegments | json_array | 高风险内容片段 | N | 检测文本包含涉政、暴恐、违禁、广告法等风险内容的时候存在，[详见riskSegments参数](#riskSegments) |

其中，<span id="matchedLists">textDetails的riskDetail下matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 命中的名单名称 | N | 命中的名单名称 |
| words | json_array | 命中的敏感词数组 | N | 命中的敏感词数组，[详见words参数](#words) |

其中，<span id="words">matchedLists中，words数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 命中的敏感词 | N | 命中的敏感词 |
| position | int_array | 敏感词所在位置 | N | 敏感词所在位置 |

其中，<span id="riskSegments">textDetails的riskDetail下riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置 |

其中，<span id="allLabels">allLabels的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskLevel | string | 风险等级 | Y | 可能返回值：<br/>`REVIEW`：可疑<br/>`REJECT`：违规 |
| riskLabel1 | string | 一级风险标签 | Y | allLabels不为空时必返 |
| riskLabel2 | string | 二级风险标签 | Y | allLabels不为空时必返 |
| riskLabel3 | string | 三级风险标签 | Y | allLabels不为空时必返 |
| riskDescription | string | 风险原因 | Y | allLabels不为空时必返 |
| probability | float | 置信度 | Y | 可选值在0～1之间，值越大，可信度越高。注意：allLabels不为空时必返 |
| riskDetail | json_object | 映射后风险详情 | Y | 格式与上层riskDetail结构相同。注意：allLabels不为空时必返，[详见riskDetail参数](#allLabelsRiskDetail) |

其中，<span id="allLabelsRiskDetail">allLabels的riskDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| matchedLists | json_array | 命中的客户自定义名单列表 | N | 命中的客户自定义名单列表，[详见matchedLists参数](#allLabelsMatchedLists) |
| riskSegments | json_array | 高风险内容片段 | N | 高风险内容片段，检测文本包含涉政、暴恐、违禁、广告法等风险内容的时候存在，[详见riskSegments参数](#allLabelsRiskSegments) |

其中，<span id="allLabelsMatchedLists">allLabels的riskDetail下matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范**|
| --- | --- | --- | --- | --- |
| name | string | 命中的名单名称 | N | 命中的名单名称|
| words | json_array | 命中的敏感词数组 | N | 命中的敏感词数组，[详见words参数](#allLabelsWords) |

其中，<span id="allLabelsWords">allLabels的riskDetail下matchedLists的words数组每个元素的内容如下：</span>

| **参数名称** | **类型**| **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 命中的敏感词 | N | 命中的敏感词 |
| position | int_array | 敏感词所在位置 | N | 敏感词所在位置 |

其中，<span id="allLabelsRiskSegments">allLabels的riskDetail下riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置 |

其中，<span id="tokenLabels">tokenLabels的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| UGC_account_risk | json_object | UGC内容相关风险 | N | UGC内容相关风险，[详见UGC_account_risk参数](#tokenLabelsUGCAccountRisk) |

其中，<span id="tokenLabelsUGCAccountRisk">tokenLabels的UGC_account_risk的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| sexy_risk_tokenid | float | 色情账号风险分 | N | 色情账号风险分，取值区间[0-1] |

其中，<span id="textDetailsAuxInfo">textDetails的auxInfo的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| filteredText | string | 风险片段被替换为*后的文本 | N | 风险片段被替换为*后的文本 |
| passThrough | json_object | 透传字段 | N | 该字段内容与请求参数data中extra的passThrough的值相同 |
| contactResult | json_array | 联系方式识别结果 | N | 联系方式识别结果，包含识别出的微信、QQ、手机号的字符串类型和内容，[详见contactResult参数](#textDetailsContactResult) |
| contextText | string | 上下文文本 | N | 上下文生效时返回 |
| unauthorizedType | string | 未授权的type | N | 未授权的type |

其中，<span id="textDetailsContactResult">textDetails的auxInfo的contactResult数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| contactType | int | 联系方式类型 | N | 联系方式类型，可选值：<br/>`0`：手机号<br/>`1`：QQ号<br/>`2`：微信号 |
| contactString | string | 联系方式串 | N | 联系方式串 |

其中，<span id="businessLabels">businessLabels的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| businessLabel1 | string | 一级业务标签 | Y | businessLabels不为空必返 |
| businessLabel2 | string | 二级业务标签 | Y | businessLabels不为空必返 |
| businessLabel3 | string | 三级业务标签 | Y | businessLabels不为空必返 |
| businessDescription | string | 标签描述 | Y | businessLabels不为空必返 |
| probability | float | 置信度 | Y | 可选值在0～1之间，值越大，可信度越高。businessLabels不为空必返 |
| businessDetail | json_object | 业务详情 | Y | businessLabels不为空必返 |

其中，<span id="langResult">langResult的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| detectedLang | string | 语种识别结果 | N | 当在国际化文本产品下传入lang的值为`auto`时返回该字段。值为标准语言代码表，例如：`zh`、`en`、`ar`等 |
| translatedText | string | 文本翻译结果 | N | 当传入`translationTargetLang`时返回该字段。值为翻译后的文本 |

其中，<span id="tokenProfileLabels">tokenProfileLabels、tokenRiskLabels的内容如下：</span>

| 参数名称    | 类型   | 参数说明     | 是否必返 | 规范                       |
| ----------- | ------ | ------------ | -------- | -------------------------- |
| label1      | string | 一级标签     | N        |                            |
| label2      | string | 二级标签     | N        |                            |
| label3      | string | 三级标签     | N        |                            |
| description | string | 标签描述     | N        |                            |
| timestamp   | int    | 打标签时间戳 | N        | 13位Unix时间戳，单位：毫秒 |

其中，<span id="imgDetails">imgDetails</span>的内容如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| requestId | string | 请求标识 | Y | 本次请求数据的唯一标识，用于问题排查和效果优化，强烈建议保存 |
| imgUrl | string | 图片地址或数据 | Y | 当前图片实际送审的地址或数据；普通图片返回图片URL，Base64图片在开启对象存储上传且上传成功时返回上传后的URL，否则保留原始Base64图片数据。图片检测成功或失败时均返回该字段 |
| message | string | 返回码描述 | Y | 和code对应：成功、QPS超限、参数不合法、服务失败、字数超限 |
| code | int | 返回码 | Y | `1100`：成功<br/>`1901`：QPS超限<br/>`1902`：参数不合法<br/>`1903`：服务失败<br/>`1911`：图片下载失败 |
| riskLevel | string | 处置建议 | Y | 可能返回值：<br/>`PASS`：正常，建议直接放行<br/>`REVIEW`：可疑，建议人工审核<br/>`REJECT`：违规，建议直接拦截 |
| riskLabel1 | string | 一级风险标签 | Y | 一级风险标签，当riskLevel为`PASS`时返回`normal` |
| riskLabel2 | string | 二级风险标签 | Y | 二级风险标签，当riskLevel为`PASS`时为空 |
| riskLabel3 | string | 三级风险标签 | Y | 三级风险标签，当riskLevel为`PASS`时为空 |
| riskDescription | string | 风险原因 | Y | 当riskLevel为`PASS`时为"正常" |
| resultType | int | 当前结果是机审还是人审环节结果 | Y | 可选值：<br/>`0`：机审<br/>`1`：人审 |
| finalResult | int | 是否最终结果 | Y | 可选值：<br/>`0`：不是最终结果，该结果为数美风控的过程结果，还需要经过数美人审再次check后回传<br/>`1`：最终结果，可直接拿返回结果进行处置、分发等下游场景的使用 |
| auxInfo | json_object | 辅助信息 | Y | 辅助信息，[详见auxInfo参数](#imgDetailsAuxInfo) |
| allLabels | json_array | 风险标签列表 | Y | 命中的所有风险标签以及详情信息，[详见allLabels参数](#imgDetailsAllLabels) |
| businessLabels | json_array | 业务标签 | N | 命中的所有业务标签以及详细信息，[详见businessLabels参数](#imgDetailsBusinessLabels) |
| riskDetail | json_object | 风险详情 | Y | 风险详情，[详见riskDetail参数](#imgDetailsRiskDetail) |
| disposal | json_object | 处置和映射结果 | N | 数美可按照贵司的标签体系和标识进行返回；未配置自定义标签体系则不返回该字段，[详见disposal参数](#imgDetailsDisposal) |
| tokenLabels | json_object | 账号风险画像标签信息 | Y | 账号风险画像标签信息，仅在提供tokenId并联系数美开通时返回，[详见tokenLabels参数](#imgDetailsTokenLabels) |
| tokenProfileLabels | json_array | 辅助信息 | N | 属性账号类标签，仅在提供tokenId并开通标签服务时返回。[详见账号标签参数](#tokenProfileLabels) |
| tokenRiskLabels | json_array | 辅助信息 | N | 风险账号类标签，仅在提供tokenId并开通标签服务时返回。[详见账号标签参数](#tokenProfileLabels) |

其中，<span id="imgDetailsRiskDetail">imgDetails的riskDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskSource | int | 风险来源 | Y | 可能取值：<br/>`1000`：无风险<br/>`1001`：文字风险<br/>`1002`：视觉图片风险 |
| face_num | int | 人脸数量 | N | 人脸数量 |
| person_num | int | 人像数量 | N | 人像数量 |
| faces | json_array | 图片中涉政人物的名称及位置信息 | N | 当命中人脸-人脸类型-多人脸时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见faces参数](#imgDetailsRiskDetailFaces) |
| objects | json_array | 物品信息 | N | 返回图片中标识或物品的名称及位置信息，[详见objects参数](#imgDetailsRiskDetailObjects) |
| ocrText | json_object | 返回图片中文字识别内容 | N | 当请求参数imgType字段包含`IMGTEXTRISK`或`ADVERT`时存在，[详见ocrText参数](#imgDetailsRiskDetailOcrText) |
| persons | json_array | 图片中人物的名称及位置信息 | N | 仅当命中人像-多人时，数组元素会有多个，最多10个，[详见persons参数](#imgDetailsRiskDetailPersons) |

其中，<span id="imgDetailsRiskDetailFaces">imgDetails的riskDetail下faces数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| face_ratio | float | 人脸占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| id | string | 人物编号 | N | 图片同一个位置下的人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| name | string | 人物名称 | N | 能识别的公众人物名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人物位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="imgDetailsRiskDetailObjects">imgDetails的riskDetail下objects数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 物品或标识编号 | N | 保证同一个位置下的物品在不同标签下的编号相同 |
| name | string | 物品名称 | N | 物品名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| qrContent | string | 二维码地址 | N | 仅当命中二维码相关标签时返回 |
| location | int_array | 物品位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="imgDetailsRiskDetailPersons">imgDetails的riskDetail下persons数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 人物编号 | N | 保证同一个人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| person_ratio | float | 人像占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人像位置坐标 | N | 人像位置坐标 |

其中，<span id="imgDetailsRiskDetailOcrText">imgDetails的riskDetail下ocrText的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| text | string | 图片中识别出的文字 | Y | 图片中识别出的文字 |
| matchedLists | json_array | 命中的客户自定义名单列表 | N | 仅在命中客户自定义名单时返回，[详见matchedLists参数](#imgDetailsRiskDetailMatchedLists) |
| riskSegments | json_array | 高风险片段内容 | N | 检测图片包含涉政、暴恐、违禁、广告法等风险内容的时候存在，[详见riskSegments参数](#imgDetailsRiskDetailRiskSegments) |

其中，<span id="imgDetailsRiskDetailMatchedLists">imgDetails的riskDetail下ocrText的matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 命中的名单名称 | N | 命中的名单名称 |
| words | json_array | 命中的敏感词信息 | N | 命中的这个名单中的敏感词信息，[详见words参数](#imgDetailsRiskDetailWords) |

其中，<span id="imgDetailsRiskDetailWords">imgDetails的riskDetail下ocrText的matchedLists的words数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 命中的敏感词 | N | 命中的敏感词 |
| position | int_array | 敏感词所在位置 | N | 敏感词所在位置 |

其中，<span id="imgDetailsRiskDetailRiskSegments">imgDetails的riskDetail下ocrText的riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置，下标从0开始计数 |

其中，<span id="imgDetailsAuxInfo">imgDetails的auxInfo的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segments | int | 实际处理的片段数 | Y | 实际处理的片段数 |
| typeVersion | json_object | 模型版本号 | Y | 对应传入type值的模型版本号，[详见typeVersion参数](#imgDetailsTypeVersion) |
| errorCode | int | 错误码 | N | 可选值：<br/>`2001`：输入数据格式不正确，不是有效的JSON数据<br/>`2002`：输入参数字段非法（缺少必填字段、类型错误、取值非法等）<br/>`2003`：图片下载失败<br/>`2004`：图片过大，超过10M<br/>`2005`：非法图片格式<br/>`2006`：非法风险监控类型 |
| frameTime | int | 截帧时间戳 | N | 当请求参数传入`streamInfo`功能时返回相似功能。13位毫秒级时间戳 |
| qrContent | string | 二维码地址 | N | 返回图片中识别的二维码地址 |
| streamId | string | 流标识 | N | 请求参数中包含streamInfo等参数，传入后会返回相似功能 |
| passThrough | json_object | 透传字段 | N | 客户传入的透传字段。数美内部不会识别处理该字段，随结果返回给用户 |

其中，<span id="imgDetailsTypeVersion">imgDetails的auxInfo的typeVersion的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| ADVERT | string | 广告版本号 | N | 格式为`X.Y`，其中`X`表示主版本号，通常表示模型整体效果迭代；`Y`表示次版本号，通常表示日常例行迭代。例如`1001001.2`表示主版本号为`1001001`，次版本号为`2` |
| EROTIC | string | 色情版本号 | N | 格式为`X.Y`，其中`X`表示主版本号，通常表示模型整体效果迭代；`Y`表示次版本号，通常表示日常例行迭代。例如`1001001.2`表示主版本号为`1001001`，次版本号为`2` |
| IMGTEXTRISK | string | 图片文字违规版本号 | N | 格式为`X.Y`，其中`X`表示主版本号，通常表示模型整体效果迭代；`Y`表示次版本号，通常表示日常例行迭代。例如`1001001.2`表示主版本号为`1001001`，次版本号为`2` |
| POLITY | string | 涉政版本号 | N | 格式为`X.Y`，其中`X`表示主版本号，通常表示模型整体效果迭代；`Y`表示次版本号，通常表示日常例行迭代。例如`1001001.2`表示主版本号为`1001001`，次版本号为`2` |
| QRCODE | string | 二维码版本号 | N | 格式为`X.Y`，其中`X`表示主版本号，通常表示模型整体效果迭代；`Y`表示次版本号，通常表示日常例行迭代。例如`1001001.2`表示主版本号为`1001001`，次版本号为`2` |
| VIOLENT | string | 暴恐版本号 | N | 格式为`X.Y`，其中`X`表示主版本号，通常表示模型整体效果迭代；`Y`表示次版本号，通常表示日常例行迭代。例如`1001001.2`表示主版本号为`1001001`，次版本号为`2` |

其中，<span id="imgDetailsAllLabels">imgDetails的allLabels的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskLevel | string | 风险等级 | Y | 可能返回值：<br/>`REVIEW`：可疑<br/>`REJECT`：违规 |
| riskLabel1 | string | 一级风险标签 | Y | allLabels不为空时必返 |
| riskLabel2 | string | 二级风险标签 | Y | allLabels不为空时必返 |
| riskLabel3 | string | 三级风险标签 | Y | allLabels不为空时必返 |
| riskDescription | string | 风险原因 | Y | allLabels不为空时必返。当riskLevel为PASS时返回正常；其他情况展现形式为："一级标签:二级标签:三级标签"的中文名。仅供人了解风险原因时作为参考，程序请勿依赖该参数的值做逻辑处理 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高。注意：allLabels不为空时必返 |
| riskDetail | json_object | 映射后风险详情 | Y | 格式与imgDetails的riskDetail结构相同。注意：allLabels不为空时必返，[详见riskDetail参数](#imgDetailsAllLabelsRiskDetail) |

其中，<span id="imgDetailsAllLabelsRiskDetail">imgDetails的allLabels的riskDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskSource | int | 风险来源 | Y | 可能取值：<br/>`1000`：无风险<br/>`1001`：文字风险<br/>`1002`：视觉图片风险 |
| face_num | int | 人脸数量 | N | 人脸数量 |
| person_num | int | 人像数量 | N | 人像数量 |
| faces | json_array | 图片中涉政人物的名称及位置信息 | N | 当命中人脸-人脸类型-多人脸时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见faces参数](#imgDetailsAllLabelsFaces) |
| objects | json_array | 物品信息 | N | 返回图片中标识或物品的名称及位置信息，[详见objects参数](#imgDetailsAllLabelsObjects) |
| ocrText | json_object | 返回图片中文字识别内容 | N | 当请求参数imgType字段包含IMGTEXTRISK或ADVERT时存在，[详见ocrText参数](#imgDetailsAllLabelsOcrText) |
| persons | json_array | 图片中人物的名称及位置信息 | N | 当命中'人像-多人'标签时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见persons参数](#imgDetailsAllLabelsPersons) |

其中，<span id="imgDetailsAllLabelsFaces">imgDetails的allLabels的riskDetail的faces数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| face_ratio | float | 人脸占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| id | string | 编号 | N | 图片同一个位置下的人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| name | string | 人物名称 | N | 人物名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人物位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="imgDetailsAllLabelsObjects">imgDetails的allLabels的riskDetail的objects数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 物品或标识编号 | N | 保证同一个位置下的物品在不同标签下的编号相同 |
| name | string | 物品名称 | N | 物品名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| qrContent | string | 返回图片中识别的二维码地址 | N | 返回图片中识别的二维码地址 |
| location | int_array | 物品位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="imgDetailsAllLabelsOcrText">imgDetails的allLabels的riskDetail的ocrText的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| text | string | 图片中识别出的文字 | Y | 图片中识别出的文字 |
| matchedLists | json_array | 命中的客户自定义名单信息 | N | 仅在命中客户自定义名单时返回，[详见matchedLists参数](#imgDetailsAllLabelsMatchedLists) |
| riskSegments | json_array | 高风险片段内容 | N | 检测图片包含涉政、暴恐、违禁、竞品、广告法等风险内容的时候存在，[详见riskSegments参数](#imgDetailsAllLabelsRiskSegments) |

其中，<span id="imgDetailsAllLabelsMatchedLists">imgDetails的allLabels的riskDetail的ocrText的matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 命中的名单名称 | N | 命中的名单名称 |
| words | json_array | 命中的这个名单中的敏感词信息 | N | [详见words参数](#imgDetailsAllLabelsWords) |

其中，<span id="imgDetailsAllLabelsWords">imgDetails的allLabels的riskDetail的ocrText的matchedLists的words数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 命中的敏感词 | N | 命中的敏感词 |
| position | int_array | 敏感词所在位置 | N | 敏感词所在位置 |

其中，<span id="imgDetailsAllLabelsRiskSegments">imgDetails的allLabels的riskDetail的ocrText的riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置，下标从0开始计数 |

其中，<span id="imgDetailsAllLabelsPersons">imgDetails的allLabels的riskDetail的persons数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 编号 | N | 保证同一个人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| person_ratio | float | 人像占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人像位置坐标 | N | 人像位置坐标 |

其中，<span id="imgDetailsBusinessLabels">imgDetails的businessLabels数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| businessDescription | string | 业务标签描述 | Y | 格式为"一级标签:二级标签:三级标签"的中文名称 |
| businessLabel1 | string | 一级业务标签 | Y | 一级业务标签 |
| businessLabel2 | string | 二级业务标签 | Y | 二级业务标签 |
| businessLabel3 | string | 三级业务标签 | Y | 三级业务标签 |
| probability | float | 置信度 | Y | 可选值在0～1之间，值越大，可信度越高 |
| confidenceLevel | int | 置信等级 | N | 可选值在0～2之间，值越大，可信度越高 |
| businessDetail | json_object | 业务标签详情 | N | [详见businessDetail参数](#imgDetailsBusinessDetail) |

其中，<span id="imgDetailsBusinessDetail">imgDetails的businessLabels的businessDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| face_compare_num | int | 人脸对比数量 | N | 当传入FACECOMPARE业务类型和imgCompareBase时存在。imgCompareBase检测传入图片中的人脸数量 |
| face_num | int | 人脸数量 | N | 人脸数量 |
| face_ratio | float | 人脸占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| name | string | 人物名称 | N | 人物名称 |
| person_num | int | 人像数量 | N | 人像数量 |
| person_ratio | float | 人像占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| faces | json_array | 图片中涉政人物的名称及位置信息 | N | 当命中人脸-人脸类型-多人脸时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见faces参数](#imgDetailsBusinessDetailFaces) |
| location | int_array | 位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |
| objects | json_array | 物品信息 | N | 返回图片中标识或物品的名称及位置信息，[详见objects参数](#imgDetailsBusinessDetailObjects) |
| persons | json_array | 图片中人物的名称及位置信息 | N | 当命中'人像-多人'标签时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见persons参数](#imgDetailsBusinessDetailPersons) |

其中，<span id="imgDetailsBusinessDetailFaces">imgDetails的businessLabels的businessDetail的faces数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| face_ratio | float | 人脸占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| id | string | 编号 | N | 图片同一个位置下的人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| name | string | 人物名称 | N | 人物名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人物位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="imgDetailsBusinessDetailObjects">imgDetails的businessLabels的businessDetail的objects数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 物品或标识编号 | N | 保证同一个位置下的物品在不同标签下的编号相同 |
| name | string | 物品名称 | N | 物品名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| qrContent | string | 返回图片中识别的二维码地址 | N | 返回图片中识别的二维码地址 |
| location | int_array | 物品位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="imgDetailsBusinessDetailPersons">imgDetails的businessLabels的businessDetail的persons数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 编号 | N | 保证同一个人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| person_ratio | float | 人像占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人像位置坐标 | N | 人像位置坐标 |

其中，<span id="imgDetailsDisposal">imgDetails的disposal的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskDescription | string | 映射后风险原因 | Y | 当riskLevel为PASS时为正常 |
| riskLabel1 | string | 映射后一级风险标签 | Y | 一级风险标签，当数美标签未映射上自定义标签，且disposal下的riskLevel为PASS时，riskLabel1值为normal |
| riskLabel2 | string | 映射后二级风险标签 | Y | 二级风险标签，当数美标签未映射上自定义标签，且disposal下的riskLevel为PASS时，riskLabel2值为空 |
| riskLabel3 | string | 映射后三级风险标签 | Y | 三级风险标签，当数美标签未映射上自定义标签，且disposal下的riskLevel为PASS时，riskLabel3值为空 |
| riskLevel | string | 处置建议 | Y | 若贵司有自己的处置规则，数美可按照贵司的处置逻辑配置并返回对应的处置建议；若规则标签未映射上，则返回默认处置建议 |
| riskDetail | json_object | 映射后风险详情 | Y | 格式与imgDetails的riskDetail结构相同，[详见riskDetail参数](#imgDetailsDisposalRiskDetail) |

其中，<span id="imgDetailsDisposalRiskDetail">imgDetails的disposal的riskDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskSource | int | 风险来源 | Y | 可能取值：<br/>`1000`：无风险<br/>`1001`：文字风险<br/>`1002`：视觉图片风险 |
| face_num | int | 人脸数量 | N | 人脸数量 |
| person_num | int | 人像数量 | N | 人像数量 |
| faces | json_array | 图片中涉政人物的名称及位置信息 | N | 当命中人脸-人脸类型-多人脸时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见faces参数](#imgDetailsDisposalFaces) |
| objects | json_array | 物品信息 | N | 返回图片中标识或物品的名称及位置信息，[详见objects参数](#imgDetailsDisposalObjects) |
| ocrText | json_object | 返回图片中文字识别内容 | N | 当请求参数imgType字段包含IMGTEXTRISK或ADVERT时存在，[详见ocrText参数](#imgDetailsDisposalOcrText) |
| persons | json_array | 图片中人物的名称及位置信息 | N | 当命中'人像-多人'标签时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见persons参数](#imgDetailsDisposalPersons) |

其中，<span id="imgDetailsDisposalFaces">imgDetails的disposal的riskDetail的faces数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| face_ratio | float | 人脸占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| id | string | 编号 | N | 图片同一个位置下的人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| name | string | 人物名称 | N | 人物名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人物位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="imgDetailsDisposalObjects">imgDetails的disposal的riskDetail的objects数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 物品或标识编号 | N | 保证同一个位置下的物品在不同标签下的编号相同 |
| name | string | 物品名称 | N | 物品名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| qrContent | string | 返回图片中识别的二维码地址 | N | 返回图片中识别的二维码地址 |
| location | int_array | 物品位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="imgDetailsDisposalOcrText">imgDetails的disposal的riskDetail的ocrText的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| text | string | 图片中识别出的文字 | Y | 图片中识别出的文字 |
| matchedLists | json_array | 命中的客户自定义名单信息 | N | 仅在命中客户自定义名单时返回，[详见matchedLists参数](#imgDetailsDisposalMatchedLists) |
| riskSegments | json_array | 高风险片段内容 | N | 检测图片包含涉政、暴恐、违禁、竞品、广告法等风险内容的时候存在，[详见riskSegments参数](#imgDetailsDisposalRiskSegments) |

其中，<span id="imgDetailsDisposalMatchedLists">imgDetails的disposal的riskDetail的ocrText的matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 命中的名单名称 | N | 命中的名单名称 |
| words | json_array | 命中的这个名单中的敏感词信息 | N | [详见words参数](#imgDetailsDisposalWords) |

其中，<span id="imgDetailsDisposalWords">imgDetails的disposal的riskDetail的ocrText的matchedLists的words数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 命中的敏感词 | N | 命中的敏感词 |
| position | int_array | 敏感词所在位置 | N | 敏感词所在位置 |

其中，<span id="imgDetailsDisposalRiskSegments">imgDetails的disposal的riskDetail的ocrText的riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置，下标从0开始计数 |

其中，<span id="imgDetailsDisposalPersons">imgDetails的disposal的riskDetail的persons数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 编号 | N | 保证同一个人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| person_ratio | float | 人像占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人像位置坐标 | N | 人像位置坐标 |

其中，<span id="imgDetailsTokenLabels">imgDetails的tokenLabels的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| UGC_account_risk | json_object | UGC内容相关风险 | N | UGC内容相关风险，[详见UGC_account_risk参数](#imgDetailsUGCAccountRisk) |
| machine_account_risk | json_object | 机器控制相关风险 | N | 机器控制相关风险，[详见machine_account_risk参数](#imgDetailsMachineAccountRisk) |
| scene_account_risk | json_object | 场景账号风险 | N | 场景账号风险，仅在特殊场景下可获得，如航空公司等，[详见scene_account_risk参数](#imgDetailsSceneAccountRisk) |

其中，<span id="imgDetailsUGCAccountRisk">imgDetails的tokenLabels的UGC_account_risk的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| b_advertise_risk_tokenid | int | 广告风险 | N | 可选值：<br/>`0`：当前未检测到广告风险<br/>`1`：存在广告风险 |
| b_advertise_risk_tokenid_last_ts | int | 广告风险时间 | N | 广告风险时间戳 |
| b_politics_risk_tokenid | int | 涉政风险 | N | 可选值：<br/>`0`：当前未识别到涉政风险<br/>`1`：存在涉政风险 |
| b_politics_risk_tokenid_last_ts | int | 涉政风险时间 | N | 涉政风险时间戳 |
| b_sexy_risk_tokenid | int | 色情风险 | N | 可选值：<br/>`0`：当前暂时未检测到色情风险<br/>`1`：存在色情风险 |
| b_sexy_risk_tokenid_last_ts | int | 色情风险时间 | N | 色情风险时间戳 |

其中，<span id="imgDetailsMachineAccountRisk">imgDetails的tokenLabels的machine_account_risk的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| b_machine_control_tokenid | int | 机器账号 | N | 可选值：<br/>`0`：非机器控制账号<br/>`1`：机器控制账号 |
| b_machine_control_tokenid_last_ts | int | 机器账号时间 | N | 机器账号时间戳 |
| b_offer_wall_tokenid | int | 积分墙账号 | N | 可选值：<br/>`0`：非积分墙账号<br/>`1`：积分墙账号 |
| b_offer_wall_tokenid_last_ts | int | 积分墙账号时间 | N | 积分墙账号时间戳 |

其中，<span id="imgDetailsSceneAccountRisk">imgDetails的tokenLabels的scene_account_risk的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| i_tout_risk_tokenid | int | 航空公司占座账号 | N | 可选值：<br/>`0`：非航空公司占座账号<br/>`1`：航空公司占座账号 |
| i_tout_risk_tokenid_last_ts | int | 航空公司占座时间 | N | 航空公司占座时间戳 |

其中，<span id="audioDetails">audioDetails</span>的内容如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| requestId | string | 请求标识 | Y | 本次请求的唯一标识，用于问题排查和效果优化，强烈建议保存 |
| code | int | 返回码 | Y | `1100`：成功<br/>`1101`：正在处理中<br/>`1901`：QPS超限<br/>`1902`：参数不合法<br/>`1903`：服务失败<br/>`1904`：下载失败<br/>`1905`：解码失败<br/>`9100`：余额不足<br/>除message和requestId之外的字段，只有当code为1100时才会存在 |
| message | string | 返回码描述 | Y | 和code对应：成功、正在处理中、QPS超限、参数不合法、服务失败、下载失败、解码失败、余额不足 |
| riskLevel | string | 处置建议 | Y | 可能返回值：<br/>`PASS`：正常，建议直接放行<br/>`REVIEW`：可疑，建议人工审核<br/>`REJECT`：违规，建议直接拦截<br/>建议：对接初期不直接使用结果，进行拦截尺度调优，符合预期后再进行使用 |
| audioText | string | 整段音频转译文本结果 | Y | 整段音频转译文本结果 |
| audioTime | int | 整段音频的音频时长 | Y | 单位秒 |
| audioDetail | json_array | 音频片段信息 | Y | 回调的音频片段信息，[详见audioDetail参数](#audioDetail) |

其中，<span id="audioDetail">audioDetail</span>具体参数如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| requestId | string | 请求标识 | Y | 音频片段请求唯一标识 |
| audioStarttime | float | 音频片段起始时间 | Y | 相对音频开始的时间距离，单位是秒 |
| audioEndtime | float | 音频片段结束时间 | Y | 相对音频开始的时间距离，单位是秒 |
| audioUrl | string | 音频片段链接 | Y | mp3格式 |
| riskLevel | string | 处置建议 | Y | 可能返回值：<br/>`PASS`：正常，建议直接放行<br/>`REVIEW`：可疑，建议人工审核<br/>`REJECT`：违规，建议直接拦截 |
| businessLabels | json_array | 业务标签 | N | 命中的所有业务标签以及详细信息，[详见businessLabels参数](#audioDetailBusinessLabels) |
| allLabels | json_array | 风险标签列表 | N | 命中的所有风险标签以及详情信息，[详见allLabels参数](#audioDetailAllLabels) |
| riskLabel1 | string | 一级风险标签 | Y | 一级风险标签，当riskLevel为`PASS`时返回`normal` |
| riskLabel2 | string | 二级风险标签 | Y | 二级风险标签，当riskLevel为`PASS`时为空 |
| riskLabel3 | string | 三级风险标签 | Y | 三级风险标签，当riskLevel为`PASS`时为空 |
| riskDescription | string | 风险原因 | Y | 当riskLevel为`PASS`时为"正常" |
| riskDetail | json_object | 风险详情 | N | 风险详情，[详见riskDetail参数](#audioDetailRiskDetail) |

其中，<span id="audioDetailBusinessLabels">audioDetail的businessLabels数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| businessLabel1 | string | 一级业务标签 | Y | 一级业务标签 |
| businessLabel2 | string | 二级业务标签 | Y | 二级业务标签 |
| businessLabel3 | string | 三级业务标签 | Y | 三级业务标签 |
| businessDescription | string | 业务标签描述 | Y | 格式为"一级标签:二级标签:三级标签"的中文名称 |
| confidenceLevel | int | 置信等级 | N | 可选值在0～2之间，值越大，可信度越高 |
| probability | float | 置信度 | Y | 可选值为0~1，值越大，可信度越高 |
| businessDetail | json_object | 业务标签详情 | N | 保留字段 |

其中，<span id="audioDetailAllLabels">audioDetail的allLabels数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskLevel | string | 风险等级 | Y | 可能返回值：<br/>`REVIEW`：可疑<br/>`REJECT`：违规 |
| riskLabel1 | string | 一级风险标签 | Y | allLabels不为空时必返 |
| riskLabel2 | string | 二级风险标签 | Y | allLabels不为空时必返 |
| riskLabel3 | string | 三级风险标签 | Y | allLabels不为空时必返 |
| riskDescription | string | 风险原因 | Y | allLabels不为空时必返。当riskLevel为PASS时返回正常；其他情况展现形式为："一级标签:二级标签:三级标签"的中文名。仅供人了解风险原因时作为参考，程序请勿依赖该参数的值做逻辑处理 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，风险可能性越高，值越小，无风险可能性越高。注意：allLabels不为空时必返 |
| riskDetail | json_object | 映射后风险详情 | Y | 格式与audioDetail的riskDetail结构相同。注意：allLabels不为空时必返，[详见riskDetail参数](#audioDetailAllLabelsRiskDetail) |

其中，<span id="audioDetailAllLabelsRiskDetail">audioDetail的allLabels的riskDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskSource | int | 风险来源 | Y | 可能取值：<br/>`1000`：无风险<br/>`1001`：文字风险<br/>`1003`：音频语音风险 |
| audioText | string | 音频转译文本的结果 | N | 音频转译文本的结果 |
| matchedLists | json_array | 命中的客户自定义名单信息 | N | 仅在命中客户自定义名单时返回，[详见matchedLists参数](#audioDetailAllLabelsMatchedLists) |
| riskSegments | json_array | 高风险内容片段 | N | [详见riskSegments参数](#audioDetailAllLabelsRiskSegments) |

其中，<span id="audioDetailAllLabelsMatchedLists">audioDetail的allLabels的riskDetail的matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 客户自定义名单名称 | Y | 客户自定义名单名称 |
| words | json_array | 命中的这个名单中的敏感词信息 | Y | [详见words参数](#audioDetailAllLabelsWords) |

其中，<span id="audioDetailAllLabelsWords">audioDetail的allLabels的riskDetail的matchedLists的words数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 敏感词 | Y | 敏感词 |
| position | int_array | 敏感词所在位置 | Y | 敏感词所在位置 |

其中，<span id="audioDetailAllLabelsRiskSegments">audioDetail的allLabels的riskDetail的riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置 |

其中，<span id="audioDetailRiskDetail">audioDetail的riskDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskSource | int | 风险来源 | Y | 可能取值：<br/>`1000`：无风险<br/>`1001`：文字风险<br/>`1003`：音频语音风险 |
| audioText | string | 音频转译文本的结果 | N | 音频转译文本的结果 |
| matchedLists | json_array | 命中的客户自定义名单信息 | N | 仅在命中客户自定义名单时返回，[详见matchedLists参数](#audioDetailMatchedLists) |
| riskSegments | json_array | 高风险内容片段 | N | [详见riskSegments参数](#audioDetailRiskSegments) |

其中，<span id="audioDetailMatchedLists">audioDetail的riskDetail的matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 客户自定义名单名称 | Y | 客户自定义名单名称 |
| words | json_array | 命中的这个名单中的敏感词信息 | Y | [详见words参数](#audioDetailWords) |

其中，<span id="audioDetailWords">audioDetail的riskDetail的matchedLists的words数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 敏感词 | Y | 敏感词 |
| position | int_array | 敏感词所在位置 | Y | 敏感词所在位置 |

其中，<span id="audioDetailRiskSegments">audioDetail的riskDetail的riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置 |

其中，<span id="videoDetails">videoDetails</span>具体参数如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| code | int | 返回码 | Y | `1100`：成功<br/>`1901`：QPS超限<br/>`1902`：参数不合法<br/>`1903`：服务失败<br/>`1905`：字数超限 |
| message | string | 返回码描述 | Y | 和code对应：成功、QPS超限、参数不合法、服务失败、字数超限 |
| requestId | string | 请求标识 | Y | 本次请求数据的唯一标识，用于问题排查和效果优化，强烈建议保存 |
| riskLevel | string | 处置建议 | Y | 可能返回值：<br/>`PASS`：正常，建议直接放行<br/>`REVIEW`：可疑，建议人工审核<br/>`REJECT`：违规，建议直接拦截 |
| frameDetail | json_array | 风险详情 | N | 有风险片段或returnAllVideoImg=1时返回，[详见frameDetail说明](#frameDetail) |
| audioDetail | json_array | 音频片段信息 | N | 有风险片段或returnAllVideoAudio=1时返回，[详见audioDetail说明](#videoAudioDetail) |
| auxInfo | json_object | 辅助信息 | N | code为1100时存在，[详见auxInfo说明](#videoAuxInfo) |
| tokenProfileLabels | json_array | 账号属性标签 | N | 仅在开启功能时返回，[详见tokenProfileLabels说明](#tokenProfileLabels) |
| tokenRiskLabels | json_array | 账号风险标签 | N | 仅在开启功能时返回，[详见tokenProfileLabels说明](#tokenProfileLabels) |

其中，<span id="frameDetail">frameDetail</span>具体参数如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| requestId | string | 请求标识 | Y | 本次请求数据的唯一标识，用于问题排查和效果优化，强烈建议保存 |
| imgUrl | string | 截帧图片地址 | Y | 截帧图片地址 |
| riskDescription | string | 风险描述 | Y | 当riskLevel为`PASS`时返回：正常。格式为："一级风险标签：二级风险标签：三级风险标签"，的中文名称。对于命中用户自定义名单时返回：命中自定义名单。 |
| riskLabel1 | string | 一级风险标签 | Y | 一级风险标签，当riskLevel为`PASS`时返回`normal` |
| riskLabel2 | string | 二级风险标签 | Y | 二级风险标签，当riskLevel为`PASS`时为空 |
| riskLabel3 | string | 三级风险标签 | Y | 三级风险标签，当riskLevel为`PASS`时为空 |
| riskLevel | string | 处置建议 | Y | 可能返回值：<br/>`PASS`：正常，建议直接放行<br/>`REVIEW`：可疑，建议人工审核<br/>`REJECT`：违规，建议直接拦截 |
| allLabels | json_array | 风险标签列表 | Y | 命中的所有风险标签以及详情信息，[详见allLabels参数](#frameAllLabels) |
| auxInfo | json_object | 辅助信息 | Y | 辅助信息，[详见auxInfo参数](#frameAuxInfo) |
| riskDetail | json_object | 风险详情 | Y | 风险详情，[详见riskDetail参数](#frameRiskDetail) |
| imgText | string | 截帧图片OCR文本内容 | N | 截帧图片OCR文字识别，仅传入ADVERT、IMGTEXTRISK时返回 |
| time | float | 截帧在视频文件中的时间 | N | 截帧图片相对视频文件的时间，单位为秒 |
| businessLabels | json_array | 业务标签 | N | 命中的所有业务标签以及详细信息，[详见businessLabels参数](#frameBusinessLabels) |

其中，<span id="frameAllLabels">frameDetail的allLabels数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskLevel | string | 风险等级 | Y | 可能返回值：<br/>`REVIEW`：可疑<br/>`REJECT`：违规 |
| riskLabel1 | string | 一级风险标签 | Y | allLabels不为空时必返 |
| riskLabel2 | string | 二级风险标签 | Y | allLabels不为空时必返 |
| riskLabel3 | string | 三级风险标签 | Y | allLabels不为空时必返 |
| riskDescription | string | 风险原因 | Y | allLabels不为空时必返。当riskLevel为PASS时返回正常；其他情况展现形式为："一级标签:二级标签:三级标签"的中文名。仅供人了解风险原因时作为参考，程序请勿依赖该参数的值做逻辑处理 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高。注意：allLabels不为空时必返 |
| riskDetail | json_object | 映射后风险详情 | Y | 格式与frameDetail的riskDetail结构相同。注意：allLabels不为空时必返，[详见riskDetail参数](#frameAllLabelsRiskDetail) |

其中，<span id="frameAllLabelsRiskDetail">frameDetail的allLabels的riskDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskSource | int | 风险来源 | Y | 可能取值：<br/>`1000`：无风险<br/>`1001`：文字风险<br/>`1002`：视觉图片风险 |
| face_num | int | 人脸数量 | N | 人脸数量 |
| person_num | int | 人像数量 | N | 人像数量 |
| faces | json_array | 图片中涉政人物的名称及位置信息 | N | 当命中人脸-人脸类型-多人脸时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见faces参数](#frameAllLabelsFaces) |
| objects | json_array | 物品信息 | N | 返回图片中标识或物品的名称及位置信息，[详见objects参数](#frameAllLabelsObjects) |
| ocrText | json_object | 返回图片中文字识别内容 | N | 当请求参数imgType字段包含IMGTEXTRISK或ADVERT时存在，[详见ocrText参数](#frameAllLabelsOcrText) |
| persons | json_array | 图片中人物的名称及位置信息 | N | 当命中'人像-多人'标签时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见persons参数](#frameAllLabelsPersons) |

其中，<span id="frameAllLabelsFaces">frameDetail的allLabels的riskDetail的faces数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| face_ratio | float | 人脸占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| id | string | 人物编号 | N | 图片同一个位置下的人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| name | string | 人物名称 | N | 能识别的公众人物名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人物位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="frameAllLabelsObjects">frameDetail的allLabels的riskDetail的objects数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 物品或标识编号 | N | 保证同一个位置下的物品在不同标签下的编号相同 |
| name | string | 物品名称 | N | 物品名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| qrContent | string | 二维码地址 | N | 仅当命中二维码相关标签时返回 |
| location | int_array | 物品位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="frameAllLabelsOcrText">frameDetail的allLabels的riskDetail的ocrText的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| text | string | 图片中识别出的文字 | Y | 图片中识别出的文字 |
| matchedLists | json_array | 命中的客户自定义名单信息 | N | 仅在命中客户自定义名单时返回，[详见matchedLists参数](#frameAllLabelsMatchedLists) |
| riskSegments | json_array | 高风险片段内容 | N | 检测图片包含涉政、暴恐、违禁、竞品、广告法等风险内容的时候存在，[详见riskSegments参数](#frameAllLabelsRiskSegments) |

其中，<span id="frameAllLabelsMatchedLists">frameDetail的allLabels的riskDetail的ocrText的matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 命中的名单名称 | N | 命中的名单名称 |
| words | json_array | 命中的这个名单中的敏感词信息 | N | [详见words参数](#frameAllLabelsWords) |

其中，<span id="frameAllLabelsWords">frameDetail的allLabels的riskDetail的ocrText的matchedLists的words数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 命中的敏感词 | N | 命中的敏感词 |
| position | int_array | 敏感词所在位置 | N | 敏感词所在位置 |

其中，<span id="frameAllLabelsRiskSegments">frameDetail的allLabels的riskDetail的ocrText的riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置，下标从0开始计数 |

其中，<span id="frameAllLabelsPersons">frameDetail的allLabels的riskDetail的persons数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 人物编号 | N | 保证同一个人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| person_ratio | float | 人像占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人像位置坐标 | N | 人像位置坐标 |

其中，<span id="frameAuxInfo">frameDetail的auxInfo的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| similarity | float | 相似度 | Y | 返回当前截帧图片和上一帧截帧图片的相似度。视频文件初始第一帧将比对纯黑背景图片。与上一张截帧图片的相似概率值，取值范围[0-1]，数值越接近1越相似 |
| qrContent | string | 二维码地址 | N | 返回图片中识别的二维码地址 |

其中，<span id="frameRiskDetail">frameDetail的riskDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskSource | int | 风险来源 | Y | 可能取值：<br/>`1000`：无风险<br/>`1001`：文字风险<br/>`1002`：视觉图片风险 |
| face_num | int | 人脸数量 | N | 人脸数量 |
| person_num | int | 人像数量 | N | 人像数量 |
| faces | json_array | 图片中涉政人物的名称及位置信息 | N | 当命中人脸-人脸类型-多人脸时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见faces参数](#frameRiskDetailFaces) |
| objects | json_array | 物品信息 | N | 返回图片中标识或物品的名称及位置信息，[详见objects参数](#frameRiskDetailObjects) |
| ocrText | json_object | 返回图片中文字识别内容 | N | 当请求参数imgType字段包含IMGTEXTRISK或ADVERT时存在，[详见ocrText参数](#frameRiskDetailOcrText) |
| persons | json_array | 图片中人物的名称及位置信息 | N | 当命中'人像-多人'标签时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见persons参数](#frameRiskDetailPersons) |

其中，<span id="frameRiskDetailFaces">frameDetail的riskDetail的faces数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| face_ratio | float | 人脸占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| id | string | 人物编号 | N | 图片同一个位置下的人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| name | string | 人物名称 | N | 能识别的公众人物名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人物位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="frameRiskDetailObjects">frameDetail的riskDetail的objects数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 物品或标识编号 | N | 保证同一个位置下的物品在不同标签下的编号相同 |
| name | string | 物品名称 | N | 物品名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| qrContent | string | 二维码地址 | N | 仅当命中二维码相关标签时返回 |
| location | int_array | 物品位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="frameRiskDetailOcrText">frameDetail的riskDetail的ocrText的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| text | string | 图片中识别出的文字 | Y | 图片中识别出的文字 |
| matchedLists | json_array | 命中的客户自定义名单信息 | N | 仅在命中客户自定义名单时返回，[详见matchedLists参数](#frameRiskDetailMatchedLists) |
| riskSegments | json_array | 高风险片段内容 | N | 检测图片包含涉政、暴恐、违禁、竞品、广告法等风险内容的时候存在，[详见riskSegments参数](#frameRiskDetailRiskSegments) |

其中，<span id="frameRiskDetailMatchedLists">frameDetail的riskDetail的ocrText的matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 命中的名单名称 | N | 命中的名单名称 |
| words | json_array | 命中的这个名单中的敏感词信息 | N | [详见words参数](#frameRiskDetailWords) |

其中，<span id="frameRiskDetailWords">frameDetail的riskDetail的ocrText的matchedLists的words数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 命中的敏感词 | N | 命中的敏感词 |
| position | int_array | 敏感词所在位置 | N | 敏感词所在位置 |

其中，<span id="frameRiskDetailRiskSegments">frameDetail的riskDetail的ocrText的riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置，下标从0开始计数 |

其中，<span id="frameRiskDetailPersons">frameDetail的riskDetail的persons数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 人物编号 | N | 保证同一个人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| person_ratio | float | 人像占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人像位置坐标 | N | 人像位置坐标 |

其中，<span id="frameBusinessLabels">frameDetail的businessLabels数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| businessDescription | string | 业务标签描述 | Y | 格式为"一级标签:二级标签:三级标签"的中文名称 |
| businessLabel1 | string | 一级业务标签 | Y | 一级业务标签 |
| businessLabel2 | string | 二级业务标签 | Y | 二级业务标签 |
| businessLabel3 | string | 三级业务标签 | Y | 三级业务标签 |
| probability | float | 置信度 | Y | 可选值在0～1之间，值越大，可信度越高 |
| confidenceLevel | int | 置信等级 | N | 可选值在0～2之间，值越大，可信度越高 |
| businessDetail | json_object | 业务标签详情 | N | [详见businessDetail参数](#frameBusinessDetail) |

其中，<span id="frameBusinessDetail">frameDetail的businessLabels的businessDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| face_num | int | 人脸数量 | N | 人脸数量 |
| person_num | int | 人像数量 | N | 人像数量 |
| faces | json_array | 图片中涉政人物的名称及位置信息 | N | 当命中人脸-人脸类型-多人脸时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见faces参数](#frameBusinessDetailFaces) |
| objects | json_array | 物品信息 | N | 返回图片中标识或物品的名称及位置信息，[详见objects参数](#frameBusinessDetailObjects) |
| persons | json_array | 图片中人物的名称及位置信息 | N | 当命中'人像-多人'标签时，数组元素会有多个，最多10（如果超过10个，选择probability最高的10个），[详见persons参数](#frameBusinessDetailPersons) |

其中，<span id="frameBusinessDetailFaces">frameDetail的businessLabels的businessDetail的faces数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| face_ratio | float | 人脸占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| id | string | 人物编号 | N | 图片同一个位置下的人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| name | string | 人物名称 | N | 能识别的公众人物名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人物位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="frameBusinessDetailObjects">frameDetail的businessLabels的businessDetail的objects数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 物品或标识编号 | N | 保证同一个位置下的物品在不同标签下的编号相同 |
| name | string | 物品名称 | N | 物品名称 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| qrContent | string | 二维码地址 | N | 仅当命中二维码相关标签时返回 |
| location | int_array | 物品位置信息 | N | 该数组有四个值，分别代表左上角的坐标和右下角的坐标。例如[207,522,340,567] 207代表的是左上角的x坐标 522代表左上角的y坐标 340代表的是右下角的x坐标 567代表的是右下角的y坐标 |

其中，<span id="frameBusinessDetailPersons">frameDetail的businessLabels的businessDetail的persons数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| id | string | 人物编号 | N | 保证同一个人在不同标签下的编号相同。如果同一个人在图片中出现n次，分配n个ID |
| person_ratio | float | 人像占比 | N | 在区间0-1，数值越大，人脸占比越高 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高 |
| location | int_array | 人像位置坐标 | N | 人像位置坐标 |

其中，<span id="videoAudioDetail">videoDetails的audioDetail</span>具体参数如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| requestId | string | 请求标识 | Y | 本次请求数据的唯一标识，用于问题排查和效果优化，强烈建议保存 |
| audioUrl | string | 音频片段地址 | Y | 音频片段地址 |
| riskDescription | string | 风险描述 | Y | 当riskLevel为`PASS`时返回：正常。格式为："一级风险标签：二级风险标签：三级风险标签"，的中文名称。对于命中用户自定义名单时返回：命中自定义名单。 |
| riskLabel1 | string | 一级风险标签 | Y | 一级风险标签，当riskLevel为`PASS`时返回`normal` |
| riskLabel2 | string | 二级风险标签 | Y | 二级风险标签，当riskLevel为`PASS`时为空 |
| riskLabel3 | string | 三级风险标签 | Y | 三级风险标签，当riskLevel为`PASS`时为空 |
| riskLevel | string | 处置建议 | Y | 可能返回值：<br/>`PASS`：正常，建议直接放行<br/>`REVIEW`：可疑，建议人工审核<br/>`REJECT`：违规，建议直接拦截 |
| allLabels | json_array | 风险标签列表 | Y | 命中的所有风险标签以及详情信息，[详见allLabels参数](#videoAudioAllLabels) |
| audioEndtime | float | 音频片段结束时间 | N | 相对音频开始时间的距离，单位是秒 |
| audioStarttime | float | 音频片段开始时间 | N | 相对音频开始时间的距离，单位是秒 |
| audioText | string | 该片段识别的文字内容 | N | 该片段识别的文字内容 |
| businessLabels | json_array | 业务标签 | N | 命中的所有业务标签以及详细信息，[详见businessLabels参数](#videoAudioBusinessLabels) |
| riskDetail | json_object | 风险详情 | N | 风险详情，[详见riskDetail参数](#videoAudioRiskDetail) |

其中，<span id="videoAudioAllLabels">videoDetails的audioDetail的allLabels数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskLevel | string | 风险等级 | Y | 可能返回值：<br/>`REVIEW`：可疑<br/>`REJECT`：违规 |
| riskLabel1 | string | 一级风险标签 | Y | allLabels不为空时必返 |
| riskLabel2 | string | 二级风险标签 | Y | allLabels不为空时必返 |
| riskLabel3 | string | 三级风险标签 | Y | allLabels不为空时必返 |
| riskDescription | string | 风险原因 | Y | allLabels不为空时必返。当riskLevel为PASS时返回正常；其他情况展现形式为："一级标签:二级标签:三级标签"的中文名。仅供人了解风险原因时作为参考，程序请勿依赖该参数的值做逻辑处理 |
| probability | float | 置信度 | N | 可选值在0～1之间，值越大，可信度越高。注意：allLabels不为空时必返 |
| riskDetail | json_object | 映射后风险详情 | Y | 格式与videoDetails的audioDetail的riskDetail结构相同。注意：allLabels不为空时必返，[详见riskDetail参数](#videoAudioAllLabelsRiskDetail) |

其中，<span id="videoAudioAllLabelsRiskDetail">videoDetails的audioDetail的allLabels的riskDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskSource | int | 风险来源 | Y | 可能取值：<br/>`1000`：无风险<br/>`1001`：文字风险<br/>`1003`：音频语音风险 |
| audioText | string | 该片段识别的文字内容 | N | 该片段识别的文字内容 |
| matchedLists | json_array | 命中的客户自定义名单信息 | N | 仅在命中客户自定义名单时返回，[详见matchedLists参数](#videoAudioAllLabelsMatchedLists) |
| riskSegments | json_array | 高风险片段内容 | N | 检测图片包含涉政、暴恐、违禁、竞品、广告法等风险内容的时候存在，[详见riskSegments参数](#videoAudioAllLabelsRiskSegments) |

其中，<span id="videoAudioAllLabelsMatchedLists">videoDetails的audioDetail的allLabels的riskDetail的matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 名单名称 | N | 名单名称 |
| words | json_array | 命中的这个名单中的敏感词信息 | N | [详见words参数](#videoAudioAllLabelsWords) |

其中，<span id="videoAudioAllLabelsWords">videoDetails的audioDetail的allLabels的riskDetail的matchedLists的words数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 敏感词 | N | 命中的敏感词 |
| position | int_array | 敏感词所在位置 | N | 敏感词所在位置，下标从0开始计数 |

其中，<span id="videoAudioAllLabelsRiskSegments">videoDetails的audioDetail的allLabels的riskDetail的riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置，下标从0开始计数 |

其中，<span id="videoAudioBusinessLabels">videoDetails的audioDetail的businessLabels数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| businessDescription | string | 业务标签描述 | Y | 格式为"一级标签:二级标签:三级标签"的中文名称 |
| businessLabel1 | string | 一级业务标签 | Y | 一级业务标签 |
| businessLabel2 | string | 二级业务标签 | Y | 二级业务标签 |
| businessLabel3 | string | 三级业务标签 | Y | 三级业务标签 |
| probability | float | 置信度 | Y | 可选值在0～1之间，值越大，可信度越高 |
| confidenceLevel | int | 置信等级 | N | 可选值在0～2之间，值越大，可信度越高 |
| businessDetail | json_object | 业务标签详情 | N | [详见businessDetail参数](#videoAudioBusinessDetail) |

其中，<span id="videoAudioBusinessDetail">videoDetails的audioDetail的businessLabels的businessDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskSource | int | 风险来源 | Y | 可能取值：<br/>`1000`：无风险<br/>`1001`：文字风险<br/>`1003`：音频语音风险 |
| audioText | string | 该片段识别的文字内容 | N | 该片段识别的文字内容 |
| matchedLists | json_array | 命中的客户自定义名单信息 | N | 仅在命中客户自定义名单时返回，[详见matchedLists参数](#videoAudioBusinessMatchedLists) |
| riskSegments | json_array | 高风险片段内容 | N | 检测音频包含未成年，唱歌等风险内容的时候存在，[详见riskSegments参数](#videoAudioBusinessRiskSegments) |

其中，<span id="videoAudioBusinessMatchedLists">videoDetails的audioDetail的businessLabels的businessDetail的matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 名单名称 | N | 名单名称 |
| words | json_array | 命中的这个名单中的敏感词信息 | N | [详见words参数](#videoAudioBusinessWords) |

其中，<span id="videoAudioBusinessWords">videoDetails的audioDetail的businessLabels的businessDetail的matchedLists的words数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 敏感词 | N | 命中的敏感词 |
| position | int_array | 敏感词所在位置 | N | 敏感词所在位置，下标从0开始计数 |

其中，<span id="videoAudioBusinessRiskSegments">videoDetails的audioDetail的businessLabels的businessDetail的riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置，下标从0开始计数 |

其中，<span id="videoAudioRiskDetail">videoDetails的audioDetail的riskDetail的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| riskSource | int | 风险来源 | Y | 可能取值：<br/>`1000`：无风险<br/>`1001`：文字风险<br/>`1003`：音频语音风险 |
| audioText | string | 该片段识别的文字内容 | N | 该片段识别的文字内容 |
| matchedLists | json_array | 命中的客户自定义名单信息 | N | 仅在命中客户自定义名单时返回，[详见matchedLists参数](#videoAudioRiskDetailMatchedLists) |
| riskSegments | json_array | 高风险片段内容 | N | 检测图片包含涉政、暴恐、违禁、竞品、广告法等风险内容的时候存在，[详见riskSegments参数](#videoAudioRiskDetailRiskSegments) |

其中，<span id="videoAudioRiskDetailMatchedLists">videoDetails的audioDetail的riskDetail的matchedLists数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 名单名称 | N | 名单名称 |
| words | json_array | 命中的这个名单中的敏感词信息 | N | [详见words参数](#videoAudioRiskDetailWords) |

其中，<span id="videoAudioRiskDetailWords">videoDetails的audioDetail的riskDetail的matchedLists的words数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| word | string | 命中的敏感词 | N | 命中的敏感词 |
| position | int_array | 敏感词所在位置 | N | 敏感词所在位置，下标从0开始计数 |

其中，<span id="videoAudioRiskDetailRiskSegments">videoDetails的audioDetail的riskDetail的riskSegments数组每个元素的内容如下：</span>

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| segment | string | 高风险内容片段 | N | 高风险内容片段 |
| position | int_array | 高风险内容片段所在位置 | N | 高风险内容片段所在位置，下标从0开始计数 |

其中，<span id="videoAuxInfo">videoDetails的auxInfo</span>具体参数如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| audioDuration | float | 当前请求中的视频里的音频时长 | Y | 单位是秒，与计费数目一致。审核视频时，如果视频文件中音轨数据和视频时长不一致，计费时长以实际的音轨时长为准；例如可能会存在没有音轨的情况，计费时长就为0 |
| frameCount | int | 返回的视频截帧数量 | Y | returnAllImg=0时为风险数量，returnAllImg=1时为全部数量 |
| videoDuration | float | 视频时长 | Y | 单位是秒 |

其中，<span id="auxInfo">auxInfo</span>的内容如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| textNum | int | 当前请求中的字符数 | Y | 当前请求中的字符数，与计费数目一致。字符数包括汉字、英文、标点符号、空格等 |
| imgNum | int | 当前请求中的图片数 | Y | 当前请求中的图片数，与计费数目一致。如遇动图会截取3帧；如遇长图会进行切分 |
| audioNum | int | 当前请求中的音频数 | Y | 当前请求中的音频数，与计费数目一致 |
| videoNum | int | 当前请求中的视频数 | Y | 当前请求中的视频数，与计费数目一致 |
| passThrough | json_object | 透传字段 | N | 客户传入的透传字段，数美内部不会对该字段进行识别处理，会随结果原样返回给用户 |
| archiveManifestDetail | json_object | 压缩包目录清单 | N | 仅当`fileFormat`为压缩包类型且公司已开启目录清单配置、解析成功时返回，[详见archiveManifestDetail参数](#archiveManifestDetail) |

其中，<span id="archiveManifestDetail">archiveManifestDetail</span>为压缩包内文件目录树，根节点及各子节点字段如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| name | string | 文件或目录名 | Y | 根节点为空字符串 |
| type | string | 节点类型 | Y | `directory`：目录<br/>`file`：文件 |
| path | string | 相对路径 | N | 相对压缩包根目录的路径，根节点可为空 |
| url | string | 对象存储地址 | N | 仅`type=file`时返回；公司已开启目录清单配置且上传成功时返回 URL，上传失败或未开启时可能为空或不返回 |
| size | int | 文件大小 | N | 单位：字节，仅`type=file`时返回 |
| fileType | string | 文件格式 | N | 仅`type=file`时返回。白名单内：取文件后缀大写，如`PDF`、`JPG`；白名单外有后缀：返回后缀大写（如`EXE`）；无后缀：返回`UNKNOWN` |
| category | string | 文件分类 | N | 仅`type=file`时返回。白名单内：`document`/`image`/`audio`/`video`/`text`/`code`；白名单外或未识别：返回`other`（`other`类文件不参与内容识别送审，可能触发`archive unsupported file: {path}`） |
| md5 | string | 文件MD5 | N | 仅`type=file`时返回，32位小写hex；计算失败时可能为空字符串 |
| children | json_array | 子节点列表 | N | 仅`type=directory`时返回，元素结构同本表 |

### 示例

#### 回调模式示例

以下示例仅展示字段结构，内容为虚构占位数据。

##### 请求示例

```json
{
    "accessKey": "your_access_key",
    "appId": "your_app_id",
    "eventId": "document",
    "imgType": "POLITY_EROTIC_ADVERT",
    "txtType": "TEXTRISK",
    "audioType": "POLITY_EROTIC_ADVERT",
    "videoImgType": "POLITY_EROTIC_ADVERT",
    "videoAudioType": "POLITY_EROTIC_ADVERT",
    "callback": "http://www.xxx.top/callbackaddr",
    "data": {
        "url": "https://example.com/files/sample.pdf",
        "fileFormat": "PDF",
        "tokenId": "your_token_id",
        "lang": "zh",
        "acceptLang": "zh",
        "returnAllImg": 0,
        "returnAllText": 0,
        "returnAllVideoImg": 0,
        "returnAllVideoAudio": 0,
        "returnAllVideo": 0,
        "returnAllAudio": 0,
        "level": 2,
        "gender": "male",
        "nickname": "sample_user",
        "ip": "127.0.0.1",
        "deviceId": "your_device_id",
        "dataId": "your_data_id",
        "extra": {
            "room": "sample_room",
            "passThrough": {
                "customField": "customValue"
            }
        }
    }
}
```

##### 请求即时响应示例

```json
{
    "code": 1100,
    "message": "success",
    "requestId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

##### 回调返回示例

```json
{
    "code": 1100,
    "message": "success",
    "requestId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "riskLevel": "REVIEW",
    "textDetails": [
        {
            "allLabels": [
                {
                    "probability": 1,
                    "riskDescription": "广告:营销推广:营销关键词",
                    "riskDetail": {
                        "matchedLists": [
                            {
                                "name": "sample_list",
                                "words": [
                                    {
                                        "position": [10, 11],
                                        "word": "keyword"
                                    }
                                ]
                            }
                        ]
                    },
                    "riskLabel1": "ad",
                    "riskLabel2": "ad",
                    "riskLabel3": "ad",
                    "riskLevel": "REVIEW"
                }
            ],
            "requestId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx_1",
            "riskDescription": "广告:营销推广:营销关键词",
            "riskDetail": {
                "matchedLists": [
                    {
                        "name": "sample_list",
                        "words": [
                            {
                                "position": [10, 11],
                                "word": "keyword"
                            }
                        ]
                    }
                ]
            },
            "riskLabel1": "ad",
            "riskLabel2": "ad",
            "riskLabel3": "ad"
        }
    ],
    "imgDetails": [],
    "auxInfo": {
        "imgCount": 2,
        "textCount": 100
    }
}
```

---



#### 静态HTML检测示例

以下示例通过文档接口检测一个静态HTML文件。`fileFormat`也可根据实际文件格式传入`HTM`或`XHTML`。

##### 请求示例

```json
{
    "accessKey": "your_access_key",
    "appId": "your_app_id",
    "eventId": "document",
    "imgType": "POLITY_EROTIC_ADVERT",
    "txtType": "TEXTRISK",
    "audioType": "POLITY_EROTIC_ADVERT",
    "videoImgType": "POLITY_EROTIC_ADVERT",
    "videoAudioType": "POLITY_EROTIC_ADVERT",
    "callback": "http://www.xxx.top/callbackaddr",
    "data": {
        "url": "https://example.com/files/sample.html",
        "fileFormat": "HTML",
        "tokenId": "your_token_id",
        "returnAllImg": 0,
        "returnAllText": 0,
        "returnAllAudio": 0
    }
}
```

#### 压缩包检测示例

以下示例基于 `fileFormat=TAR_GZ` 的压缩包检测请求。示例仅展示字段结构，内容为虚构占位数据。

##### 请求示例

```json
{
    "accessKey": "your_access_key",
    "appId": "your_app_id",
    "eventId": "document",
    "imgType": "POLITY_EROTIC_ADVERT",
    "txtType": "TEXTRISK",
    "audioType": "POLITY_EROTIC_ADVERT",
    "videoImgType": "POLITY_EROTIC_ADVERT",
    "videoAudioType": "POLITY_EROTIC_ADVERT",
    "callback": "http://www.xxx.top/callbackaddr",
    "data": {
        "url": "https://example.com/files/sample.tar.gz",
        "fileFormat": "TAR_GZ",
        "tokenId": "your_token_id",
        "returnAllImg": 0,
        "returnAllText": 0,
        "returnAllAudio": 0
    }
}
```

##### 请求即时响应示例

```json
{
    "code": 1100,
    "message": "success",
    "requestId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

##### 回调返回示例

```json
{
    "code": 1100,
    "message": "success",
    "requestId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "riskLevel": "REJECT",
    "textDetails": [],
    "imgDetails": [],
    "audioDetails": [],
    "videoDetails": [],
    "auxInfo": {
        "textNum": 10,
        "imgNum": 2,
        "audioNum": 1,
        "videoNum": 1,
        "billingImgNum": 2,
        "billingAudioDuration": 10,
        "audioDuration": 20,
        "archiveManifestDetail": {
            "name": "",
            "type": "directory",
            "children": [
                {
                    "name": "dir_code",
                    "type": "directory",
                    "path": "dir_code",
                    "children": [
                        {
                            "name": "sample.java",
                            "type": "file",
                            "path": "dir_code/sample.java",
                            "url": "https://example.cos.region.com/path/archive_code_aaaaaaaa.java",
                            "size": 1024,
                            "fileType": "JAVA",
                            "category": "code",
                            "md5": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
                        }
                    ]
                },
                {
                    "name": "dir_image",
                    "type": "directory",
                    "path": "dir_image",
                    "children": [
                        {
                            "name": "sample.jpg",
                            "type": "file",
                            "path": "dir_image/sample.jpg",
                            "url": "https://example.cos.region.com/path/archive_image_bbbbbbbb.jpg",
                            "size": 20480,
                            "fileType": "JPG",
                            "category": "image",
                            "md5": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"
                        }
                    ]
                },
                {
                    "name": "dir_document",
                    "type": "directory",
                    "path": "dir_document",
                    "children": [
                        {
                            "name": "sample.pdf",
                            "type": "file",
                            "path": "dir_document/sample.pdf",
                            "url": "https://example.cos.region.com/path/archive_document_cccccccc.pdf",
                            "size": 102400,
                            "fileType": "PDF",
                            "category": "document",
                            "md5": "cccccccccccccccccccccccccccccccc"
                        }
                    ]
                },
                {
                    "name": "dir_video",
                    "type": "directory",
                    "path": "dir_video",
                    "children": [
                        {
                            "name": "sample.mp4",
                            "type": "file",
                            "path": "dir_video/sample.mp4",
                            "url": "https://example.cos.region.com/path/archive_video_dddddddd.mp4",
                            "size": 1048576,
                            "fileType": "MP4",
                            "category": "video",
                            "md5": "dddddddddddddddddddddddddddddddd"
                        }
                    ]
                },
                {
                    "name": "dir_audio",
                    "type": "directory",
                    "path": "dir_audio",
                    "children": [
                        {
                            "name": "sample.mp3",
                            "type": "file",
                            "path": "dir_audio/sample.mp3",
                            "url": "https://example.cos.region.com/path/archive_audio_eeeeeeee.mp3",
                            "size": 51200,
                            "fileType": "MP3",
                            "category": "audio",
                            "md5": "eeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee"
                        },
                        {
                            "name": "sample2.mp3",
                            "type": "file",
                            "path": "dir_audio/sample2.mp3",
                            "url": "https://example.cos.region.com/path/archive_audio_ffffffff.mp3",
                            "size": 25600,
                            "fileType": "MP3",
                            "category": "audio",
                            "md5": "ffffffffffffffffffffffffffffffff"
                        }
                    ]
                }
            ]
        }
    },
    "resultType": 0,
    "finalResult": 1
}
```

> 说明：以上示例仅展示字段结构，内容为虚构占位数据。`auxInfo.archiveManifestDetail` 仅在公司已开启目录清单配置时返回；未开启时 `auxInfo` 不含该字段。 回调中 `textDetails`/`imgDetails` 等字段结构与常规文档检测一致，此处省略。

##### 异常回调返回示例（1904 / 1905）

`code` 为 `1904` 或 `1905` 时，回调体仅包含 `code`、`message`、`requestId`，不含 `riskLevel`、`textDetails` 等业务字段。

```json
{
    "code": 1904,
    "message": "get content has errors",
    "requestId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

```json
{
    "code": 1904,
    "message": "archive corrupted",
    "requestId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

```json
{
    "code": 1904,
    "message": "archive encrypted",
    "requestId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

```json
{
    "code": 1904,
    "message": "archive unsupported file: inner/sample.exe",
    "requestId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

```json
{
    "code": 1905,
    "message": "content format has errors",
    "requestId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

```json
{
    "code": 1905,
    "message": "word count limit, quota: 10000, current: 15000",
    "requestId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

## 结果查询接口

用于异步队列、`callback` 回调或音视频分段回调等场景下，按检测接口返回的 `requestId` 主动查询终态审核结果（业务字段与上文[回调返回结果](#回调返回结果)一致）。

### 请求参数

#### 请求URL：

| 集群 | URL |
| --- | --- |
| 北京 | `http://api-article-bj.fengkongcloud.com/query_document/v4` |
| 弗吉尼亚 | `http://api-article-fjny.fengkongcloud.com/query_document/v4` |
| 新加坡 | `http://api-article-xjp.fengkongcloud.com/query_document/v4` |

#### 字符编码格式：

`UTF-8`字符集编码

#### 请求方法：

`POST`

#### 建议超时时长：

15s

#### 请求参数：

放在HTTP Body中，采用Json格式，Body大小不可超过1M，具体参数如下：

| **请求参数名** | **类型** | **参数说明** | **是否必传** | **规范** |
| --- | --- | --- | --- | --- |
| accessKey | string | 接口认证密钥 | Y | 与检测接口一致，由数美提供 |
| requestIds | string_array | 待查询的检测请求标识列表 | Y | 传入检测接口[请求即时响应](#请求即时响应)中的 `requestId`；单次最多20条，单条长度不超过128字符；重复项会去重 |

#### 查询响应

放在HTTP Body中，采用Json格式，具体参数如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| code | int | 返回码 | Y | `1100`：成功；`1902`：整单请求不合法。`1101`、`1903` 不出现在本字段，仅见于下文 `machineResult.code` |
| message | string | 返回码描述 | Y | 与 code 对应 |
| requestId | string | 请求标识 | Y | 本次查询请求的标识 |
| contents | json_array | 查询结果列表 | Y | 与请求 `requestIds` 顺序一致，元素结构见下表 |

其中，**contents** 数组每个元素的内容如下：

| **参数名称** | **类型** | **参数说明** | **是否必返** | **规范** |
| --- | --- | --- | --- | --- |
| requestId | string | 检测请求标识 | Y | 对应某项待查 `requestId` |
| machineResult | json_object | 机审结果 | Y | 单项 `code`（与顶层 `code` 独立）：`1100` 终态成功，业务字段同上文[回调返回结果](#回调返回结果)；`1101` 无历史记录或仍在处理（message 为「请求正在处理」）；`1902` 历史表 `data` 无法解析为合法 JSON；`1903` 历史结果因数据过长写入降级记录（message 为「服务失败」，含 `detail` 等）。任务失败时也可返回检测接口的错误码，如 `1904` 或 `1905`。 |
| mergeResult | json_object | 合并结果 | N | 优先展示策略合并结果，例如 `riskLevel` |

### 示例

#### 请求示例

```json
{
    "accessKey": "your_access_key",
    "requestIds": ["xxx_detection_request_id"]
}
```

#### 返回示例

##### 处理中（machineResult.code 为 1101）

```json
{
    "code": 1100,
    "message": "正常",
    "requestId": "query_req_001",
    "contents": [
        {
            "requestId": "xxx_detection_request_id",
            "machineResult": {
                "code": 1101,
                "message": "请求正在处理",
                "requestId": "xxx_detection_request_id"
            },
            "mergeResult": {
                "riskLevel": "xxx"
            }
        }
    ]
}
```

##### 终态成功（machineResult.code 为 1100）

```json
{
  "code": 1100,
  "message": "正常",
  "requestId": "query_req_001",
  "contents": [
    {
      "requestId": "xxx_detection_request_id",
      "machineResult": {
        "code": 1100,
        "message": "成功",
        "requestId": "xxx_detection_request_id",
        "riskLevel": "xxx",
        "textDetails": [],
        "imgDetails": [],
        "audioDetails": [],
        "videoDetails": [],
        "auxInfo": {},
        "resultType": 0,
        "finalResult": 1
      },
      "mergeResult": {
        "riskLevel": "xxx"
      }
    }
  ]
}
```
