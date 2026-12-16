# R2 凭证与远程读写

SuperDepot 的包对象与索引对象存放在 Cloudflare R2（S3 兼容 API）中。SDK 与 CLI 使用显式凭证访问指定桶；**不得**从进程环境变量读取 Access Key / Secret（包括依赖库的默认环境变量回退）。

## 对象布局

与本地 `--store` 目录一致：

| 对象键 | 内容 |
| --- | --- |
| `packages/{key}` | 完整 ZIP 字节 |
| `index/{key}.sha256` | UTF-8 文本，一行十六进制 SHA-256（可含末尾换行） |

`{key}` 可含 `/` 分段（例如 `demo/score`），不得含 `..`。

## SDK

宿主构造 `R2Credentials` 或 `R2Config`，再创建 `R2PackageStore`：

```csharp
var credentials = R2Credentials.FromConfig(new R2Config
{
    AccountId = "YOUR_CLOUDFLARE_ACCOUNT_ID",
    AccessKeyId = "YOUR_R2_ACCESS_KEY_ID",
    SecretAccessKey = "YOUR_R2_SECRET_ACCESS_KEY",
    Bucket = "your-bucket-name",
    // Endpoint 可省略，默认 https://{accountId}.r2.cloudflarestorage.com/
    Region = "auto"
});

using var store = new R2PackageStore(credentials);
var published = await Depot.PublishAsync(store, "demo/score", packageBytes);
var imported = await Depot.DownloadAndImportAsync(store, "demo/score", "map/scripts/score");
```

同一 `key` 再次 `PublishAsync` 即覆盖包对象与索引（更新）。缺少必填字段时构造失败；凭证错误或只读权限在写入时抛出，消息经脱敏，不含密钥原文。

## CLI

`--store <dir>` 保持本地文件系统模式。`--config <file>` 读取**本机 JSON 文件**中的字段并传给 SDK，不读环境变量：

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

`endpoint`、`region` 可选。同一命令不可同时使用 `--store` 与 `--config`。

```sh
superdepot-cli publish ./score.zip --key demo/score --config ./r2.config.json
superdepot-cli get demo/score ./out/score --config ./r2.config.json
```

配置文件勿提交真实密钥；仓库示例只含占位符。

## 鉴权

使用 AWS Signature Version 4，服务名 `s3`，区域默认 `auto`。路径风格 URL：`https://{accountId}.r2.cloudflarestorage.com/{bucket}/{objectKey}`。
