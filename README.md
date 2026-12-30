[English](./README.md) | [简体中文](./README.zh.md)

# NVIDIA NIM

![XWorkmate v1.2.7](https://img.shields.io/badge/XWorkmate-v1.2.7-1455aa) ![DSH 0.4.0-rc.1](https://img.shields.io/badge/DSH-0.4.0--rc.1-1455aa) ![MIT](https://img.shields.io/badge/License-MIT-087554) ![MITNC-1.0](https://img.shields.io/badge/Addendum-MITNC--1.0-875312) ![No-Anthropic](https://img.shields.io/badge/No--Anthropic-087554) ![Desktop / Cloud-Web](https://img.shields.io/badge/Desktop-Cloud--Web-485569)

Discover NVIDIA NIM models and stream responses through DSH.

## Showcase

![NVIDIA NIM provider card with demo usage](./docs/screenshots/overview.png)

## Features

- Refresh the model catalog and select a supported model.
- Review usage and key cooldowns before retrying a request.
- Set NVIDIA_API_KEY on the host or use its credential service. Requests go to the selected provider.

## Installation

```sh
dsh plugin add @ai-workspace-lab/dsh-nvidia-cloud-provider
```

Once listed, search DSH Market (`dshmarket`) for `@ai-workspace-lab/dsh-nvidia-cloud-provider`, install it in the active profile and enable it. For manual setup, apply this `cordis.patch.yml` once.

```yaml
- insert:
    - id: llm-nvidia-nim
      name: "@ai-workspace-lab/dsh-nvidia-cloud-provider"
      config:
        apiKeyEnv: NVIDIA_API_KEY
```

See the [usage guide](./GUIDE.md)

## Compatibility

| Component | Target |
| --- | --- |
| DSH | 0.4.0-rc.1 |
| XWorkmate | v1.2.7 |
| Node.js | >=22 |
| Desktop | Local host |
| Cloud-Web | Requires the corresponding host services. Live verification pending. |

## License & Compliance

[MIT](./LICENSE) + [MITNC-1.0](./LICENSE-MITNC-1.0). The addendum restricts certain parties and applies only to Shipyard original work and modifications. Those terms are source-available. Upstream licenses remain intact.

**No-Anthropic**. The package has no Anthropic SDK or model dependency and does not require Claude Code.

## About XWorkmate


Powered by [XWork Technologies 官网](https://xworktech.com/)

Upstream project: [GooDAnDReaDY/dsh-ollama-cloud-provider](https://github.com/GooDAnDReaDY/dsh-ollama-cloud-provider).

[XWorkmate](https://xworktech.com/products/xworkmate/) is a DeepSeek Harness distribution. This plugin targets XWorkmate v1.2.7 and DSH 0.4.0-rc.1.

Desktop + Cloud-Web · MIT + MITNC-1.0 · No-Anthropic
