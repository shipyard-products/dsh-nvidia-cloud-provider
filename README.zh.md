[English](./README.md) | [简体中文](./README.zh.md)

# NVIDIA NIM

![XWorkmate v1.2.7](https://img.shields.io/badge/XWorkmate-v1.2.7-1455aa) ![DSH 0.4.0-rc.1](https://img.shields.io/badge/DSH-0.4.0--rc.1-1455aa) ![MIT](https://img.shields.io/badge/License-MIT-087554) ![MITNC-1.0](https://img.shields.io/badge/Addendum-MITNC--1.0-875312) ![No-Anthropic](https://img.shields.io/badge/No--Anthropic-087554) ![Desktop / Cloud-Web](https://img.shields.io/badge/Desktop-Cloud--Web-485569)

在 DSH 中发现 NVIDIA NIM 模型并使用流式响应。

## 插件展示截图

![NVIDIA NIM 提供方与模拟用量](./docs/screenshots/overview.png)

## 插件特性

- 刷新模型目录，选择受支持的模型。
- 重试前查看用量和密钥冷却状态。
- 在主机上设置 NVIDIA_API_KEY 或使用凭证服务。请求会发送到所选提供方。

## 安装与启用

```sh
dsh plugin add @ai-workspace-lab/dsh-nvidia-cloud-provider
```

上架后在插件市场（`dshmarket`）搜索 `@ai-workspace-lab/dsh-nvidia-cloud-provider`，安装到当前配置并启用。手动注册时仅应用一次以下 `cordis.patch.yml`。

```yaml
- insert:
    - id: llm-nvidia-nim
      name: "@ai-workspace-lab/dsh-nvidia-cloud-provider"
      config:
        apiKeyEnv: NVIDIA_API_KEY
```

参见[使用说明](./GUIDE.zh.md)

## 兼容性矩阵

| 组件 | 目标环境 |
| --- | --- |
| DSH | 0.4.0-rc.1 |
| XWorkmate | v1.2.7 |
| Node.js | >=22 |
| Desktop | 本地主机 |
| Cloud-Web | 依赖配套主机服务，待实机验证。 |

## 协议与合规声明

[MIT](./LICENSE) + [MITNC-1.0](./LICENSE-MITNC-1.0). 附加条款仅适用于 Shipyard 原创部分及修改，限制特定主体使用。组合条款属于源码可用许可，保留上游原许可。

**No-Anthropic**。本包不依赖 Anthropic SDK 或模型，无需 Claude Code。

## 关于 XWorkmate


Powered by [XWork Technologies 官网](https://xworktech.com/)

上游项目: [GooDAnDReaDY/dsh-ollama-cloud-provider](https://github.com/GooDAnDReaDY/dsh-ollama-cloud-provider).

[XWorkmate](https://xworktech.com/products/xworkmate/) 是 DeepSeek Harness 发行版。本插件面向 XWorkmate v1.2.7 和 DSH 0.4.0-rc.1。

Desktop + Cloud-Web · MIT + MITNC-1.0 · No-Anthropic
