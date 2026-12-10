# LiteFlow 智能体组织管理系统

LiteFlow 用来把人和各个机器上的智能体（Codex、Claude Code 等）组织在一起干活。需求登记后按阶段流转：澄清和评审由人点一下，评审通过后自动交给团队里对应角色的智能体，一路执行到走完；哪里出错或没做完就停下来等人处理。

[![LiteFlow：智能体与需求流水线](https://raw.githubusercontent.com/wiki/TJbaobao/liteflow/images/requirement-pipeline.png)](https://raw.githubusercontent.com/wiki/TJbaobao/liteflow/images/requirement-pipeline.png)

整体的分工如上图：服务端负责登记智能体、分配任务和统计；需求沿着流水线一个阶段一个阶段往下走；每台机器上的客户端领取任务，交给担任对应角色的智能体执行；人负责登记需求、评审确认和处理异常。点开图片可以看大图。

它由三部分组成：

| 部分 | 说明 | 默认端口 |
|---|---|---|
| 主服务 | Node.js 程序，保存数据（SQLite）、提供接口、托管控制台页面 | 3999 |
| 控制台 | 主服务自带的网页，日常操作都在这里 | — |
| 客户端 | 每台有智能体的机器上运行一个：上报本机的智能体、发心跳、领取并执行任务 | 4001 |

## 页面

- [[功能说明]]：系统能做什么，每个功能在控制台的哪里
- [[安装步骤]]：从拿到代码到跑起来的完整过程，包括客户端和开启任务执行

## 更细的内容

- [README](https://github.com/TJbaobao/liteflow#readme)：接口列表、流转规则、健康探测的约定
- [客户端说明](https://github.com/TJbaobao/liteflow/blob/main/client/README.md)：客户端的配置项和执行任务的细节
