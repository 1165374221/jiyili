# 技毅力 · 交换机配置工具

**Jiyili | Network Switch Configuration Tool for Windows**　·　[English](README.en.md)

把端口分配表变成交换机命令。选好华为 Huawei、H3C、思科 Cisco 或锐捷 Ruijie 的型号，在端口面板上选择接口，即可预览对应厂商的 VLAN 配置。支持 SSH 和 Console 串口，也可以只生成命令，留到维护窗口再执行。

**[下载 v1.2.0 授权版](https://github.com/1165374221/jiyili/releases/latest)**　·　[使用指南](GUIDE.md)　·　[问题反馈](https://github.com/1165374221/jiyili/issues/new/choose)　·　[作者网站](https://jyl.tcfjuzhu.xyz/)

> Windows · 需安装 [Node.js 24](https://nodejs.org/zh-cn/download) · 需机器码激活。
>
> **试用、授权与技术支持** · [tcfjuzhu@outlook.com](mailto:tcfjuzhu@outlook.com) · 微信公众号 **技毅力**
>
> 请勿在公开 Issue 中提交机器码、授权码或真实设备配置。

![技毅力交换机配置工具，华为 S5700 的 1 至 8 号端口加入 VLAN 20，右侧显示生成的命令](images/workspace.png)

## 把 8 个办公端口划入 VLAN 20

1. 选择「华为 Huawei」和「S5700 接入」，进入「VLAN / 端口」。
2. 填写 VLAN ID `20`，选择 Access，在面板中选中 1–8 号口。确认上联端口没有被选中。
3. 在右侧检查接口名称、VLAN ID 和每一行命令。可以复制给同事复核，或导出项目留待后续修改。

## 现场工作流程

| 任务 | 工具支持 |
| --- | --- |
| 规划接入交换机 | 批量配置 Access 和 Trunk，设置端口描述、速率与启停，检查重复分配 |
| 准备变更 | 查看分段命令，校验常用 IP、DHCP、ACL、NAT 和路由参数，保存 JSON、Excel 或 TXT 项目 |
| 使用 Console 线 | 自动列出本机 COM 口，也可手填串口号与波特率。读取设备信息、端口状态、VLAN 和运行配置 |
| 远程维护 | 通过 SSH 使用命令终端、查询端口状态或核对后下发命令 |
| 核查结果 | 串口下发前复核原配置，逐行检查回显，回读后比较变更 |
| AI 辅助检查 | 可选接入 DeepSeek、通义千问、Ollama 或兼容接口。预览发送内容，人工确认草稿 |

### 串口回读示例

左侧模拟设备的 1 号口在 VLAN 10，右侧草稿准备改成 VLAN 20。先确认该终端是否需要迁移，再决定是否保留这一行变更。

![模拟 COM7 回读交换机当前配置，与右侧草稿对照](images/serial.png)

<details><summary>查看 AI 配置分析界面</summary>

![交换机配置脱敏后进入 AI 对话，由用户预览并决定是否发送](images/assistant.png)

</details>

## 下载与支持

- 请在 [Releases](https://github.com/1165374221/jiyili/releases) 的 **Assets** 中下载 `Jiyili-1.2.0-Windows.zip`。GitHub 自动生成的 Source code 压缩包仅含展示文档。
- 本仓库用于产品介绍、版本发布和问题反馈。软件为闭源授权产品，未经许可禁止转售、出租、分发或用于对外收费服务。
- 界面截图使用模拟设备。厂商、型号和系统版本会影响命令兼容性。操作前请备份，命令终端直接发送输入，配置变更不会自动回滚。
- [安装、激活与常见问题](GUIDE.md) · [提交功能建议](https://github.com/1165374221/jiyili/issues/new/choose)
