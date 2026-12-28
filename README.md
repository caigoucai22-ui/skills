# Skills

AI Agent 技能包合集。每个技能是一个文件夹，核心是 `SKILL.md` 说明书，装上后 Agent 按里面的规矩干活。全部来自实战踩坑，不是纸上谈兵。

## 技能列表

| 技能 | 说明 | 版本 |
|---|---|---|
| [code-video-explainer](skills/code-video-explainer/SKILL.md) | 代码做讲解动画视频：分镜、逐帧渲染、字幕节奏、响度、发布包，零幻觉画面 | 0.1.0 |
| [comfyui-workflow-doctor](skills/comfyui-workflow-doctor/SKILL.md) | ComfyUI工作流排错改装：缺节点、双份存储、积分尾巴、上架AI应用（RunningHub适用） | 0.1.0 |
| [short-video-decomposer](skills/short-video-decomposer/SKILL.md) | 爆款短视频拆解蒸馏：账号卡、六要素拆解、可执行模板（抖音/小红书） | 0.1.0 |
| [xiaohongshu-mini-tool](skills/xiaohongshu-mini-tool/SKILL.md) | 小红书小工具开发上架：容器规范、过审避坑、定价赞赏、挂笔记引流 | 0.1.0 |
| [ai-content-compliance](skills/ai-content-compliance/SKILL.md) | AI生成内容合规发布：标注、同质化限流避坑、带货规矩（抖音/小红书/快手/B站） | 0.1.0 |
| [outfit-swap-video](skills/outfit-swap-video/SKILL.md) | AI穿搭换装与带货视频制作：人物不变、版型不走样、动作去AI感、批量质检 | 0.2.0 |

## 安装

```bash
npx skills add caigoucai22-ui/skills --skill code-video-explainer
npx skills add caigoucai22-ui/skills --skill comfyui-workflow-doctor
npx skills add caigoucai22-ui/skills --skill short-video-decomposer
npx skills add caigoucai22-ui/skills --skill xiaohongshu-mini-tool
npx skills add caigoucai22-ui/skills --skill ai-content-compliance
npx skills add caigoucai22-ui/skills --skill outfit-swap-video
```

## 各技能解决什么

**code-video-explainer**：把一个主题做成能直接发布的讲解动画片。不用拍摄、不用AI生成画面，纯代码逐帧渲染，数字结构零幻觉。含分镜脚本法、字幕节奏公式、60秒快检流程、响度标准、封面标题发布包。

**comfyui-workflow-doctor**：工作流报错、开关不生效、导入标红、积分被扣——云端平台跑ComfyUI最常见的坑一次讲清：开关双份存储、预览与正式输出、缺节点替代路线、积分保护尾巴、上架AI应用的规矩。

**short-video-decomposer**：把"这条为什么火"拆成能照着做的模板。先拆账号（定位/封面/中位数数据/变现），再拆单条六要素（钩子/镜头/动作节奏/构图/文案/转化点，精确到秒），最后归纳成带验证数据的可执行模板。

**xiaohongshu-mini-tool**：小红书官方小工具货架的实战手册。容器硬规范（内联脚本、clipboard、localStorage全是雷）、zip结构、过审与入口、免费+赞赏起步、挂笔记引流、矩阵打法。纯前端零服务器成本。

**ai-content-compliance**：AI内容发得出去、不被限流。主动标注不绕检测；平台限的不是AI是同质化，轮换结构防限流；带货AI图与实物一致；被限后对症处理。

**outfit-swap-video**：把参考服装换到固定人物图上、生成自然动作的穿搭展示视频时，AI最容易翻车的地方：版型变了、多出包和头饰、脸糊了、腿露多了、动作像机器人、面料发灰。这个技能把实战踩坑总结成的硬规矩写死：构图锁死、人物锁死、版型锁死、配饰逐件点名、质感一遍到位、动作靠节奏去AI感、交付前逐张质检。

## 更新记录

见 [CHANGELOG.md](CHANGELOG.md)。
