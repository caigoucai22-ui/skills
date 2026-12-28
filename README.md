# Skills

AI Agent 技能包合集。每个技能是一个文件夹，核心是 `SKILL.md` 说明书，装上后 Agent 按里面的规矩干活。

## 技能列表

| 技能 | 说明 | 版本 |
|---|---|---|
| [outfit-swap-video](skills/outfit-swap-video/SKILL.md) | AI穿搭换装与带货视频制作：人物不变、版型不走样、动作去AI感、批量质检 | 0.2.0 |

## 安装

```bash
npx skills add caigoucai22-ui/skills --skill outfit-swap-video
```

## outfit-swap-video 解决什么

把参考服装换到固定人物图上、生成自然动作的穿搭展示视频时，AI 最容易翻车的地方：版型变了、多出包和头饰、脸糊了、腿露多了、动作像机器人、面料发灰。这个技能把实战踩坑总结成的硬规矩写死：构图锁死、人物锁死、版型锁死、配饰逐件点名、质感一遍到位、动作靠节奏去AI感、交付前逐张质检。

适合：抖音/小红书穿搭带货、批量换装出图、动作迁移视频、AI生成内容合规发布。

## 更新记录

见 [CHANGELOG.md](CHANGELOG.md)。
