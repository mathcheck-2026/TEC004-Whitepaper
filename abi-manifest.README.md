---
schema_version: doc-meta/v1
type: doc
id: abi-manifest-readme
status: confirmed
owner: "发布方"
date: 2026-11-28
version: "2.0"
tags: [ABI, 只读子集, 接口清单, CC BY 4.0]
links:
  - {path: ./abi-manifest.json, purpose: "机器可读 ABI 清单"}
  - {path: ./SHA256SUMS, purpose: "发布集校验和"}
token_est: 2k
tldr: "ABI 清单说明：只读子集 90 function／49 event／74 error，selector/topic0 口径与复算方式，M4 只读白名单单列。"
intent: "需要核 ABI 清单来源、口径、只读边界或复算方式时读。"
triggers: [ABI, 只读子集, selector, topic0, 复算, M4]
desensitized: true
contains_secrets: false
pii_scope: partial
---

# 白皮书 ABI 清单说明

本文件说明 `abi-manifest.json` 的来源、口径与复算方式。**对外发布集 5 件：白皮书 PDF、多语种摘要 PDF、`abi-manifest.json`、本说明与 `SHA256SUMS`（docx 与摘要 md 不随发）；不含 SDK、源码、可运行服务或链上地址。**

## 一、ABI 来源

| 键 | 文件 | 字节 | sha256 | 源条目数（过滤前） | 归属 |
|---|---|---|---|---|---|
| M1 | `M1SprintCore.abi.json` | 34513 | `11ab6ec556d4bb495ec82536f3571c589e7d7c1526c3bf28b6c850bd66dc1167` | 95 | 对外 ABI 子集（内部构建） |
| M2d | `M2dHABRegistryV2.abi.json` | 23627 | `463c4f3f9b40ca40d9f70766eb80c30b273614768bcec2f41d248a68fd463195` | 72 | 对外 ABI 子集 |
| M9 | `M9OracleGuardV2.abi.json` | 30409 | `abd72f3298c9b4a43cb313444f261b162849049f458230f6b81df1d6bc9b6c7d` | 87 | 防御公开（已公开）·只读子集 |
| M4 | `M4SedimentationRegistry.readonly.abi.json` | 2133 | `0a35ecaffb3934f697dde44a494150f9ffefa71813936b7ffa26f956eff42673` | 5 | readonly 白名单（3 function＋2 event），**不并入对外 ABI 子集** |

- 口径分层：**业务合约只读函数子集**＝M1/M2d/M9 的 view/pure 函数，共 **87** 个（33＋22＋32；与 M9 源条目数 87 同数不同义）；**M4 只读白名单**＝3 function＋2 event，独立列入 `abi-manifest.json` 的 M4 分区，但不并入上述三份业务合约的 ABI 子集。`abi-manifest.json` 合计 **90 function＋49 event＋74 error＝213** 条，其中 function 全部为 view/pure。

## 二、生成与复算方式

口径（固定）：
- selector = `keccak256(规范签名串)` 前 4 字节小写 hex，manifest 中以 `0x`+8 hex 存储（另存 `selectorNoPrefix`）
- topic0 = `keccak256(规范事件签名串)` 全 32 字节小写 hex（`0x`+64 hex）
- 签名串用 ABI 规范类型：`uint256` 不写 `uint`；tuple 递归展开为 `(t1,t2)` 并保留数组后缀；不用 `internalType` 别名
- **只读子集（自本版起）**：function 仅保留 `stateMutability ∈ {view, pure}`，剔除 `constructor` 与 `receive`；event 与 error 全量保留

核心逻辑（node，加载 ethers 6.x）：

```js
const ethers = require('ethers');
function canonType(p){ const t=p.type||'';
  if(t.startsWith('tuple')) return '('+(p.components||[]).map(canonType).join(',')+')'+t.slice(5);
  return t; }
function sig(name,inputs){ return name+'('+(inputs||[]).map(canonType).join(',')+')'; }
// 逐 ABI 条目： selector = ethers.id(sig(e.name,e.inputs)).slice(0,10)
//            topic0   = ethers.id(sig(e.name,e.inputs))
```

自检：每条 function/event/error 的自建签名串与 `ethers.FunctionFragment.from(e).format('sighash')` / `EventFragment` / `ErrorFragment` 输出逐条比对，结果 `signatureCrosscheckMismatches = []`（0 处不一致）。

复算：对四个源 ABI 重跑上述逻辑并施加上述只读过滤，比对 `abi-manifest.json` 的 `provenance[].sha256`、顶层 `counts`（过滤后口径）、`abis.*.*.selector/topic0` 及文件 sha256。

> **发布集口径**：发布集不含四个源 ABI 文件，外部只能复算 `abi-manifest.json` 的内部一致性（counts／selector／topic0），**不能复算 `provenance[].sha256`**；`provenance` 仅用于内部溯源复算，源 ABI 文件保留在内部归档。

## 三、ABI 与部署状态的关系声明

- 本 manifest 仅描述**源码侧 ABI 事实**：来自内部构建的源 ABI 产物，以及 M4 readonly 白名单。
- ABI 中存在某个函数/事件，**不等于**该函数/事件已在某条链、某个地址实际部署或启用；**ABI 公开不等于实现公开，也不等于合约已部署或启用**。部署状态须以链上代码或部署记录为独立证据源。
- M4 白名单只代表“允许暴露的只读调用面”，不代表 M4 全量 ABI，也不并入对外 ABI 子集。
- 本说明随 manifest 版本同步。

## 四、许可与法律边界

- `abi-manifest.json`（134,834 B／sha256 `07e7c3a19f34917eb2d09702810f7fe4515e10da357298d46a33559185cb9531`）为**接口事实清单**，不单独断言其在所有法域均构成作品；本说明为其配套文档。该 sha 对应含 `annotations`／`exportedContracts`／`lastModifiedUTC` 的版本。
- 相关材料以 **CC BY 4.0** 提供（就其中依法构成作品的部分；署名、变更标识等义务随之适用）。
- CC BY 4.0 **仅涉著作权及相关权利**，不构成专利许可、专利权放弃、实施授权，也不构成对实施可行性的认可。
- 本说明**不提供实施所需的专用材料**（含可运行代码、部署脚本、参数配置、密钥或 RPC 接入），亦不构成对任何实施的教唆、帮助或诱导；任何实施均须自行评估并取得必要授权。
- 本清单不含源码、字节码、脚本、参数、RPC 端点或实际部署地址；ABI 公开不等于实现公开，也不等于合约已部署或启用。
- 本清单为只读子集，条目与 `counts` 以过滤后口径为准；`provenance` 记录源 ABI 全量（sha256／bytes／entries），仅用于复算溯源，不随清单条目同步。

## 五、治理/运维只读接口（共享基座，标注）

以下只读接口为共享治理/运维基座（逐函数分布见 manifest `annotations.sharedGovernanceReadonly.byFunction` 与本表），**不属 M9 多源预言机校验业务面**；保留于只读子集仅为接口完整性，不代表业务写入路径：

| 函数 | M1 | M2d | M9 | 性质 |
|---|:-:|:-:|:-:|---|
| `deposits(address)` | ✓ | — | ✓ | 存款/质押余额 |
| `totalLocked()` | ✓ | ✓ | ✓ | 锁仓总量 |
| `tvlCap()` | ✓ | ✓ | ✓ | TVL 上限 |
| `paused()` | ✓ | ✓ | ✓ | 暂停标志（OZ 标准） |

> 口径依据：发布方 2026-11-27 决策「M9 选项①标注」。**不清除函数、不改 counts（仍 90 function）**，仅在 manifest `annotations`（手工附加字段）与本说明中划定边界。

## 六、脱敏版说明（镜像/公开面）

本说明为**脱敏版**：不含内部盘符、任务编号、专利名称／申请号／公布号、内部仓路径与工作树；仅承载 ABI 只读子集的接口事实与口径。镜像/发布时以本脱敏版为准，内部工作副本不随发。
