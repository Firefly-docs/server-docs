# 快速开始

本阵列式算力服务器采用多 SoC 互联架构，通过 USB 与以太网组成算力集群，突破单计算单元算力瓶颈，在同等算力下相比传统 x86 服务器具备更佳成本优势；区别于多台算力盒子分散组网方案，整机一体化形态适配标准机房机柜，依托自研 aBMC 实现集群统一远程管控，大幅简化部署与运维。

| 项目 | 说明 |
| :--- | :--- |
| 成本 | 标准服务器 > 阵列式服务器 > 同等算力算力盒子 |
| 管理便捷性 | 依托 aBMC 实现远程刷机、网络配置、状态监控，远程运维便捷 |
| 性能 | 机架式具备更强的供电与散热能力，相比算力盒子稳定性更好 |
| 部署交付 | 算力节点整机集成，适配机房机柜，方便现场部署、验收 |



<CodeBlockTabs defaultValue="BMC">
    <CodeBlockTabsList>
        <CodeBlockTabsTrigger value="BMC">BMC</CodeBlockTabsTrigger>
        <CodeBlockTabsTrigger value="L3_netword">内置3层网络</CodeBlockTabsTrigger>
    </CodeBlockTabsList>


    <CodeBlockTab value="BMC">
    ![feature_BMC](../../../servers_img/common/introduction/feature_BMC.png)
    </CodeBlockTab>

    <CodeBlockTab value="L3_netword">
    ![feature_Server_L3_netword](../../../servers_img/common/introduction/feature_Server_L3_netword.png)
    </CodeBlockTab>
</CodeBlockTabs>



# 常用操作
如果您是第一次使用 CSB1-N10SPK3 服务器，建议按以下顺序了解和使用本产品，从产品认知、开机验证到开发对接与现场交付，逐步完成上手。
1. 产品规格介绍
2. 服务器开机测试
3. 服务器相关SDK和API开发资料获取
4. 服务器固件计算节点固件
5. 现场交付

<Callout title="上电前先看：安全规范" type="warn">
  严禁带电插拔电源线；断电后等待 30 秒以上再上电。不同机型的上电方式不同，请先阅读对应机型的[电源操作](start-server-power)。
</Callout>

<CodeBlockTabs defaultValue="tasks">
    <CodeBlockTabsList>
        <CodeBlockTabsTrigger value="tasks">按任务查找</CodeBlockTabsTrigger>
        <CodeBlockTabsTrigger value="first">第一次使用</CodeBlockTabsTrigger>
    </CodeBlockTabsList>

    <CodeBlockTab value="tasks">
      <Cards>
        <Card title="安装与上电" href="start-server-installation">
          服务器安装、电源规范、上电与状态检查。
        </Card>
        <Card title="网络与登录" href="start-server-network">
          BMC IP、子板网络，以及 Web / SSH / 串口登录。
        </Card>
        <Card title="aBMC 功能" href="aBMC">
          用户、告警、存储、电源策略等常用管理功能。
        </Card>
        <Card title="应用案例" href="application-cases">
          单网卡多网段、网络隔离、网络共享等案例。
        </Card>
        <Card title="固件与定制" href="bmc-firmware-upgrade">
          BMC 升级、定制固件与 recovery；SDK 与系统支持见「获取 SDK 与系统支持」。
        </Card>
        <Card title="运维与排障" href="op-issues-troubleshooting">
          日志收集、异常排查、子板断联处理。
        </Card>
      </Cards>
    </CodeBlockTab>

    <CodeBlockTab value="first">
      | **准备** | **联网** | **使用** | **交付** |
      | :---: | :---: | :---: | :---: |
      | 1–4 | 5–6 | 7–8 | 9 |

      ### 准备 · 确认规格与支持 [step]

      确认节点数量、接口、功耗，以及本机型支持的操作系统和子板型号。

      - [规格和组件](product-specifications)
      - [系统支持列表](sdk-application#系统支持列表)

      ### 开箱与配件确认 [step]

      核对电源线、滑轨 / 支架、SFP 模块、串口线等配件，具体以机型配件清单为准。

      ### 上电规范 [step]

      确认供电、接地和上电顺序，严禁带电插拔电源线；断电后等待 30 秒以上再上电。

      - [电源操作](start-server-power)

      ### 上电、开机与状态检查 [step]

      接入电源，检查节点 / 系统指示灯和 BMC 指示灯，确认设备进入可管理状态。

      - [状态识别](start-server-status)

      ### 联网 · 网络接线与访问 BMC [step]

      按现场方式接好管理网络，用默认 IP 或 DHCP 地址访问 BMC，完成首次登录。

      - [网络接线方式](start-server-network)
      - [访问 BMC](start-login-bmc)

      ### 配置 aBMC 网络与子板 [step]

      登录后再修改 BMC 的 IP / VLAN，确认管理网络符合现场规划，然后登录子板。

      - [aBMC 网络配置](/docs/server/bmc-software/aBMC/bmcNetwork)
      - [子节点登录](start-login-sub)
      - [串口使用](start-server-serial)

      ### 使用 · aBMC 功能与方案 [step]

      配置用户、告警、存储、电源策略等常用功能，按现场需求选择网络方案。

      - [aBMC 使用手册](/docs/server/bmc-software/aBMC/preface)
      - [应用案例](application-cases)

      ### SDK、固件与定制 [step]

      在「获取 SDK 与系统支持」页面查看系统支持列表并获取 SDK；按需升级 BMC 或定制固件。

      - [获取 SDK 与系统支持](sdk-application)
      - [定制固件](dev-sub-firmware)
      - [BMC 升级](bmc-firmware-upgrade)

      ### 交付 · 现场部署与上架安装 [step]

      完成上架、接线和上电。客户部署自己的业务软件，验收标准由客户自行确定。

      - [服务器安装](start-server-installation)
      - [电源操作](start-server-power)
    </CodeBlockTab>
</CodeBlockTabs>

## 下载与支持

<Cards>
  <Card title="下载与支持" href="/docs/server/bmc-software/aBMC/install">
    获取 aBMC 安装包，查看版本目录与安装命令。
  </Card>
  <Card title="获取 SDK 与系统支持" href="sdk-application#系统支持列表">
    查看系统支持列表并获取 SDK。
  </Card>
  <Card title="更新记录" href="release-notes">
    查看 aBMC 与 Wiki 的最新变更。
  </Card>
</Cards>