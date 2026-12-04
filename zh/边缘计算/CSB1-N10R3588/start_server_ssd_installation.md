# SSD 安装

<Callout type="warn" title="重要提示">
CSB1-N10 的 M.2 2280 NVMe SSD 可安装在 BMC 和子板上；CSB1-1684X 机型仅支持在 BMC 上安装。拆装过程存在风险，操作不当可能损坏硬件，请务必小心操作。
</Callout>

<Callout type="warn" title="安全警示">
安装 SSD 前必须完全断开服务器外部供电，并佩戴防静电腕带，避免静电损伤主板、BMC、子板及 SSD。拆装过程中请勿直接触碰电路板焊点、芯片引脚和 SSD 金手指。
</Callout>

## 拆卸机盖 [step]

1. 关闭服务器并断开外部供电，等待设备完全下电。
2. 使用十字螺丝刀拆下机盖固定螺丝。
3. 向后平行推动并取下机盖。

## BMC 侧 SSD 安装位置 [step]

打开机盖后即可直接看到 BMC 侧的 M.2 SSD 安装位置，无需拆卸 BMC 或子板，红色框选位置如下图所示。

![BMC 侧的 SSD 安装位置](../../../servers_img/CSB1-N10/ssd_installation/bmc_ssd_location.png)

## 子板侧 SSD 安装位置 [step]

B1 的子板均采用独立散热结构，直接拆下子板即可看到 M.2 SSD 安装位置。

1. 使用螺丝刀拆下子板的固定螺丝。
2. 取出子板，放置在防静电垫或防静电包装袋上。
3. 拆下子板后，即可看到子板下方的 M.2 SSD 安装位置，红色框选位置如下图所示。

![子板侧的 SSD 安装位置](../../../servers_img/CSB1-N10/ssd_installation/subboard_ssd_location.png)

## 安装 SSD [step]

1. 确认 SSD 规格为 M.2 2280 NVMe。
2. 将 SSD 金手指对准插槽缺口，以约 30° 斜角插入插槽，确保完全到位。
3. 下压 SSD 尾部，使尾部螺孔对准螺柱，并用螺丝固定。

<Callout type="info" title="安装方向">
SSD 金手指的缺口方向须与插槽缺口一致，切勿强行反向插入，以免损坏插槽或 SSD。
</Callout>

## 复原服务器 [step]

1. 若 SSD 安装在子板侧，装回子板并拧紧固定螺丝。
2. 装回机盖并拧紧固定螺丝。
3. 连接外部供电，上电后确认系统可正常识别 SSD。