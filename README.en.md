# Jiyili · Network Switch Configuration Tool

[简体中文](README.md) · [Windows download](https://github.com/1165374221/jiyili/releases/latest) · [Report an issue](https://github.com/1165374221/jiyili/issues/new/choose)

Jiyili is a Chinese-language Windows desktop tool for preparing and reviewing switch configurations for **Huawei, H3C, Cisco and Ruijie**. Map access ports to VLANs, preview vendor-specific CLI commands and export reusable projects before connecting to a switch.

![Visual VLAN planning and CLI preview for a Huawei S5700](images/workspace.png)

- Plan VLANs, trunks, interface addresses, DHCP, ACLs and routing changes.
- Use SSH or a serial console. Select a detected COM port or enter settings manually.
- Read and back up running configurations over serial, review commands and compare the configuration after delivery.
- Optionally review redacted configuration snippets with DeepSeek, Qwen, Ollama or a compatible endpoint. Review outgoing data before sending.

## Get started

1. Install [Node.js 24](https://nodejs.org/en/download) on Windows. Download `Jiyili-1.2.0-Windows.zip` from the [release assets](https://github.com/1165374221/jiyili/releases/latest).
2. Extract the entire ZIP, run `start.bat` and open http://localhost:3001.
3. For trials, licensing or technical support, email [tcfjuzhu@outlook.com](mailto:tcfjuzhu@outlook.com) or contact **技毅力** on WeChat. Paste the activation code on the original machine. Offline use is supported after activation.

This repository contains documentation and releases for a proprietary application. GitHub's source archives contain only the showcase files. Redistribution and resale require permission.

Screenshots use simulated devices. Verify syntax against the target firmware and back up configurations before applying changes. Terminal input goes directly to the device. There is no automatic rollback.

Please keep activation codes, machine IDs, credentials and production configurations out of public issues.
