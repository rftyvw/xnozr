# LinkMatrix Asia

LinkMatrix Asia 是一个面向数据聚合、网络爬虫与区域化信息监控场景的开源外链资源索引项目。项目定位于技术开发者、运维工程师与信息安全研究人员，提供一套结构化、可扩展的亚洲区域互联网资源入口清单。本项目不依赖第三方 API 或商业数据库，所有收录资源均为公开可访问的域名，经过基础连通性校验与类别标注，可直接用于网络拓扑分析、定时监控脚本、流量转发测试或地区化内容采集任务的基础层 URL 池。

本项目解决的核心问题包括：缺乏结构化区域域名清单导致的采集任务配置分散、域名变更滞后、手动维护成本高昂；以及跨境网络测试中缺少稳定且类别清晰的测试端点。通过集中维护并按类别组织域名列表，用户可快速获取适配特定用途的资源起点，减少重复性探查工作。

## 功能概览

- **按区域与用途分类的域名索引**：提供以亚洲区域为核心的域名分类列表，每个类别下包含多个独立域名，便于按场景筛选。
- **基础连通性状态标记**：每个域名附带近期可达性状态与响应延迟区间参考，辅助用户判断可用性。
- **裸域名格式输出**：所有资源链接均保留原始裸域名格式，无协议前缀与路径后缀，适配各类网络工具直接调用。
- **定期更新机制**：项目维护频率为每两周一次，包含新增域名与失效域名剔除，确保清单时效性。
- **轻量级集成方式**：支持单文件 JSON 导出与纯文本列表导出，可无缝接入 Shell 脚本、Python 爬虫框架或 Prometheus 黑盒监控。
- **可扩展分类模板**：提供自定义分类的 YAML 模板，用户可依据自身需求扩展私有域名清单并提交社区共享。

## 应用场景

- **区域化网络性能监控**：运维人员可利用本清单配置分布式探测节点，定期向亚洲区域多个域名发送 ICMP 或 HTTP 探针，生成地域性延迟与可用性报表。
- **数据采集任务入口管理**：爬虫开发者可将清单作为种子 URL 池，结合去重与泛解析逻辑，快速发现同站点或同 IP 段下的关联资源，降低入口发现成本。
- **网络访问策略测试**：安全测试人员可使用清单中的域名作为测试目标，验证防火墙策略、DNS 解析路径或 CDN 调度效果，尤其适用于跨国组网场景。
- **学术研究与网络拓扑分析**：研究人员可基于清单进行 ASN 归属分析、IP 地理分布统计或域名注册信息聚合，用于互联网基础设施区域化特征研究。

## 快速开始

以下步骤帮助您在本地环境中快速部署并使用 LinkMatrix Asia 资源清单。

```bash
# 克隆项目仓库
git clone https://github.com/linkmatrix-asia/linkmatrix-asia.git

# 进入项目目录
cd linkmatrix-asia

# 安装依赖（仅需基础工具：curl, jq, grep）
# 以下命令适用于 Debian/Ubuntu 系发行版
sudo apt update && sudo apt install -y curl jq grep

# 运行本地校验脚本，生成可用性报告
./scripts/check_availability.sh

# 导出最新可用域名列表（纯文本格式）
cat data/available_domains.txt
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Bash | 4.0 及以上 | 用于执行维护脚本与定时任务封装 |
| curl | 7.68 及以上 | 执行域名连通性探测与 HTTP 状态检查 |
| jq | 1.5 及以上 | 解析与处理 JSON 格式的域名元数据 |
| grep | 3.4 及以上 | 用于日志过滤与文本模式匹配 |
| cron / systemd-timer | 任意稳定版本 | 推荐用于定期自动更新清单（可选） |
| git | 2.25 及以上 | 用于拉取仓库更新与提交本地变更 |
| make | 3.81 及以上 | 支持通过 Makefile 简化常用命令组合 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | docs/user-guide.md | 如何获取、筛选与更新域名清单？如何导出自定义格式？ |
| 运维指南 | docs/operations.md | 如何配置自动化探测任务？如何调整超时与重试参数？ |
| 分类标准 | docs/category-rules.md | 域名按什么规则分类？类别标签的命名规范是什么？ |
| 贡献指南 | CONTRIBUTING.md | 如何提交新增域名？如何报告失效链接？审核流程是什么？ |
| 常见问题 | docs/faq.md | 为什么某些域名无法访问？更新频率如何保证？ |
| 版本记录 | CHANGELOG.md | 每个版本新增了哪些域名？移除了哪些域名？ |

## 资源列表

### 核心资源索引

lsv.asia

lsx1.asia

matchbet.asia

matchnow.asia

mscr.asia

oddslive.asia

## 项目结构

```
linkmatrix-asia/
├── README.md                     # 项目概述与快速入门
├── CONTRIBUTING.md               # 贡献者指南与提交规范
├── CHANGELOG.md                  # 版本更新历史记录
├── LICENSE                       # MIT 许可证文本
├── Makefile                      # 常用命令快捷方式
├── data/                         # 核心数据目录
│   ├── raw/                      # 原始域名收集文件
│   │   ├── sources_2026.txt      # 本年度收集的原始来源列表
│   │   └── manual_additions.txt  # 人工审核补充的域名
│   ├── processed/                # 处理后数据
│   │   ├── domains.json          # 全量域名结构化元数据
│   │   ├── available_domains.txt # 当前可用裸域名列表
│   │   └── categories.yaml       # 分类映射定义
│   └── reports/                  # 周期性可用性报告
│       ├── 2026-06-29_report.json
│       └── latest_report.json    # 最新报告软链接
├── scripts/                      # 可执行脚本目录
│   ├── check_availability.sh     # 主探测脚本，输出 JSON 报告
│   ├── update_categories.py      # 分类自动归并脚本（Python 3）
│   ├── export_formats.sh         # 导出为 CSV / JSON / TXT 格式
│   └── archive_old_data.sh       # 历史报告归档与清理
├── tests/                        # 单元测试与集成测试
│   ├── test_domain_parser.py     # 域名格式校验测试
│   └── test_connectivity.py      # 连通性模拟测试
├── docs/                         # 完整文档目录
│   ├── user-guide.md
│   ├── operations.md
│   ├── category-rules.md
│   └── faq.md
└── examples/                     # 使用示例
    ├── prometheus_blackbox.yml   # Prometheus 黑盒监控配置示例
    └── crawler_seed_import.py    # 爬虫种子池导入示例
```

## 贡献指南

1.  **克隆仓库并创建特性分支**：从主分支检出最新代码，创建以 `feature/` 或 `fix/` 为前缀的分支，避免直接在 main 分支上操作。
2.  **更新域名清单数据**：若需新增域名，请编辑 `data/raw/manual_additions.txt` 文件，每行一个裸域名，并添加简要备注（如来源或用途）。若需移除失效域名，请在对应条目行首添加 `#DEPRECATED#` 标记。
3.  **运行本地验证脚本**：在提交前执行 `make validate` 或直接运行 `./scripts/check_availability.sh`，确保新增域名通过基础连通性检测，且未破坏 JSON 或 YAML 结构。
4.  **编写清晰的提交信息**：提交信息应包含操作类型（add/remove/update）、涉及域名数量及简要理由，例如 `add: 5 new domains for sports category`。
5.  **提交 Pull Request**：向主仓库的 `main` 分支发起 PR，等待至少一名维护者审核。审核通过后由维护者合并并更新公开清单。

## 常见问题

**问：为什么清单中的部分域名在探测时显示不可达？**

答：域名可达性受网络环境、目标服务器策略及地域封锁等多因素影响。本项目每两周执行一次全量探测，探测源位于亚太地区多个节点，但无法覆盖所有网络出口。若您所在网络无法访问特定域名，建议更换探测节点或检查本地 DNS 配置。不可达域名会保留在原始数据中但标记为 `unavailable`，不会出现在 `available_domains.txt` 中。

**问：更新频率能否缩短为每日一次？**

答：项目默认发布周期为两周一次，以平衡数据稳定性与维护成本。若您需要更高频率的更新，可自行修改本地 cron 任务，并调整 `scripts/check_availability.sh` 中的超时参数。项目提供的脚本支持每日执行，但需注意目标服务器可能对频繁探测施加限制，建议合理设置探测间隔。

**问：如何请求添加特定类别的域名？**

答：请通过 GitHub Issues 提交新增请求，标题注明 `[DOMAIN REQUEST]`，并提供域名、所属类别及简要用途说明。维护团队会在下一次更新周期评估并决定是否收录。自主添加可参考贡献指南中的 `manual_additions.txt` 编辑流程。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-06-29 23:26:00
