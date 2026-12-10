DSH 整合包：29 个插件，一条命令装好

给 DeepSeek Harness 用的插件整合包，附带两份不需要懂代码就能用的 AI 提示词。

快速开始

想手动装，就解压后运行安装器（ 需要 Node 20 以上 ）：
Windows：双击 install\install.cmd
macOS / Linux：sh install/install.sh
也可以指定 profile 或 DSH 位置：
node install/install.mjs --profile desktop
装完重启一次 DSH。

两个前提，先说清楚：

安装过程需要联网。本包只记录插件版本号，不携带插件本体，安装时按版本从插件市场取包；断网环境下装不上。

本包不包含配置快照。装完是各插件的默认设置，需要自己按习惯调。

项目简介

DSH（DeepSeek Harness）本身是个空壳，好不好用取决于装了什么插件、设置调成什么样。

但插件有几十个，新手挨个去市场里找、装、调设置，常常还没开始用就先卡在装环境上。这个整合包把常用的 29 个插件记成一份清单，用安装器一次性装齐，省掉逐个查找和安装的步骤。

包里还附了一份提示词包：两份写好的提示词（一份用来读透文案，一份用来买东西不踩坑），加上使用说明和一键记忆指令。不需要懂代码，复制粘贴就能用。

详细介绍

一、包里有哪些插件（29 个）

按用途分组，每个插件一句话。版本号可在 dsh-modpack.json 里查。

对话与记忆

billion-context — 上下文压缩，小窗口也能跑长对话，省 token。

dsh-prime-memory — 分层记忆，自动记对话、抽要点、攒画像，下次自动想起来。

@vectorize-io/hindsight-coding-agents — 给编程用的 agent 加上跨会话的长期记忆。

dsh-recall-plugin — 撤回自己发过的消息，文件和对话一起退回到那条消息之前。

dsh-archive-favorites-forge — 对话收藏、上锁、批量归档、导出清单、在新窗口续聊。

@deepseek-ai/dsh-subagent-codex — 把 Codex 接进来当一次性子代理。

ds-bot — 多 Bot 团队：主 Bot、Bot 之间传话、群聊协作。

生图、看图与视频

dsh-image-gen — 接入 Gemini、OpenAI、Seedream、DashScope、本地 ComfyUI 等多家生图服务。

dsh-plugin-image-workbench — 侧栏生图工作台，也可接任意 OpenAI 兼容接口。

dsh-vision-router — 给纯文本模型加视觉能力。注意：默认会把图片发往远端视觉服务，需要保密就在设置里限制为仅本地。

dsh-see-now — 实时看屏幕或摄像头，只保留画面变化的那几帧。

dsh-video-forge — 用在线模型生成视频，长任务有记录可查，成片落到工作区。

dsh-guizang-design — 歸藏设计：网页 PPT、图文卡片、网页排版、去 AI 味四个技能。

文档与办公

dsh-univer-office — 集成 Univer，表格、文档、幻灯片可以在 DSH 里直接预览和修改。

@michengai/dsh-skills-manager — 统一加载、管理本机的 Agent Skills。

浏览器

dsh-browser-cdp — 看得见的 agent 浏览器，也能接管你本机的 Chrome / Edge。

界面与阅读体验

dsh-interim-narration — 让 agent 每轮先讲理解与计划，工具调用之间用正文说明在做什么。

@ayanehana/dsh-reasoning-effort — 推理力度滑杆，按模型分档，带实时预览。

dsh-plugin-wallpaper-engine — 把 Wallpaper Engine 壁纸放到聊天背景后面。

@local/dsh-narration-wallpaper-contrast — 修「过程叙述」设置页对比度的小补丁。 仅打包者本机可用，npm 上没有这个包，对外安装会失败。

@wufeng0105/dsh-enhance — 在系统提示末尾追加你自己写的文本，可开关；另一个功能是能一键把权限档写进 profile，属于提权操作。

配置、备份与维护

dsh-config-manager — 配置备份、恢复、导出、导入、迁移、同步，换机器不用重配。

dsh-undo-savepoint — 改配置自动存快照，改坏了随时撤销，DSH 起不来也能救。

dsh-light-guard — 不常驻轮询的性能监控，可按需做存储体检、归档冷会话。

dsh-modpack-kit — 整合包工具：把插件打成 .dshpack ，也能当插件管理器用。

dshmarket — 可视化插件市场，浏览、搜索、一键安装。

远程与扩展

ds-harness-remote — P2P 端到端加密的远程访问，手机和网页都能连回本机。

dsh-plugin-rea — 自动准备 Node / REA / JDK / Ghidra 并接入 REA 的工具。需要联网下载，占用较大磁盘空间。

dsh-claude-preset — 给 DSH 加一个 Claude Code 风格的 agent 预设。

关于"带本地修改"

ds-bot 、 @deepseek-ai/dsh-subagent-codex 、 @local/dsh-narration-wallpaper-contrast 三个在原机上有打包者的本地改动，但本包没有携带它们本体，安装得到的是市场原版。如果你的改动是必要的，需要另行提供改动版。

二、提示词包里有什么

文案分析提示词 — 把一篇文章或一期视频的文案拆开：哪些是事实、哪些是观点、哪里在煽情、证据够不够。适合常刷到"震惊体"、想看清它可不可信的人。

购物提示词 — 先问你几个关键问题把需求收敛，再按"官方资料 > 销售售后 > 独立评测 > 用户反馈"的顺序比较证据，最后给一张能照着买的决策卡（买什么、多少钱、在哪买、何时买、三条避雷）。适合在参数里纠结半天、怕被营销话术忽悠的人。

使用说明书 — 怎么用：复制、粘贴、补一句你的真实需求，以及那些 xxx 该怎么换成你自己的信息。

一键记忆指令 — 让有记忆功能的 AI 把两套提示词存下来，以后说一句就能调用。记忆容量小的 AI 还有精简版。

三、目录结构
dsh-modpack.json 清单，记录 29 个插件的名字和版本
integrity.json 包内文件的 sha256，安装器会先用它校验文件有没有被改动
security/ 安全检测报告
install/ 安装器，不依赖插件，裸 DSH 也能用
README.txt 打包时生成的说明
本包不含插件本体，也不含配置快照，所以没有 plugins/ 、 configs/ 、 data/ 这些目录。

总结

这个整合包想解决的问题很直接：别让人在装插件这件事上耗光耐心。把 29 个常用插件记成一份清单，用安装器一次装齐，装完重启就能用。

附带的提示词包是另一种开箱即用：不装任何东西，复制一段文字粘给任何一个 AI 对话框，它就能按一套稳定的标准帮你分析文案、挑东西。

需要说明的是，它省下的是"找插件、装插件"的步骤，不是"判断结果好不好"的步骤。装完之后哪些插件该开、参数怎么调、哪些结论可信，还是得自己看。

许可证与使用边界

许可证

提示词包 ：MIT License，可自由使用、修改、再分发，保留出处即可。

整合包清单与安装脚本 ： install/install.mjs 由 dsh-modpack-kit 生成并原样放入，许可以 dsh-modpack-kit 的条款为准（PolyForm Noncommercial 1.0.0，禁止商业使用）。清单与 README 可自由使用与再分发。

包内 29 个插件 ：版权归各自作者，按本机各插件 package.json 的实际声明统计如下：

许可证

数量

MIT

20

Apache-2.0

5

AGPL-3.0-only

1（ dsh-guizang-design ）

PolyForm Noncommercial 1.0.0

1（ dsh-modpack-kit ）

未声明

2（ @local/dsh-narration-wallpaper-contrast 、 @vectorize-io/hindsight-coding-agents ）

需要注意的两条：

dsh-guizang-design 是 AGPL-3.0，属强 copyleft。再分发时需要一并提供对应源码。

dsh-modpack-kit 禁止商业使用。如果你要商用，这个插件不能跟着一起发。

使用边界

本包不包含账号凭证、密钥，不绕过任何官方渠道，不提供规避授权的功能。

dsh-vision-router 默认会把图片内容发送给远端视觉服务，涉及隐私的图片请先在设置里切换为仅本地。

提示词包不会读取你的相关信息资料，文档均储存在你的本地。

使用须遵守所在地法律法规，以及 DeepSeek、B 站等平台的服务条款。

提示词包中的分析结果与商品推荐仅供参考，不构成专业意见。下单前请自行核对型号与价格。

免责声明

本项目按"现状"（AS IS）提供，不对可用性、稳定性、安全性作任何明示或暗示的担保。

包内的安全检测覆盖 0 个文件，未命中不代表安全。因安装、使用或无法使用本项目产生的任何直接或间接损失，作者不承担责任。是否安装、安装哪些插件，由你自行判断并承担相应风险。
