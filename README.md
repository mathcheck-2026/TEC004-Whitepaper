# 链上责任追溯系统：全球AI监管合规技术白皮书 V2.0

**On-Chain Responsibility Traceability System: A Technical Whitepaper on Global AI Regulatory Compliance V2.0**

> **概述 / Overview**
>
> AI cannot be injured by its own commitments, and so cannot truly bear responsibility. Decision authority must be restored to whoever bears final responsibility.
>
> AI 因其无法被其承诺所伤，故无法承担责任，因此决策权应归还责任主体

| 项 | 内容 |
|:--|:--|
| 作者 | Z.H QIAN（ORCID: 0009-0004-9465-3623） |
| 规范记录 | Zenodo DOI: [10.5281/zenodo.24501862](https://doi.org/10.5281/zenodo.24501862)（**已生效；规范版本以 Zenodo 记录为准**） |
| 许可 | CC BY 4.0（仅涉著作权；不涉及专利申请权、专利权或实施专利技术的许可；不构成专利许可或实施授权） |
| 版权 | © 2026 Z.H QIAN |

> **仓库状态**：私有镜像，**已与 Zenodo 规范记录同步**（DOI 已生效）。本仓所载五件与 Zenodo 记录一致；如两者有差异，以 Zenodo 记录为准。Changes indicated if adapted.

## 文件

| 文件 | 字节 | sha256 |
|:--|--:|:--|
| `TEC004_Whitepaper_V2.0.pdf` | 896,746 | `f9738ead111fb5e1015e488ad06e733dc20f219df52e595c7acf80dfb9eff8b3` |
| `TEC004_Whitepaper_Abstract_V2.0.pdf` | 449,192 | `0028cd1694a5c3a62c4a12192a5200a8f29a2e28acf1268fee59099f97739244` |
| `abi-manifest.json` | 134,834 | `07e7c3a19f34917eb2d09702810f7fe4515e10da357298d46a33559185cb9531` |
| `abi-manifest.README.md` | 6,939 | `5f3a2b10fd0694a97595667a57c29583e4db202e0d76964d20eebe11308297f4` |
| `SHA256SUMS` | 368 | `2e7ea7ed828b961301d64958292b598c22015cb506a48c8979950a16ed33855e`（文件自身） |

## 校验

```bash
sha256sum -c SHA256SUMS
```

预期：4/4 OK。

## 范围与边界

- 本仓只含上述五件；**不含**源码、字节码、测试件、部署记录、SDK、可运行服务或链上地址。
- `abi-manifest.json` 为**只读接口子集**（90 function／49 event／74 error，覆盖 M1／M2d／M9；M4 为独立只读白名单）。
- **ABI 公开不等于实现公开，也不等于合约已部署或启用**；部署状态须以链上代码或部署记录为独立证据。
- 本文档为技术参考，**不构成法律意见、合规认定、认证、投资建议或任何实施授权**；不构成专利许可或实施专利技术的许可。
- 所述核心方案已申请专利（**已公布、未授权**）。

## 许可范围

除非另有说明，本仓文件以 **CC BY 4.0** 提供：允许复制、分发、改编与再创作，须署名、注明许可并标示变更；该许可**仅涉著作权**，不涉及专利申请权、专利权或实施专利技术的许可，不构成专利许可或实施授权。Changes indicated if adapted.

---

*本 README 为白皮书 V2.0 的正式发布说明。规范版本以 Zenodo 记录为准：<https://doi.org/10.5281/zenodo.24501862> 。*
