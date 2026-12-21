> [!IMPORTANT]
> 本账号已停止更新。LingDaWork 灵搭及全部 DSH 插件已迁至 **[@lingdawork](https://github.com/lingdawork)**，主仓：[lingdawork/LingDaWork](https://github.com/lingdawork/LingDaWork)。
> This account is no longer maintained. Everything moved to **[@lingdawork](https://github.com/lingdawork)**.

# 灵搭 · lingda-ai

做 AI 基础设施里「看不见但要命」的那一层：**花了多少钱、预算还剩多少、改坏了能不能退回去、出了问题能不能复盘**。

---

## 三条产品线

### 一、DSH 桌面与插件（开源）

给 DeepSeek Harness 加一层可观测、可限额、可回滚的桌面增强。全部 Apache-2.0 / MIT，装完就能看到五张面板。

| 项目 | 它解决什么 |
|---|---|
| [dsh-desktop](https://github.com/lingda-ai/dsh-desktop) | 跨平台桌面宿主，含真机安装实录与五张实拍面板 |
| [账本 ledger](https://github.com/lingda-ai/dsh-plugin-ledger) | 一次会话花了多少、缓存省了多少、最贵的一步是谁 |
| [航油 quota](https://github.com/lingda-ai/dsh-plugin-quota) | 按日/周/月设预算，到线通知或降级模型 |
| [黑匣子 replay](https://github.com/lingda-ai/dsh-plugin-replay) | 会话时间轴与热点归因，只记结构不记内容 |
| [机库 vault](https://github.com/lingda-ai/dsh-plugin-vault) | 改配置前拍快照，改坏了用一条命令退回 |
| [空港 skyport](https://github.com/lingda-ai/dsh-plugin-skyport) | 一屏看清今天花了多少、预算剩多少 |
| [塔台 tower](https://github.com/lingda-ai/dsh-plugin-tower) | 任务、依赖与在办事项可视化 |
| [链路 hublink](https://github.com/lingda-ai/dsh-plugin-hublink) | 跨实例的运行事件汇聚 |
| [空港套件 kit](https://github.com/lingda-ai/dsh-plugin-skyport-kit) | 一条命令装齐五个面板（元包） |

一条命令装齐：

```bash
dsh plugin --profile web add @lingda-ai/dsh-plugin-skyport-kit
```

兼容 DSH `>=0.2.2-rc.5 <0.3.0`。装完完全退出宿主再打开，五个面板在右栏 tab 条的「+」里。

社区索引：[awesome-dsh-plugin](https://github.com/lingda-ai/awesome-dsh-plugin) —— 收录第三方插件，欢迎提交。

### 二、灵搭 AI 平台（私有化交付，专有授权）

以 `run` 为商业与审计单元的私有化 AI 应用平台：控制面管应用、运行、工具、知识与许可，执行面可换（DSH / Octop ACP，Native 协议留给自研 harness）。多租户隔离（PostgreSQL + RLS）、Durable Run、知识库混合检索、受控浏览器、应用发布为公开网页与 API。

Java 基座 `lingda-libs`（`lingda-parent` / `lingda-core` / `lingda-platform`）与平台主仓托管在 Gitee：[LingDaAi](https://gitee.com/linzhengtong/LingDaAi)。

> 平台层为专有软件、按私有化部署授权条款发布，**不是开源**。DSH 系才是开源部分。

### 三、实验与工具

[dsh-rosa](https://github.com/lingda-ai/dsh-rosa) 等探索性项目，不承诺兼容期。

---

## 从哪里开始

1. **只想看懂一次对话花了多少钱** → 装账本 + 航油，两条命令，五分钟
2. **想先看装完长什么样** → [安装实录](https://github.com/lingda-ai/dsh-desktop/blob/main/docs/verified-install.md)（五张真实面板截图与四个踩过的坑）
3. **要评估私有化平台** → 走公众号留言，说明行业、规模与现有模型接入方式

## 联系

- 微信公众号：**林正深研**（ID `linzhengview`），关注后回复「群」进用户群
- 讨论区：[Discussions](https://github.com/lingda-ai/dsh-desktop/discussions)，答案能被搜到

## 许可

插件与平台组件 Apache-2.0，桌面宿主 MIT，索引类项目 CC0-1.0；平台层为专有授权。商标、品牌与商业服务不随代码授权。
