# LumeDesk 光感工作台

> **官方网站**：[https://lumedesk.top](https://lumedesk.top) · **免费离线电脑修图软件**（支持 Win / Mac 双平台、原生相机 RAW 直读与 LR 预设导入）

嫌手机修图屏幕太小？**LumeDesk 光感工作台**是一款面向创作者与摄影爱好者的本地离线桌面修图软件，支持 Windows 10/11（64 位）与 macOS（Apple Silicon M 系列 / Intel 芯片），免安装/拖拽即用，核心修图 100% 本地离线运行。

## 下载入口（v1.0.1）

| 渠道 | 地址 | 说明 |
| :--- | :--- | :--- |
| **官方网站（推荐）** | [https://lumedesk.top](https://lumedesk.top) | 图文介绍、SHA-256 校验与一键下载 |
| **国内高速下载（百度网盘）** | [https://pan.baidu.com/s/14GPHZVF2Yfb3TYJ9c2skXA?pwd=lume](https://pan.baidu.com/s/14GPHZVF2Yfb3TYJ9c2skXA?pwd=lume) | 提取码：`lume`（永久有效，含 Win + Mac 三端成品） |
| **GitHub Releases 直链** | [https://github.com/lumedesk-studio/LumeDesk/releases/tag/v1.0.1](https://github.com/lumedesk-studio/LumeDesk/releases/tag/v1.0.1) | `v1.0.1` 全端安装包与发布说明 |
| **备用发布页** | [https://lumedesk-studio.github.io/LumeDesk/](https://lumedesk-studio.github.io/LumeDesk/) | GitHub Pages 镜像页 |

## 当前版本（v1.0.1）校验信息

| 平台 | 文件名 | 大小 | SHA-256 |
| :--- | :--- | ---: | :--- |
| **Windows 10/11 (64 位)** | `LumeDesk-Beta-v1.0.1-Win64-Portable.exe` | 95.71 MB | `CDBBCCF1676BFA7714DE56C826FF819FE9A14592FD8985F775404EE20BC0DC91` |
| **macOS Apple Silicon (M 系列)** | `LumeDesk-Beta-v1.0.1-mac-arm64.dmg` | 140.87 MB | `21790610105EE2763B083AA141BFCA10140095E932C9CF84D699AB6B07463C25` |
| **macOS Intel (x86_64)** | `LumeDesk-Beta-v1.0.1-mac-x64.dmg` | 145.29 MB | `F469BC93D58D1834E1BDA3AA33BE8FC7B83EE82F6EFA1409181949EEA13BFB45` |

Windows 校验命令（PowerShell / CMD）：

```powershell
certutil -hashfile LumeDesk-Beta-v1.0.1-Win64-Portable.exe SHA256
```

## 首次打开系统安全放行提示

- **Windows SmartScreen**：因个人独立开发公测版暂未购买代码签名证书，首次启动若提示「Windows 已保护你的电脑」，确认 SHA-256 一致后点击 **「更多信息」→「仍要运行」** 即可。
- **macOS 15**：首次打开若提示「无法验证开发者」，请前往 **系统设置 → 隐私与安全性 → 仍要打开** 即可正常启动（或终端执行 `xattr -cr "/Applications/LumeDesk.app"`）。

## 核心能力亮点

- **原生相机 RAW 解码（内置静态 LibRaw 0.21.4）**：索尼 `.ARW` 深度支持，同步开放 `.CR2 / .CR3 / .NEF / .RAF / .DNG`（Beta）；单张导入、精修、导出永久免费。
- **免费导入 LR `.xmp` 预设与 `.cube` 3D LUT**：自动映射曝光、对比度、高光、阴影、色温、HSL 与曲线参数。
- **人像保毛孔磨皮与专业调色**：本地离线处理，免订阅零按张扣费，支持批量配方同步与宫格拼图。
- **PRO 商业版原地升级**：同一安装包内输入激活码即可解锁无限 RAW 批量、景区联机快出与扫码防盗选片、28 套商业海报与物理光影场景融合（详见 [https://lumedesk.top](https://lumedesk.top)）。

> 本仓库仅用于公开分发安装包、更新说明与发布页镜像，客户端源代码未在本仓库公开。