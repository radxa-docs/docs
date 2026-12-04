---
sidebar_position: 1
doc_kind: page
---

# 硬件信息

## 芯片框图

<div style={{textAlign: 'center'}}>
   <img src="/img/cm-a7/a733-block-diagram.webp" alt="全志 A733 芯片框图" style={{width: '100%', maxWidth: '1200px'}} />
</div>

## 系统框图

<div style={{textAlign: 'center'}}>
   <img src="/img/cm-a7/cm-a7-block-diagram.webp" alt="瑞莎 CM-A7 系统框图" style={{width: '100%', maxWidth: '1200px'}} />
</div>

## 接口信息

<Tabs queryString="product-interface">

<TabItem value="module" label="核心模组">

<div style={{textAlign: 'center'}}>
  <img src="/img/cm-a7/cm-a7-interface.webp" alt="瑞莎 CM-A7 正反面器件与接口标注图" style={{width: '100%', maxWidth: '1200px'}} />
</div>

| 序号 | 名称                         | 序号 | 名称                    | 序号 | 名称                 |
| ---- | ---------------------------- | ---- | ----------------------- | ---- | -------------------- |
| 1    | LPDDR5 内存                  | 4    | 音频编解码器            | 7    | 千兆以太网 PHY       |
| 2    | 全志 A733 SoC                | 5    | 天线接口                | 8    | 3 × 100-Pin B2B 接口 |
| 3    | 板载 Wi-Fi 6 / 蓝牙 5.4 模块 | 6    | SPI NOR Flash（未焊接） | 9    | 可选板载 eMMC 5.1    |

</TabItem>

<TabItem value="dev-kit" label="开发套件">

开发套件由瑞莎 CM-A7 与树莓派 CM5 载板（RPi CM5 IO Board）组成。

:::note 说明

实际功能以接口显示为准，部分功能可能因软件或硬件限制而无法使用。

:::

<div style={{textAlign: 'center'}}>
  <img src="/img/cm-a7/cm-a7-dev-kit-interface.webp" alt="瑞莎 CM-A7 开发套件接口编号标注图" style={{width: '100%', maxWidth: '1200px'}} />
</div>

| 序号 | 名称             | 序号 | 名称       | 序号 | 名称                                        |
| ---- | ---------------- | ---- | ---------- | ---- | ------------------------------------------- |
| 1    | 4 通道 MIPI DSI  | 6    | HDMI 0     | 11   | 风扇接口                                    |
| 2    | 电源按键         | 7    | 不支持     | 12   | microSD 卡槽                                |
| 3    | 4 通道 MIPI CSI  | 8    | PoE 接口   | 13   | M.2 M Key 插槽                              |
| 4    | 40-Pin GPIO 排针 | 9    | 千兆以太网 | 14   | 5 V USB-C 供电                              |
| 5    | RTC 电池座       | 10   | 瑞莎 CM-A7 | 15   | 上：USB 2.0 Type-A<br />下：USB-A（5 Gbps） |

</TabItem>

</Tabs>
