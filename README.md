# AI-Comic-Director · AI 漫剧工作台

[简体中文](./README.md) · [English](./README_EN.md) · [Gitee](https://gitee.com/yu-you/AI-Comic-Director) · [GitHub](https://github.com/yy18570728781/AI-Comic-Director)

**把一段剧本拍成一部漫剧。** 导入剧本，提取角色和场景，编排分镜，先试拍一个动作，再把满意的镜头连成一集。

**[在线创作](https://agentdrama.top/series-production)　·　[飞书教程与客户端下载](https://my.feishu.cn/wiki/BNyCwAkHbizOwRkLg5jcFDBnnMb)　·　[从剧本到成片](https://my.feishu.cn/wiki/JciYwt2imiOmiLkbEQGcpDDYnDe)　·　[本地部署](#本地部署)　·　[开源画布](https://github.com/yy18570728781/AI-Comic-Director-Canvas)**

[![《遮天三体》第一季 · 叶凡与星河](./images/agent-drama/hero.jpg)](https://agentdrama.top/)

[![Docker Pulls](https://img.shields.io/docker/pulls/paopaoyuy/ai-comic-web)](https://hub.docker.com/r/paopaoyuy/ai-comic-web)
[![GitHub Stars](https://img.shields.io/github/stars/yy18570728781/AI-Comic-Director)](https://github.com/yy18570728781/AI-Comic-Director)
[![License](https://img.shields.io/badge/license-AGPL--3.0-blue)](./LICENSE)

本仓库开放短剧工作台前端和部署文档。想直接拍一镜，可以用 [Agent Drama 在线工作台](https://agentdrama.top/) 或 [桌面端](https://github.com/yy18570728781/Agent-Drama)。下面的样片与操作取自 Agent Drama，功能和模型以你使用的版本为准。

## 作品展映

点击剧照，在飞书观看对应原片。

| [![石像展开双翼，护住人群](./images/agent-drama/guardian.jpg)](https://my.feishu.cn/wiki/Dqmswo9jDinBLqkFdUtcOaGhnNc#DZtTdHswWok38ex8XSPcj72wnVf) | [![母子在气球下合影](./images/agent-drama/return.jpg)](https://my.feishu.cn/wiki/Dqmswo9jDinBLqkFdUtcOaGhnNc#Cje6diWmBo9RtTxsy3Hc06tKn4c) | [![新人抱着绿植来到办公室](./images/agent-drama/office.jpg)](https://my.feishu.cn/wiki/Dqmswo9jDinBLqkFdUtcOaGhnNc#R3X2dEgdqohQqex7n7AccORdnqh) |
| :---: | :---: | :---: |
| [英雄联盟2 · 奇幻特效](https://my.feishu.cn/wiki/Dqmswo9jDinBLqkFdUtcOaGhnNc#DZtTdHswWok38ex8XSPcj72wnVf) | [归期 · 亲情短片](https://my.feishu.cn/wiki/Dqmswo9jDinBLqkFdUtcOaGhnNc#Cje6diWmBo9RtTxsy3Hc06tKn4c) | [短剧样片 · 职场剧情](https://my.feishu.cn/wiki/Dqmswo9jDinBLqkFdUtcOaGhnNc#R3X2dEgdqohQqex7n7AccORdnqh) |

继续看 [魔幻手机二创](https://my.feishu.cn/wiki/Dqmswo9jDinBLqkFdUtcOaGhnNc#T9pEd3wyfoIivixEKMkcHocAntb) · [树脂手作](https://my.feishu.cn/wiki/Dqmswo9jDinBLqkFdUtcOaGhnNc#DTVGdKpz1on3tjx0gRYc9stlnVg) · [全部案例](https://my.feishu.cn/wiki/Dqmswo9jDinBLqkFdUtcOaGhnNc#KklmdoOeqobZGSxC153cjPs1nAe)

## 跟着样片做一镜

《遮天三体》第一季第 14 集里，叶凡赶到和出拳写在相邻两段。制作时把这两个动作合成了 **11 秒** 的连续镜头。

| 从剧本安排动作 | 从参考图拖出视频节点 |
| :--- | :--- |
| [![叶凡出拳的成片画面](./images/agent-drama/strike.jpg)](https://my.feishu.cn/wiki/JciYwt2imiOmiLkbEQGcpDDYnDe) | [![从图片右侧加号拖到画布空白处](./images/agent-drama/drag.jpg)](https://my.feishu.cn/wiki/RU3RwnESFitdJrkANaPcsbGgnue) |
| 在「剧本创作 Agent」导入已有剧本。保留一个集标题，核对预览集数，再从「本剧资产库」确认白金长袍、肩甲和道具。打开分镜明细，前 5 秒安排叶凡赶到，后 6 秒接上出拳。 | 在「无限画布」上传参考图，按住图片右侧的「＋」拖到空白处，松开选择「视频」。检查新节点是否带上参考图，再输入动作、选择模型和时长，确认费用后试拍。 |
| [打开剧本工作台](https://agentdrama.top/series-production) · [看短剧项目实操](https://my.feishu.cn/wiki/JciYwt2imiOmiLkbEQGcpDDYnDe) | [打开无限画布](https://agentdrama.top/smart-canvas) · [看 4 分 10 秒画布教程](https://my.feishu.cn/wiki/RU3RwnESFitdJrkANaPcsbGgnue) |

## 让 ComfyUI 跑在云端显卡上

想在画布里用自己的 ComfyUI 服务，可以跟着 [仙宫云部署视频](https://my.feishu.cn/wiki/RU3RwnESFitdJrkANaPcsbGgnue) 连接一台云端实例。

1. 打开 [仙宫云 AgentDrama 镜像](https://www.xiangongyun.com/image/detail/18380dcd-0062-4ac0-ab83-04835712f34c)，核对镜像作者、显卡和计费方式，确认后启动实例。
2. 等实例运行，打开 8188 服务，复制 HTTPS 根地址。到 [ComfyUI 连接设置](https://agentdrama.top/desktop-settings?section=comfy) 测试连接，成功后保存。
3. 回画布提交一条短片，下载结果。确认队列清空后回到 [实例列表](https://www.xiangongyun.com/console/instance) 关机，存储按云平台规则计费。

[画布与 ComfyUI 详细图文](https://my.feishu.cn/wiki/Dqmswo9jDinBLqkFdUtcOaGhnNc) · [无限画布前端源码](https://github.com/yy18570728781/AI-Comic-Director-Canvas) · [桌面端使用说明](https://github.com/yy18570728781/Agent-Drama)

## 本地部署

以下命令用于运行开源工作台前端。模型调用和任务调度需要可用的后端服务。

#### 首次部署

```bash
# 1. 克隆项目
git clone https://github.com/yy18570728781/AI-Comic-Director.git
cd AI-Comic-Director

# 2. 启动服务
# 首次启动时会自动拉取所需官方镜像
docker-compose up -d

# 3. 访问应用
# 浏览器打开 http://localhost:3005
```

**访问地址：** [http://localhost:3005](http://localhost:3005)

#### 常用命令

```bash
# 查看日志
docker-compose logs -f

# 停止服务
docker-compose down

# 重启服务
docker-compose restart
```

#### 更新到最新版本

```bash
# 拉取最新镜像并重建容器
docker-compose pull
docker-compose up -d --force-recreate
```

---

## 🎬 功能演示

### 1️⃣ 小说生成 → 剧本转换

AI 自动将小说转换为结构化剧本，智能提取角色、场景、对话

![小说生成 → 剧本转换](./images/1小说生成%20→%20剧本转换.jpg)

![小说生成 → 剧本转换2](./images/1小说生成%20→%20剧本转换2.jpg)

### 2️⃣ 剧本管理

剧本列表管理，支持新建 编辑 删除，一键转换为分镜脚本

![剧本管理](./images/2剧本管理.jpg)

### 3️⃣ 智能分镜设计

AI 自动拆分剧本为分镜脚本，生成镜头号、画面描述、提示词, 一键绑定角色

![智能分镜设计](./images/3智能分镜设计.jpg)

### 4️⃣ 角色场景生成

AI 生成一致性角色形象和场景背景，保存到资源库

![角色场景生成](./images/4角色场景生成.jpg)

### 5️⃣ 首页概览

一站式 AI 漫剧创作平台，从小说到视频的全流程工具

![首页](./images/首页.jpg)

### 6️⃣ 创作工作台

智能分镜设计，AI 自动拆分剧本为分镜脚本

![创作工作台](./images/seedance2创作工作台.jpg)

### 7️⃣ 图生图功能

AI 图像生成，支持文生图、图生图、图像融合

![图生图](./images/图生图.jpg)

### 8️⃣ 图生视频功能

批量生成视频，自动合成完整短剧

![图生视频](./images/图生视频.jpg)

---

## ✨ 核心功能

### 📝 AI 内容创作

- ✅ **小说生成** - 根据主题/大纲生成完整小说
- ✅ **剧本转换** - 小说自动转换为结构化剧本
- ✅ **分镜脚本** - AI 自动生成详细分镜（镜头号、画面描述、提示词）
- ✅ **提示词优化** - 智能优化图像和视频生成提示词

### 🎨 AI 视觉生成

- ✅ **角色生成** - AI 生成一致性角色形象
- ✅ **场景生成** - AI 生成场景背景
- ✅ **图像生成** - 支持文生图、图生图、图像融合
- ✅ **视频生成** - 支持图生视频、文生视频

### 🎞️ 智能制作工具

- ✅ **角色库管理** - 保存角色 ID，确保人物一致性
- ✅ **资源库管理** - 永久保存生成的图像和视频
- ✅ **批量生成** - 一键批量生成所有分镜
- ✅ **实时预览** - 实时查看生成进度和结果

### 🤖 支持的 AI 模型

- **文本生成** - DeepSeek、OpenAI GPT、豆包
- **图像生成** - Stable Diffusion、DALL-E、Midjourney
- **视频生成** - Sora、Vidu、Runway、Luma

---

## 🎯 适用场景

### 📱 短视频创作者

- 快速生成短剧内容，日更不是梦
- 降低制作成本，提高产出效率
- 适合抖音、快手、视频号等平台

### 📚 网文作者

- 将小说改编为漫剧，扩大影响力
- 多渠道变现，增加收入来源
- 吸引更多读者关注

### 🎬 MCN 机构

- 批量生产短剧内容
- 降低人力成本
- 提高内容产出效率

### 🏢 企业营销

- 快速制作产品宣传短剧
- 降低营销成本
- 提高传播效果

---

## 💰 使用成本

### 免费试用

- ✅ 完整功能体验
- ✅ 无需科学上网

## 🔧 常用命令

```bash
# 查看运行状态
docker-compose ps

# 查看日志
docker-compose logs -f

# 停止服务
docker-compose down

# 重启服务
docker-compose restart
```

### 端口配置

默认端口是 `3005`，如果需要修改，编辑 `docker-compose.yml`：

```yaml
ports:
  - "8080:80"  # 改为 8080 端口
```

### 故障排查

#### 问题 1：端口被占用

```bash
# Windows 查看端口占用
netstat -ano | findstr :3005

# Linux/Mac 查看端口占用
lsof -i :3005

# 修改为其他端口（编辑 docker-compose.yml）
```

#### 问题 2：无法访问

```bash
# 检查容器是否运行
docker-compose ps

# 查看容器日志
docker-compose logs

# 重启容器
docker-compose restart
```

#### 问题 3：API 请求失败

前端会自动连接到后端服务，请确保：

- ✅ 网络连接正常
- ✅ 没有代理或防火墙拦截

---

## 📖 使用教程

### 第一步：创建项目

1. 点击"新建项目"
2. 输入项目名称和描述
3. 选择项目类型（小说、剧本、分镜）

### 第二步：生成内容

1. 输入小说主题或大纲
2. AI 自动生成完整小说
3. 一键转换为剧本和分镜

### 第三步：生成素材

1. AI 自动提取角色和场景
2. 批量生成角色形象和场景背景
3. 保存到资源库

### 第四步：生成视频

1. 为每个分镜添加参考图
2. 批量生成视频
3. 下载或在线预览

---

## 🤝 商业合作

### 个人使用（免费）

- ✅ 学习、研究、个人创作
- ✅ 非商业用途
- ✅ 遵守 AGPL-3.0 协议

### 商业授权（闭源商用）

- 💼 **闭源商用授权** - 如需闭源商用、去除 AGPL 开源义务，请联系作者
- 💼 **企业定制** - 定制开发、私有化部署
- 💼 **技术支持** - 7x24 小时技术支持

### 联系方式

- 📧 **邮箱** - yy18570728781@163.com
- 💬 **微信** - yy18570728781
- 🌐 **在线体验** - [https://agentdrama.top](https://agentdrama.top)

#### **补充说明：**

考虑到很多用户可能不会代码都是使用者居多 本项目当前公开代码主要开源前端代码，docker一键本地部署前端即用，开发者可基于现有前端自行接入适合自己的后端能力。后端后续考虑开源中 等搭建好了自己聚合api平台后会考虑开放 因为作者目前没有团队是一个人开发 所以开发缓慢 同时也会考虑后续自己的温饱问题（本人现在是失业状态，希望能够理解支持）

#### 交流群

欢迎扫码加入交流群：

![交流群](./images/交流群.png)

---

### 模型支持

- 🤖 **模型全** - 支持 20+ 主流 AI 模型
- 🔄 **自动切换** - 模型故障自动切换备用
- 📊 **实时监控** - 实时查看生成进度和状态

---

## 🔗 相关链接

- [在线体验](https://agentdrama.top/) - 无需安装，立即使用
- [项目主页](https://github.com/yy18570728781/AI-Comic-Director)
- 📦 [Docker Hub](https://hub.docker.com/r/paopaoyuy/ai-comic-web)
- 📖 [使用文档](https://my.feishu.cn/wiki/BNyCwAkHbizOwRkLg5jcFDBnnMb)
- 💬 [问题反馈](https://github.com/yy18570728781/AI-Comic-Director/issues)

---


## 📄 开源协议

本文档旨在明确本项目的开源范围、共建规则、授权约束及合作方式，兼顾社区共建的开放性与核心权益的保护性。

### 一、开源范围说明

当前仓库主要开放的是前端代码与部署文档，包含界面、交互、组件、前端逻辑、多语言适配、样式优化等内容。

后端部分更多承担的是 **第三方大模型服务对接、任务调度与业务编排** 这类能力，开发者可以根据自己的业务场景、模型平台和部署方式，自行实现或接入自己的后端服务。

**补充说明：**
考虑到很多用户可能不会代码都是使用者居多 本项目当前公开代码主要开源前端代码，docker一键本地部署前端即用，开发者可基于现有前端自行接入适合自己的后端能力。后端后续考虑开源中 等搭建好了自己聚合api平台后会考虑开放 因为作者目前没有团队是一个人开发 所以开发缓慢 同时也会考虑后续自己的温饱问题（本人现在是失业状态，希望能够理解支持）

### 二、开源协议与授权约束

本项目前端代码基于 **AGPL-3.0** 协议开源，所有使用者、开发者需遵守以下规则：

1. 非商用用途：
   允许个人学习、修改、部署和使用，但需保留原作者版权声明与协议说明。
2. 网络服务场景：
   如果你基于本项目前端代码进行修改，并通过网站、SaaS、在线工具等方式对外提供服务，必须按照 AGPL-3.0 要求公开对应的修改后源码。
3. 闭源商用：
   如需闭源商用、去除 AGPL 开源义务，请联系作者获取商业授权。
4. 侵权追责：
   对于未经授权闭源商用、恶意去署名分发等行为，原作者保留投诉、要求下架及依法追责的权利。

### 三、社区共建规则

欢迎围绕前端部分参与共建：

- 共建范围：界面交互优化、BUG 修复、多语言补充、兼容性适配、前端新功能开发、样式美化等。
- 参与方式：Fork 仓库后基于 `develop` 分支开发，完成后提交 PR。
- 提交要求：提交前请确保代码规范、逻辑清晰、关键逻辑保留中文注释，并符合项目整体风格。
- 重大功能优化：建议先通过 Issues 与原作者沟通确认方向，避免重复开发。

### 四、权限与贡献说明

- 普通开发者：可提交 PR，经原作者审核通过后合并。
- 核心共建者：长期贡献且代码质量稳定的开发者，可申请前端 Collaborator 权限。
- 贡献认可：所有被合并的有效 PR，都会纳入项目贡献记录。

### 五、合作与沟通方式

- 商业授权 / 私有化部署 / 深度合作：请联系原作者单独沟通。
- 前端共建相关问题：欢迎通过 GitHub Issues 或仓库讨论区交流。
- 禁止基于本项目公开代码恶意复刻竞品；若有联合开发、功能互补等合作意愿，请先联系协商。

### 六、免责声明

- 当前开源前端代码仅提供基础界面与接口对接能力，无后端支持时无法实现完整核心功能。
- 使用、修改、分发本项目代码带来的任何风险或损失，由使用者自行承担。
- 所有参与共建的开发者需确保提交内容无版权纠纷、无恶意代码，否则由提交者自行承担责任。
- 原作者保留对项目开源范围、协议条款、共建规则的最终解释权，并可根据项目发展进行调整。

---

## 📞 联系我们

### 技术支持

- 📧 **邮箱** - yy18570728781@163.com
- 💬 **微信** - wslyy3399

### 商务合作

- 📧 **邮箱** - yy18570728781@163.com
- 📞 **电话** - 18570728781

---

<div align="center">

**⭐ 如果这个项目对你有帮助，请给个 Star！⭐**

[🌐 在线体验](https://agentdrama.top/) | [📖 查看文档](https://my.feishu.cn/wiki/BNyCwAkHbizOwRkLg5jcFDBnnMb) | [💬 问题反馈](https://github.com/yy18570728781/AI-Comic-Director/issues) | [📧 联系我们](mailto:yy18570728781@163.com)

</div>

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=yy18570728781/AI-Comic-Director&type=Date)](https://www.star-history.com/#yy18570728781/AI-Comic-Director&Date)

---

## 🔍 SEO 关键词

AI 漫剧 | AI 短剧生成 | 小说转视频 | 漫剧制作工具 | AI 视频生成 | 短剧创作 | 文生视频 | 图生视频 | AI 导演 | 自动分镜 | 角色一致性 | 场景生成 | 批量生成 | 短视频制作 | 抖音短剧 | 快手短剧 | 视频号短剧 | MCN 工具 | 网文改编 | AI 创作工具

---

<div align="center">
<sub>Built with ❤️ by AI Comic Studio Team</sub>
</div>
