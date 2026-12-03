# FORGE（智铸）

**FORGE（智铸）是智能组织的运营管理平台。** 它帮助企业构建和运营数字岗位、数字员工与数字团队。

本仓库是智铸的公开介绍与文档门面，**不包含**产品商业源码，也不提供源码安装或自助部署包。工程仓库中曾使用旧名 MetaOrg；对外产品名与本公开仓库名一律为 FORGE（智铸）。

与 [LATTICE（晶格）](https://github.com/3TDL/lattice) 协同，构建能够组织、管理、协作并持续完成实际工作的企业智能组织：**FORGE 管组织，LATTICE 管工作能力。** 统一桌面客户端见 [desktop](https://github.com/3TDL/desktop)。

## 智铸做什么

智能组织需要被构建，也需要被运营。智铸面向这一层：把数字岗位定义清楚，把数字员工与数字团队组织起来，并在日常中管理他们如何分工、协作、议事与交付。

它不是「数字员工管理后台」，也不只是给数字员工做账号和名单维护。它是智能组织的运营管理平台：岗位如何设立与复用，员工与团队如何组建与运作，跨岗位如何协同，例行工作如何被值守，关键动作如何仍由人来确认。

人和数字员工要基于企业真实资源开展工作，这一层工作能力由 [LATTICE（晶格）](https://github.com/3TDL/lattice) 提供。把企业业务系统（例如 ERP）接到「能用」，以及内置制造业系统接入供体验，都在晶格中完成，而不是由智铸去对接这些系统。智铸负责把组织建起来、运转起来。

## 组织运营能力（概览）

- **数字岗位**：将岗位职责、方法与边界沉淀为可定义、可授权、可复用的岗位，供组织重复使用，而不是每次从对话里临时拼凑。
- **数字员工与数字分身**：按岗位聘任数字员工进入团队；也可以构建以真人为原型的数字分身，按授权参与协同。
- **数字团队**：组建常驻团队，明确分工与负责人，通过任务协作完成交付，并在关键节点向真人请示。
- **组织内的议事与协作**：支持跨岗位共同讨论复杂议题，也支持更深入的一对一沟通，使组织决策不只停留在单人问答。
- **持续运营**：为团队配置例行与定时工作，将成熟规则做成可复核的工具并挂到岗位与员工上复用；个人空间与机构空间可切换，组织资产与权限边界清晰。
- **运营总控**：企业侧可通过 Forge Studio 对岗位、团队与组织资产进行运营与治理，而不是把智能组织留在个人对话里。

数字员工要查询企业系统、引用企业知识、完成受控的业务动作时，应使用晶格所连接的工作能力。智铸运营组织，晶格提供工作能力。

## 私有化部署与源码备案

支持私有化部署，以保障客户安全。产品资料与官网写明：提供公有云、混合云独立业务主机、全栈独立专享托管、工业本地/内网私有化等交付模式；私有化部署下，业务数据可完全留在客户自有环境。

企业私有化交付可按约定办理源码备案，以保障客户安全。源码备案不是开源，也不会把商业源码放到公开 GitHub。本仓库是介绍与文档门面，**不包含**产品商业源码。

## 如何体验

- 官网：[https://www.3tdl.cn/](https://www.3tdl.cn/)
- 在线工作台：[https://js.3tdl.top](https://js.3tdl.top)
- 桌面客户端「3TDL」：一次登录可进入智铸与晶格。可从 [GitHub Releases](https://github.com/3TDL/desktop/releases)、[官网](https://www.3tdl.cn/) 或 [https://dl.3tdl.top](https://dl.3tdl.top) 下载 `.dmg` 与 `.exe`（当前版本 1.0.13；支持 macOS Apple silicon 与 Windows x64）。客户端自动更新仍走官方下载服务 `https://dl.3tdl.top`，不以 GitHub Releases 作为自动更新源。公开分发需要代码签名与 macOS 公证；若尚未完成签名，首次打开可能被系统拦截，请以当时官网或 Release 说明为准。说明见 [desktop](https://github.com/3TDL/desktop)。
- 晶格工作台：[https://lattice.3tdl.top](https://lattice.3tdl.top)
- 联系：微信 `T3DLVision`

如需私有化部署、源码备案或商务沟通，请通过官网或微信联系。

## 相关仓库

- [LATTICE（晶格）](https://github.com/3TDL/lattice) — 智能组织的智能工作平台
- [desktop](https://github.com/3TDL/desktop) — 统一桌面客户端「3TDL」

---

## English

# FORGE

**FORGE is the operating and management platform for an intelligent organization.** It helps enterprises build and operate digital positions, digital employees, and digital teams.

This repository is a public introduction and documentation facade. It does **not** include commercial source code and does not provide source-based install or self-serve deployment packages. The engineering repository previously used the name MetaOrg; the public product name and this public repository name are FORGE.

Together with [LATTICE](https://github.com/3TDL/lattice), it helps build an enterprise intelligent organization that can organize, manage, collaborate, and continuously get real work done. **FORGE manages the organization; LATTICE manages work capabilities.** The unified desktop client is in [desktop](https://github.com/3TDL/desktop).

Forge is not merely an admin console for digital employees, and it is not limited to account or roster management. It is the platform for building and operating the intelligent organization: defining and reusing digital positions, forming and running digital employees and teams, collaborating across roles, keeping routine work staffed, and keeping critical actions under human confirmation.

The work capabilities that people and digital employees use with the enterprise’s real resources are provided by [LATTICE](https://github.com/3TDL/lattice). Connecting business systems such as an ERP so they are usable, and the built-in manufacturing system connections for experience, are done in Lattice, not by Forge connecting those systems. Forge is responsible for building and running the organization.

**Organization operating capabilities (overview)**

- Digital positions: capture responsibilities, methods, and boundaries as definable, authorizable, reusable roles.
- Digital employees and digital avatars: appoint employees into teams from positions; optionally build person-based avatars that collaborate under authorization.
- Digital teams: form standing teams with clear division of work and a lead, complete delivery through task collaboration, and escalate key steps to a person.
- Deliberation and collaboration inside the organization: cross-role discussion of complex issues, as well as deeper one-to-one conversations, so decisions are not limited to single-person Q&A.
- Ongoing operations: scheduled and routine work, reusable tools attached to positions and employees, and a clear boundary between personal and organization space.
- Operating control: Forge Studio supports enterprise-side operation and governance of positions, teams, and organization assets.

When digital employees need to query enterprise systems, cite enterprise knowledge, or take controlled business actions, they should use the work capabilities connected by Lattice. Forge operates the organization; Lattice provides work capabilities.

**Private deployment and source-code filing**

Private deployment is supported to help protect customer security. Product materials and the official website describe delivery modes including public cloud, hybrid dedicated business hosts, fully isolated managed stacks, and on-premises / industrial-intranet private deployment; in a private deployment, business data can remain entirely in the customer’s own environment. Source-code filing may be arranged as agreed for private-deployment customers. Source-code filing is not open source, and commercial source code is not placed on public GitHub. This repository is an introduction and documentation facade and does **not** include commercial source code.

**Get started**

- Website: [https://www.3tdl.cn/](https://www.3tdl.cn/)
- Online workbench: [https://js.3tdl.top](https://js.3tdl.top).
- Desktop client “3TDL”: one sign-in for Forge and Lattice. Download the `.dmg` or `.exe` from [GitHub Releases](https://github.com/3TDL/desktop/releases), the [website](https://www.3tdl.cn/), or [https://dl.3tdl.top](https://dl.3tdl.top) (current version 1.0.13; macOS Apple silicon and Windows x64). Automatic updates still come from `https://dl.3tdl.top`, not from GitHub Releases. Public distribution requires code signing and macOS notarization; if signing is not yet complete, the first launch may be blocked by the system. Follow the website or Release notes at the time. See [desktop](https://github.com/3TDL/desktop).
- Lattice workbench: [https://lattice.3tdl.top](https://lattice.3tdl.top)
- WeChat: `T3DLVision`
