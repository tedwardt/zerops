
---

# Zerops Proxy Node Deployment 🚀

本项目用于在 [zerops](https://app.zerops.io/) 云平台上自动化部署。通过集成 Cloudflare Argo Tunnel (`cloudflared`)，免公网 IP 部署，并原生支持 CDN 优选 IP。

## ✨ 特性

* **☁️ 开箱即用**：基于 `zerops.yml` 声明式配置，全自动拉取镜像并构建。
* **🔒 架构安全**：流量全程通过 Cloudflare Argo Tunnel 转发，完美隐藏真实服务端 IP。
* **🐳 容器化隔离**：核心服务运行于 `ghcr.io/edward-tao-tech/nodejs` 容器中，采用 Host 网络模式保证性能。
* **📊 探针集成**：内置支持哪吒探针 (Nezha) 等环境变量配置。

## ⚙️ 环境变量配置

在 Zerops 控制面板中，需要为服务配置以下环境变量（Environment variables），这些变量会在启动时自动注入到 Docker 容器中：

| 变量名 | 必填 | 说明 | 示例 |
| --- | --- | --- | --- |
| `ARGO_AUTH` | ✅ | Cloudflare Argo Tunnel 的认证 Token | `eyJh...` |
| `ARGO_DOMAIN` | ✅ | 绑定的 Cloudflare 域名 (用于隧道穿透和 SNI) | `zerops.example.com` |
| `UUID` | ✅ | 核心代理协议的用户 UUID | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |
| `SUB_PATH` | ✅ | WebSocket 传输路径 (不带斜杠) | `edwardsub` |
| `NEZHA_SERVER` | ❌ | 哪吒探针服务端地址及端口 | `nezha.example.com:5555` |
| `NEZHA_KEY` | ❌ | 哪吒探针客户端密钥 | `your-nezha-key` |
| `CFIP` | ❌ | Cloudflare 优选 IP | `1.1.1.1` |
| `NAME` | ❌ | 节点展示名称 | `Zerops-Node` |

## 🚀 部署配置 (zerops.yml)

请确保代码仓库根目录下的 `zerops.yml` 内容如下。**注意：`setup` 字段的值必须与你在 Zerops 面板中创建的服务名称（hostname）完全一致。**

```yaml
zerops:
  - setup: tedwardt  # ⚠️ 请修改为你的 Zerops 服务名称
    run:
      base: alpine/docker@26.1.5
      prepareCommands:
        - docker pull ghcr.io/edward-tao-tech/nodejs:latest
      start: >
        env | grep -E '^(SUB_PATH|UUID|NEZHA_SERVER|NEZHA_KEY|ARGO_DOMAIN|ARGO_AUTH|CFIP|NAME)=' > /tmp/.docker.env &&
        exec docker run --network=host --env-file /tmp/.docker.env ghcr.io/edward-tao-tech/nodejs
    ports:
      - port: 8080
        httpSupport: true

```

> **设计说明**：这里使用了 `env | grep` 的方式精确提取所需的环境变量并传递给 Docker，避免了 Zerops 宿主机的无关系统变量污染容器环境。
