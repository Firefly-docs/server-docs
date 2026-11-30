# Switch Management

## Introduction

Switch Management is an out-of-band switch management feature provided by aBMC. aBMC connects to the L3 switch through the internal serial port of the machine, so configuration neither occupies service ports of the switch nor depends on the management IP of the switch. Without logging in to the switch CLI, users can complete the following operations on the page:

1. Port Details: view the connections and running status of L3 switches, physical ports, and attached L2 switches in a tree, and configure the admin status, speed, and VLANs of physical ports.
2. VLANs: view Layer 2 VLANs and their member ports, create and delete VLANs in batch, and configure the Layer 3 interface (SVI) of a VLAN and its IPv4 address.
3. Trunks: create and delete link aggregation interfaces, set member ports, and configure the speed and VLANs of an aggregation interface.
4. Terminal Debug: open the serial terminal of the switch for viewing and troubleshooting beyond the page features.

This feature is only available on models with a built-in L3 switch.

<Callout title="Version Requirement" type="info">
    aBMC version >= v3.1.4. Some features were introduced in later versions and are marked separately in the text.
</Callout>

## Development Vision

1. Provide users with a unified entry point for switch configuration, so that topology viewing, port, VLAN, and aggregation configuration can be completed on the page without logging in to the CLI of each switch.

# Feature Usage

## Opening the Switch Management Page

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### Open the Switch Management page [step]

    1. Select **Devices** in the left main navigation bar.
    2. Select **Switch Management** in the secondary navigation bar.
    3. Switch tabs according to the resource to handle: **Port Details** to view the topology and ports, **VLANs** to manage VLANs and SVIs, and **Trunks** to manage aggregation interfaces.
    4. In **Port Details**, each L3 switch is a root node of the tree list, for example `L3_SW1 (online)`. The status in the parentheses: **online** indicates that aBMC can access the switch through the serial port; **offline** indicates that the management channel is unavailable and the switch cannot be queried or configured. A machine can have multiple L3 switches, which are displayed and configured independently.
    5. When there are many ports, filter by port name or peer name in the search box; click **Expand All** or **Collapse All** to expand or collapse the whole tree.

    ![Open the Switch Management page: 1 Devices, 2 Switch Management, 3 Port Details, VLANs, and Trunks tabs, 4 switch name and online status, 5 search box, 6 Port Config, 7 Expand All and Collapse All, 8 Open Terminal, 9 Port Config in the port row](../../../aBMC_img/v3.0/switchManagement_img/01-open-switch-management-en-steps-v1.png)

    ### Operating conventions [step]

    | Item | Description |
    | --- | --- |
    | Scope | L3 switches and their ports. L2 switches only display connections and cannot be configured in the current version. |
    | Operation order | aBMC manages a switch through one serial connection. Queries and configurations for the same switch are executed in order, and a later-submitted operation waits for the previous one to finish; different switches do not affect each other. |
    | Configuration saving | Configuration operations on the page only modify the running configuration of the switch. On versions that support automatic saving, a successful operation is automatically saved to the startup configuration; see the note below for version differences. |
    | Failure handling | If a command is rejected by the switch or times out during configuration, the operation fails immediately. Commands already issued are not rolled back and are not saved automatically. |

    <Callout title="Configuration Saving across Versions" type="info">

      - aBMC v3.2.5 and later: after a page configuration operation succeeds, aBMC automatically saves the running configuration as the startup configuration, and the configuration remains in effect after the switch restarts.
      - Earlier versions: page configurations are not saved automatically and are lost after the switch restarts. After configuring, open the terminal and run `write` to save the configuration.
    </Callout>

    <Callout title="Configuration Change Risks" type="warn">
      Before modifying a port, VLAN, or aggregation interface, confirm the link usage and impact scope; shutting down a port or configuring a wrong VLAN disconnects the network of the connected devices.
    </Callout>
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | Operation | Method | URI |
    | --- | --- | --- |
    | View the switch list | GET | `/redfish/v1/Switch` |

    <Callout title="Note" type="info">
      Switch-related interfaces are located under `/redfish/v1/Switch`, and `{SwitchID}` is the switch name, for example `L3_SW1`. For details about interface authentication, request parameters, response fields, and error codes, see the Redfish API documentation.
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## Viewing Port Details

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### View the topology [step]

    1. Go to **Switch Management > Port Details**.
    2. The list is displayed as a tree rooted at the L3 switch:
       - The L3 switch node shows the switch name and status, and the **Ops** column provides **Open Terminal**. Only L3 switches can open a terminal.
       - Physical ports are located under the L3 switch node, one port per row, for example `ge1/1` and `xe1/29`; the **Ops** column provides **Port Config**.
       - When the peer of a port is an L2 switch, the L2 switch node and its ports are further expanded under that port, for example `port1` under `L2_SW1`.
    3. Click the arrow at the beginning of a row to expand or collapse a node and view the peer device and running status of the ports.

    <Callout title="L2 Switches" type="info">
      An L2 switch node only displays port names, roles, and peer devices. The current version does not support configuring L2 switches on the page, nor opening their terminals.
    </Callout>

    ### Port field description [step]

    | Column | Description |
    | --- | --- |
    | Port name | The first column, showing the port name, for example `ge1/1`, `xe1/29`, or `fe1/1`. Ports of an L2 switch use logical names such as `port1`. |
    | Port Role | `uplink` indicates an uplink port connected to an external network port of the machine; `downlink` indicates a downlink port connected to a core board, a BMC network port, or an L2 switch. |
    | Peer Name | The device connected to the peer end of the port, in the format `device name:network port`. For example, `sub01:PHY0` indicates `PHY0` of core board `sub01`; `bmc:PHY0` indicates a BMC network port; and `cluster:GE0` or `cluster:SFP+1` indicates an external network port of the machine. |
    | Admin Status | `up` means enabled; `down` means disabled. |
    | Oper. Status | Link running status; `up` means the link is up. |
    | Curr. Speed | Current link speed, for example `full-1000` or `full-10000`. Displays `--` when the link is down. |
    | Config. Speed | `auto` (auto-negotiation) or a fixed speed. |
    | Agg. Group | The aggregation interface the port belongs to, for example `trunk1`. Displays `--` when the port does not belong to an aggregation interface. |
    | VLAN Mode | VLAN mode of the port: `access`, `trunk`, or `hybrid`. |
    | Default VLAN ID | Default VLAN. In Access mode it is the VLAN the port belongs to; in Trunk and Hybrid modes it is the Native VLAN. |
    | Tagged | VLANs the port joins as tagged members; multiple VLANs are listed one by one. |
    | Untagged | VLANs the port joins as untagged members. |
    | Ops | **Port Config** is used to configure the port and opens the **Configure Port** window. |

    ### Determine whether a port can be configured [step]

    A port cannot be configured in the following cases:

    - The Agg. Group of the port is not empty: the port belongs to an aggregation interface. Go to **Trunks** and configure the corresponding aggregation interface.
    - Ports of an L2 switch: not supported in the current version.
    - The switch status is **offline**: restore the serial connection first.
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | Operation | Method | URI |
    | --- | --- | --- |
    | View the port topology of all switches | GET | `/redfish/v1/Switch/Oem/Firefly/Ports` |
    | View the port topology of a specified switch | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Ports` |

    <Callout title="Note" type="info">
      The port topology is returned with the L3 switch as the root node. The `operations` field of a port node lists the available operations (such as `configure-port`), and the switch node provides `open-terminal`. For details about interface authentication, request parameters, response fields, and error codes, see the Redfish API documentation.
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## Configuring Ports

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### Preparation [step]

    1. Confirm that the target switch is **online** and that the target port does not belong to an aggregation interface.
    2. To add a new VLAN, create it in **VLANs** first.
    3. Record the current speed and VLAN configuration of the port so that it can be restored if an exception occurs.

    ### Configure a port [step]

    1. In **Port Details**, find the target port and click **Port Config** in the **Ops** column of the row to open the **Configure Port** window.
    2. Set **Admin Status**, **Speed**, **VLAN Mode**, and **Default VLAN ID**.
    3. When **VLAN Mode** is `trunk`, the window displays **Tagged VLAN**; when it is `hybrid`, the window displays both **Tagged VLAN** and **Untagged VLAN**. Separate multiple VLANs with English commas, for example `10,11`.
    4. Click **Save Configuration**. To discard the changes, click **Cancel**.

    ![Configure a single port: 1 Admin Status, 2 Speed, 3 VLAN Mode, 4 Default VLAN ID, 5 Cancel and Save Configuration](../../../aBMC_img/v3.0/switchManagement_img/02-configure-port-en-steps-v1.png)

    ### Configure ports in batch [step]

    1. In **Port Details**, select the ports to be configured with the same settings.
    2. Click **Port Config** in the upper right corner to open the **Configure Port** window. The top of the window displays `The same configuration will be applied to N ports` and lists the selected ports.
    3. In batch configuration, the window opens with default values and does not load the current configuration of the selected ports. Fill in **Admin Status**, **Speed**, **VLAN Mode**, **Default VLAN ID**, and the required Tagged and Untagged VLANs completely.
    4. Click **Save Configuration**; all selected ports are set to the same parameters.

    ![Configure ports in batch: 1 select ports, 2 click Port Config in the upper right corner, 3 the message The same configuration will be applied to 2 ports, 4 Save Configuration](../../../aBMC_img/v3.0/switchManagement_img/03-batch-configure-port-en-steps-v1.png)

    ### Parameter description [step]

    | Parameter | Required | Description | Value |
    | --- | --- | --- | --- |
    | Admin Status | Yes | Admin status of the port, corresponding to the Admin Status column in the list. | `up` enables the port; `down` disables the port. |
    | Speed | Yes | Configured speed of the port, corresponding to the Config. Speed column in the list. | `auto` (auto-negotiation), `full-10`, `full-100`, `full-1000`, `full-2500`, `full-5000`, `full-10000`, `half-10`, `half-100`. |
    | VLAN Mode | Yes | VLAN mode of the port. | `access`, `trunk`, `hybrid`. |
    | Default VLAN ID | Yes | Default VLAN, which is the Native VLAN in Trunk and Hybrid modes. | `1–4094`. |
    | Tagged VLAN | No, can be empty | VLANs joined as tagged members. Displayed in Trunk and Hybrid modes. | Separate multiple VLANs with English commas; each ID is in the range `1–4094`. |
    | Untagged VLAN | No, can be empty | VLANs joined as untagged members. Displayed only in Hybrid mode. | Separate multiple VLANs with English commas; each ID is in the range `1–4094`. |

    ### VLAN mode rules [step]

    - The same VLAN cannot appear in both Tagged VLAN and Untagged VLAN.
    - An input box cannot contain duplicate VLAN IDs.
    - A VLAN to be added to a port must already exist on the switch. When adding a VLAN that does not exist, the switch rejects the command and reports an error.

    <Callout title="Link Interruption Risk" type="warn">
      Shutting down a port, changing the speed, or changing VLANs directly changes the forwarding behavior of the port, and the connected core board or BMC network port may lose its link. Confirm the impact scope before the operation, and verify the status of the connected devices promptly after the configuration.
    </Callout>
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | Operation | Method | URI |
    | --- | --- | --- |
    | Query the parameters of the Configure action | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Ports/Actions/Configure.ActionInfo` |
    | Configure a port | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Ports/Actions/Configure` |

    <Callout title="Note" type="info">
      The **Configure** action specifies the port through `name` and submits the complete target configuration consisting of `adminStatus`, `configuredSpeed`, `vlanMode`, `defaultVLAN`, `taggedVLANs`, and `untaggedVLANs`; the request fails if the request body contains an undefined field. For details about interface authentication, request parameters, response fields, and error codes, see the Redfish API documentation.
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## Opening the Switch Terminal

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### Open the terminal [step]

    1. In **Port Details**, find the target L3 switch node and click **Open Terminal** in the **Ops** column of the row.
    2. The page enters **Terminal Debug** and displays the serial terminal of the switch. When the terminal opens, aBMC automatically logs in to the switch and places it in user mode, with the prompt `Switch>`.
    3. Close the browser tab promptly after use to release the switch.

    ![Terminal Debug page: the serial terminal of the switch with the prompt Switch>](../../../aBMC_img/v3.0/switchManagement_img/04-open-switch-terminal-en-v1.png)

    ### Usage restrictions [step]

    | Item | Description |
    | --- | --- |
    | Scope | Only L3 switches can open a terminal. |
    | Exclusive access | While the terminal is open, the switch is exclusively occupied by the terminal, and queries and configurations for the switch on the page fail; other switches are not affected. Switching to another page does not disconnect the terminal; only closing the browser tab where Terminal Debug is located (or the idle timeout) releases the switch. |
    | Idle timeout | The terminal disconnects automatically after `5` consecutive minutes without keyboard input. |
    | Configuration saving | Configurations manually changed in the terminal are not saved automatically. Run `write` to save them to the startup configuration; otherwise they are lost after the switch restarts. |
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | Operation | Method | URI |
    | --- | --- | --- |
    | Open the switch terminal | GET (Websocket) | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Terminal` |

    <Callout title="Note" type="info">
      For details about interface authentication, request parameters, response fields, and error codes, see the Redfish API documentation.
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## Managing VLANs

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### View VLANs [step]

    1. Go to **Switch Management > VLANs**.
    2. The list is grouped by switch and displays all VLANs on each switch. VLAN 1 is the default VLAN; it always exists and cannot be deleted.
    3. When there are many switches or VLANs, filter with the **Select a switch** and **Select a VLAN ID** drop-down lists.

    ![VLANs tab: 1 Select a switch and Select a VLAN ID filters, 2 Batch Create, 3 Batch Delete, 4 Refresh, 5 Configure SVI](../../../aBMC_img/v3.0/switchManagement_img/05-view-vlans-en-steps-v1.png)

    | Column | Description |
    | --- | --- |
    | Switch | The L3 switch the VLAN belongs to; it also serves as the grouping node of the list. |
    | VLAN ID | VLAN ID, in the range `1–4094`. |
    | Status | VLAN status, for example `active`. |
    | Tagged | Ports and aggregation interfaces that join the VLAN as tagged members. When there are many members, only the first part is displayed; hover over the member list to display the full list. |
    | Untagged | Ports and aggregation interfaces that join the VLAN as untagged members. When there are many members, only the first part is displayed; hover over the member list to display the full list. |
    | SVI Config | Whether a Layer 3 interface is configured. `enabled` means configured; `disabled` means not configured. |
    | SVI Admin | Admin status of the SVI, `up` or `down`. |
    | SVI Oper. | Running status of the SVI, `up` or `down`. |
    | SVI IPv4 | IPv4 address and prefix length of the SVI, for example `192.168.50.1/24`. |
    | Ops | **Configure SVI** is used to configure the Layer 3 interface of the VLAN. |

    ### Create VLANs [step]

    1. In **VLANs**, click **Batch Create**.
    2. Select the target L3 switch for **Switch Name**.
    3. In **VLAN ID**, enter the VLANs to create, separating multiple VLANs with English commas, for example `100,101`. The VLAN ID range is `2–4094`.
    4. Click **Create**.

    ![Batch Create VLANs: 1 Switch Name, 2 VLAN ID, 3 Cancel and Create](../../../aBMC_img/v3.0/switchManagement_img/06-batch-create-vlans-en-steps-v1.png)

    ### Delete VLANs [step]

    1. In **VLANs**, select the VLANs to delete; multiple VLANs can be selected at once.
    2. Click **Batch Delete**. In the **Batch Delete** confirmation window, check the prompt `Are you sure you want to delete the N selected VLAN(s)?` and click **OK**.
    3. Click **Refresh** and confirm that the VLANs have been removed.

    ![Batch Delete confirmation window: 1 select VLANs, 2 Batch Delete, 3 the prompt Are you sure you want to delete the 2 selected VLAN(s)?, then click OK](../../../aBMC_img/v3.0/switchManagement_img/07-batch-delete-vlans-en-steps-v1.png)
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | Operation | Method | URI |
    | --- | --- | --- |
    | View the VLANs of all switches | GET | `/redfish/v1/Switch/Oem/Firefly/Vlans` |
    | View the VLANs of a specified switch | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans` |
    | Query the parameters of the Create action | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/Create.ActionInfo` |
    | Create VLANs | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/Create` |
    | Query the parameters of the Delete action | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/Delete.ActionInfo` |
    | Delete VLANs | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/Delete` |

    <Callout title="Note" type="info">
      The **Create** and **Delete** actions submit VLAN IDs through the `ids` array, so multiple VLANs can be created or deleted at once, in the range `2–4094`. For details about interface authentication, request parameters, response fields, and error codes, see the Redfish API documentation.
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## Configuring an SVI

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### Configure an SVI [step]

    1. In **VLANs**, find the target VLAN and click **Configure SVI** in the **Ops** column of the row.
    2. Turn on the **SVI Config** switch.
    3. Set the **SVI Admin** switch as needed: on for `up`, off for `down`.
    4. In **SVI IPv4 Address**, enter an address in `address/prefix length` format, for example `192.168.50.1/24`.
    5. Click **Save Configuration**.

    ![Configure SVI: 1 SVI Config switch, 2 SVI Admin switch, 3 SVI IPv4 Address, 4 Cancel and Save Configuration](../../../aBMC_img/v3.0/switchManagement_img/08-configure-svi-en-steps-v1.png)

    ### Parameter description [step]

    | Parameter | Required | Description | Requirements |
    | --- | --- | --- | --- |
    | Switch, VLAN ID | Read-only | The switch and VLAN currently being configured. | In the range `1–4094`, and the VLAN already exists on the switch. |
    | SVI Config | Yes | Whether to enable the Layer 3 interface. | On enables the SVI; off removes the SVI. |
    | SVI Admin | Required when the SVI is enabled | Admin status of the SVI. | On for `up`, off for `down`. |
    | SVI IPv4 Address | Required when the SVI is enabled | IPv4 address of the SVI. | In `address/prefix length` format, for example `192.168.50.1/24`. |

    ### Configuration rules [step]

    - An SVI supports only one IPv4 address and does not support IPv6. Changing SVI IPv4 Address replaces the original address.
    - The first octet of the IPv4 address cannot be greater than `223`; multicast addresses (`224–239`) and reserved addresses cannot be used.
    - When SVI Admin is off, the admin status of the SVI is `down`.
    - The running status of an SVI depends on the member ports of the VLAN. When no member port of the VLAN has a link up, SVI Oper. is `down` even if SVI Admin is `up`.
    - Turning off the **SVI Config** switch and saving deletes the Layer 3 interface and IPv4 address of the VLAN; the Layer 2 VLAN and its member ports remain unchanged.

    <Callout title="Gateway Address Change Risk" type="warn">
      Modifying or removing an SVI address that is in use interrupts the Layer 3 forwarding that depends on this gateway.
    </Callout>
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | Operation | Method | URI |
    | --- | --- | --- |
    | Query the parameters of the ConfigureSVI action | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/ConfigureSVI.ActionInfo` |
    | Configure an SVI | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Vlans/Actions/ConfigureSVI` |

    <Callout title="Note" type="info">
      For details about interface authentication, request parameters, response fields, and error codes, see the Redfish API documentation.
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## Managing Aggregation Interfaces

<CodeBlockTabs defaultValue="WEB">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="WEB">WEB</CodeBlockTabsTrigger>
    <CodeBlockTabsTrigger value="API">API</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="WEB">
    ### View aggregation interfaces [step]

    1. Go to **Switch Management > Trunks**.
    2. The list is grouped by switch and displays all aggregation interfaces created on each switch; when there is no aggregation interface, the list is empty.
    3. Filter with the **Select a switch** and **Select a trunk interface** drop-down lists.

    ![Trunks tab: 1 Select a switch and Select a trunk interface filters, 2 Create, 3 Batch Delete, 4 Refresh, 5 Configure](../../../aBMC_img/v3.0/switchManagement_img/09-view-trunks-en-steps-v1.png)

    | Column | Description |
    | --- | --- |
    | Switch | The L3 switch the aggregation interface belongs to; it also serves as the grouping node of the list. |
    | Interface | Aggregation interface name in the format `trunkN`, where N is the aggregation group ID, in the range `1–32`. |
    | Mode | Aggregation mode. `Static` is static aggregation; `LACP` is dynamic aggregation. |
    | Members | Member physical ports of the aggregation interface. |
    | Admin Status | Admin status of the aggregation interface. |
    | Oper. Status | Running status of the aggregation interface. |
    | Curr. Speed | Current speed of the aggregation interface. |
    | Config. Speed | Configured speed of the aggregation interface. |
    | VLAN Mode | VLAN mode of the aggregation interface. |
    | Default | Default VLAN of the aggregation interface. |
    | Tagged | VLANs the aggregation interface joins as tagged members. |
    | Untagged | VLANs the aggregation interface joins as untagged members. |
    | Ops | **Configure** is used to configure the aggregation interface and opens the **Trunk Configuration** window. |

    <Callout title="Terminology" type="info">
      The aggregation interface (Trunk, `trunkN`) here refers to link aggregation, which combines multiple physical links into one logical link; it is not the same concept as `trunk` in the VLAN mode of a port.
    </Callout>

    ### Create an aggregation interface [step]

    1. In **Trunks**, click **Create**.
    2. Select the target L3 switch for **Switch Name**.
    3. In **Aggregation Group ID**, enter the aggregation group ID, in the range `1–32`. Before creating, confirm in the list that the ID is not in use.
    4. Select `Static` or `LACP` for **Aggregation Mode**.
    5. Click **Create**.

    ![Create Trunk: 1 Switch Name, 2 Aggregation Group ID, 3 Aggregation Mode (Static, LACP), 4 Cancel and Create](../../../aBMC_img/v3.0/switchManagement_img/10-create-trunk-en-steps-v1.png)

    | Parameter | Required | Description | Requirements |
    | --- | --- | --- | --- |
    | Switch Name | Yes | The L3 switch on which the aggregation interface is created. | — |
    | Aggregation Group ID | Yes | Aggregation group ID. | An integer in the range `1–32` that is not used by another aggregation interface. |
    | Aggregation Mode | Yes | Aggregation mode. | `Static` or `LACP`. |

    <Callout title="Mode Selection" type="info">
      `LACP` requires the peer device (peer switch or NIC) to also enable LACP for successful negotiation; `Static` does not depend on the peer protocol. The aggregation mode cannot be changed on the page after creation. To change the mode, delete the aggregation interface and create it again.
    </Callout>

    ### Configure an aggregation interface [step]

    1. In **Trunks**, find the target aggregation interface and click **Configure** in the **Ops** column of the row to open the **Trunk Configuration** window.
    2. **Switch**, **Interface Name**, and **Aggregation Mode** at the top of the window are read-only.
    3. In **Member Ports**, enter the member port numbers, separating multiple ports with English commas, for example `ge1/1,ge1/2`.
    4. Set **Admin Status**, **Config. Speed**, **VLAN Mode**, and **Default VLAN ID** as needed. When VLAN Mode is `trunk` or `hybrid`, **Tagged VLAN** and **Untagged VLAN** are also displayed, with the same rules as port configuration.
    5. Click **Save Configuration**.

    ![Trunk Configuration (Access mode): 1 read-only Switch, Interface Name, and Aggregation Mode, 2 Member Ports, 3 Admin Status, 4 Config. Speed, 5 VLAN Mode, 6 Default VLAN ID, 7 Cancel and Save Configuration](../../../aBMC_img/v3.0/switchManagement_img/11-configure-trunk-en-steps-v1.png)

    ### Member port rules [step]

    - Each aggregation interface supports at most `8` member ports.
    - A physical port can belong to only one aggregation interface at a time.
    - After a port joins an aggregation interface, its speed and VLANs are configured uniformly on the aggregation interface and cannot be configured separately in **Port Details**.
    - Member ports should be connected to the same peer device.

    ### Delete aggregation interfaces [step]

    1. In **Trunks**, select the aggregation interfaces to delete; multiple interfaces can be selected at once.
    2. Click **Batch Delete**. In the **Batch Delete** confirmation window, check the prompt `Are you sure you want to delete the N selected trunk interface(s)?` and click **OK**.
    3. Click **Refresh** and confirm that the aggregation interfaces have been removed and the original member ports have left the aggregation interface.

    <Callout title="Confirm Before Deleting" type="warn">
      When deleting, aBMC first removes all member ports from the aggregation interface and then deletes the aggregation interface. Devices using the aggregated link will be disconnected; confirm that no service depends on the link.
    </Callout>
  </CodeBlockTab>

  <CodeBlockTab value="API">
    | Operation | Method | URI |
    | --- | --- | --- |
    | View the aggregation interfaces of all switches | GET | `/redfish/v1/Switch/Oem/Firefly/Trunks` |
    | View the aggregation interfaces of a specified switch | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks` |
    | Query the parameters of the Create action | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Create.ActionInfo` |
    | Create an aggregation interface | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Create` |
    | Query the parameters of the Delete action | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Delete.ActionInfo` |
    | Delete aggregation interfaces | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Delete` |
    | Query the parameters of the Configure action | GET | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Configure.ActionInfo` |
    | Configure an aggregation interface | POST | `/redfish/v1/Switch/{SwitchID}/Oem/Firefly/Trunks/Actions/Configure` |

    <Callout title="Note" type="info">
      For details about interface authentication, request parameters, response fields, and error codes, see the Redfish API documentation.
    </Callout>
  </CodeBlockTab>
</CodeBlockTabs>

## FAQ

### 1. The switch status shows offline

aBMC cannot access the switch through the serial port, so the switch cannot be queried or configured. Check whether the switch is present and powered on and whether the serial connection is normal, then refresh the page.

### 2. A port cannot be configured

When the Agg. Group of a port is not empty, the port is a member of an aggregation interface; go to **Trunks** and configure the corresponding aggregation interface. Ports of an L2 switch are not supported in the current version; when the switch is **offline**, restore the serial connection first.

### 3. Saving the port configuration prompts non-existing vlan

The VLAN to be added to the port does not exist on the switch. Create the VLAN in **VLANs** first, and then configure the port again.

### 4. The prompt says the switch is occupied by a terminal session

The terminal of the switch is open, and queries and configurations on the page are rejected. Close the browser tab where Terminal Debug is located, or wait `5` minutes for the idle timeout to disconnect automatically.

### 5. How to handle a configuration failure

When the switch rejects a command during configuration, the operation fails immediately; commands already issued are not rolled back and are not saved automatically. Correct the parameters according to the error and submit again. To check the actual configuration on the switch, open the terminal and run `show running-config`.

### 6. Configuration is lost after the switch restarts

Configurations manually changed in the terminal are not saved automatically. After making changes, run `write` to save the running configuration as the startup configuration.

### 7. SVI Oper. always shows down

First confirm that SVI Admin is `up`, and then confirm that at least one member port of the VLAN has a link up. When all member ports are down, SVI Oper. is `down`.

### 8. The Curr. Speed of a port shows --

The switch does not report the current speed when the link is down. Check the peer device and peer port status; the current speed is displayed after the link is up.

### 9. Deleting a VLAN prompts VLAN x is still used by ...

Versions earlier than aBMC v3.2.4 refuse to delete a VLAN that is still referenced by ports. Adjust the configuration of the ports that reference the VLAN in **Port Details** first, and then delete it.

### 10. Entering an aggregation group ID from 9 to 32 prompts out of range

The aggregation group ID range `1–32` is supported since aBMC v3.2.5; earlier versions support only `1–8`.
