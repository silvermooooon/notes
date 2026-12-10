# 企业内部 Personal Agent 云电脑架构调研与落地方案分析

> 整理日期：2026-12-10
> 说明：本文梳理当前（2026 年）主流 Personal Agent 云电脑与沙箱架构的公开技术细节，并结合企业内部落地约束（AWS / GCP 双云可选、Muse 式临时凭证出口替换、7×24 持久化与空闲挂起资源回收）形成架构推演与待收敛问题清单。本文记录调研结论与方案对比，不代表最终实现。

---

## 核心结论

- **Firecracker 只是整套“Agent 云电脑”工程的底层底座（约占 20%）**，并非唯一选择（例如 Meta Muse 实际使用 **Cloud Hypervisor + `systemd-nspawn`**）。
- 真正决定企业内部能否**安全、低成本、稳定落地**的，是虚拟化层之外的六块拼图：**虚拟化底座与机房适配、快照休眠与算力回收、零明文凭证隔离与带外审批、控制面/执行面解耦、防横向移动网络边界、以及浏览器接管与沙箱加固**。
- 在“**7×24 后台任务**”与“**空闲挂起回收算力**”并存的前提下，**所有定时/事件触发器必须外置到常驻控制面，严禁依赖沙箱内进程自驱动**。

---

## 一、主流 Personal Agent 云电脑实现全景

### 1.1 横向对比

| 产品 / 方案 | 底层隔离方案 | 云电脑形态与状态 | 核心工程与安全机制 |
| :--- | :--- | :--- | :--- |
| **Meta Muse** | **Cloud Hypervisor**（外层专用 VM，约 2 vCPU / 8 GiB RAM）+ **`systemd-nspawn`**（内层非特权容器，UID 映射至宿主机非特权段） | 每用户一台**持久化专用云 VM** | 1. **零凭证进沙箱**：宿主机侧 `hatch-authd` 托管真实 OAuth / 密码 / 支付信息，Agent 仅持有占位符（Surrogate Token），出口边界动态替换。<br>2. **带外守门人 `Sentinel`**：结合 eBPF/LSM 做污点追踪与出站策略审批，Agent 只能提议动作。<br>3. **`Spaces` 预览**：通过 `ingress-rev-proxy` + **Noise_XX** 加密长隧道将容器内 Unix Socket 暴露为独立子域 Web 应用。 |
| **xAI Grok Bot** | **Firecracker** 微虚拟机为主（代码向 `Grok Build` 结合 E2B 一次性沙箱模板） | **账户级持久化云电脑**，同一账户下的多个命名 Bot **共享**该云电脑 | 1. **多 Bot 共享底座**：共享文件系统、CLI 凭证与浏览器登录态/Cookie，避免重复登录。<br>2. **并行虚拟屏幕**：单机支持多个隔离的 1920×1200 虚拟帧缓冲（如 `Xvfb`），经 `virtio-vsock` 流式回传支持并行 Computer Use。<br>3. **策略闸门 + 检查点**：操作经策略评估与自动审查（放行 / 拒绝 / `needs user` 暂停并持久化检查点，审批后续跑）；支持 `workspace` 与严格 `read-only`（子进程断网）权限档位。 |
| **Perplexity Computer (SPACE)** | **Firecracker**（自研运行时 SPACE，Apache 2.0 开源） | 面向长周期（跨天/跨月）任务的可休眠、可分支微虚拟机 | 1. **三维隔离**：独立内核 + 独立文件系统 + 私有网络命名空间。<br>2. **滚动快照（Rolling Snapshots）**：支持任务中途暂停/恢复，以及直接从检查点分叉出多个并行 Sub-agent。<br>3. **网关代理令牌**：真实密钥不进沙箱，仅通过认证网关签发短时代理 Token。 |
| **Manus** | **E2B（基于 Firecracker）** | 从早期单任务阅后即焚，演进出持久化云电脑 | **CodeAct 范式**（在 Ubuntu 微虚拟机内直接写/跑脚本）；利用 Firecracker 内存+磁盘快照实现约 150ms 暂停与恢复；内置 Chromium + **noVNC** 支持实时围观与人工接管登录/验证码。 |
| **Claude Cowork / OpenAI Codex** | Anthropic：Firecracker / gVisor；OpenAI：托管 Linux 沙箱 + Vault 凭证库 | 云端托管沙箱 + 本地/企业内网混合执行器 | 1. Anthropic 客户端按授权将本地目录或连接器选择性代理进云端隔离环境。<br>2. OpenAI 提供适合企业的 **`codex exec-server`** 混合架构：执行环境留在企业内网（如 OpenShift / K8s），仅通过**出站 WebSocket** 连回模型控制面，不开放入站端口。 |
| **OpenClaw（原 Clawdbot）生态** | 控制面宿主常驻 + 工具执行下放至 **Firecracker / Kata Containers (`kata-fc`) / Docker** | 长期记忆与多通道网关外置，执行沙箱可销毁重建 | 典型的**控制面/执行面解耦**：只读基础镜像（`squashfs`）+ 独立持久化用户数据卷分离；宿主与微虚拟机优先通过 `vsock` 通信，外部入站通过安全隧道代理。 |

### 1.2 Meta Muse 实战安全教训

根据安全研究机构（如 NebuSec 等）针对 Meta Muse 沙箱边界的公开分析：由于内层 `systemd-nspawn` 容器与外层 Cloud Hypervisor VM 共享内核，且无头 Chromium 辅助进程沙箱存在弱化，攻击者曾构造恶意网页触发 Prompt Injection，结合浏览器组件漏洞尝试突破容器边界并探测数据外泄路径（后续已由 Meta 修复）。

这说明：**即便外层用了硬件级虚拟化，浏览器自身的渲染进程沙箱、容器与宿主机的内核边界、以及出站污点审计仍然同等关键，切忌为了省事直接给 Chromium 加 `--no-sandbox`。**

---

## 二、虚拟化底座选型：为什么不止 Firecracker

| 维度 | **Firecracker** | **Cloud Hypervisor** | **Kata Containers** | **gVisor (`runsc`)** |
| :--- | :--- | :--- | :--- | :--- |
| **隔离机制** | KVM 硬件虚拟化（独立 Guest 内核，Rust VMM） | KVM 硬件虚拟化（基于 `rust-vmm`，独立 Guest 内核） | 将 Firecracker / Cloud Hypervisor / QEMU 封装为标准 OCI/CRI 容器运行时 | 用户态应用内核（Go 编写），拦截并过滤系统调用 |
| **是否强依赖 KVM** | 是（需裸金属或嵌套虚拟化） | 是（需裸金属或嵌套虚拟化） | 是 | **否**（普通云主机 / 标准 K8s 节点即可运行） |
| **启动与恢复速度** | 冷启动 ~125ms；快照恢复 ~30–50ms | 冷启动 <100ms；支持完整内存/设备快照恢复 | 接近底层 VMM（略有 CRI 封装开销） | 容器级冷启动，支持本地内存快照（Checkpoint/Restore） |
| **设备与高级特性** | 极简设备模型（约 5 类设备），无 PCI、`virtio-fs`、热迁移与原生 GPU 直通；内置 `jailer` 强化宿主隔离 | 原生支持 **`virtio-fs`**、CPU/内存热插拔、**热迁移（Live Migration）**、PCI/VFIO GPU 直通与机密计算（TDX/SEV-SNP） | 原生融入 **Kubernetes** 生态与 OCI 镜像工作流 | 高密度部署，但在 I/O 与 syscall 密集场景（`npm install`、编译、重度浏览器）存在明显性能损耗与少量 syscall 兼容差异 |
| **典型采用方** | E2B、Fly.io Sprites、Perplexity SPACE、Vercel Sandbox、AWS Lambda / Bedrock AgentCore | Meta Muse、Northflank、部分 GKE 微虚拟机场景 | 企业级 K8s 多租户隔离集群 | GKE Sandbox / Agent Sandbox、Google Cloud Run、Modal、Anthropic 部分代码执行场景 |

---

## 三、超越 VMM 的六大关键工程拼图

1. **虚拟化底座与机房适配**：先确认是否具备 KVM 裸金属/嵌套虚拟化能力，或者是否可以直接使用云厂商托管的一级微虚拟机 / 沙箱运行时（见第四章 AWS vs GCP 对比）。
2. **快照、休眠与成本控制（Scale-to-Zero）**：全员常驻 2C8G VM 成本不可控。主流范式为 **只读基础镜像（`squashfs`/overlayfs）+ 独立持久化用户数据卷 + 空闲快照休眠**，按需唤醒。
3. **凭证隔离与防 Prompt Injection**：一旦 Agent 具备阅读邮件、网页、外部文档的能力，间接 Prompt Injection 几乎不可避免。核心底线是**云电脑内“零明文高危凭证”**，所有敏感凭据留在沙箱外部 Vault，通过统一出口网关校验并动态替换。
4. **控制面（Harness）位置选择**：
   - **放 VM 内**（如 Muse 的 `Hatch`）：状态内聚、本地工具延迟低；但沙箱沦陷时对话上下文与编排逻辑一并暴露。
   - **放 VM 外**（如 OpenClaw / E2B / Codex 模式）：Agent 循环、记忆、策略引擎留在可信控制面，经 `virtio-vsock` 或出站 WebSocket 下发执行指令。对企业合规、统一审计与故障止损通常更稳妥。
5. **网络边界与防内网横向移动**：
   - 宿主与微虚拟机通信优先使用 **`virtio-vsock`**，Guest 内尽量零监听端口。
   - 所有出站流量收口到统一 Egress Gateway，**默认禁止访问企业内网任意私网 IP 段及云 Metadata 地址（`169.254.169.254`）**，仅放行白名单域名与受控内部网关，避免云电脑沦为内网跳板机。
   - 如需暴露 Agent 生成的 Web 预览（类似 Muse `Spaces`），采用加密反向隧道代理而非直接暴露沙箱端口。
6. **浏览器自动化与人工接管**：
   - 企业内大量旧系统缺少 API，往往仍需 Chromium + 虚拟帧缓冲（`Xvfb`）+ **noVNC / WebRTC** 画面流，支持员工实时查看或接管 MFA / 扫码登录 / 人工审批。
   - 严禁关闭 Chromium 自身沙箱，并优先将带高敏登录态的浏览器与任意代码执行环境隔离。

---

## 四、结合企业当前约束的架构推演

### 当前已明确的约束条件

- **云底座**：公司与 **AWS**、**GCP** 均有合作，两者均可部署，按架构契合度择优。
- **内部系统与身份**：采用 **Meta Muse 模式**——仅对 Agent 暴露临时占位凭证，在统一出口网关完成真实凭证替换。
- **产品形态与资源回收**：提供类似 Muse 的 **7×24 后台可运行持久化云电脑**，但在**空闲时挂起并回收算力**分配给其他用户。
- **安全与合规红线**：暂待后续与企业安全团队进一步对齐。

---

### 4.1 AWS vs. GCP：三条云落地路线对比

| 路线 | 核心技术栈 | 隔离边界 | 空闲挂起与算力回收机制 | 工程优劣与适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **路线 A：GCP 原生保内存方案** | **GKE + `kubernetes-sigs/agent-sandbox` + GKE Pod Snapshots（gVisor）** | 中高（gVisor 用户态内核；重算力/特殊内核需求节点可混部 Cloud Hypervisor） | 原生支持 `Sandbox` / `SandboxWarmPool` CRD 与 `operatingMode: Suspended`；**GKE Pod Snapshots 可将内存态 + 文件系统一并冻结落盘并释放 CPU/RAM**，新请求由 Sandbox Router 自动唤醒恢复现场（含活跃进程与无头浏览器上下文） | **最快做出近似 Muse 的无缝冻结/恢复体验**，免维护裸金属与自研 VMM；需评估 gVisor 在编译/重 I/O 场景的性能表现 |
| **路线 B：AWS 原生硬件隔离方案** | **AWS EKS 1.36+ / ECS + AWS Nitro Sandboxes**（2026 年 11 月 GA，无额外沙箱附加费） | **极高**（每个 Pod 直接跑在 Nitro Hypervisor 一级硬件微虚拟机内，无需裸金属或嵌套虚拟化；可选 `confidential-sandbox` 防宿主运维窥探） | K8s 层目前以**“销毁空闲 Pod 释放算力 + 保留 EBS / EFS / S3 持久化卷”**为主；唤醒时由热池快速起新 Pod 并挂载用户盘（文件完整保留，但内存进程需重建） | **安全隔离强度与 K8s 运维性价比极高**；适合能接受“挂起保磁盘、唤醒秒级重建进程”的产品体验 |
| **路线 C：自建或 BYOC 微虚拟机调度** | **Firecracker / Cloud Hypervisor**（自研或 E2B BYOC 等方案）部署在 **AWS EC2 `.metal`** 或 **GCP 开嵌套虚拟化的 Compute Engine** | **极高**（完全掌控 Guest 内核、eBPF、`vsock`） | 支持**两级休眠**：本地 NVMe 温挂起 + `userfaultfd` 按页懒加载实现 ~100–300ms 唤醒；长时间空闲压缩落 S3/GCS 冷休眠、支持跨宿主机调度 | **极致超卖比、毫秒级唤醒与最高自定义能力**；但需专门 Infra 团队维护 VMM 编排与快照体系。<br>*成本提示：GCP 常规 VM 原生支持嵌套虚拟化，初期弹性优于必须整台起步的 AWS `.metal` 裸金属。* |

**选型建议速查**：
- 初期追求**快速闭环 + 原地保内存休眠** → 优先评估 **路线 A（GCP GKE Agent Sandbox + Pod Snapshots）**。
- 安全隔离要求压倒一切且**可接受磁盘级恢复** → 优先评估 **路线 B（AWS EKS + Nitro Sandboxes）**。
- 规模扩大到千人以上、需要精细定制 `vsock` / eBPF 与极致超卖 → 演进至 **路线 C（或基于 E2B BYOC）**。

---

### 4.2 “7×24 后台任务”与“空闲挂起回收”的解耦设计

一旦引入空闲挂起，云电脑内部的 `cron`、`systemd timer` 和常驻轮询脚本都会随进程冻结而停摆。因此必须将架构拆分为 **“常驻极轻控制面 + 按需唤醒的计算面”**：

```
[IM / Web / Cron 调度器 / Webhook / 事件总线]
                    │  (7×24 常驻，极轻无状态)
                    ▼
          [中央控制面 & Sandbox Router]
           ├─ 有活跃 Lease / 正在交互 ──► 直接路由至运行中沙箱
           └─ 沙箱处于 Suspended ──────► 触发唤醒 (L1 NVMe / L2 对象存储)
                                              │
                                              ▼
                                    [用户专属云电脑沙箱]
                                     ├─ 执行完任务 / 释放 Lease
                                     └─ 空闲超时 (如 5–15 min) ──► 挂起并回收 CPU/RAM
```

1. **区分两类后台任务**
   - **事件/周期驱动型（占日常 80%–90%）**：如定时汇总日报、邮件/工单到达触发分析。由控制面按 Cron 或 Webhook 唤醒沙箱，执行数十秒后释放租约、等待超时挂起。该模式下**用户数与活跃沙箱的超卖比可达 10:1 ~ 30:1**。
   - **持续运行型（如长时构建、数据跑批）**：执行期间由控制面颁发**活跃租约（Lease / Heartbeat）**阻止空闲回收，同时强制最大超时（TTL）与配额限制。
2. **两级休眠分层（针对保内存态路线）**
   - **L1 温挂起（空闲 5–15 分钟）**：冻结 vCPU，内存快照写宿主本地 NVMe，立刻释放 Host RAM；唤醒时借助 **`userfaultfd`** 按页懒加载，实现百毫秒级恢复。
   - **L2 冷休眠（空闲 >2 小时或节点缩容）**：将压缩后的内存快照与增量盘同步至 S3 / GCS 并卸载数据卷，算力成本归零，下次可调度至集群任意空闲节点（约 1–3 秒）。
3. **唤醒后的两个必解工程细节**
   - **Guest 时钟跳变**：从数小时前的快照恢复后，Guest 系统时钟仍停留在挂起时刻，直接发起 HTTPS / JWT 请求极易因证书有效期或 `iat/exp` 校验失败报错。唤醒钩子必须在业务逻辑恢复前强制完成时钟同步。
   - **长连接半开失效**：挂起期间 TCP / WebSocket / `vsock` 连接均会断开。沙箱内执行器（Daemon）需监听唤醒事件并主动向控制面重连与拉取待办任务。

---

### 4.3 Muse 式“临时占位凭证 + 统一出口替换”企业落地架构

#### 端到端数据流与四步校验

```
[云电脑沙箱：仅持有无真实权限的占位符 st_v1_xxxx]
        │  (网络层强制仅走统一出口，禁止直连私网 / 公网 / Metadata)
        ▼
[统一 Egress Gateway + 带外策略/审批引擎 (类 Sentinel)]
   ① 核验来源身份：基于宿主机网络身份 / vsock / mTLS 确认源用户与沙箱 ID（防跨沙箱盗用占位符）
   ② 核验目标绑定：检查 st_v1_xxxx 绑定的目标域名、路径与 HTTP Method 白名单
                   （即便 Agent 被 Prompt Injection 诱导发往恶意域名，因目标不匹配直接拒替并告警）
   ③ 策略与人工审批：低风险读操作放行；高危写操作（外发邮件、审批通过、删改数据）挂起推送给员工确认
   ④ 动态凭证替换：从沙箱外 Vault / authd（对接 AWS/GCP KMS）取真实 Token 注入 Header 转发，
                   并在返回沙箱前清洗敏感响应头，防止上游回传凭据
        │
        ▼
[企业内部系统（IM / 文档 / Jira / Git / 审批） / 受控外部 SaaS]
```

#### 关键架构抉择：显式反向代理网关 vs. 透明 TLS-MITM 代理

- **显式反向代理网关（优先推荐用于内部 API / MCP / Git）**
  - 将内部系统（如 `https://jira.corp.internal`）统一映射为沙箱侧网关地址（如 `http://gateway.sandbox/jira/...`）。
  - **优势**：沙箱内工具与 MCP 客户端无需信任企业自签根证书、不破坏证书锁定（Cert Pinning）、路由策略与审计日志最清晰。
- **透明 HTTPS-MITM 正向代理（补充用于通用出站脚本 / 浏览器）**
  - 沙箱配置强制 `HTTPS_PROXY` 并预置内部 CA，适合允许 Agent 自由用 Python `requests` / `curl` 调外部服务的场景，但需处理证书锁定兼容性与流式响应性能。
- **推荐组合**：**企业内部高频系统优先走显式反代 / MCP 网关；其余通用出站走白名单透明代理。**

#### 企业内最大隐形坑：浏览器 SSO 与 Cookie 隔离

纯 HTTP API 层的凭证替换相对干净，但一旦员工要求 Agent **打开浏览器操作没有 API 的老 OA / ERP / 内部管理后台**，SSO 登录产生的 `Session Cookie` 或现代 SPA 存在 `localStorage` 中的 JWT 会直接落进云电脑里的 Chromium——此时沙箱内任意脚本都可能读取磁盘或通过 CDP 窃取真实凭证，导致“凭证不可见”防线在浏览器环节失效。

对应三条渐进解法：
1. **API / MCP 优先（最彻底）**：将高频内部系统能力收口为受控内部 API 或 MCP Server，走出口网关替换；浏览器尽量只用于公开网页调研，不承载高敏内部登录态。
2. **代理层代管 Cookie**：由 Egress MITM 代理截获响应里的 `Set-Cookie` 并存入外部 `authd`，向浏览器回填假 Cookie，出站时按域名动态替换（对传统服务端 Session Cookie 有效，但对前端 JS 读写 `localStorage` 拼装 `Authorization` Header 的 SPA 难以完全透明）。
3. **浏览器与代码沙箱物理分离（Remote Browser Isolation, RBI）**：将持有企业登录态的浏览器独立运行在受控浏览器沙箱中，与 Agent 的 Shell/代码执行环境物理隔离；Agent 仅通过受限的 Action / CDP 代理发送点击和输入指令，无法接触浏览器进程与本地 Cookie 存储。

---

## 五、待确认约束与下一步收敛清单

在正式敲定技术选型与详细设计前，还需进一步对齐以下四项内部约束：

1. **内部系统接入占比**：员工高频场景中，**可通过内部 API / MCP 完成**与**必须依赖浏览器操作无 API 内部网页**的比例大致是多少？（决定是否必须引入浏览器代理代管 Cookie 或 RBI 架构。）
2. **唤醒体验底线**：空闲挂起后唤醒时，业务能否接受**只保留磁盘状态、进程 2–5 秒冷重建**（偏向 AWS Nitro Sandboxes），还是强要求**内存与活跃浏览器页面原地冻结恢复**（偏向 GCP GKE Pod Snapshots 或自建微虚拟机）？
3. **安全与合规红线**：企业安全团队的具体硬性要求（如数据不出内网、公网出站管控级别、全量操作审计/录屏、写操作人工二次确认覆盖范围、是否需要机密计算防运维窥探）。
4. **研发人力与初期规模**：初期面向多少员工试点？倾向于**直接基于云原生 / 开源底座二开**（如 `kubernetes-sigs/agent-sandbox`、AWS Nitro Sandboxes、E2B BYOC），还是有专门 Infra 团队自研微虚拟机编排引擎？
