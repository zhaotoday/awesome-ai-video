# awesome-ai-video

AI 视频生产资源索引。收录产品与官网、短剧 / 漫剧产线、短剧看片、小说写作、导演台与预演、一键短视频、换脸、高光切片与混剪、时间线剪辑器、字幕与本地化、多平台分发、照片套爆款模板、ComfyUI × MiniMax H3、Agent 框架与 Skills、手绘讲解与白板动画、模型网关、画布工作台、语音、配音与转写，以及云厂商智剪 / 高光 API。

GitHub 项目按 Star 降序排列。产品与官网先按用途分子类，同一子类里按知名度排列。

## 产品与官网

### 剪辑与时间线

- [剪映 CapCut](https://www.capcut.cn/) — 剪映 CapCut：一站式 AI 成片、图片设计、配音与多轨精剪，草稿生态是很多开源流水线的导出目标。
- [Diffusion Studio](https://diffusion.studio/) — 面向人和编程 Agent 的开源剪辑器：浏览器可直接剪，桌面端用 dapi 看片、改时间线并导出。
- [OpenReel](https://openreel.video/) — OpenReel 官网：和 AI Agent 对话就能改完整时间线，可接 OpenAI / Anthropic / 自建端点，本地优先、MIT。
- [Speclip](https://speclip.com/) — Speclip 桌面 AI 剪辑：VibeCut 把自然语言变成 macOS / Windows 上的多轨编辑，面向创作者本机出片。
- [KinoCut](https://kinocut.dev/) — 本地优先的 Agent 视频剪辑站：FFmpeg 工具带预检、质量门和 Video Receipt，提供 MCP、Python 客户端和 kino CLI。
- [CutAgent](https://cutagent.online/) — CutAgent：汇总本地 TTS、ASR、视频处理与工作站部署的一键启动整合，偏分镜 / 广告向剪辑环境。
- [Barz Studio](https://barzvideo.com/) — 浏览器说唱歌词视频：导入音轨，自动或手动画轴，节拍驱动画面，导出竖屏 WebM。不生成歌曲、人声或 AI 画面。
- [Vidmoat](https://vidmoat.com/) — 把素材交给 Agent，在可改的时间线上切镜、加字幕和调色；Claude、Cursor 也能经 MCP 改同一条时间线，导出 MP4。
- [Remotion](https://www.remotion.dev/) — 用 React 编写视频并渲染成 MP4，给人和编程 Agent 共用的程序化成片框架。
- [Recut](https://tryrecut.com/) — 创意 Agent：用一句话编排 fal、Replicate 和 ElevenLabs 上的模型，每一步的结果留在时间线上对比和重跑。

### 模型

- [MiniMax](https://www.minimax.cn/) — MiniMax 海螺：文本、语音、音乐和视频模型的产品站，H3 是这套索引里大量 ComfyUI 节点和短剧 Skill 的出片模型。
- [海螺 AI](https://hailuoai.com/) — MiniMax 海螺的视频站：文生视频和图生视频。
- [可灵](https://klingai.com/) — 快手可灵：文生视频、图生视频和视频编辑。
- [即梦](https://jimeng.jianying.com/) — 剪映即梦：图像和视频生成，支持文生视频、图生视频和多模态参考。
- [通义万相](https://www.wanxiang.art/) — 阿里通义万相：图像和视频生成，支持文生视频和图生视频。
- [Sand.ai](https://sand.ai/) — Sand.ai 的 MAGI-2：单次生成最长约 30 秒、带原生音频的 1080P 视频，支持多模态参考、精确编辑和自动运镜。
- [AI Chili](https://aichili.ai/) — 自研 Chili 2.0：文生视频、图生视频和数字人口播，最长约 30 秒、1080P，也可把模型部署到私有云。
- [ArtBox](https://artbox.top/) — Artdance 视频生成 API：文生视频、图生视频，以及多图、多视频和音频参考。
- [Seedance Now](https://seedancenow.com/) — 独立的多模型视频工作室：可调用 Seedance、可灵、Wan 和 MiniMax 做文生视频和图生视频。与字节跳动无关。
- [Cyanvid](https://cyanvid.com/) — 多模型视频工作室：文生视频和图生视频，生成前给出积分报价，模型包括 Wan、Seedance、可灵和 Veo。
- [Wan 2.7 Studio](https://wan27.org/wan2-2-free) — 第三方 Wan 视频生成工作室，可在线试用 Wan 2.2，并提供 ComfyUI 工作流、模型下载和显存选配指南。
- [AIVD](https://aivd.ai/) — 多模型视频工作室：用同一份积分调用 Seedance、可灵、Veo、HappyWan、Wan 和 MiniMax H3 等模型，生成前标出积分，失败自动退回。
- [KeyCine](https://keycine.com/) — 独立多模型视频工作室：文生视频、图生视频和首尾帧，可并排对比模型，生成前标出积分，默认私有存储。
- [HappyWan](https://happywanai.art/) — 独立的 HappyWan 视频工作室：文生视频、图生视频和多参考生成，带原生音频。与阿里云、通义万相无关。
- [H3 MiniMax](https://h3minimax.com/) — 独立的 MiniMax H3 网页工作室：文生视频和图生视频，4–15 秒，768P 或 2K。与 MiniMax 无关。
- [Kleo](https://kleooai.com/) — 对话式创作工作室：用 Seedance、可灵、HappyWan、MiniMax 等模型出视频、图片、配音和短片，生成前给出积分价格，并提供远程 MCP。

### 高光、理解与复刻

- [HeyGen Instant Highlights](https://www.heygen.com/en-in/apps/ai-video-highlights) — HeyGen 高光应用：长视频上传或贴链接，自动出多条带字幕、可选画幅的高光短片。
- [Twelve Labs](https://www.twelvelabs.io/) — Twelve Labs：企业级多模态视频理解，在画面、声音和语言上做检索、分析与理解。
- [NarratoAI](https://www.narratoai.cn/) — NarratoAI 官网：面向创作者与内容团队的 AI 解说与短视频工作流，字幕识别、画面理解、解说稿、旁白、剪辑到导出。
- [Hypit](https://hypit.ai/zh/) — Hypit 中文站：用 Agent 复刻参考视频的结构，替换人物、台词和素材，批量出可继续改的成片。
- [RemakeThat](https://remakethat.com/) — 粘贴 TikTok 或 Facebook 公开视频链接，按原片节奏用自选 AI 达人重拍，可排成按日程自动出片的系列。
- [shortshort](https://www.shortshort.io/) — 长访谈、播客或讲座切成竖屏短片：切点落在完整句子上，9:16 跟随画面中的人脸，逐字字幕四种样式，导出 1080×1920 MP4，也可按日程发到 YouTube。
- [OpenShorts.io](https://openshorts.io/) — 长视频切成带逐字字幕的竖屏短片：按句子找高光、竖屏跟脸，也可自托管，并提供 API 和 MCP。
- [Sisyphos](https://www.getsisyphos.com/) — Mac 上的素材筛选：在本机看完每帧，挑出值得留的片段并写明理由，可推进达芬奇，或导出 FCPXML 和 EDL。

### 分镜与预演

- [Shotline](https://naicongh.gumroad.com/l/shotline) — 离线浏览器分镜台：把简报整理成带时长的镜头表，锁定角色、服装和道具，再导出 JSON、CSV 或 Markdown 提示词。
- [Seeli.ai](https://seeli.ai/storyboard-ai) — 分镜台：用想法、剧本或参考图排出可改的分镜，锁定角色脸和声音，再把通过的镜头渲成视频。规划分镜不扣积分。
- [VideoPromptMaker](https://videopromptmaker.com/) — 浏览器分镜和提示词台：把一句想法拆成镜头，写出 Seedance、可灵、Veo、Sora 等模型能用的提示词，本身不出片。
- [NicheCue](https://facelessyoutubeniches.com/zh/) — 免费的无露脸 YouTube 选题和分拍大纲库，中英双语，不登录。它不自动成片。

### 画布与节点工作流

- [MiniMax Design](https://design.minimax.cn/) — MiniMax 创作台：Agent 拆剧本、分镜、画面、配音和剪辑，带画布、3D 导演台和 H3 生成，也可接 ComfyUI。
- [LibTV](https://www.liblib.tv/) — 哩布 LibTV：无限画布和节点工作流，把剧本、分镜、镜头和剪辑放在同一项目里，可调可灵、Wan、Seedance、MiniMax 等模型，也能把 Skill 交给 Agent。
- [RunningHub](https://www.runninghub.cn/) — RunningHub：ComfyUI 云端和无限画布，用来跑短剧、H3 和 Agent 工作流。
- [新片场 Shotlab](https://aigc.xinpianchang.com/) — 新片场 Shotlab：节点式无限画布，把图片、视频、音乐、分镜和剪辑串在一起，支持文生视频、参考生视频和首尾帧。
- [TapNow](https://app.tapnow.media/) — TapNow：智能体创意画布，把电商广告、短片和生成项目放在同一块画布上。
- [Takeboard](https://fourques.github.io/Takeboard/) — Takeboard：在浏览器里打开的 ComfyUI 向创作画布。
- [Helios](https://helios.sdd.cash/gallery) — 自托管生成式 AI 桌面端的作品廊，可看图像和视频生成结果。开源仓库在生成工作室一节。
- [Floart](https://books-art.com/) — 设计师用的无限画布。可以排图片、音频和 3D，也有 TVC 和短剧 Agent，视频模型包括 Seedance、可灵和 Vidu。
- [FariVideo](https://farivideo.com/zh-CN) — 多模型视频工作台：对话写分镜、快速出片，也能在画布上串镜头；照片转视频，支持 Web、iOS 和 Android。
- [YWave](https://studio.imzyw.com/canvas) — 独立的无限画布工作室：节点工作流和托管 MCP，可导出剪映草稿和 FCPXML。开源套件在无限画布一节。
- [MiaoImg](https://miaoimg.com/) — 桌面端无限画布：角色、分镜、镜头和成片放在同一画布上，带 3D 导演台，也可交给 Claude Code、Codex。
- [Nor Canvas](https://norcanvas.com/) — 托管的无限画布：生成并连接图片、文本和短视频，也可走 API 和 MCP。站点禁止色情内容。

### 短剧、漫剧与成片

- [小云雀](https://www.xiaoyunque.com/) — 抖音旗下的内容创作 Agent：Seedance 2.5 短剧、爆款复刻和创意营销，从剧本解析走到成片。
- [短剧创作者中心](https://www.shortdramas.com/) — 抖音集团的短剧创作服务平台：编剧投稿、导演和演员撮合，以及成品剧版权合作。
- [灵芽](https://lingya.qq.com/) — 腾讯视频的 AI 创作社区：调用可灵、Seedance、海螺等模型做视频，并带首帧参考和分镜。
- [OiiOii](https://www.oiioii.tv/zh/) — AI 动画 Agent：编剧、角色、场景和分镜分工出片，自由画布上改角色和场景，也能拉片复刻爆款结构。
- [Updream](https://www.updream.cn/) — 哔哩哔哩 Updream：面向 UP 主、短剧和漫剧的 AI 视频创作，带节点画布、可复用 Skill、Agent 和分镜预演。
- [Flova](https://flova.tv/zh-CN/) — AI 视频 Agent：用自然语言或剧本推进分镜、素材、配音和时间线，角色与场景可跨项目复用，并提供 CLI 给编程 Agent。
- [AniShort](https://anishort.ai/) — AI 影视剧协作平台：多人在无限画布上做脚本、分镜和资产，带剪辑预览和 3D 导演台。
- [ArcReel](https://arc-reel.com/zh/) — ArcReel 中文站：小说或剧本走到角色、分镜、成片和剪映草稿。开源仓库在短剧一节。
- [BigBanana AI Director](https://director.tree456.com/) — AI 漫剧和短剧工作台：剧本、角色资产、九宫格分镜、关键帧到成片。开源仓库在短剧一节。
- [MagicLight 短剧应用](https://magiclight.ai/tools/short-drama-app/) — MagicLight 短剧应用：脚本到角色、场景、口播成片，37 种声线、20+ 画风、跨集角色不重置，支持多语言与 720p/1080p 导出。
- [有戏 AI](https://youxi.fullpeace.net/) — 有戏 AI：从剧本到成片的短剧创作工具。
- [GenFlick](https://genflick.com/) — 电影、剧集、音乐视频和广告的 AI 制片厂：同一组角色跨镜头保持一致，覆盖分镜、成片和首映页。
- [AlphaDrama](https://www.getalphadrama.com) — 小说或剧本转竖屏分集短剧：角色跨镜保持同一张脸，带分镜、配音和字幕；也可以用商品图做带货短片。
- [Pixmax](https://www.pixmax.cn/) — AI 短剧和漫剧平台：在无限画布上从故事、生图、成片走到配音。
- [F TITLE](https://www.ftitle.studio/) — 面向内容团队的 AI 视频生产平台：剧本拆解、角色和场景资产、九宫格分镜，画布和模块两种做法，并带团队权限和版本记录。
- [梦帧 AI](https://mengzhen.work/) — 面向内容团队的 AI 视频生成工作台，支持 Seedance 2.5、参考素材和任务追踪。
- [塔猴](https://www.tahou.com/) — AI 内容交付平台。需求方发单，平台按工序验收短剧、漫剧、短视频和商单，创作者接单交付。站点写明不满意不结款。
- [剧幕](https://jumu.zeelin.cn/) — AI 短剧派单。平台把制作单派给接单的人，并提供 AIGC 视频工具。
- [OpenTalking](https://www.opentalking.net/) — 可私有部署的 AI 数字人，支持实时对话。开源仓库在数字人一节。
- [AIGCPanel](https://aigcpanel.com/) — 本地数字人系统，做视频合成、声音合成和声音克隆。开源仓库在数字人一节。
- [Plot Party](https://plotparty.ai/) — AI 短剧制作台：把剧本拆成分镜，锁定角色和 3D 场景机位，调用 Seedance、可灵、Veo 等模型出片并做多语种配音，也提供 MCP。
- [Blubiu](https://blubiu.ai/zh) — AI 动画和漫剧工作台：先保存角色、场景和道具，再用故事流程或节点画布切换 Seedance、可灵、Veo、万相等模型出片。
- [Pavo AI](https://pavoai.app/) — 短剧和社媒短片生成：从一句场景或一张图出镜头，用角色资产让同一张脸跨镜头保持一致。

### 字幕、翻译与本地化

- [JollyToday / GhostCut](https://jollytoday.com/) — JollyToday / GhostCut：擦除硬字幕、语音翻译，并在 100+ 语种配音；面向短剧与电商批量本地化，可走 API。
- [Vozo](https://www.vozo.ai/) — 视频翻译与配音：160+ 语种译制、声线克隆、口型同步、字幕和画面文字替换，并提供 API。
- [NextSub](https://www.nextsub.cn/) — NextSub：本地字幕识别和对齐，素材默认留在本机。

### 广告与轻量成片

- [Topview](https://www.topview.ai/) — Topview：AI 产品广告视频，并提供 MCP 给 Agent 调用。
- [Stivio](https://stivio.ai/) — 图生视频：上传照片并用一句话描述动作，几分钟出 3–30 秒 MP4；网页上可右键图片生成，也提供远程 MCP 给 Claude、Cursor 调用。
- [AI Rap Video](https://airapvideo.us/) — 用照片和自己的歌词生成说唱短片：可选男声、女声或自动人声，并对口型，时长 8、12 或 15 秒，按包付费。
- [iArt](https://www.iart.ai/) — 用文字或现成素材生成动态图形：Logo 动画、动态文字和讲解片。改动用自然语言说，导出 MP4，也提供远程 MCP 给 Claude Code、Codex 调用。
- [青虎 AI](https://www.iqinghu.com/) — 电商生图和商品视频工具，支持图片转视频、换背景和 AI 模特。
- [pixpix](https://www.pixpix.com/zh-CN) — 电商商品图和爆款短视频生成，上传商品图即可出主图、场景图和短视频。
- [DeepSeen](https://deepseen.ai/) — 面向跨境卖家的图片和视频内容生产线。
- [ViewGum](https://viewgum.com/) — 输入一行主题，生成带配音、字幕和音效的 9:16 竖屏短视频，可对话修改后导出 MP4，也提供远程 MCP。
- [ReelsMakerAI](https://reelsmakerai.com/) — 输入主题、脚本或文章链接，生成带配音、字幕和配乐的竖屏短视频，可在时间线上编辑并定时发布。
- [MakeAIVideo](https://makeaivideo.ai/) — 无露脸频道成片：按主题规划栏目、写稿、配音并生成 AI 画面，可定时发到 YouTube、TikTok 等平台。
- [CutHop](https://cuthop.com/) — 音乐视频工作台：上传歌曲和参考图，在可改的分镜里排镜头，按镜生成并导出 MP4。
- [NENE](https://nene.video/talkpix-alternative) — 一张人像生成对口型口播短片。仅限已成年且授权的人物，或原创角色。

### 设计与电商创作

- [稿定设计](https://www.gaoding.com/) — 在线设计平台：海报、图片和视频模板，也可做电商主图和营销物料。
- [创客贴](https://www.chuangkit.com/) — 在线设计平台：图片、海报和视频，面向运营和电商出图。
- [美图设计室](https://www.designkit.cn/) — 美图的设计工具：图片编辑、海报和视频模板。
- [腾讯广告妙思](https://miaosi.qq.com/) — 腾讯广告的 AIGC 创意平台：商品图、海报和广告视频。
- [京东羚珑](https://ling.jd.com/) — 京东的营销设计工具：商品图、海报和营销视频。
- [即时设计](https://d.design/) — 在线界面设计与协作。
- [PicCopilot](https://www.piccopilot.com/zh) — 阿里国际的电商视觉工具：商品主图、场景图和详情图。
- [帧象 PixPix](https://www.pixpix.art/zh-CN) — AI 创意工作台：Agent 拆任务，出图片、分镜和视频，也可改已有画面。
- [WeShop](https://www.weshop.com/) — AI 商拍：商品图、模特换装和展示视频。
- [SellerPic](https://www.sellerpic.ai/) — 跨境电商商品图和视频，面向亚马逊等商品页。
- [潮际好麦](https://marketing.k-fashionshop.com/) — 服饰 AI 商拍：虚拟试衣、模特图和商品视频。
- [Fashn](https://fashn.ai/) — AI 虚拟试衣：用服装图生成上身效果。
- [Morzai](https://www.morzai.com/zh-CN) — 商品视觉平台：一张商品图出主图、场景图和社媒视频。
- [Flux Art](https://flux-art.net/zh) — 多模型视觉创作台：图片和视频生成，也做电商主图和详情图。
- [栖影 AI](https://qiyinghub.com/) — 电商图生视频和商品视觉，可接 Sora、Veo、Seedance 等模型。
- [易可图](https://www.yiketu.com/) — 电商做图：商品套图、爆款图复刻，以及带货视频。
- [绘蛙](https://www.ihuiwa.com/) — 阿里的电商 AI 设计工具，已停止维护。
- [BrickGPT](https://brickgpt.online/) — 独立工具：用一张成品积木照片生成步骤图和短拼装视频，供演示，不提供经核验的实物拼装说明。与学术 BrickGPT 项目无关。

### 换脸与直播

- [LiveMorph](https://livemorph.app/) — 浏览器实时换脸、虚拟试衣和风格化，并提供 Windows / macOS 虚拟摄像头，接入 OBS、Discord、Zoom。使用他人肖像须取得授权。

## 短剧 / 漫剧 / 影视工业化生产

- [Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app) `25,344` — AI 短剧与漫剧创作平台，在无限画布上管理剧本、分镜、角色和场景，结合智能体与可视化工作流生成图像和视频。
- [huobao-drama](https://github.com/chatfire-AI/huobao-drama) `18,675` — 火宝短剧：一句话到成片的一站式 AI 短剧平台，剧本、分镜到成片全自动；全栈 TypeScript / Vue，面向自动化短剧生产。
- [waoowaoo](https://github.com/waooAI/waoowaoo) `15,137` — 工业级全流程 AI 影视 Agent 平台：从短片到真人可控成片，按好莱坞式工作流管理分镜、镜头与生成，强调过程可控而非抽卡。
- [ViMax](https://github.com/HKUDS/ViMax) `13,733` — Agent 化长视频生成：导演、编剧、制片与出片一体，针对短片段、角色漂移、只有画面没有叙事结构等常见问题做端到端编排。
- [ArcReel](https://github.com/ArcReel/ArcReel) `7,840` — 可自部署 AI 视频工作台：小说/剧本转角色、场景、道具、分镜、成片和剪映草稿，支持跨镜一致性、多模型供应商与费用追踪。
- [Jellyfish](https://github.com/Forget-C/Jellyfish) `7,797` — AI 短剧端到端工作台：剧本输入、结构化分镜、一致性管理、镜头准备、视频生成到导出一条链，面向可重复的短剧产线。
- [printfilm](https://github.com/yi1108/printfilm) `7,058` — AI 短视频和短剧创作平台：主题或剧本走到分镜、生图、生视频，再合成成片。
- [dramaclaw](https://github.com/dramaclaw/dramaclaw) `5,202` — 通用 AIGC 视频引擎：剧本到成片一条流水线，覆盖漫剧、广告、电商、乙游等；自托管，带分镜、TTS 与文/图生视频。
- [LocalMiniDrama](https://github.com/xuanyustudio/LocalMiniDrama) `2,739` — 本地离线 AI 短剧 / 漫剧工具：故事→分镜→成片，数据不出本机；已接 Seedance 2，支持 AI 真人剧与漫剧工作流管理。
- [BigBanana-AI-Director](https://github.com/shuyu-labs/BigBanana-AI-Director) `2,517` — 工业级 AI 短剧 / 漫剧导演台：用 Script-to-Asset-to-Keyframe 替代抽卡式生成，一句话到成片，控制角色一致、场景连续与镜头运动。
- [ai_story](https://github.com/xhongc/ai_story) `2,269` — AI 视频 / 动漫 / 短剧 / 漫剧自动生成工具，把故事文本走完分镜到成片的自动化链路。
- [VideoClaw](https://github.com/HITsz-TMG/VideoClaw) `1,952` — 哈工大（深圳）开源 AI 导演：一句话或梗概走完剧本、角色场景、分镜、参考图、视频生成和后期，支持短剧续写、解说短视频和数字人口播。
- [ai-fusion-video](https://github.com/Stonewuu/ai-fusion-video) `1,905` — 融光：基于 Agent + AgentScope 2.0 的短剧 / 漫剧 / 视频全流程平台，Java 后端，从创作到成片编排。
- [director_ai](https://github.com/freestylefly/director_ai) `1,865` — 手机上的 AI 漫剧应用：一键生成剧本、分镜并合成视频。
- [LingGuo-Drama](https://github.com/LingGuoAI/LingGuo-Drama) `1,729` — 灵果短剧 AI：一句话生成短剧或漫剧，从剧本到成片全自动，一站式短剧 / 漫剧生产平台。
- [ai-moive-studio](https://github.com/869413421/ai-moive-studio) `1,697` — AICON：自然语言 + 无限画布驱动的影视工作流 Agent，覆盖剧本拆解、分镜、素材、合成与分发，把文本/图/视频节点串成可编辑产线。
- [lumenx](https://github.com/alibaba/lumenx) `1,576` — 阿里 LumenX Studio：小说到动态视频的短漫剧一站式生产，打通剧本分析、角色定制、分镜绘制到视频合成。
- [OpenDirector](https://github.com/ThinkFlowLab/OpenDirector) `1,290` — 本地短片工作台：对话生成素材，在画布上整理并改画面，再排进时间线导出 MP4，项目留在本机。
- [reveric](https://github.com/looplj/reveric) `1,259` — 本地桌面工作台：从整部小说写到短剧成片。
- [openstory](https://github.com/openstory-so/openstory) `733` — 把剧本收成角色一致的成片：同一组人物、声音和配乐，也可交给 Agent 驱动。
- [Nomi](https://github.com/aqm857886159/Nomi) `722` — 适用于 macOS 和 Windows 的本地优先 AI 制片工作台，在无限画布上编写剧本和分镜，支持 Seedance 与本机 ComfyUI。
- [CineGen-ShortDrama](https://github.com/UllrAI/CineGen-ShortDrama) `603` — 开源 AI 导演系统：覆盖漫剧、动漫、短剧、解说漫与动态漫生成，从脚本到动画成片。
- [KomaSlate](https://github.com/xeronsh/KomaSlate) `418` — 本地优先的非破坏性 AI 分镜工作台，可重拍单镜、对比版本并导出 FCPXML。
- [Toonflow-web](https://github.com/HBAI-Ltd/Toonflow-web) `414` — 已归档。Toonflow 的前端已并入 Toonflow-app，这个仓库不再维护。
- [fablr](https://github.com/tarai-dl/fablr) `159` — 剧工已停更，功能与 splicr 合并到 Dramaxis（剧枢），后者现名 soli-lume。
- [openframe](https://github.com/murongg/openframe) `147` — 开源免费 AI 漫剧工作台：剧本到角色/场景、分镜、成片，导出 FCPXML / EDL，支持 Web 与桌面端。
- [youmedhub](https://github.com/kociii/youmedhub) `126` — AI 分镜脚本工具：上传短视频拆成景别、运镜和台词，也可从零写分镜，并导出 Excel。
- [comfyui-auto-drama](https://github.com/qiukaihui/comfyui-auto-drama) `86` — 用 ComfyUI 和 MiniMax H3 串起来的短剧流水线：剧本、参考资产、批量生成和合成。
- [dsh-short-video-studio](https://github.com/fengyungithub/dsh-short-video-studio) `58` — DeepSeek Harness 上的本地短剧画布：生成走本机 ComfyUI，可放大到 2K / 4K。
- [drama-mesh](https://github.com/Zoybzo/drama-mesh) `0` — 剧网工坊：开源 Web 短剧和漫剧工作台，局域网多人协作，带质检门、2D 走位、无限画布和 1080p 导出。
- [2026年风口项目：AI漫剧怎么做？](https://juejin.cn/post/7594722586732789766) — 掘金上的 AI 漫剧入门教程，按步骤说明怎么做。
- [我用AI做了一个48秒的真人精品漫剧](https://juejin.cn/post/7623609603088367631) — 用 AI 做出 48 秒真人漫剧的实操记录。

## 短剧看片

- [hongguo-drama](https://github.com/jackotom/hongguo-drama) `3,729` — 红果短剧桌面播放器：可搜索、播放和下载。仓库已暂停维护。
- [hongguoTV](https://github.com/N3urda/hongguoTV) `3,021` — 安卓 TV 上的红果短剧客户端。
- [hongguo-shortdramabox](https://github.com/kiroswu/hongguo-shortdramabox) `835` — 非官方红果短剧电脑版：免安装，覆盖 Windows、macOS 和 Linux。
- [NetShort](https://netshort.com/zh) — 竖屏短剧播放站，按集看剧。

## 小说写作

- [Pagekin](https://github.com/EthanYoQ/Pagekin) `3,569` — 免费的长篇小说和网文写作软件，仓库原名 AI-Novel-Writer。用章节蓝图、人物时间线和伏笔追踪推进连载，可以续写、审稿和修稿。作品存在本机，模型自己配置。有 Windows 和 macOS，官网是 [orz.md/ai-novel-writer](https://www.orz.md/ai-novel-writer/)。
- [story-skills](https://github.com/danjdewhurst/story-skills) `593` — 用 Markdown 把故事从开头写到结尾的 Agent Skills，可以装进 Codex 和 Claude Code。
- [dramatica-flow](https://github.com/ydsgangge-ux/dramatica-flow) `191` — 按 Dramatica 理论写小说的 Agent 引擎：5 层写作管线，管因果链、多线叙事和伏笔。

## 导演台与预演

- [CozyClay](https://github.com/HaD0Yun/CozyClay) `1,786` — 浏览器里的开源预演：先摆人物、机位和剪辑，再把同一镜头交给视频模型。
- [storyai-3d-director-desk](https://github.com/jiguang132/storyai-3d-director-desk) `925` — 浏览器里的 3D 导演台演示，用来摆镜头，不是完整出片产线。
- [director-desk](https://github.com/mangfufu/director-desk) `603` — AI 短剧三维预演：摆场景、走位和运镜，导出参考视频和提示词，也可让 AI 改工程。
- [open-storyboard-canvas](https://github.com/ganbo-gab/open-storyboard-canvas) `423` — 本地优先的桌面分镜画布：多模型渠道、无限节点、三维导演台和 Agent 放在同一套工程里。
- [3d-director-desk](https://github.com/xiaozangao/3d-director-desk) `226` — 浏览器里的 3D 运镜分镜台：摆人物和道具，用第一人称记轨迹点，并导出参考 MP4。
- [canvasflow-3d-director-stage](https://github.com/sunnygirl-0106/canvasflow-3d-director-stage) `51` — 浏览器里的轻量 3D 分镜台：摆角色和机位、沿路径走位，可导出分镜图和 MP4。

## 一键短视频与批量成片

- [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) `150,981` — 按主题或关键词走大模型 + 自动化工作流，一键生成高清短视频，是目前最常见的开源批量短视频引擎之一。
- [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) `91,289` — 开源智能体影视制作系统，提供 12 条制作流程和 100 多种工具，供编程助手调用。
- [hypit](https://github.com/hypit-ai/hypit) `33,616` — 开源爆款视频复刻：Agent 按参考片重建镜头、节奏、字幕和特效，可换人脸、台词和 B-roll，一条命令批量出变体，并在 Studio 里改时间线。
- [MoneyPrinterV2](https://github.com/FujiwaraChoki/MoneyPrinterV2) `32,784` — 在线变现自动化：包含 YouTube Shorts 定时生成，也做 Twitter 机器人、联盟营销和本地商家外联。
- [Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video) `31,123` — AI 全自动短视频引擎，把选题到成片做成可调度的自动化流水线。
- [OpenFilm](https://github.com/openfilm/openfilm) `11,394` — 开源 AI 视频 Agent（MIT）：编程 Agent 把片子写成 HTML，本地 Studio 在同一条时间线上改画面和剪辑，再渲染成 MP4。
- [ShortGPT](https://github.com/RayVentura/ShortGPT) `8,295` — 面向 YouTube Shorts 和 TikTok 的实验性自动化框架：脚本、配音、素材和字幕串成可批量出片的短视频流水线。
- [short-video-factory](https://github.com/YILS-LIN/short-video-factory) `6,557` — 跨平台桌面批量剪辑：一键做产品营销与泛内容短视频，AI 自动切片拼装，面向高颜值本地出片。
- [video-autopilot-kit](https://github.com/Hao0321/video-autopilot-kit) `2,440` — 短视频自动化框架，负责规划和成片检查。项目已停止维护，作者建议改用 Editkin。
- [ClipForge](https://github.com/xixihhhh/clipforge) `1,773` — 一张商品图生成带货短视频：提炼卖点、写脚本、配画面、配音和字幕，可本地部署。
- [video-podcast-maker](https://github.com/Agents365-ai/video-podcast-maker) `1,766` — 给编程 Agent 用的「主题→4K 解说视频」流水线：本地 / Azure TTS、清单式素材引擎、Remotion 合成，可发 B 站 / YouTube / 小红书 / 抖音 / 视频号。
- [YumCut](https://github.com/IgorShadurin/app.yumcut.com) `922` — 一句话生成竖屏短视频，自动写脚本、配音和字幕，可自托管。仓库已归档。
- [ai-shortVideo-pipeline](https://github.com/myccarl/ai-shortVideo-pipeline) `852` — 端到端短视频产线：FastAPI 编排 + Spring 网关，多模型容灾、熔断、计量与可观测；CLIP 一致性与音画同步自动补救做画质门禁。
- [ViralForge](https://github.com/fendouai/ViralForge) `610` — 开源短视频复刻工作室（Apache-2.0）：拆参考片的钩子和镜头结构，导出可编辑项目和带成本的变体脚本。
- [Vidu-S](https://github.com/shengshu-ai/Vidu-S) `551` — Vidu S 实时视频生成模型，支持交互、画面编辑与空间视频生成。
- [mulmocast-cli](https://github.com/receptron/mulmocast-cli) `484` — MulmoCast：用 MulmoScript 把叙事编成视频、播客、幻灯片、漫画和 PDF，给人和大模型共用的多模态演示工具。
- [OpenReels](https://github.com/tsensei/OpenReels) `279` — 把选题做成可发的短视频：调研、脚本、配音、画面、音乐和字幕一条命令走完。
- [Pilipili-AutoVideo](https://github.com/OpenDemon/Pilipili-AutoVideo) `214` — 可本地部署的全自动视频代理：一句话生成带字幕的成片。
- [AI-generated-English-podcast-videos](https://github.com/liangdabiao/AI-generated-English-podcast-videos) `198` — 一键生成英文教育短视频：双人对话、语音讲解和单词配图，可直接下载发抖音。
- [ai-video-agent](https://github.com/xuanyuanzhifeng/ai-video-agent) `171` — 用 AI 生成图片轮播视频和 HTML 动画视频，适合轻量讲解 / 演示向短片。
- [Vibefilming](https://github.com/wangzai-double-milk/Vibefilming) `144` — 开源参考片复刻导演：上传母片并说清要改什么，保留钩子和节奏，再拆镜、生成、审片并交付。
- [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) `121` — 全自动 AIGC 短视频：LibLib 文生图、即梦图生视频 / 文生音乐、豆包写提示词，PyQt5 一键串起来。
- [qietiao_ai](https://github.com/qietiao/qietiao_ai) `90` — 茄条短视频智能体：对标文案、仿写、声线克隆、数字人口播、画中画、多镜混剪、字幕 BGM、标题封面到多平台发布。
- [dev-shorts-ai](https://github.com/quanxuanji/dev-shorts-ai) `21` — 面向开发者内容的 AI 短视频项目，把技术讲解做成可批量生产的短视频流水线。
- [dsh-image-video](https://github.com/ihero3/dsh-image-video) `12` — DeepSeek Harness 插件：文生图和文生视频，可切换 MiniMax H3、Wan 和 Seedance。

## 换脸

- [Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) `102,518` — 用一张照片做实时换脸，也可一键导出换脸视频。
- [facefusion](https://github.com/facefusion/facefusion) `31,314` — 换脸平台，可处理图片和视频中的人脸。

## 高光切片、智能混剪与解说二创

- [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) `25,345` — AutoClip：本地优先的开源切片工具，把播客、访谈和课程切成带字幕、封面和发布文案的短片，并提供 MCP。
- [NarratoAI](https://github.com/linyqh/NarratoAI) `12,245` — 大模型一键解说并剪辑：识别字幕与画面，生成解说稿、配音和成片，是开源 AI 解说剪辑的常用底座。
- [openshorts](https://github.com/mutonby/openshorts) `10,878` — 长视频转 9:16 竖屏：AI 找高光、人脸跟踪、字幕与配音；可 Docker 自托管，也提供云 GPU、MCP / API 给 Agent。
- [FunClip](https://github.com/modelscope/FunClip) `6,737` — FunASR 转写 + 字幕 + LLM 辅助切片，本地 Gradio 界面，适合在本机完成识别、打轴和粗剪。
- [FireRed-OpenStoryline](https://github.com/FireRedTeam/FireRed-OpenStoryline) `3,863` — 对话式视频剪辑 Agent：用自然语言找素材、写旁白并编排成片，把手工剪辑收成可审的意图导演。
- [chengfeng-videocut-skills](https://github.com/Agentchengfeng/chengfeng-videocut-skills) `3,343` — 用 Claude Code Skills 驱动的视频剪辑 Agent，把粗剪、切片等步骤交给技能而不是手工时间线。
- [video-analyzer](https://github.com/byjlw/video-analyzer) `1,636` — 用大模型、计算机视觉和语音识别分析视频。
- [JJYB_AI_VideoAutoCut](https://github.com/jianjieyiban/JJYB_AI_VideoAutoCut) `1,375` — JJYB 智剪：自动剪辑 + AI 解说，支持离线 TTS、原声/原创解说、混剪与配音。
- [clips-studio](https://github.com/ColinGPT9/clips-studio) `939` — Clips Kitty 基于 Concat 实现本地视频切片和剪辑，结合 Whisper 转写与 HyperFrames 特效，支持说话人跟踪和字幕编辑。
- [artbyjazi/autoclip](https://github.com/artbyjazi/autoclip) `695` — 本地优先切片：长视频进、带字幕且跟踪说话人的 9:16 片段出；Whisper + Ollama 可全离线，也可接自己的 API Key。
- [hotclip](https://github.com/xixihhhh/hotclip) `626` — 本地无水印切片：长视频 / 直播回放 / 播客一键转竖屏，AI 找金句与弹幕爆点、自动字幕，可发抖音快手 B 站小红书视频号。
- [openclip](https://github.com/linzzzzzz/openclip) `588` — OpenClip：AI 从长视频里抽精彩时刻，自动标高光再导出短片。
- [VideoHighlighter](https://github.com/Aseiel/VideoHighlighter) `564` — 本地 Ollama 视频分析：视觉检索、自动高光、场景/动作/物体检测、音频分析与字幕，对标 Twelve Labs / Runway / Descript 的离线替代。
- [soli-lume](https://github.com/Agions/soli-lume) `480` — 剧枢（原 Dramaxis）由多个智能体协作撰写影视解说，支持多轨对齐和剪映草稿导出。
- [playlet-clip](https://github.com/Anning01/playlet-clip) `265` — 短剧自动化剪辑：按集批量处理短剧素材，切出适合分发的片段。
- [superAIAutoCutVideo](https://github.com/xiaohu2206/superAIAutoCutVideo) `212` — AI 自动剪辑视频，把长素材交给模型做切片与成片，降低手工粗剪成本。
- [DramaClip](https://github.com/efarsoft/DramaClip) `124` — 短剧高光双模式：原片直剪或 AI 解说，一次处理 1～N 集，自动出符合分发规范的竖屏高光成片。
- [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) `110` — 长视频高光剪辑：Whisper 转写 + LLM 评分和标题，把课程、访谈、直播回放切成一批可发短视频，PyQt5 + FFmpeg。
- [dsh-video-lens](https://github.com/dundunhan/dsh-video-lens) `107` — 给文本 Agent 看视频：按场景抽帧，结合视觉模型和可选语音转写。
- [ai-mixed-cut](https://github.com/toki-plus/ai-mixed-cut) `98` — 高客单向混剪引擎：先解构爆款结构再重构素材，自动生成高还原、偏原创的短视频（LLM + FFmpeg）。
- [hookcut-mcp](https://github.com/CancelYourSaas/hookcut-mcp) `0` — 本机 MCP：把长视频切成带字幕的竖屏短片，由 Agent 挑选片段。

## 时间线剪辑器、无损切割与草稿导出

- [hyperframes](https://github.com/heygen-com/hyperframes) `114,588` — 开源 AI 视频编辑器：用自己的素材剪，或让 Claude Code、Codex 和 Studio 用 HTML 重制一条片子。
- [OpenCut](https://github.com/OpenCut-app/OpenCut) `101,167` — 开源 CapCut 替代：在本地时间线上剪视频。
- [lossless-cut](https://github.com/mifi/lossless-cut) `47,642` — 无损音视频剪切瑞士军刀：按关键帧快切、合并不重编码，适合粗切素材、拆集与导出再精剪。
- [video-use](https://github.com/browser-use/video-use) `32,789` — 用编程 Agent 剪视频：把原始素材交给 Claude Code 一类助手，编排并导出成片。
- [Concat](https://github.com/jub0t/Concat) `29,898` — 免费开源的本地剪辑器，覆盖 macOS、Windows、Linux 和 Android：多轨时间线、自动字幕、人声分离、配音与声音克隆、抠像和 4K 导出都在本机完成，并内置 MCP 给 Agent。
- [shotcut](https://github.com/mltframework/shotcut) `16,064` — 跨平台开源时间线剪辑器（Qt / GPLv3），本地多轨剪辑、转场与导出，不绑云端。
- [palmier-pro](https://github.com/palmier-io/palmier-pro) `14,894` — 面向 AI 的 macOS 视频编辑器。
- [openreel-video](https://github.com/Augani/openreel-video) `6,884` — 浏览器里的开源 CapCut 替代：无需安装、不上传云、无水印，在网页里完成专业向剪辑。
- [pyJianYingDraft](https://github.com/GuanYixuan/pyJianYingDraft) `5,391` — 用 Python 生成并导出剪映草稿，把自动剪辑 / 混剪流水线接到剪映时间线；CapCut 版在 pyCapCut 推进。
- [OpenChatCut](https://github.com/0xsline/OpenChatCut) `3,828` — 开源本地优先的对话式 AI 剪辑器：专业多轨时间线，带 Agent Skills 和 MCP，用 Remotion 渲染。
- [editor](https://github.com/diffusionstudio/editor) `3,712` — 面向 Agent 的开源剪辑器：剪辑操作落成代码，代码再渲染成视频，适合程序化改时间线。
- [freecut](https://github.com/walterlow/freecut) `2,428` — 浏览器里的专业多轨剪辑器：素材留在本机，带关键帧、转场和调色，本机转写、配音、配乐，再用 WebCodecs 导出。
- [pireel](https://github.com/pireel/pireel) `1,616` — 开源 AI 剪辑器，支持字幕、镜头剪切和补充素材编排，可将工程导出到 Premiere 与 DaVinci Resolve。
- [ai-video-editor](https://github.com/MartinDelophy/ai-video-editor) `1,091` — 本地优先开源时间线：创作者和 AI Agent 编辑同一条真实时间线，而不是各玩各的草稿。
- [OrkasVideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) `834` — 本地视频剪辑工具，通过 CLI 和 MCP 让 Claude Code、Codex 或 Cursor 剪辑素材并制作动效。
- [video-editor-skills](https://github.com/appariciojunior/video-editor-skills) `568` — 给 Claude Code 的达芬奇粗剪 Skill：按转写切镜，配 B-roll、音乐、字幕和动效。
- [velorn](https://github.com/VelornLabs/velorn) `567` — 开源桌面视频工作站：真实多轨时间线加 100+ MCP 工具，生成走本地 ComfyUI，剪辑、字幕和导出可离线交给 Agent。
- [DaVinci-AutoEdit-Agent](https://github.com/liuluhaixiu/DaVinci-AutoEdit-Agent) `552` — 达芬奇 MCP 自动粗剪 Skill：让 Agent 第一次就能在 DaVinci 里跑通自媒体向自动剪辑。
- [kinocut](https://github.com/KyaniteLabs/kinocut) `332` — 给 Agent 用的带护栏视频剪辑 MCP：FFmpeg、Hyperframes、再利用工具，以及 Python 客户端和 CLI，本地免费。
- [webcut](https://github.com/tangshuang/webcut) `256` — 给网页应用接专业剪辑界面的前端框架。
- [timeline-studio](https://github.com/chatman-media/timeline-studio) `246` — 带 AI 能力的时间线视频编辑器。
- [cut-director](https://github.com/Fangx-AI/cut-director) `188` — 口播剪辑 Skill：给 ChatCut 用，附可复用的动效提示。
- [CutVoke](https://github.com/frankShan001/CutVoke) `76` — 本地优先的开源桌面剪辑器（MIT）：Claude Code、Codex、Cursor 经 MCP 改同一条多轨时间线，人再在同一工程里手修。
- [hyperframes-cn](https://github.com/bbylw/hyperframes-cn) `31` — 把 HTML / CSS / 媒体和可 seek 动画渲染成确定性 MP4；可本地 CLI，也可给 Agent Skills 或托管工作流当渲染核。

## ComfyUI、MiniMax H3 与节点生态

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) `153,283` — 最强模块化扩散 GUI / API / 节点后端：用图节点拼图像、视频、音频工作流，是开源 AIGC 与 H3 节点生态的底座。
- [MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3) `13,005` — MiniMax H3 官方仓库：长视频 / 多模态生成模型与配套提示词 Skills，ComfyUI 与各类导演节点都围绕它展开。
- [FreeVideo](https://github.com/FlashML-org/FreeVideo) `6,704` — 本机桌面端跑 MiniMax H3：最低约 8 GB 显存和 16 GB 内存，按硬件选择加速路径。
- [AIMixer/ComfyUI_MiniMaxH3_Director](https://github.com/AIMixer/ComfyUI_MiniMaxH3_Director) `3,185` — 对接官方 ComfyUI MiniMax-H3 的多段导演节点：按片段编排提示词、参考与衔接，做分镜级 H3 出片。
- [ComfyUI_frontend](https://github.com/Comfy-Org/ComfyUI_frontend) `2,177` — ComfyUI 官方前端实现，负责节点画布、工作流编辑与和后端引擎的交互。
- [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) `1,984` — ComfyUI 视频工作流节点，用来加载、合成和导出视频。
- [huangserva/ComfyUI_MiniMaxH3_Director](https://github.com/huangserva/ComfyUI_MiniMaxH3_Director) `1,691` — 另一套 ComfyUI MiniMax H3 Director 工作流，用导演节点把多段 H3 生成串成可改的分镜链。
- [ComfyUI-H3-Motion-Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context) `1,617` — H3 片段衔接：让运动和音频在镜头接缝处真正连续，而不是硬切两段独立生成。
- [comfyui-mcp](https://github.com/artokun/comfyui-mcp) `1,043` — 本地优先的 ComfyUI Agent 控制面：MCP + 侧栏，178 工具 / 36 skills，可用 Claude、ChatGPT、Gemini 或离线 Ollama 改实时节点图。
- [ComfyUI-MiniMaxH3-Easy](https://github.com/nkxx188/ComfyUI-MiniMaxH3-Easy) `960` — 最简 H3 工作流：T2V / I2V / 首尾帧 / 参考视频合一，统一多媒体输入、@引用和台词块，少连线多控制。
- [ComfyUI-MiniMax-H3-Turbo](https://github.com/Larryvrh/ComfyUI-MiniMax-H3-Turbo) `650` — ComfyUI 上的 MiniMax H3 Turbo 加速节点，在官方 H3 工作流里换更快的采样 / 推理路径。
- [h3lite](https://github.com/Rimagination/h3lite) `552` — 硬件感知的 Codex Skill：按本机显存与算力选择参数，经 ComfyUI 跑本地 MiniMax H3 视频。
- [minimax-h3-prompt-skill-T8](https://github.com/T8mars/minimax-h3-prompt-skill-T8) `388` — H3 与 Seedance 2.0 的创意提示词案例 + 可安装 Skills，附 Electron 视频查看器。
- [ComfyUI-ALLinONE-MinimaxH3](https://github.com/LeonQ8/ComfyUI-ALLinONE-MinimaxH3) `382` — 单节点打包 H3：T2V / T2I / I2V / R2V、遮罩、音频驱动、关键帧、延长与 Motion Context 衔接。
- [ComfyUI-MiniMaxH3-Director](https://github.com/seesee75-commits/ComfyUI-MiniMaxH3-Director) `379` — ComfyUI 内 H3 时间线导演：分镜提示词、首尾帧、图/视频/音频参考、联合音频、实时预览、重拍与镜头串联。
- [ComfyUI-MiniMax-H3-Guide](https://github.com/ethanfel/ComfyUI-MiniMax-H3-Guide) `369` — ComfyUI 节点：引导式准备 MiniMax H3 提示词，把杂乱描述收成模型吃得下的结构。
- [ComfyUI-MiniMaxH3-Prompt-Writer](https://github.com/duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer) `356` — ComfyUI 多模态 H3 提示词写入节点，可走本地或云端模型供应商。
- [ComfyUI-MiniMax-H3-LongMedia](https://github.com/vizart-vj/ComfyUI-MiniMax-H3-LongMedia) `337` — H3 长视频 / 长音频节点：流式 Sol attention、压缩 KV、自适应显存守卫与分块 MLP，面向有限显存的长序列。
- [minimax-h3-prompt-composer](https://github.com/BMB12d3/minimax-h3-prompt-composer) `326` — ComfyUI 离线 MiniMax H3 提示词编排器，不依赖云端即可拼电影级提示词。
- [ComfyUI-MiniMax-H3-Promptor](https://github.com/1038lab/ComfyUI-MiniMax-H3-Promptor) `285` — 为 MiniMax H3 生成电影工业级提示词的 ComfyUI 节点套件，按成片格式自动排版。
- [ComfyUI-MiniMax-H3-Image-Studio](https://github.com/astropuzzo/ComfyUI-MiniMax-H3-Image-Studio) `232` — 已归档。ComfyUI 节点：MiniMax H3 静帧生成和参考编辑，再用 Qwen 修细节。
- [dsh-comfyui](https://github.com/fandc520/dsh-comfyui) `216` — 把 ComfyUI 接到 DeepSeek Harness 的插件。
- [video-prompting-skill](https://github.com/Square-Zero-Labs/video-prompting-skill) `210` — 给 Agent 用的视频模型提示词 Skill：按镜头、运动、风格和模型口味写可执行提示词。
- [MiniMaxH3-Studio](https://github.com/rookiestar28/MiniMaxH3-Studio) `177` — MiniMax H3 视频工作室，覆盖从创意构思到视频生成的制作流程。
- [MiniMax-H3-Director-Cut-Studio](https://github.com/karuvanan/MiniMax-H3-Director-Cut-Studio) `168` — MiniMax H3 导演工作室：规划镜头、整理素材和时间线提示词，经 ComfyUI 渲染长视频。
- [ComfyUI-MiniMax-H3-Studio](https://github.com/thaakeno/ComfyUI-MiniMax-H3-Studio) `148` — ComfyUI 上的 MiniMax H3 静帧工作室，生成时可以带参考图。
- [minimax-h3-opencode-skills](https://github.com/unknowlei/minimax-h3-opencode-skills) `146` — OpenCode 用 H3 技能包：导演、路由、多镜规划、提示词生成与成片复审。
- [reference-video-director](https://github.com/sgyno09-source/reference-video-director) `139` — 参考视频导演：以参考片约束 H3 / 参考视频向生成，对齐运动、节奏与镜头语言。
- [Colab-Tools](https://github.com/LJMStark/Colab-Tools) `64` — 开源桌面端：在 Google Colab 上跑 MiniMax H3 的 ComfyUI 工作流，支持 GPU 队列回退和空闲关机。
- [minimax-h3-video-skill](https://github.com/madersasuke/minimax-h3-video-skill) `12` — 风格参考驱动的本地 H3 Skills：PV、MAD、动效、字效、BGM 同步，经 ComfyUI 出片。
- [minimax-desgin-plugin](https://github.com/MiniMax-AI/minimax-desgin-plugin) `12` — MiniMax Design 的 ComfyUI 插件源码：工作流界面和 Python 推理后端，可在本地跑 H3。
- [ComfyUI-Yuanbo](https://github.com/Tony-Fast/ComfyUI-Yuanbo) `0` — 元铂AI 的 ComfyUI 节点：调用多家云端视频和图像模型，失败自动退分。
- [comfyui-wan2-video-api-on-rented-gpu](https://github.com/cloudgpu-app/comfyui-wan2-video-api-on-rented-gpu) `0` — 在租用 GPU 上部署 ComfyUI 与 Wan 视频生成 API：显存预检、批量脚本和安装说明。
- [MiniMax Design Plugin 说明](https://www.jxxy.net/ai/articles/minimax-design-plugin-comfyui-local-inference-open-source/) — 觉醒 AI 对这份插件的说明：前端工作流和 H3 本地推理代码已按 GPL-3.0 公开。
- [Minimax H3 Director Cut 讨论](https://lcz.me/topic/1240/2) — 抡锤者论坛上的讨论。作者在做一套本地 H3 导演剪辑台，仓库就是上面的 [MiniMax-H3-Director-Cut-Studio](https://github.com/karuvanan/MiniMax-H3-Director-Cut-Studio)，项目页在 [lcz.me/project/dcs](https://lcz.me/project/dcs)。帖子里也在对照 MiniMax Design。

## Agent 框架、数字人与运行时

- [Fay](https://github.com/xszyou/Fay) `13,686` — Fay：把 2.5D/3D/移动/PC/网页数字人或 OpenAI 兼容 / DeepSeek 大模型接到真实业务系统的 Agent 框架。
- [LiveTalking](https://github.com/lipku/LiveTalking) `12,217` — 实时交互数字人：流式音视频驱动口型和形象，适合对话和直播出镜。
- [InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) `8,625` — 不限时长的说话视频生成，支持图生视频和视频生视频。
- [aigcpanel](https://github.com/modstart-lib/aigcpanel) `5,954` — 本地数字人系统：视频合成、声音合成和声音克隆，并管理本地模型。
- [opentalking](https://github.com/datascale-ai/opentalking) `3,557` — 可私有部署的开源数字人框架，支持实时对话，模型可插拔。
- [gflow-cli](https://github.com/ffroliva/gflow-cli) `2,612` — 非 Google 官方的 Flow CLI 与 MCP：用本人已登录的 Flow 会话，在终端或 Claude Code、Cursor、Codex 里调用 Veo 3.1、Omni 视频和 Nano Banana / Imagen 图像生成。
- [VideoAgent](https://github.com/HKUDS/VideoAgent) `2,273` — EMNLP 2026 VideoAgent：视频理解、剪辑与重制一体的 Agent 框架，一条链路做看懂、剪开、再生成。
- [JoyAI-VL-Interaction](https://github.com/jd-opensource/JoyAI-VL-Interaction) `2,084` — 京东开源的 8B 实时视频对话模型。对着摄像头或直播流看画面，自己决定开口、沉默，或把难任务交给后台模型。仓库同时带可部署的系统，也能做离线视频理解。演示在 [项目页](https://joyai-vl-video-future-academy-jd.github.io/JoyAI-VL-Interaction/)。
- [video-ai-talking](https://github.com/yizhi-chengzi/video-ai-talking) `538` — 真人口播合成：上传出镜视频并写好字幕，在浏览器里完成本机配音和对口型，导出竖屏 MP4，密钥留在本地。

## 模型网关

- [AgnesAI-Models](https://github.com/AgnesAI-Labs/AgnesAI-Models) `5,313` — Agnes AI 官方网关与模型目录：OpenAI 兼容接口统一接文本、图像、视频生成和 Agent 工作流。
- [RelayClaw](https://relayclaw.cdnfg.com/) — AI 模型网关和管理台。站点说明是用来接入和管理模型。
- [i2v.ai](https://i2v.ai/) — 图片和视频模型的 API 与 MCP 网关：多个模型走同一套接口，付费任务先报价，可设置单次消费上限。
- [Giky API](https://gikyapi.com/) — 文生视频和图生视频的 REST 与 MCP 网关：用预充值积分提交异步任务，再取回结果。
- [Revana](https://revana.si/unified-ai-api) — 视频、图像、音乐和对话模型的统一 API 与 MCP：按秒或按张预付，失败不计费。
- [元铂AI](https://yuanboai.pro/) — 视频和图像多模型 API 网关：同一套接口调用 MiniMax H3、Seedance、可灵、Veo、Wan 等，失败自动退分。开源 MCP 和 ComfyUI 节点见对应仓库。
- [Ace Data Cloud](https://platform.acedata.cloud/) — 统一 API：对话、图像、音乐和视频走同一密钥，模型包括可灵、Veo、Seedance 和 Wan，按量计费。
- [Muart](https://muart.ai/) — 独立的图像、视频和音频 API：同一密钥调用多家模型，任务前报价，失败退回积分，并提供 MCP。
- [HaryAI](https://haryai.com/zh) — 视频、图片和对话模型的折扣商店：同一份按量余额调用多家模型，也提供 OpenAI / Anthropic 兼容接口。
- [土豆API](https://api-us.ai-tudou.net) — OpenAI 兼容的多模型网关：对话、图像和视频走同一套接口，通道失败会切到可用线路。

## Agent Skills、提示词与导演技能

- [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) `33,684` — 给 Claude Code 的代码拍片风格库：99 种现成风格，每种都配风格提示词和一条完全用代码制作的示范短片，不调用视频生成模型。
- [video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) `29,286` — 用 Claude Code 或 Codex 制作产品宣传片，提供镜头配方和可编辑的 Remotion 工程。
- [awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos) `18,199` — Claude Opus 5.5 爆款视频案例和提示词合集：原片对照可复现的重制，并持续更新。
- [kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director) `14,422` — 给 Claude Code / Codex 的火柴人视频 Skill：一句话出带配音、字幕和音效的动画短片，多种画风。
- [seedance-2.0](https://github.com/Emily2040/seedance-2.0) `8,732` — 给 Agent 的 Seedance 2.0 Skill：规划镜头、绑定参考，并从已通过的片段继续，生成交给视频服务商。
- [shuohao-skills](https://github.com/eternityspring/shuohao-skills) `8,056` — AI 短剧 Skill：角色设定、改编大纲、场景道具、剧本和分镜，可在 Claude Code 与 Codex 里用。
- [drama-skills](https://github.com/zenstory-ai/drama-skills) `6,322` — 短剧和漫剧 Skills：从原著或点子走到剧本、视觉设定、分镜提示词、生产和剪辑审查。
- [scenario-labs/skills](https://github.com/scenario-labs/skills) `6,128` — 通过 Scenario MCP 生成图像、视频、音频和 3D 素材，支持模型选择、费用预估以及角色和品牌一致性控制。
- [mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) `5,115` — 15 种动效风格成片：每条由 Claude 按一条提示词写成代码，可看成片并复制提示词。
- [seedance2-skill](https://github.com/dexhunter/seedance2-skill) `4,715` — 给 Seedance 2.0 写视频提示词的 Skill，把镜头意图收成模型能直接用的生成提示。
- [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) `4,355` — 让 Claude Code、Codex 等编程 Agent 做视频的开源 Skill 合集，按类型整理并做了安全分级。
- [anything2explainer](https://github.com/Vincentwei1021/anything2explainer) `4,321` — 给 Claude Code / Codex 的讲解片 Skill：一个主题出带配音和字幕的黑底动效片，用 Remotion 逐帧渲染。
- [manju-laoli-skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) `4,215` — 漫剧老李：短剧和漫剧导演 Skill 套装，覆盖剧本、资产、分镜、打戏和质检，提示词可投喂 Seedance 或 MiniMax H3。
- [motion-skills](https://github.com/iart-ai/motion-skills) `3,775` — 56 个开源 Skills，教编程 Agent 做动态图形、动画和视频：动态文字、数据可视化、讲解片、TikTok / Reels、WebGL、Manim，分成 19 个可装的包。
- [awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) `3,751` — AI 短剧 / 漫剧 Agent Skill 精选：剧本、改编、分镜，以及 Seedance、可灵、MiniMax 等模型的视频提示词，给 Claude Code、Codex、千问、豆包和 OpenClaw 用。
- [lanshu-create-ai-presenter-video](https://github.com/cclank/lanshu-create-ai-presenter-video) `3,168` — 给 Codex 的数字人口播片 Skill：用脚本和已授权的出镜形象图做成经过核验的 AI 主播视频，不绑定某家服务商。
- [Seedance2-Storyboard-Generator](https://github.com/liangdabiao/Seedance2-Storyboard-Generator) `3,139` — Seedance 2.0 分镜 Skill：把小说或故事写成多集剧本和分镜提示词，用来做短剧。
- [video-talkcraft](https://github.com/Vincentwei1021/video-talkcraft) `2,992` — 给 Claude Code / Codex 的口播讲解片 Skill：配音按词对齐，用 Remotion 渲染动效。
- [ZeroLu/awesome-seedance](https://github.com/ZeroLu/awesome-seedance) `2,949` — Seedance 2.0 提示词和资料合集，覆盖电影、动漫、UGC 和社媒成片。
- [awesome-seedance](https://github.com/LearnPrompt/awesome-seedance) `2,939` — 收录 1,000 多个可追溯到原帖的 Seedance 2.5 和 2.0 提示词案例，并提供可安装的 Skill。
- [awesome-seedance-2-prompts](https://github.com/YouMind-OpenLab/awesome-seedance-2-prompts) `2,320` — 2000+ 精选 Seedance 2.0 视频提示词：电影、动漫、UGC、广告、梗图；含 API、角色一致性与进阶工作流。
- [short-drama](https://github.com/0xsline/short-drama) `1,791` — 短剧剧本 Skill：从选题、分集写到自检、合规和出海改编。
- [adu-motion-video](https://github.com/adunext/adu-motion-video) `1,312` — 阿杜的 AI 剪辑 Skill：用 Opus 5.5 做的代码级动画模板，适合口播和知识讲解，模板已改用 MotionGit 的 .motion 开放格式。
- [reelbench-skills](https://github.com/eternityspring/reelbench-skills) `1,301` — AI 视频方向的学习笔记和工具 Skills。
- [ai-manju-skills](https://github.com/zhanghao123vip/ai-manju-skills) `1,207` — 覆盖 21 个题材的漫剧技能集，从创意生成企划、素材提示词、分集剧本、分镜和视频提示词。
- [contentskills](https://github.com/blotato/contentskills) `1,207` — 面向智能体的内容制作与分发技能集，支持脚本写作、视频生成与剪辑、特效、社交平台发布和私信自动化。
- [muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) `1,135` — Muse 内置视频生成的提示词 Skill：六段式提示词模板，生成、拼接多段长片，再抽帧核对。
- [seedance-2-5-video-director](https://github.com/liyue-aigc/seedance-2-5-video-director) `986` — 面向即梦 Seedance 2.5 的导演 Skill：把创意、人物参考和分镜收成可复制的脚本、导演方案和提示词。
- [director](https://github.com/s1dashu/director) `908` — 给 Agent 的成片导演 Skill：从主题、经历或定稿剧本走到视觉、人物声音和镜头，覆盖动画解说、故事动画和剧情影像。
- [short-drama-factory](https://github.com/lixiaoxiao9888-create/short-drama-factory) `874` — 短剧剧本引擎：一句创意或一部网文生成多集剧本，带付费点设计，只做到剧本、不生成视频。
- [pexo-skills](https://github.com/pexoai/pexo-skills) `849` — 开源内容创作 Agent Skills 合集，覆盖图像、音频和视频生产步骤。
- [video-production-skills](https://github.com/Pluviobyte/video-production-skills) `740` — 可复用的 AI 视频制作 Skills：创作、复刻、动效、片头与质检，按工序拆成技能而不是一次性提示词。
- [video-recap-skills](https://github.com/zenstory-ai/video-recap-skills) `730` — 视频解说 Skill：自动切镜头、看画面写解说、配音合成，并可导出剪映草稿。
- [jianying-editor-skill](https://github.com/isYangs/jianying-editor-skill) `727` — 剪映自动化 Skill：用自然语言写文案、配音、加字幕、选音乐、上特效并导出。
- [opus-video-skills](https://github.com/tuzhechen2005/opus-video-skills) `658` — 给 Claude Code 里 Opus 5.5 的做视频 Skills：每帧和每个音符都用代码生成，一种风格一个 Skill，如手绘动画和动态字幕短片。
- [video-director](https://github.com/win4r/video-director) `627` — 给 Claude Code 的代码成片 Skill：用 HTML、Canvas 或 Remotion 逐帧渲染短片，并检查时间线和成片。
- [heygen-com/skills](https://github.com/heygen-com/skills) `626` — HeyGen 官方 Agent Skills：通过 v3 Video Agent 流水线创建数字人和做视频。
- [muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill) `619` — 由导演、编剧、摄影、美术、特效和声音六个角色协作，将创意整理成剧本、分镜、提示词和模型调用指令，附 38 个案例。
- [chaojifeng-video-design](https://github.com/mileson/chaojifeng-video-design) `588` — 给 Agent 的视频设计 Skill：主线、分镜、声画节奏、制作和验收。
- [video-fetcher-to-markdown](https://github.com/JimmySadek/video-fetcher-to-markdown) `565` — 把 YouTube、Instagram、TikTok、X 等视频链接转成可放进 Obsidian 的 Markdown 笔记：字幕或本地 Whisper 转写、画面帧、元数据和时间戳。
- [ai-promo-video-maker](https://github.com/liyupi/ai-promo-video-maker) `562` — 输入产品名或网址，让 Cursor、Claude Code 或 Codex 调研产品、截取页面、生成旁白并按音乐节拍剪辑，输出 4K 宣传片和网页版本。
- [XiaoLuo-AI-Drama-Skill](https://github.com/zhurui0523/XiaoLuo-AI-Drama-Skill) `552` — 小洛 AI 短剧 Skill。
- [marketplace](https://github.com/aiskillstore/marketplace) `518` — 面向 Claude / Codex / Claude Code 的技能市场：安全审计、一键安装、质量核验后再上架。
- [agnes-ai-generation-skill](https://github.com/Yacey/agnes-ai-generation-skill) `431` — 调用 Agnes AI 文本、图像和视频生成接口的 Agent Skill。
- [director-skills](https://github.com/kangarooking/director-skills) `416` — 给 Claude Code / Codex 的导演 Skill 套装：把创意、剧本、分镜和成片收成可执行流程，覆盖宣传片、文旅、打戏和表演。
- [awesome-motion-design-agent-skills](https://github.com/frankxai/awesome-motion-design-agent-skills) `375` — 动效设计 Agent Skills 精选：GSAP、Motion、Remotion、Lottie 和 Rive，用于网页动画、程序化视频和动效检查。
- [minimax-h3-video-reverse-skill](https://github.com/gnipbao/minimax-h3-video-reverse-skill) `372` — MiniMax H3 视频反推 Skill：从真实镜头反推首帧和动态提示词，支持 AUTO / T2VA / I2V / DUAL 模式，附中文教程和验证工具。
- [video-publisher-skill](https://github.com/oil-oil/video-publisher-skill) `371` — 把视频、标题和封面整理成经核验的多平台草稿，支持断点续传，停在最终发布之前。
- [seedance-prompt](https://github.com/zhouwei713/seedance-prompt) `357` — 给 Seedance 和文生视频模型写写实提示词的 Hermes Skill。
- [editor-pro-max](https://github.com/soyenriquerocha/editor-pro-max) `328` — 用 Remotion 和 Claude Code 做的 AI 视频编辑：用自然语言描述视频，出专业 MP4，含 25 个组件、9 套模板和 7 个 Skill。
- [smy-seedance-storyboard](https://github.com/liangdabiao/smy-seedance-storyboard) `313` — 给一个故事，出一套能直接拿去生图、生视频的上美影风格短剧制作文档，复古手绘动画味。
- [awesome-seedance-2.5-prompts-skills](https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills) `306` — 100+ 条带视频预览的 Seedance 2.5 提示词，加一个可装的 Skill：优化提示词、做分镜并调用 Seedance 出片。
- [vibe-knowledge-video](https://github.com/xiazhuo123456789/vibe-knowledge-video) `296` — 「Vibe 知识大赏」风格的知识短视频 Skill：纯代码生成，无配音，双语字幕、合成 BGM、历史文献再现，风格规范取自 8 条抖音爆款原片的逐帧分析。
- [CryptoYuyyy02/stickman-video-director](https://github.com/CryptoYuyyy02/stickman-video-director) `289` — 面向 Muse 的火柴人故事视频导演 Skill，提供 16 种画风。
- [video-clone-lite](https://github.com/liangdabiao/video-clone-lite) `268` — 轻量视频复刻：给一条参考视频，按自己的商品和效果做出同款或同结构的新视频，过程可控、可改。
- [video-shotcraft-dsh](https://github.com/kingselyjoe/video-shotcraft-dsh) `250` — 面向 DeepSeek Harness 的产品视频 Skill，含 152 张镜头配方卡、Remotion 模板、代码组件和音频素材。
- [video-to-note](https://github.com/like-attract/video-to-note) `240` — 本地优先的视频转结构化笔记：B 站、抖音和本地视频，平台字幕加本地离线转写，大模型出带时间轴的笔记，桌面应用、MCP、Agent Skill 三种接入。
- [workrally](https://github.com/Tencent/workrally) `238` — 腾讯开源的漫剧 Agent Skill：把生图、生视频、画布和场次制作交给 Agent 调用。
- [ecommerce-video-skills](https://github.com/xianyu110/ecommerce-video-skills) `226` — 12 个电商短视频 Skills：3 秒钩子、卖点分镜、图生视频提示词、edge-tts 配音、字幕花字、ffmpeg 自动成片，导出抖音 / TikTok Shop / 视频号，也含直播切片、多语言配音和封面 A/B。
- [boring-video-studio](https://github.com/sugarforever/boring-video-studio) `216` — 小木头的个人视频流水线 Agent Skill。
- [video-copy-analyzer](https://github.com/ALBEDO-TABAI/video-copy-analyzer) `215` — 视频转写与文案分析 Skill。
- [qisi-video-remix](https://github.com/wyuzhi/qisi-video-remix) `207` — 视频创意改编 Skill：参考视频到剧本、分镜，再到分段生成提示词。
- [juben](https://github.com/VanGong1999/juben) `205` — 短剧策划、写作和评估平台，由 40 多个专用智能体协作生成大纲、人物小传和剧本。
- [motion-video-skill](https://github.com/unclejobs-ai/motion-video-skill) `196` — 15–90 秒动态图形、宣传片和角色视频 Skill：参考分析、七道阶段门，Remotion 和 HyperFrames 两种渲染引擎。
- [short-drama-production](https://github.com/suihe1/short-drama-production) `193` — AI 短剧制作 Skill，支持导演分镜、MiniMax H3、CompShare、声音素材管理、粗剪和质检，默认画幅为 16:9。
- [video-skills-toolkit](https://github.com/bozhouDev/video-skills-toolkit) `178` — Remotion 用的视频 Skill：口播、素描故事，以及音频转字幕。
- [video-db/skills](https://github.com/video-db/skills) `163` — 服务端视频流程 Skills：接入、理解、搜索、剪辑和流式输出。
- [ecom-video-seedance-prompt](https://github.com/liangdabiao/ecom-video-seedance-prompt) `155` — 带货视频复刻 Skill：用视觉模型把爆款拆成镜头卡，再写成可直接粘贴进即梦 Seedance 的提示词，支持忠实复刻、自然流和付费流。
- [motion-skill](https://github.com/derek-zhuolin/motion-skill) `144` — 不出镜，用文案或录音把想法做成视频：Codex + Remotion 的动态图形 Skill，可用真实素材和字幕，工程可改，附 96 个动效研究。
- [chaojifeng-video-content-creator](https://github.com/mileson/chaojifeng-video-content-creator) `123` — 中文视频内容创作 Skill：脚本、分镜、口播音频清理、148 种 HTML / GSAP 特效、字幕和发布包。
- [speclip-skills](https://github.com/linyqh/speclip-skills) `111` — Speclip 的对话式 AI 剪辑 Skills：用自然语言驱动多轨剪辑流程，把复杂时间线操作收成可复用技能。
- [ai-video-guide](https://github.com/lonely-dance-lab/ai-video-guide) `99` — 《AI 视频不完全指南》系列文章配套的开源 Skill 合集。
- [Generative-Media-Skills](https://github.com/SamurAIGPT/Generative-Media-Skills) `92` — 给 Claude Code / Cursor / Gemini CLI 用的多模态生成 Skills，经 muapi.ai 出图、视频和音频。
- [jimeng-mcp-server](https://github.com/wwwzhouhui/jimeng-mcp-server) `88` — 即梦的 MCP 服务：让 Agent 调用文生图、多图合成，以及文生视频和图生视频。
- [realistic-portrait-video](https://github.com/liangdabiao/realistic-portrait-video) `84` — 人物照片转视频提示词 Skill：给一张人物照片，写出视频模型能看懂的中文提示词，让人动起来，不换脸，像真实摄影机拍的。
- [tiktok-video-skills](https://github.com/iart-ai/tiktok-video-skills) `62` — 给 Claude Code 的短视频 Skills：做 Reels、TikTok 和 YouTube Shorts。
- [roblox-style-video](https://github.com/yuzhang-zhong/roblox-style-video) `59` — 方块人竖屏短视频 Skill：锁定角色比例，出四镜头分镜和本地 3D 预演，再写成可灵、即梦、海螺等模型的提示词。
- [dsh-directorx](https://github.com/LaplaceYoung/dsh-directorx) `56` — DeepSeek Harness 插件：视频、图像和音频 Skill，并可配置视觉和视频模型。
- [aliang-skills](https://github.com/aliang2052/aliang-skills) `33` — 一句话走完的 AIGC Skills 合集，其中包含短剧成片、配音和多人播客。
- [awesome-video-skills](https://github.com/awesome-video-skills/awesome-video-skills) `24` — 给 Claude Code、Codex 等 Agent 的视频 Skills：写稿、画面、动效、配音，渲染成片并检查。
- [minecraft-style-video](https://github.com/yuzhang-zhong/minecraft-style-video) `7` — 方块体素短视频 Skill：锁定角色和方块比例，出竖屏分镜和本地 3D 预演，再写成视频模型提示词。
- [awesome-muse-video-2-videos](https://github.com/mofa-si/awesome-muse-video-2-videos) `7` — Meta Muse Video 2 的案例、提示词和可安装 Skill，并接到 SunoMV MCP。
- [lego-style-video](https://github.com/yuzhang-zhong/lego-style-video) `4` — 积木定格短片 Skill：锁定人仔比例，出分镜和本地关键帧，再写成视频模型提示词。
- [sunomv-skill](https://github.com/mofa-si/sunomv-skill) `2` — SunoMV 的 Agent Skills 和 MCP：把 Suno 歌曲或提示词做成带声音的音乐视频。
- [anime-sakuga-restore](https://github.com/B1lli/anime-sakuga-restore) `0` — AI 动漫成片精修 Skill 和 CLI：超分、锁色、去闪烁，并检查卡顿。
- [yuanbo-mcp-server](https://github.com/Tony-Fast/yuanbo-mcp-server) `0` — 元铂AI 的 MCP：让 Agent 调用视频、图像生成、超分和去字幕。
- [Speclip 短剧解说 Skill](https://skillsmp.com/creators/linyqh/speclip-skills/short-drama-video-drama-explainer) — SkillsMP 上的 drama-explainer：解说配音穿插原片高张力片段，产出可剪脚本、配音、分镜和短剧解说成片。
- [Launchry Cold Start](https://github.com/SnapSnap-LLC/awesome-gpt-6-2-sol-videos/tree/main/skills/launchry-cold-start) — 给 Codex 和 Claude Code 的产品演示片 Skill：把一项功能做成可改的 HTML 影片和镜头。

## 手绘讲解与白板动画

- [manim](https://github.com/3b1b/manim) `98,205` — 用 Python 做讲解动画并导出视频，3Blue1Brown 的数学动画引擎。
- [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) `9,165` — 给编程 Agent 的艺术动画 Skill，用代码把画面画出来并让它动，覆盖多种艺术风格和 9 种解说语法，也可做白板与口播片段。
- [srt-whiteboard-animation](https://github.com/geeklee/srt-whiteboard-animation) `6,281` — 把 SRT 字幕做成暖米黄纸底的白板手绘动画，按字幕顺序连续落笔，先铺线稿再上色，导出 MP4。
- [story-to-handdrawn-video](https://github.com/gnipbao/story-to-handdrawn-video) `2,646` — 把中文故事或一组图做成手绘日记漫画动画，逐层绘制或翻书，输出无声 MP4。
- [sweety-handdraw-video](https://github.com/threerocks/sweety-handdraw-video) `1,419` — 从主题、文章或故事做成边画边讲的有声手绘视频，逐笔描线、手写文字，并用 VoiceStudio 对齐配音。
- [cs-board](https://github.com/ChenShuo2004/cs-board) `823` — 本地优先的白板动画工作台，用参考声音和中文文案完成音色克隆、插画、对象级手绘与成片合成。
- [whiteboard-teacher-video](https://github.com/liangdabiao/whiteboard-teacher-video) `663` — 将讲解稿转成手绘白板动画，逐笔呈现图形和文字，提供五套风格，使用本地 Chrome 渲染。

## 无限画布、生成工作室与演示视频

- [Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) `40,351` — 可自托管的开源图像 / 视频生成工作室：800+ 模型（Flux、Midjourney、Kling、Sora、Veo 等），无内容过滤，MIT。
- [Recordly](https://github.com/webadderallorg/Recordly) `38,922` — 不用会剪辑也能出演示视频，覆盖 Mac / Windows / Linux，把产品讲解收成成品片。
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) `29,507` — 图像和视频生成工作室，用扩散模型做视觉创作。
- [infinite-canvas](https://github.com/basketikun/infinite-canvas) `11,493` — 开源无限画布：生图、参考图编辑、生视频、Agent 助手、画布编排、提示词库与素材管理，兼容 OpenAI 及各类 2api 渠道。
- [Sana](https://github.com/NVlabs/Sana) `10,090` — 英伟达的生成模型与 Sol 引擎：覆盖图像、视频和世界模型的训练与推理。
- [HeliosGen](https://github.com/SegFault42/HeliosGen) `3,475` — 自托管的生成式 AI 桌面端，用来替代 Higgsfield、OpenArt、Freepik 一类的图像和视频生成站。
- [open-ai-canvas](https://github.com/ddcat-ai/open-ai-canvas) `2,394` — 影策：面向 AI 影视的开源无限画布，做多模态生成、分镜编排和素材管理。
- [Vibe-Workflow](https://github.com/SamurAIGPT/Vibe-Workflow) `665` — 节点式生成工作流，把图像和视频模型串成可自托管的流水线。
- [flowboard](https://github.com/crisng95/flowboard) `518` — 开源无限画布做 AI 产品视频：节点拖模型、产品、场景、成片，本地运行，Google Flow + Claude CLI 自动写提示词。
- [TwitCanva](https://github.com/SankaiAI/TwitCanva-Video-Workflow) `300` — 无限画布：节点式工作流，可接 Gemini、Veo 和 LangGraph Agent。
- [AIGCCanvasFlow](https://github.com/MaLunan/AIGCCanvasFlow) `134` — Vue 3 + VueFlow 的 AIGC 无限画布，接近可灵 / libTv 的节点编辑器，可挂分镜与剪辑节点。
- [DeepSeek-Harness-Video-Director](https://github.com/chiphoton/DeepSeek-Harness-Video-Director) `75` — DeepSeek Harness 的节点式视频导演：把剧本、提示词、图像、音频和视频串成画布，可接 ComfyUI、Ollama 和 MiniMax H3。
- [dsh-plugin-aigc-canvas](https://github.com/HuanLinOTO/dsh-plugin-aigc-canvas) `18` — DeepSeek Harness 插件：无限画布，带 ffmpeg 后处理和重抽。
- [MagicPot](https://github.com/MagicPotTeam/MagicPot-Terrarium) `16` — 桌面 AI 工作台：把对话、ComfyUI、参考画布和视频生成放在同一个客户端里。
- [zaowu](https://github.com/wqe1212/zaowu) `3` — 造物：本地桌面创作台，把对话展开成可读的节点流程，带无限画布和 3D 导演台，并用本机 FFmpeg 导出 1080P。
- [ywave-studio-kit](https://github.com/yuanweizhang94-crypto/ywave-studio-kit) `0` — YWave 的开源漫剧分镜工作台：带 MCP、CLI 和 Agent Skill，可导出剪映草稿。

## 语音、配音与转写

- [VoiceStudio](https://github.com/debpalash/VoiceStudio) `136,197` — 本地 ElevenLabs 替代：克隆、音色设计、视频配音、听写、转写与有声书，宣称覆盖 646 种语言。
- [fish-speech](https://github.com/fishaudio/fish-speech) `34,371` — 开源语音合成，用来做配音和有声内容。
- [VideoLingo](https://github.com/Huanshere/VideoLingo) `19,840` — 一键完成视频字幕切分、翻译、对齐和配音。
- [pipecat](https://github.com/pipecat-ai/pipecat) `18,213` — 开源实时语音和多模态 Agent 框架，由 Daily 维护。
- [VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner) `16,875` — 卡卡字幕助手：语音识别、字幕断句与校正、翻译、烧录一条链，提供 CLI 和桌面界面，也可交给 Claude Code Skill。
- [agents](https://github.com/livekit/agents) `16,064` — LiveKit 实时语音 / 视频 AI Agent 框架，用来搭可通话、可看视频的实时智能体。
- [OpenCreator](https://github.com/krillinai/OpenCreator) `15,194` — 原 KrillinAI。创作者工作台：视频翻译和配音覆盖 120 多种语言，也可让 Agent 做图、音频、视频和剪辑。
- [edge-tts](https://github.com/rany2/edge-tts) `12,980` — 调用 Microsoft Edge 在线语音合成的 Python 库和命令行工具，可输出 MP3 音频与 SRT 字幕。
- [ten-framework](https://github.com/TEN-framework/ten-framework) `11,289` — 开源对话式语音 AI Agent 框架，面向实时多轮语音交互与工具调用。
- [ChatTTS-ui](https://github.com/jianchang512/ChatTTS-ui) `7,666` — 本地网页把文字合成语音，并对外提供 API。
- [YouDub-Desktop](https://github.com/liuzhao1225/YouDub-Desktop) `6,050` — 开源视频本地化与配音桌面工具，支持 YouTube 和 B 站视频的语音识别、字幕翻译、声音克隆与混音。
- [openai-agents-js](https://github.com/openai/openai-agents-js) `4,168` — OpenAI Agents JS/TS SDK：轻量多 Agent 与语音工作流，提供商无关，可接 OpenAI 及其他 API。
- [AI-Video-Transcriber](https://github.com/wendy7756/AI-Video-Transcriber) `3,485` — 把视频和播客转写成文字并做摘要，支持多平台和多语言。
- [flycut-caption](https://github.com/x007xyz/flycut-caption) `1,790` — 带语音识别的视频字幕编辑组件，可在画面上改字幕。
- [violin](https://github.com/shang-zhu/violin) `1,100` — 开源视频翻译 Skill。
- [xiaohu-video-translate](https://github.com/xiaohuailabs/xiaohu-video-translate) `679` — 把外语视频配上中文字幕：本地下载、转写、翻译、润色和烧录。
- [Drama3-Studio](https://github.com/nkxx188/Drama3-Studio) `491` — 第三方本地配音台（MIT）：在 Windows 上跑 Fish Audio Drama 3，做语音生成、声线克隆、多人对话和录音修改。
- [ai-subtitles](https://github.com/Nutlope/ai-subtitles) `484` — 用 AI 给视频生成字幕。
- [video-to-subtitle-summary-skill](https://github.com/imlewc/video-to-subtitle-summary-skill) `288` — 提取抖音、小红书和 B 站等平台的视频字幕并生成 AI 总结，支持 faster-whisper 本地转写和 YouTube 字幕抓取。
- [browser-whisper](https://github.com/tanpreetjolly/browser-whisper) `240` — 浏览器里的本地语音转写：WebGPU 跑 Whisper、Moonshine 和 Parakeet，音视频不出本机。
- [ComfyUI-Drama3](https://github.com/PedroMarinhoDev/ComfyUI-Drama3) `234` — ComfyUI 里的 Fish Audio 配音节点：克隆声线、生成对白，并带语音识别。
- [video-Ai-note](https://github.com/Jehuge/video-Ai-note) `129` — 本地提取视频音频、转写，并用大模型生成结构化笔记，也可下载 B 站视频。

## 下载与后处理

- [video-subtitle-remover](https://github.com/YaoFANGUK/video-subtitle-remover) `14,256` — 本地去掉图片和视频上的硬字幕、文字水印，不调用第三方 API。
- [VidBee](https://github.com/nexmoe/VidBee) `11,372` — YouTube / TikTok / B 站等 1000+ 站点下载或导入本地片，本机做可检索转写，再用自选模型摘要、翻译、问答。
- [backgroundremover](https://github.com/nadermx/backgroundremover) `8,238` — 用命令行去掉图片和视频背景。
- [mediabunny](https://github.com/Vanilagy/mediabunny) `7,707` — 纯 TypeScript 的浏览器媒体工具包：读写并转换 MP4、WebM、MP3、HLS 等，走 WebCodecs，可当网页里的 FFmpeg。
- [remove-ai-watermarks](https://github.com/wiltodelta/remove-ai-watermarks) `6,869` — 去掉图像 / 视频上可见与隐式 AI 水印及来源元数据：SynthID、C2PA、EXIF / IPTC / XMP 等，Python 库 + CLI。
- [StreamCap](https://github.com/ihmily/StreamCap) `4,594` — 基于 FFmpeg 的多平台直播录制客户端。覆盖抖音、快手、B 站、TikTok、YouTube 等 40 多个直播平台，可循环监控、定时录制，并在录完后转码。有 Windows、macOS 和 Web。
- [ytb2bili](https://github.com/difyz9/ytb2bili) `1,625` — 从 YouTube 等平台下载视频，并自动处理成可发布的成片。
- [video-analyse](https://github.com/ta867070117/video-analyse) `675` — 短视频解析接口：覆盖抖音、快手、小红书、微博等平台的去水印解析，给下载和二次加工接 API。
- [turbores](https://github.com/Vanilagy/turbores) `221` — 浏览器里的 WASM Apple ProRes 解码器：支持 422 / 4444 各档，可和 Mediabunny、WebCodecs 一起用。
- [video-parser](https://github.com/wwwzhouhui/video-parser) `207` — 解析并下载抖音、B 站、小红书、快手等平台的无水印视频，再用视觉模型提取内容。
- [净影 VidTidy](https://vidtidy.cn/) — 在线视频后处理：擦除硬字幕和水印、高清修复，也可粘贴平台链接解析视频。
- [RemoveBackgroundFromVideo](https://removebackgroundfromvideo.org/gif-background-remover) — 在线去掉 GIF 和短视频背景，导出透明 GIF 或带透明通道的 WebM。纯色背景可在浏览器本地抠除。

## 精选清单与免费 AI 资源

- [no-cost-ai](https://github.com/zebbern/no-cost-ai) `2,508` — 80+ 免费聊天 / 图像 / 视频 / 语音与 API 清单，用来找零成本可用的模型入口。
- [awesome-generative-ai-apps](https://github.com/Anil-matcha/awesome-generative-ai-apps) `937` — 50+ 可克隆部署的开源生成式 AI 应用：生图、视频、虚拟试衣、SaaS 模板与平台对接，模板支持 Vercel 一键部署。
- [awesome-text-to-video](https://github.com/jianzhnie/awesome-text-to-video) `762` — 文生视频论文与资料综述。
- [lanshu-awesome-ai-video-kit](https://github.com/cclank/lanshu-awesome-ai-video-kit) `496` — 企业 AI 视频制作工具包，包含 411 条提示词、15 个模型、7 个 Claude Skill 和 14 篇方法论文章。
- [awesome-ai-video-models](https://github.com/Anil-matcha/awesome-ai-video-models) `227` — 持续更新的 AI 视频模型对比：哪个模型、走哪家 API、什么价格、多快，方便选型而不是只看 Demo。
- [ai-creator-academy](https://github.com/Anil-matcha/ai-creator-academy) `60` — 面向创作者和代理商的免费生成式 AI 课程：图像、视频、音频怎么做成可交付内容。
- [awesome-higgsfield](https://github.com/reopt-ai/awesome-higgsfield) `1` — Higgsfield 资料清单：官方文档、教程、提示词、Agent Skills、MCP 和开源替代方案。
- [open-faceless-youtube-script-templates](https://github.com/a1027986420-debug/open-faceless-youtube-script-templates) `0` — NicheCue 的无露脸 YouTube 脚本模板和选题大纲，中英双语，MIT。

## 多平台分发

- [xiaobei](https://github.com/TeamWiseFlow/xiaobei) `8,850` — 小贝：中小商家的自媒体获客智能体，能生成短视频并发到视频号、抖音、小红书、快手和 TikTok。
- [creatorhub](https://github.com/3441293738/creatorhub) `5,623` — 本地优先的多账号工作台，覆盖 11 个平台，支持内容监控、文案分析、画布式视频二创和批量发布，可通过 MCP 调用。
- [MatrixMedia](https://github.com/hanliang97/MatrixMedia) `2,134` — 矩媒：Electron + CLI 的自媒体矩阵发布工具，把本地视频批量发到抖音、快手、小红书、视频号、头条等平台。
- [video-mover](https://github.com/toki-plus/video-mover) `660` — 短视频搬运：自动下载、去重、生成标题和标签，再上传到视频号、抖音、小红书或 TikTok。

## 照片套爆款模板

- [Ideoy](https://ideoy.ai) — 一张自拍套本周梗模板，MiniMax H3 生成 9:16 短片，按条付费，多条模板共用一个账户。
- [TrendSwap](https://trendswap.app/) — 一张或两张照片套 TikTok / Reels 热门模板，成片带趋势音轨，按积分选择分辨率后下载 MP4。
- [HoneyVid](https://honeyvid.ai/) — 选一条热门视频，放进人物、宠物或角色的照片，生成由它出演的新版本；每条生成前标出积分价格。
- [ReelAI](https://tryreelai.com/) — 一张照片套热门动作预设，做成竖屏短视频，也可以自己写提示词。
- [Angry Dance](https://angrydance.com/) — 一张人物或宠物照片套跳舞、整蛊和肖像特效，做成无水印 9:16 短片；生成前标出积分价格。
- [TalkPix](https://www.talkpix.ai/) — 将人物、宠物或商品照片套入短视频模板，也可输入台词或上传录音生成对口型视频。使用他人的肖像或声音须取得明确授权。

## 云厂商智能剪辑 / 高光拆条

- [mediakit-cli](https://github.com/volcengine/mediakit-cli) `253` — 火山引擎 AI MediaKit 命令行：在终端调用智媒处理、高光分析等云能力，方便脚本和 Agent 接入。
- [火山引擎 AI MediaKit 控制台](https://console.volcengine.com/imp/ai-mediakit) — 火山引擎 AI MediaKit 控制台：字节云上的智能媒体处理入口，配置工作流、高光智剪与媒资任务。
- [火山引擎 高光智剪-短剧](https://docs.volcengine.com/docs/6448/2381966?lang=zh) — 火山「高光智剪-短剧」文档：识别短剧里高冲突 / 强情绪段落并自动成片，给拆条和二创用。
- [火山高光分析 Skill 文档](https://github.com/aiskillstore/marketplace/blob/f7415d4390ac2e2fc9cd079e9ca2d7b53b77cf0d/skills/volcengine/byted-mediakit-video/reference/analyze-video-highlights.md) — 火山 MediaKit 高光分析 Skill 参考：说明如何用技能调用视频高光分析接口，给 Claude / Codex 当工具说明书。
- [火山短剧高光智剪 Skill 文档](https://github.com/aiskillstore/marketplace/blob/f7415d4390ac2e2fc9cd079e9ca2d7b53b77cf0d/skills/volcengine/byted-mediakit-video/reference/generate-highlights-microdrama.md) — 火山 MediaKit「高光智剪-短剧」Skill 参考：按故事线提取高光并混剪成投流视频，可只出分镜，也可连成片一起出。
- [腾讯云 MPS](https://cloud.tencent.com/document/product/862/107280) — 腾讯云 MPS（媒体处理）文档：转码、智能拆条、高光与短剧相关媒资处理能力，给云上剪辑流水线用。
- [腾讯云开发者社区文章](https://developer.cloud.tencent.com.cn/article/2694976) — 腾讯云实践文：AI 短漫剧工作流（剧本分镜自动化、多模态出片），讨论降本、点击率与头部团队工业化。
- [阿里云 IMS 高燃混剪成片](https://help.aliyun.com/zh/ims/user-guide/video-montage) — 阿里云 IMS「高燃混剪成片」：海量素材自动合成高能混剪短片，含功能、计费与 API 调用流程。
- [阿里云 高光拆条用例](https://help.aliyun.com/zh/ims/use-cases/highlight-clip-extraction) — 阿里云高光拆条用例：SubmitHighlightExtractionJob，配置 InputConfig 等参数做自动高光提取。
- [阿里云 高燃混剪参数](https://help.aliyun.com/zh/ims/use-cases/create-highlight-videos) — 阿里云高燃混剪参数说明：SmoothHighlight 等策略，以及 InputConfig / EditingConfig 的配置与示例。
- [阿里云 SubmitScreenMediaHighlightsJob](https://www.alibabacloud.com/help/zh/ims/developer-reference/api-ice-2020-11-09-submitscreenmediahighlightsjob) — SubmitScreenMediaHighlightsJob：提交高燃混剪异步任务，输入短剧等素材，自动识别高光并回调任务 ID。
- [百度智能云 VOD](https://cloud.baidu.com/doc/VOD/s/1m5lxhdlf) — 百度智能云 VOD：采集上传、存储、智能处理、审核、分发到播放的一站式点播，可挂工作流做媒资处理。
