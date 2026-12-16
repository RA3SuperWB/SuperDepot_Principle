# SuperDepot Principle

本仓库记录 **SuperDepot** 的系统设计与操作指南。SuperDepot 是面向 RA3（命令与征服：红色警戒 3）社区的包管理，发布物、索引与分发完全由 Cloudflare 对象存储托管。

这里只放设计说明和操作步骤。可执行程序、包内容本身，以及任何凭证，都不属于本仓库。

## 范围

- 系统怎么划分：对象布局、索引、版本、发布与拉取。
- 操作怎么做：发布、撤回、校验、排障。步骤里只出现变量名、控制台路径和配置位置。
- 约束怎么守：哪些信息可以写进文档，哪些必须留在仓库之外。

## 硬性约束

**本仓库不得包含任何密码、密钥、令牌或访问凭证。**

禁止入库的内容包括：

- Cloudflare API Token、R2 Access Key ID、R2 Secret Access Key
- 私钥、含私钥的证书、服务账号 JSON、连接串中的口令
- `.env`、`.dev.vars`，以及任何把上述值写进去的配置或脚本

操作需要凭证时，文档只说明配置字段名或占位符、在 Cloudflare 控制台的哪一项获取、以及如何写入本机配置文件（SDK/CLI 不读环境变量获取 R2 凭证）。真实值放在仓库之外。

提交前自查：diff 里不应出现 `sk-`、`AKIA`、R2 Secret、Bearer Token、私钥块（`BEGIN PRIVATE KEY`）等秘密材料。

## 文档

| 路径 | 内容 |
| --- | --- |
| [docs/principles.md](docs/principles.md) | 托管方式、社区范围、无密钥等不变量 |
| [docs/design/](docs/design/) | 系统设计，按主题增补 |
| [docs/guides/](docs/guides/) | 操作指南，按任务增补 |

新增设计或指南时，沿用上述目录，并保持「只写做法，不写秘密值」。
