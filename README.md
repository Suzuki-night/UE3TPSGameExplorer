# UE3GameExplorer

面向 Unreal Engine 3 / UDK（涵标准 UDK 及 TPS v815 等变体）的轻量化单文件 Windows x64 资产解析与 3D 预览工作台。

> **说明**：本仓库仅作为项目主页（GitHub Pages）、核心技术论证说明与 Releases 正式版下载入口，**不公开托管 C++ 工程源码**，亦不包含任何游戏客户端文件或版权素材。

## 下载与使用

- **项目主页**：https://suzuki-night.github.io/UE3TPSGameExplorer/
- **正式版下载**：https://github.com/Suzuki-night/UE3TPSGameExplorer/releases/latest

1. 前往 [Releases](https://github.com/Suzuki-night/UE3TPSGameExplorer/releases/latest) 页面下载最新 Windows x64 单文件绿色版 `UE3GameExplorer.exe`。
2. 无需额外安装第三方大型界面运行库，双击单文件即可启动（支持 Windows 10 / Windows 11 x64）。

## 核心技术论证摘要

- **零残余字节包尾审计**：经大量实机 v815 静态/骨骼网格样本逐字节校验，非必要编辑器冗余段可在保证反序列化完全一致的前提下安全剔除，写后重读回环残余为 0 字节。
- **单 LOD 精简封装与跨骨架重定向**：仅保留 LOD0 降低包体与显存占用，结合尺寸/脚底自动对齐、三层骨架映射与空间近邻兜底保留原材质槽绑定。
- **TFC 外部流送贴图强制内联**：改模回写阶段将依赖外部 TFC 缓存的高分辨率贴图完整解析并强制内联写入包体，避免流送偏移失效。
- **加密配置回环一致性**：配置回写前自动创建备份，并在重加密后立即执行解密比对校验。
- **单文件轻量化架构**：原生 Direct3D 11 硬件 3D 视口与内嵌桌面工作台协同运行，目录零外置界面文件、零第三方框架 DLL。

## 合规与免责声明

本项目完全免费，仅供文件格式研究与个人学习交流使用；严禁商业倒卖或用于侵犯第三方合法权益的用途。
