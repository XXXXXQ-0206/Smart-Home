# Smart-Home Web 应用

[English](README.md) | [中文](README.zh-CN.md)

## 项目概览

本仓库包含 Smart-Home 的公开静态 Web 构建产物，用于认证后的家庭、设备、场景、告警和账户管理。数据大屏作为独立仓库发布：[Smart-Home-DataScreen](https://github.com/XXXXXQ-0206/Smart-Home-DataScreen)。

本仓库只包含可部署的前端 bundle，不包含原始私有开发工作区、后端服务、数据库、用户数据或凭证。

## 功能

- 浏览器端 Smart-Home 登录和房屋选择。
- 设备、场景、环境、告警、访客和个人页面。
- 向配置好的 Smart-Home 后端发送 API 请求。
- 支持 Nginx、对象存储和类似 GitHub Pages 的静态托管。

## 截图

仓库包含构建使用的界面资源，不包含用户或家庭截图。

## 安装

公开 bundle 不需要安装依赖。将 `index.html` 和 `assets/` 复制到静态 Web 服务器即可。

本地检查：

```bash
python -m http.server 8080
```

然后打开 `http://localhost:8080/`。

## 使用

前端默认使用相对路径 `/api`。请配置 HTTPS 反向代理，将 `/api` 转发到 Smart-Home 后端；或者从私有源码工作区重新构建并配置所需的后端地址。不要把生产 token 写入静态资源。

天气页面中的 `__AMAP_WEB_SERVICE_KEY__` 是非敏感占位符；如启用该可选页面，请通过受控的构建或服务配置注入有效的服务商 Key。

## 构建

原始源码构建在公开静态 bundle 仓库之外维护。部署时直接托管已提交的 bundle，并在公开给用户前验证后端、CORS、HTTPS 证书和认证流程。

## 项目结构

```text
index.html       静态应用入口
assets/          打包后的 JavaScript、CSS 和界面图片
.github/         安全自动化和依赖更新配置
```

## 路线图

- 在源码工作区适合公开发布后提供干净的源码发行版。
- 增加 Smart-Home API 反向代理示例。
- 增加登录和 API 启动流程的部署冒烟测试。

## 贡献

请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。修改生成资源时，应说明源码构建上下文并提供验证记录。

## 许可证

本项目采用 [MIT License](LICENSE) 授权，同时遵守 bundle 中第三方依赖的声明和许可证。

## 常见问题

### 仓库包含后端吗？

不包含。必须提供兼容的 Smart-Home API 服务。

### 仓库包含数据大屏吗？

不包含。实时 API 数据大屏在独立仓库 [Smart-Home-DataScreen](https://github.com/XXXXXQ-0206/Smart-Home-DataScreen) 中维护。

## 致谢

bundle 使用了 Vue、uni-app runtime、UView 组件以及其他开源包。分发 bundle 时仍需遵守这些依赖各自的许可证。

## 免责声明

本软件按“现状”（AS IS）提供，不附带任何形式的明示或默示保证。作者和贡献者不对因使用本软件产生的任何直接、间接、偶然、特殊、后果性或其他损害承担责任。使用者自行承担风险，并负责后端授权、数据保护、部署安全和运行安全。禁止将其用于违法活动、未授权访问、不安全自动化，或任何故障可能造成人身伤害、财产损失或家庭访问权丢失的场景。
