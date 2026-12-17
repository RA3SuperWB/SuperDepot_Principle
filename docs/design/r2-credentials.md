# R2 凭证与远程读写

SuperDepot 的包对象与索引对象存放在 Cloudflare R2（S3 兼容 API）中。SDK 与 CLI 仅在写入时使用显式凭证；**不得**从进程环境变量读取 Access Key / Secret（包括依赖库的默认环境变量回退）。

## 对象布局

对象键布局如下（SDK 本地实现可选用同布局目录；CLI 不再提供 `--store`）：

| 对象键 | 内容 |
| --- | --- |
| `definitions/{key}.json` | 注册定义 |
| `packages/{key}/{version}` | 固实 LZMA 包，魔数 `SDPK`。内部是不压缩的 ZIP（仅已注册包的有效公开路径） |
| `index/{key}/{version}.sha256` | 上述存储字节的 SHA-256，UTF-8 一行十六进制 |
| `catalog/packages.json` | 当前已注册包目录，见下节 |
| `catalog/versions/{key}.json` | 某包已发布版本目录，见下节 |
| `history/packages/{key}/{version}` | 注销后封存的版本包；重新注册时恢复到 `packages/` |
| `history/index/{key}/{version}.sha256` | 注销后封存的版本索引；重新注册时恢复到 `index/` |

发布时若传入传统 Deflate ZIP，SDK 校验通过后改写成 `SDPK` 再写入。`validate` 与导入仍接受 ZIP 和 `SDPK`。LZMA 字典在编码时不超过 8 MiB，解码时拒绝超过 16 MiB 的字典。解压后的文件总量上限仍是 128 MiB。

键与版本遵循[发布规范](publishing.md)。旧版无版本对象不能充当注册记录或版本索引。

## 目录对象

公开自定义域名通常只提供单对象 GET，不能依赖桶列举。SDK 与 CLI 维护两份可匿名读取的目录对象，写入与更新须鉴权。

`catalog/packages.json` 示例：

```json
{"packages":[{"key":"demo/alpha","type":"lua-library"},{"key":"demo/score","type":"lua-library"}]}
```

`packages` 为数组，按 `key` 的字典序排列。每项只含 `key` 与 `type`。注册成功后写入或覆盖该对象；注销成功后去掉对应项。对象不存在时视为空列表。

`catalog/versions/{key}.json` 示例：

```json
{"key":"demo/score","versions":["1.2.0","1.2.1"]}
```

`versions` 为字符串数组，按三段版本号的数值次序排列。某版本的索引写成功后写入或覆盖该对象，把该版本加入列表且不删除既有项。注销默认不修改本对象，以便保留历史版本发现能力。对象不存在时视为该包尚无已发布版本。

定义、版本包和版本索引仍是 create-only。目录对象允许覆盖写入。注销时把公开 `packages/`、`index/` 对象封存到 `history/` 对应键并删除公开路径上的原对象，再删除定义；默认不永久丢弃历史字节。重新注册时把版本目录中仍列出的封存对象恢复到公开路径。撤回则删除该版本的公开与封存对象。

## 公开读取

SDK 允许独立设置公开基址，CLI 用 `--base-url` 覆盖默认值 `https://superdepot-files.ra3superwb.com`。保留基址路径前缀，以一个斜杠拼接对象键，不附加桶名。定义、索引、包和目录对象均使用匿名 HTTP GET，包括发布前的读取与两类列表。禁止携带签名、授权头或密钥，不要求写配置，也不在失败时回退到签名读取。公开地址不会改变写入端点。

匿名下载的约定公开布局为 `definitions/`、`packages/`、`index/`、`catalog/`。`history/` 仅用于注销后的可恢复封存：旧 `packages/`、`index/` 直链在注销后须无法取回内容。若自定义域名仍对整桶开放，知晓 `history/` 键的请求仍可能读到封存副本——这属于边缘访问控制缺口，验收须明确报告；修复该缺口需要阻止对 `history/` 前缀的匿名 GET（例如 Worker / WAF），或把封存放到非公开桶。

## SDK 写入

宿主通过 `R2Credentials` 或 `R2Config` 显式提供写配置。缺少必填字段时拒绝写入。凭证错误或只读权限须报告脱敏错误。create-only 对象使用条件创建；目录对象使用可覆盖写入；注销使用鉴权删除。

## CLI

CLI 已移除 `--store`：传入任意命令时以退出码 2 拒绝，且不发请求。`register` / `publish` / `unregister` / `retract` 必须提供 `--config <file>`；缺少时在发出请求前以退出码 2 报错。`get` / `list-*` / `registration` 保持匿名读取，可用 `--base-url` 覆盖默认公开基址；成功时标准输出不打印「公开读取: …」横幅。`get` 可省略 `--version`（默认 `latest`）。

`--config <file>` 读取**本机 JSON 文件**中的字段并传给 SDK，不读环境变量：

```json
{
  "accountId": "YOUR_CLOUDFLARE_ACCOUNT_ID",
  "accessKeyId": "YOUR_R2_ACCESS_KEY_ID",
  "secretAccessKey": "YOUR_R2_SECRET_ACCESS_KEY",
  "bucket": "your-bucket-name",
  "endpoint": "https://YOUR_CLOUDFLARE_ACCOUNT_ID.r2.cloudflarestorage.com",
  "region": "auto"
}
```

`endpoint`、`region` 可选。

```sh
superdepot-cli register demo/score --type lua-library --config ./r2.config.json
superdepot-cli publish ./score --key demo/score --config ./r2.config.json
superdepot-cli list-packages
superdepot-cli list-versions demo/score
superdepot-cli registration demo/score
superdepot-cli get demo/score ./out/score
superdepot-cli get demo/score ./out/score-120 --version 1.2.0
superdepot-cli import ./out/score.sdpk ./out/lua-only
superdepot-cli retract demo/score --version 1.2.0 --config ./r2.config.json
superdepot-cli unregister demo/score --config ./r2.config.json
```

`get` 按包根完整解压；省略版本时取当前有效最高版本。`import` 只写出 `luaDir` 下的小写 `.lua`。注销后不可下载，且原公开包/索引直链须失效（历史封存在 `history/`）；撤回指定版本后该版本从列表消失且公开与封存对象均删除。

配置文件勿提交真实密钥；仓库示例只含占位符。

## 远程写入鉴权

使用 AWS Signature Version 4，服务名 `s3`，区域默认 `auto`。路径风格 URL：`https://{accountId}.r2.cloudflarestorage.com/{bucket}/{objectKey}`。创建用 `If-None-Match: *`；目录覆盖写入不加该条件；删除使用 `DELETE`。
