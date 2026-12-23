# chronospp-packages

Chronospp 官方第三方包仓库（`chmm` / `chpp` 使用）。

每个包是一个 `.chm` 文件（tar.gz），根目录必须包含 **`chm.json`** 与模块文件。
`chm.json` 声明包名和导入模块名，例如：

```json
{
  "name": "string",
  "import": "string",
  "version": "1.0.0",
  "description": "字符串工具：大小写、填充、查找、替换、格式化",
  "author": "Chronos Contributors",
  "main": "index.chr",
  "requires": {}
}
```

- `name`：包名，用于 `chmm --remove` / `--update` / 仓库索引
- `import`：`import "string"` 时使用的模块名，也是 `~/.chronos/packages/` 下的安装目录名
- `main`：入口文件（缺省依次尝试 `index.chpp` / `index.chr` / `index.px`）
- 缺少 `chm.json`、缺少 `name`/`import`、`main` 不存在或包内含路径穿越时，安装会失败

## 安装 chmm

`chmm` 随 Chronospp 发布，也可以从源码构建：

```bash
go build -o chmm ./cmd/chmm
```

使用示例：

```bash
chmm --install json
chmm --install https://example.com/example.chm
chmm --remove json
chmm --update json
chmm --update                # 更新全部
chmm --list
chmm --search json
chmm --info json
```

`chpp install json` / `chpp uninstall json` / `chpp packages` 也兼容同样的包格式。
默认安装目录：`~/.chronos/packages/<import>`（可用 `CHMM_PACKAGES_DIR` 覆盖）。
可用 `CHMM_REPO=owner/repo` 指定其它包仓库，`CHMM_GITHUB_API` 指定 GitHub API 地址。

## 可用包

| 包名 | import | 版本 | 说明 |
|------|--------|------|------|
| [`json`](packages/json) | `json` | 1.0.0 | JSON 解析与生成 |
| [`string`](packages/string) | `string` | 1.0.0 | 字符串工具：大小写、填充、查找、替换、格式化 |
| [`http`](packages/http) | `http` | 1.0.0 | HTTP 请求（GET / POST，依赖系统 curl 或 wget） |

> 注意：解释器和 AOT/CBE 的内置模块优先级高于第三方包。`json` 已是内置模块名，
> 因此 `import "json"` 会使用内置实现；安装的 `json` 包仍可被 `chmm --list/--remove/--update` 管理。

## 自己写包

1. 建目录 `packages/你的包名/src/`
2. 写 `src/chm.json`（至少包含 `name`、`import`、`version`、`main`）
3. 写入口文件，例如 `src/index.chpp` 或 `src/index.chr`
4. 打包：`chpp pack packages/你的包名/src -o packages/你的包名/你的包名.chm`
   （或 `tar czf 你的包名.chm -C src .`）
5. 更新根目录 `index.json` 并提交 PR

## 许可

MIT