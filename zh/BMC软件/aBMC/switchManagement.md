# 交换机管理

## 简介

交换机管理（Switch Management）是 aBMC 提供的整机交换机带外管理功能。aBMC 通过整机内部串口连接三层交换机，配置不占用交换机业务网口，也不依赖交换机的管理 IP。用户无需登录交换机命令行，即可在页面上完成以下操作：

1. 端口详情（Port Details）：以树形查看三层交换机、物理端口以及下挂二层交换机的连接关系和运行状态，配置物理端口的管理状态、速率和 VLAN。
2. VLAN 详情（VLANs）：查看二层 VLAN 及其成员端口，批量创建、删除 VLAN，配置 VLAN 三层接口（SVI）及其 IPv4 地址。
3. 聚合详情（Trunks）：创建、删除链路聚合接口，设置成员端口，配置聚合接口的速率和 VLAN。
4. 终端调试（Terminal Debug）：打开交换机的串口终端，用于页面功能之外的查看与排查。

仅内置三层交换机的机型提供此功能。

<Callout title="版本要求" type="info">
    aBMC 版本 >= v3.1.4。部分功能在后续版本中引入，正文中有单独标注。
</Callout>

## 开发愿景

1. 为用户提供统一的交换机配置入口，在页面上完成拓扑查看、端口、VLAN 和聚合配置，免去逐台登录交换机命令行。

# 功能使用

## 进入交换机管理页面

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### 打开交换机管理页面 [step]

    1. 在左侧主导航栏中选择 **Devices**。
    2. 在二级导航栏中选择 **Switch Management**。
    3. 按需要处理的资源切换页签：**Port Details** 查看拓扑和端口，**VLANs** 管理 VLAN 和 SVI，**Trunks** 管理聚合接口。
    4. 在 **Port Details** 中，每台三层交换机是树形列表的一个根节点，例如 `L3_SW1 (online)`。括号中的状态为 **online** 表示 aBMC 可以通过串口访问交换机；为 **offline** 表示管理通道不可用，无法查询和配置该交换机。整机可以有多台三层交换机，各自独立显示和配置。
    5. 端口较多时，可以在搜索框中按端口名或对端名称过滤；单击 **Expand All**、**Collapse All** 可以展开或收起整棵树。

    ![打开交换机管理页面：1 选择 Devices，2 选择 Switch Management，3 Port Details、VLANs、Trunks 页签，4 交换机名称与 online 状态，5 搜索框，6 Port Config，7 Expand All 与 Collapse All，8 Open Terminal，9 端口行的 Port Config](../../../aBMC_img/v3.0/switchManagement_img/01-open-switch-management-en-steps-v1.png)

    ### 操作约定 [step]

    | 项目 | 说明 |
    | --- | --- |
    | 管理范围 | 三层交换机及其端口；二层交换机只展示连接关系，当前版本不支持配置。 |
    | 操作顺序 | aBMC 通过一条串口连接管理一台交换机，对同一台交换机的查询和配置依次执行，后提交的操作需要等待前一个操作完成；不同交换机之间互不影响。 |
    | 配置保存 | 页面上的配置操作只修改交换机的运行配置。支持自动保存的版本在操作成功后会自动保存为启动配置，版本差异见下方说明。 |
    | 失败处理 | 配置过程中某条命令被交换机拒绝或超时，操作立即报错。已下发的命令不会回滚，也不会被自动保存。 |

    <Callout title="配置保存的版本差异" type="info">

      - aBMC v3.2.5 及以后：页面配置操作成功后，aBMC 自动把运行配置保存为启动配置，交换机重启后配置仍然生效。
      - 更早的版本：页面配置不会自动保存，交换机重启后丢失。配置完成后请打开终端执行 `write` 保存。
    </Callout>

    <Callout title="配置变更风险" type="warn">
      修改端口、VLAN 或聚合接口前，先确认链路用途和影响范围；关闭端口或配置错误的 VLAN 会导致所连接设备的网络中断。
    </Callout>
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | 操作 | 方法 | URI |
    | --- | --- | --- |
    | 查看交换机列表 | GET | `/redfish/v1/Switch` |

    <Callout title="提示" type="info">
      交换机相关接口位于 `/redfish/v1/Switch` 下，`{SwitchID}` 为交换机名称，例如 `L3_SW1`。关于接口认证、请求参数、返回字段和错误码的详细说明，请查看 Redfish API 文档。
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## 查看端口详情

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### 查看拓扑结构 [step]

    1. 进入 **Switch Management > Port Details**。
    2. 列表以三层交换机为根节点，按树形展示：
       - 三层交换机节点显示交换机名称和状态，**Ops** 列提供 **Open Terminal**。只有三层交换机可以打开终端。
       - 物理端口位于三层交换机节点下，每个端口一行，例如 `ge1/1`、`xe1/29`，**Ops** 列提供 **Port Config**。
       - 端口的对端是二层交换机时，该端口下继续展开二层交换机节点及其端口，例如 `L2_SW1` 下的 `port1`。
    3. 单击行首的箭头展开或收起节点，查看端口的对端设备和运行状态。

    <Callout title="二层交换机" type="info">
      二层交换机节点只展示端口名称、角色和对端设备。当前版本不支持在页面配置二层交换机，也不能打开它的终端。
    </Callout>

    ### 端口字段说明 [step]

    | 列 | 说明 |
    | --- | --- |
    | 端口名称 | 第一列，显示端口名称，例如 `ge1/1`、`xe1/29`、`fe1/1`。二层交换机的端口使用 `port1` 这类逻辑名。 |
    | Port Role | `uplink` 为上行口，连接整机对外网口；`downlink` 为下行口，连接核心板、BMC 网口或二层交换机。 |
    | Peer Name | 端口对端连接的设备，格式为 `设备名:网口名`。连接核心板时例如 `sub01:PHY0`，表示核心板 `sub01` 的 `PHY0`；连接 BMC 网口时为 `bmc:PHY0`；连接整机对外网口时例如 `cluster:GE0`、`cluster:SFP+1`。 |
    | Admin Status | `up` 为开启，`down` 为关闭。 |
    | Oper. Status | 链路运行状态，`up` 表示链路已连通。 |
    | Curr. Speed | 链路当前速率，例如 `full-1000`、`full-10000`。链路未连通时显示 `--`。 |
    | Config. Speed | `auto`（自动协商）或固定速率。 |
    | Agg. Group | 端口所属的聚合接口，例如 `trunk1`。不属于聚合接口时显示 `--`。 |
    | VLAN Mode | 端口的 VLAN 模式：`access`、`trunk` 或 `hybrid`。 |
    | Default VLAN ID | 默认 VLAN。Access 模式下是端口所属的 VLAN；Trunk、Hybrid 模式下是 Native VLAN。 |
    | Tagged | 端口以带标签（Tagged）方式加入的 VLAN，多个 VLAN 时会逐个列出。 |
    | Untagged | 端口以不带标签（Untagged）方式加入的 VLAN。 |
    | Ops | **Port Config** 用于配置该端口，打开 **Configure Port** 窗口。 |

    ### 判断端口是否允许配置 [step]

    以下情况不能配置端口：

    - 端口的 Agg. Group 不为空：端口属于聚合接口，请到 **Trunks** 中配置对应的聚合接口。
    - 二层交换机的端口：当前版本不支持配置。
    - 交换机状态为 **offline**：恢复串口连接后再操作。
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | 操作 | 方法 | URI |
    | --- | --- | --- |
    | 查看全部交换机的端口拓扑 | GET | `/redfish/v1/Switch/Oem/Firefly/Ports` |
    | 查看指定交换机的端口拓扑 | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Ports` |

    <Callout title="提示" type="info">
      端口拓扑以三层交换机为根节点返回，端口节点的 `operations` 字段列出可用操作（如 `configure-port`），交换机节点为 `open-terminal`。关于接口认证、请求参数、返回字段和错误码的详细说明，请查看 Redfish API 文档。
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## 配置端口

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### 配置准备 [step]

    1. 确认目标交换机状态为 **online**，目标端口不属于聚合接口。
    2. 需要加入新的 VLAN 时，先在 **VLANs** 中创建 VLAN。
    3. 记录端口当前的速率和 VLAN 配置，以便异常时恢复。

    ### 配置端口 [step]

    1. 在 **Port Details** 中找到目标端口，单击该行 **Ops** 列中的 **Port Config**，打开 **Configure Port** 窗口。
    2. 设置 **Admin Status**、**Speed**、**VLAN Mode** 和 **Default VLAN ID**。
    3. **VLAN Mode** 为 `trunk` 时，窗口显示 **Tagged VLAN**；为 `hybrid` 时，显示 **Tagged VLAN** 和 **Untagged VLAN**。多个 VLAN 使用英文逗号分隔，例如 `10,11`。
    4. 单击 **Save Configuration**。不保存本次修改时，单击 **Cancel**。

    ![配置单个端口：1 Admin Status，2 Speed，3 VLAN Mode，4 Default VLAN ID，5 Cancel 与 Save Configuration](../../../aBMC_img/v3.0/switchManagement_img/02-configure-port-en-steps-v1.png)

    ### 批量配置端口 [step]

    1. 在 **Port Details** 中勾选需要统一配置的端口。
    2. 单击右上角的 **Port Config**，打开 **Configure Port** 窗口。窗口顶部提示 `The same configuration will be applied to N ports`，并列出所选端口。
    3. 批量配置时窗口以默认值打开，不带入所选端口的当前配置，请完整填写 **Admin Status**、**Speed**、**VLAN Mode**、**Default VLAN ID** 以及需要的 Tagged、Untagged VLAN。
    4. 单击 **Save Configuration**，所有勾选的端口会被设置为相同的参数。

    ![批量配置端口：1 勾选端口，2 单击右上角 Port Config，3 提示 The same configuration will be applied to 2 ports，4 Save Configuration](../../../aBMC_img/v3.0/switchManagement_img/03-batch-configure-port-en-steps-v1.png)

    ### 参数说明 [step]

    | 参数 | 是否必填 | 说明 | 取值 |
    | --- | --- | --- | --- |
    | Admin Status | 是 | 端口管理状态，对应列表中的 Admin Status 列。 | `up` 开启端口；`down` 关闭端口。 |
    | Speed | 是 | 端口配置速率，对应列表中的 Config. Speed 列。 | `auto`（自动协商）、`full-10`、`full-100`、`full-1000`、`full-2500`、`full-5000`、`full-10000`、`half-10`、`half-100`。 |
    | VLAN Mode | 是 | 端口 VLAN 模式。 | `access`、`trunk`、`hybrid`。 |
    | Default VLAN ID | 是 | 默认 VLAN，Trunk、Hybrid 模式下即 Native VLAN。 | `1–4094`。 |
    | Tagged VLAN | 否，可为空 | 以 Tagged 方式加入的 VLAN。Trunk、Hybrid 模式显示。 | 多个 VLAN 使用英文逗号分隔，每个 ID 取值 `1–4094`。 |
    | Untagged VLAN | 否，可为空 | 以 Untagged 方式加入的 VLAN。仅 Hybrid 模式显示。 | 多个 VLAN 使用英文逗号分隔，每个 ID 取值 `1–4094`。 |

    ### VLAN 模式规则 [step]

    - 同一个 VLAN 不能同时出现在 Tagged VLAN 和 Untagged VLAN 中。
    - 输入框中不能有重复的 VLAN ID。
    - 加入端口的 VLAN 应已在交换机上创建。对不存在的 VLAN 执行加入时，交换机会拒绝该命令并报错。

    <Callout title="链路中断风险" type="warn">
      关闭端口、修改速率或变更 VLAN 会直接改变端口的转发行为，所连接的核心板或 BMC 网口可能断链。操作前确认影响范围，并在配置后及时验证所连设备的状态。
    </Callout>
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | 操作 | 方法 | URI |
    | --- | --- | --- |
    | 查询配置动作参数 | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Ports/Actions/Configure.ActionInfo` |
    | 配置端口 | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Ports/Actions/Configure` |

    <Callout title="提示" type="info">
      **Configure** 动作通过 `name` 指定端口，并提交由 `adminStatus`、`configuredSpeed`、`vlanMode`、`defaultVLAN`、`taggedVLANs`、`untaggedVLANs` 组成的完整目标配置，请求体中出现未定义的字段时请求失败。关于接口认证、请求参数、返回字段和错误码的详细说明，请查看 Redfish API 文档。
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## 打开交换机终端

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### 打开终端 [step]

    1. 在 **Port Details** 中找到目标三层交换机节点，单击该行 **Ops** 列中的 **Open Terminal**。
    2. 页面进入 **Terminal Debug**，显示交换机的串口终端。打开时 aBMC 自动完成交换机登录，并把交换机置于普通模式，提示符为 `Switch>`。
    3. 使用完毕后应该及时关闭该浏览器标签页，以释放该交换机资源。

    ![Terminal Debug 页面：显示交换机的串口终端，提示符为 Switch>](../../../aBMC_img/v3.0/switchManagement_img/04-open-switch-terminal-en-v1.png)

    ### 使用限制 [step]

    | 项目 | 说明 |
    | --- | --- |
    | 适用范围 | 只有三层交换机可以打开终端。 |
    | 独占访问 | 终端打开期间，该交换机被终端独占，页面上针对该交换机的查询和配置都会失败；其他交换机不受影响。切换到其他页面不会断开终端，只有关闭 Terminal Debug 所在的浏览器标签页（或空闲超时）才会释放该交换机。 |
    | 空闲超时 | 连续 `5` 分钟没有键盘输入时，终端自动断开。 |
    | 配置保存 | 终端中手动修改的配置不会自动保存，需要执行 `write` 保存到启动配置，否则交换机重启后丢失。 |
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | 操作 | 方法 | URI |
    | --- | --- | --- |
    | 打开交换机终端 | GET（Websocket） | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Terminal` |

    <Callout title="提示" type="info">
      关于接口认证、请求参数、返回字段和错误码的详细说明，请查看 Redfish API 文档。
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## 管理 VLAN

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### 查看 VLAN [step]

    1. 进入 **Switch Management > VLANs**。
    2. 列表按交换机分组，显示每台交换机上的全部 VLAN。VLAN 1 是默认 VLAN，始终存在，不能删除。
    3. 交换机或 VLAN 较多时，通过 **Select a switch**、**Select a VLAN ID** 下拉框过滤。

    ![VLANs 页签：1 Select a switch 与 Select a VLAN ID 过滤，2 Batch Create，3 Batch Delete，4 Refresh，5 Configure SVI](../../../aBMC_img/v3.0/switchManagement_img/05-view-vlans-en-steps-v1.png)

    | 列 | 说明 |
    | --- | --- |
    | Switch | VLAN 所属的三层交换机，同时作为列表的分组节点。 |
    | VLAN ID | VLAN ID，取值 `1–4094`。 |
    | Status | VLAN 状态，例如 `active`。 |
    | Tagged | 以 Tagged 方式加入该 VLAN 的端口和聚合接口。成员较多时只显示前面一部分，将鼠标悬浮在其成员列表后会完整显示。 |
    | Untagged | 以 Untagged 方式加入该 VLAN 的端口和聚合接口。成员较多时只显示前面一部分，将鼠标悬浮在其成员列表后会完整显示。 |
    | SVI Config | 是否配置了三层接口。`enabled` 为已配置，`disabled` 为未配置。 |
    | SVI Admin | SVI 的管理状态，`up` 或 `down`。 |
    | SVI Oper. | SVI 的运行状态，`up` 或 `down`。 |
    | SVI IPv4 | SVI 的 IPv4 地址和前缀长度，例如 `192.168.50.1/24`。 |
    | Ops | **Configure SVI** 用于配置该 VLAN 的三层接口。 |

    ### 创建 VLAN [step]

    1. 在 **VLANs** 中单击 **Batch Create**。
    2. **Switch Name** 选择目标三层交换机。
    3. 在 **VLAN ID** 中填写要创建的 VLAN，多个 VLAN 使用英文逗号分隔，例如 `100,101`。VLAN ID 取值 `2–4094`。
    4. 单击 **Create** 进行创建。

    ![Batch Create VLANs：1 Switch Name，2 VLAN ID，3 Cancel 与 Create](../../../aBMC_img/v3.0/switchManagement_img/06-batch-create-vlans-en-steps-v1.png)

    ### 删除 VLAN [step]

    1. 在 **VLANs** 中勾选要删除的 VLAN，可以一次勾选多个。
    2. 单击 **Batch Delete**，在 **Batch Delete** 确认窗口中核对提示 `Are you sure you want to delete the N selected VLAN(s)?`，单击 **OK**。
    3. 单击 **Refresh**，确认 VLAN 已移除。

    ![Batch Delete 确认窗口：1 勾选 VLAN，2 Batch Delete，3 提示 Are you sure you want to delete the 2 selected VLAN(s)?，单击 OK](../../../aBMC_img/v3.0/switchManagement_img/07-batch-delete-vlans-en-steps-v1.png)
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | 操作 | 方法 | URI |
    | --- | --- | --- |
    | 查看全部交换机的 VLAN | GET | `/redfish/v1/Switch/Oem/Firefly/Vlans` |
    | 查看指定交换机的 VLAN | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans` |
    | 查询创建动作参数 | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/Create.ActionInfo` |
    | 创建 VLAN | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/Create` |
    | 查询删除动作参数 | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/Delete.ActionInfo` |
    | 删除 VLAN | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/Delete` |

    <Callout title="提示" type="info">
      **Create** 和 **Delete** 动作通过 `ids` 数组提交 VLAN ID，一次可以创建或删除多个 VLAN，取值 `2–4094`。关于接口认证、请求参数、返回字段和错误码的详细说明，请查看 Redfish API 文档。
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## 配置 SVI

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### 配置 SVI [step]

    1. 在 **VLANs** 中找到目标 VLAN，单击该行 **Ops** 列中的 **Configure SVI**。
    2. 打开 **SVI Config** 开关。
    3. 按需设置 **SVI Admin** 开关，打开为 `up`，关闭为 `down`。
    4. 在 **SVI IPv4 Address** 中填写 `地址/前缀长度` 格式的地址，例如 `192.168.50.1/24`。
    5. 单击 **Save Configuration**。

    ![Configure SVI：1 SVI Config 开关，2 SVI Admin 开关，3 SVI IPv4 Address，4 Cancel 与 Save Configuration](../../../aBMC_img/v3.0/switchManagement_img/08-configure-svi-en-steps-v1.png)

    ### 参数说明 [step]

    | 参数 | 是否必填 | 说明 | 配置要求 |
    | --- | --- | --- | --- |
    | Switch、VLAN ID | 只读 | 当前配置的交换机和 VLAN。 | 取值 `1–4094`，且已在交换机上存在。 |
    | SVI Config | 是 | 是否启用三层接口。 | 打开为启用 SVI；关闭为取消 SVI。 |
    | SVI Admin | 启用 SVI 时必填 | SVI 的管理状态。 | 打开为 `up`，关闭为 `down`。 |
    | SVI IPv4 Address | 启用 SVI 时必填 | SVI 的 IPv4 地址。 | 格式为 `地址/前缀长度`，例如 `192.168.50.1/24`。 |

    ### 配置规则 [step]

    - 一个 SVI 只支持一个 IPv4 地址，不支持 IPv6。修改 SVI IPv4 Address 会替换原有地址。
    - IPv4 地址的第一段不能大于 `223`，组播地址（`224–239`）和保留地址不能使用。
    - SVI Admin 关闭时，SVI 的管理状态为 `down`。
    - SVI 的运行状态取决于 VLAN 的成员端口。VLAN 中没有链路 Up 的成员端口时，SVI Oper. 为 `down`，即使 SVI Admin 为 `up`。
    - 关闭 **SVI Config** 开关后保存，会删除该 VLAN 的三层接口和 IPv4 地址，二层 VLAN 及其成员端口保持不变。

    <Callout title="网关地址变更风险" type="warn">
      修改或取消正在使用的 SVI 地址，会中断依赖该网关的三层转发。
    </Callout>
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | 操作 | 方法 | URI |
    | --- | --- | --- |
    | 查询 SVI 动作参数 | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/ConfigureSVI.ActionInfo` |
    | 配置 SVI | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/ConfigureSVI` |

    <Callout title="提示" type="info">
      关于接口认证、请求参数、返回字段和错误码的详细说明，请查看 Redfish API 文档。
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## 管理聚合接口

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### 查看聚合接口 [step]

    1. 进入 **Switch Management > Trunks**。
    2. 列表按交换机分组，显示每台交换机上已创建的全部聚合接口，没有聚合接口时列表为空。
    3. 通过 **Select a switch**、**Select a trunk interface** 下拉框过滤。

    ![Trunks 页签：1 Select a switch 与 Select a trunk interface 过滤，2 Create，3 Batch Delete，4 Refresh，5 Configure](../../../aBMC_img/v3.0/switchManagement_img/09-view-trunks-en-steps-v1.png)

    | 列 | 说明 |
    | --- | --- |
    | Switch | 聚合接口所属的三层交换机，同时作为列表的分组节点。 |
    | Interface | 聚合接口名称，格式为 `trunkN`，N 为聚合组编号，取值 `1–32`。 |
    | Mode | 聚合模式。`Static` 为静态聚合，`LACP` 为动态聚合。 |
    | Members | 聚合接口的成员物理端口。 |
    | Admin Status | 聚合接口的管理状态。 |
    | Oper. Status | 聚合接口的运行状态。 |
    | Curr. Speed | 聚合接口的当前速率。 |
    | Config. Speed | 聚合接口的配置速率。 |
    | VLAN Mode | 聚合接口的 VLAN 模式。 |
    | Default | 聚合接口的默认 VLAN。 |
    | Tagged | 聚合接口以 Tagged 方式加入的 VLAN。 |
    | Untagged | 聚合接口以 Untagged 方式加入的 VLAN。 |
    | Ops | **Configure** 用于配置该聚合接口，打开 **Trunk Configuration** 窗口。 |

    <Callout title="术语说明" type="info">
      这里的聚合接口（Trunk，`trunkN`）指链路聚合，用来把多条物理链路合并为一条逻辑链路；它与端口 VLAN 模式中的 `trunk` 不是同一个概念。
    </Callout>

    ### 创建聚合接口 [step]

    1. 在 **Trunks** 中单击 **Create**。
    2. **Switch Name** 选择目标三层交换机。
    3. 在 **Aggregation Group ID** 中填写聚合组编号，取值 `1–32`。创建前在列表中确认该编号未被使用。
    4. **Aggregation Mode** 选择 `Static` 或 `LACP`。
    5. 单击 **Create**。

    ![Create Trunk：1 Switch Name，2 Aggregation Group ID，3 Aggregation Mode（Static、LACP），4 Cancel 与 Create](../../../aBMC_img/v3.0/switchManagement_img/10-create-trunk-en-steps-v1.png)

    | 参数 | 是否必填 | 说明 | 配置要求 |
    | --- | --- | --- | --- |
    | Switch Name | 是 | 创建聚合接口的三层交换机。 | — |
    | Aggregation Group ID | 是 | 聚合组编号。 | `1–32` 之间的整数，且未被其他聚合接口使用。 |
    | Aggregation Mode | 是 | 聚合模式。 | `Static` 或 `LACP`。 |

    <Callout title="模式选择" type="info">
      `LACP` 需要对端设备（对端交换机或网卡）也启用 LACP 才能协商成功；`Static` 不依赖对端协议。聚合模式在创建后不能通过页面修改，需要更换模式时，请删除聚合接口后重新创建。
    </Callout>

    ### 配置聚合接口 [step]

    1. 在 **Trunks** 中找到目标聚合接口，单击该行 **Ops** 列中的 **Configure**，打开 **Trunk Configuration** 窗口。
    2. 窗口顶部的 **Switch**、**Interface Name**、**Aggregation Mode** 为只读。
    3. 在 **Member Ports** 中填写成员端口号，多个端口使用英文逗号分隔，例如 `ge1/1,ge1/2`。
    4. 按需设置 **Admin Status**、**Config. Speed**、**VLAN Mode** 和 **Default VLAN ID**。VLAN Mode 为 `trunk`、`hybrid` 时还会显示 **Tagged VLAN**、**Untagged VLAN**，填写规则与配置端口相同。
    5. 单击 **Save Configuration**。

    ![Trunk Configuration（Access 模式）：1 只读的 Switch、Interface Name、Aggregation Mode，2 Member Ports，3 Admin Status，4 Config. Speed，5 VLAN Mode，6 Default VLAN ID，7 Cancel 与 Save Configuration](../../../aBMC_img/v3.0/switchManagement_img/11-configure-trunk-en-steps-v1.png)

    ### 成员端口规则 [step]

    - 每个聚合接口最多 `8` 个成员端口。
    - 一个物理端口同一时间只能属于一个聚合接口。
    - 端口加入聚合接口后，它的速率和 VLAN 由聚合接口统一配置，不能在 **Port Details** 中单独配置。
    - 成员端口应连接到同一台对端设备。

    ### 删除聚合接口 [step]

    1. 在 **Trunks** 中勾选要删除的聚合接口，可以一次勾选多个。
    2. 单击 **Batch Delete**，在 **Batch Delete** 确认窗口中核对提示 `Are you sure you want to delete the N selected trunk interface(s)?`，单击 **OK**。
    3. 单击 **Refresh**，确认聚合接口已移除，原成员端口已移出聚合接口。

    <Callout title="删除前确认" type="warn">
      删除时 aBMC 会先把全部成员端口移出聚合接口，再删除聚合接口。使用该聚合链路的设备会断链，请确认业务已不再依赖该链路。
    </Callout>
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | 操作 | 方法 | URI |
    | --- | --- | --- |
    | 查看全部交换机的聚合接口 | GET | `/redfish/v1/Switch/Oem/Firefly/Trunks` |
    | 查看指定交换机的聚合接口 | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks` |
    | 查询创建动作参数 | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Create.ActionInfo` |
    | 创建聚合接口 | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Create` |
    | 查询删除动作参数 | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Delete.ActionInfo` |
    | 删除聚合接口 | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Delete` |
    | 查询配置动作参数 | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Configure.ActionInfo` |
    | 配置聚合接口 | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Configure` |

    <Callout title="提示" type="info">
      关于接口认证、请求参数、返回字段和错误码的详细说明，请查看 Redfish API 文档。
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## 常见问题 FAQ

### 1.交换机状态显示 offline

aBMC 无法通过串口访问交换机，此时不能查询或配置该交换机。检查交换机是否在位并已上电、串口连接是否正常，然后刷新页面。

### 2.端口不能配置

端口的 Agg. Group 不为空时，说明它是聚合接口的成员，请到 **Trunks** 中配置对应的聚合接口。二层交换机的端口当前版本不支持配置；交换机为 **offline** 时，恢复串口连接后再操作。

### 3.保存端口配置时提示 non-existing vlan

要加入端口的 VLAN 在交换机上不存在。先在 **VLANs** 中创建该 VLAN，再重新配置端口。

### 4.提示交换机被终端占用（is occupied by a terminal session）

该交换机的终端处于打开状态，页面的查询和配置被拒绝。关闭 Terminal Debug 所在的浏览器标签页，或等待 `5` 分钟空闲超时自动断开后再操作。

### 5.配置失败后如何处理

配置过程中交换机拒绝某条命令时操作立即报错，已下发的命令不会回滚，也不会被自动保存。根据报错修正参数后重新提交；需要核对交换机上的实际配置时，可以打开终端执行 `show running-config`。

### 6.交换机重启后配置丢失

终端中手工修改的配置不会自动保存，修改完成后需要执行 `write`，把运行配置保存为启动配置。

### 7.SVI Oper. 一直显示 down

先确认 SVI Admin 为 `up`，再确认该 VLAN 至少有一个成员端口的链路为 Up。成员端口全部断链时，SVI Oper. 为 `down`。

### 8.端口的 Curr. Speed 显示 --

链路未连通时交换机不上报当前速率。检查对端设备和对端端口状态，链路 Up 后会显示当前速率。

### 9.删除 VLAN 时提示 VLAN x is still used by ...

aBMC v3.2.4 之前的版本会拒绝删除仍被端口引用的 VLAN。先在 **Port Details** 中调整引用该 VLAN 的端口配置，再执行删除。

### 10.聚合组 ID 填写 9–32 时提示超出范围

聚合组编号范围 `1–32` 自 aBMC v3.2.5 起支持，更早的版本只支持 `1–8`。
