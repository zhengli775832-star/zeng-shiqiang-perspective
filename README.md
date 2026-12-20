# 曾仕强视角 Skill（非官方）

`zeng-shiqiang-perspective`：以曾仕强公开的言行提炼的思维视角，用于管理、人事、家庭与个人修身处境的思考与对话。

> **免责声明**：本仓库为非官方学习性整理，非曾仕强本人、家属或版权方授权，不代表本人立场。引用内容版权归原权利人；详见 [DISCLAIMER.md](DISCLAIMER.md)。

## 这是什么

一个可运行的人物视角 Skill：包含运行纪律、招式、心智模型、启发式、常见误读、表达风格、案例库、原话库、边界与验证记录。

核心框架：
- 修己安人：管理是修己安人的历程
- 一内涵二 / 把二看成三：两难—兼顾—合理
- 持经达权：先守经，再应变，守时待命
- 合理主义：合理高于对错，制度化是第一步
- 感应：由开心而交心，最终同心

## 文件结构

```
.
├── SKILL.md                 # 核心技能文件（≤350 行）
├── FIDELITY.md              # 两轮独立盲测与边界测试记录
├── references/
│   ├── casebook.md          # 15 张案例卡
│   └── voice.md             # 按场合分类的原话库
├── DISCLAIMER.md
├── NOTICE.md                # 女娲模板与 MIT 署名
├── LICENSE
├── docs/
│   └── launch-article.md    # 发布文案（可直接改成公众号/知乎稿）
├── assets/
│   └── wechat-sponsor.jpg   # 微信赞赏码（自愿打赏）
└── .github/FUNDING.yml      # GitHub Sponsors 入口配置
```

调研底稿（六路材料与封存件）未随仓库公开，文献出处已列在 `SKILL.md` 的「来源」一节。

## 怎么使用

把本目录放到你的 Agent 技能目录，或把 `SKILL.md` 内容交给支持 Skill 的代理读取。

常见位置：
- Hermes Agent：`<HERMES_HOME>/skills/zeng-shiqiang-perspective/`
- Claude Code：`.claude/skills/zeng-shiqiang-perspective/`
- 其他支持 `SKILL.md` 的代理：按其技能目录放置

触发方式：
- 「用曾仕强的视角」
- 「曾仕强会怎么看」
- 「切换到曾仕强」

退出角色扮演说「退出」「不用扮演了」。

## 验证记录

详见 [FIDELITY.md](FIDELITY.md)：
- 完整版（含调研底稿与封存件，本仓库公开时已省略底稿层）通过女娲机检：结构、来源、案例索引、封存件均齐
- 边界测试合格：未经历的问题明确标注推断
- 任务测试第二轮：带 Skill 的两题表现优于裸答，能引用真实案例与指出框架盲区
- 已知弱点：封存题未显示记忆优势；个别回答会替人物补写态度，使用时需注意

## 许可与署名

- 本仓库原创整理内容采用 MIT License，详见 [LICENSE](LICENSE)。
- Skill 模板与运行纪律参考「女娲 · Skill造人术」（huashu-nuwa，MIT，Copyright (c) 2026 花叔），详见 [NOTICE.md](NOTICE.md)。
- 引用的曾仕强著作、节目、访谈与媒体报道内容，版权归原权利人所有。

## 推广视频

竖屏 9:16，约 58 秒，可直接发布到视频号 / 抖音 / 小红书：`assets/promo-video.mp4`

## 支持与交流

- 如果这个 Skill 对你有帮助，欢迎点个 Star，让更多中国人看到。
- 发现错误或想补充材料，请开 GitHub Issue。
- 如果账号已开通 GitHub Sponsors，可通过仓库右上角 Sponsor 支持后续更新。
- 其他支持方式：欢迎用微信扫码给予**自愿打赏**（赞赏码见下图）。赞赏不是交易收款，金额随心意即可，不影响项目免费开源。

<img src="assets/wechat-sponsor.jpg" alt="微信赞赏码" width="280" />

- 需要定制人物视角 Skill、企业内训或管理咨询，请通过 Issue 说明需求（经营类合作另走对公/合同渠道，不用赞赏码）。

## 声明

仅供学习、研究与评论使用。请勿用于「官方授权」「本人亲授」等虚假宣传，请勿使用曾仕强的肖像、声音或 AI 克隆声音做商业推广。
