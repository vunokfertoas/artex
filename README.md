<p align="center">
  <a href="https://vunokfertoas.github.io/artex/"><img src="docs/assets/banner.svg" alt="artex" width="100%"></a>
</p>

<p align="center"><a href="https://vunokfertoas.github.io/artex/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# artex · 自托管多 Agent 自动化渗透

**Autonomous penetration testing that keeps its receipts.** — 自托管多 Agent 攻击面评估：规划者探索、worker 跑真工具，每条发现都绑定到证明它的资产与 HTTP 流量。

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Go](https://img.shields.io/badge/Go-1.24-00ADD8)](go.mod)
[![keyword](https://img.shields.io/badge/keyword-artex-7c3aed?style=flat-square)](https://github.com/vunokfertoas/artex)

</div>

---

## 它是什么

ARTEX 是**自托管的多 Agent 进攻性安全平台**：规划 Agent 维护探索图（goal → intent → fact → finding），
worker 真正跑工具（Nmap / HTTP / 自定义 runner），每条发现都绑到资产与 HTTP 证据上，可回放、可审计。

- **多 Agent**：planner 探索 + workers 执行 + runner 隔离
- **探索图**：goal / intent / fact / finding 链路可回溯
- **证据绑定**：finding 必带资产与 HTTP 流量证明
- **自托管**：docker compose 一键起（Postgres + runner + UI）
- **多语言 README**（en / id / de / zh-CN）

## 快速开始

```bash
git clone https://github.com/vunokfertoas/artex
cd artex

cp .env.example .env      # 设置 POSTGRES_PASSWORD、ARTEX_RUNNER_TOKEN（可选 LLM key）
docker compose build artex artex-runner
docker compose up -d
docker compose logs artex | grep "Setup token"
```

## 目录

| 路径 | 作用 |
|---|---|
| `adgraph` · `agent` · `archivestore` | 探索图 / Agent / 归档 |
| `binaryintel` · `web` · `android` | 二进制情报 / Web UI / Android |
| `db` · `runner` | 数据层与执行器 |
| `docs/` | 文档与截图 |

## 常见问题

**artex 是什么？** — 自托管多 Agent 自动化渗透平台，每条发现都带证据。

**怎么部署？** — `docker compose` 一键起。

**有 UI 吗？** — 有，`web/` 提供 Web 控制台。

## 许可

AGPL-3.0，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
