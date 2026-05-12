# kratos-consul-kit

`kratos-consul-kit` 是面向 Go Kratos 项目的 Consul 注册工具包。当前仓库提供一个轻量的 `registry` 包，用于用约定好的健康检查、心跳和超时参数创建 Kratos Consul registry。

## 功能特性

- 基于 `github.com/go-kratos/kratos/contrib/registry/consul/v2` 封装 Consul registry 创建逻辑。
- 默认启用 Consul 健康检查和心跳。
- 默认注册超时时间为 `time.Minute`，也可以通过 Kratos Consul registry option 覆盖或追加配置。
- 依赖 HashiCorp Consul 官方 Go client，适合已经使用 `github.com/hashicorp/consul/api` 的服务接入。

## 安装

```bash
go get github.com/ikaiguang/kratos-consul-kit
```

在代码中按包路径导入：

```go
import registrypkg "github.com/ikaiguang/kratos-consul-kit/registry"
```

## 快速开始

下面示例展示如何创建 Consul client，并使用本项目的默认参数构建 Kratos registry：

```go
package main

import (
	"log"

	registrypkg "github.com/ikaiguang/kratos-consul-kit/registry"
	"github.com/hashicorp/consul/api"
)

func main() {
	consulClient, err := api.NewClient(api.DefaultConfig())
	if err != nil {
		log.Fatal(err)
	}

	registry, err := registrypkg.NewConsulRegistry(consulClient)
	if err != nil {
		log.Fatal(err)
	}

	_ = registry
}
```

如需调整 Kratos Consul registry 配置，可继续传入 `consulregistry.Option`：

```go
registry, err := registrypkg.NewConsulRegistry(
	consulClient,
	consulregistry.WithTimeout(30*time.Second),
)
```

## 目录结构

```text
.
├── docs/       # 项目文档索引和协作环境说明
├── registry/   # Kratos Consul registry 创建工具
├── Makefile    # 初始化、生成和环境回显命令
├── go.mod      # Go 模块与依赖声明
└── LICENSE     # Apache-2.0 许可证
```

## 包说明

| 包 | 导入路径 | 说明 |
| --- | --- | --- |
| `registry` | `github.com/ikaiguang/kratos-consul-kit/registry` | 创建带默认健康检查、心跳和超时参数的 Kratos Consul registry。 |

## 常用命令

```bash
go test ./...
go vet ./...
make init
make generate
```

说明：

- `make init` 会安装 Kratos、Protobuf、Wire、goimports、mockgen、golangci-lint 等开发工具，执行前请确认本机网络和 Go 环境。
- 当前 `make generate` 中的实际生成命令处于注释状态，仅作为项目生成入口保留。
- 修改 Proto、Wire 或生成文件相关逻辑时，应以 `Makefile` 中约定的目标为准。

## 文档

- [docs/README.md](docs/README.md)：文档索引和阅读建议。
- [registry/README.md](registry/README.md)：`registry` 包级说明和示例。
- [README_CODING_STANDARDS.md](README_CODING_STANDARDS.md)：Go 编码规范参考。
- [README_GITFLOW.md](README_GITFLOW.md)：Git 协作流程参考。
- [AGENTS.md](AGENTS.md)：本仓库面向自动化助手的架构和工作规则。

## 安全注意事项

- 不要在代码、配置、日志或文档中提交 Consul token、账号密码、私钥、内网地址等敏感信息。
- `NewConsulRegistry` 直接使用调用方传入的 `*api.Client`，Consul 地址、认证、TLS、ACL token 和超时策略应由业务服务在创建 client 时显式配置。
- 对外发布前请检查 `docs/`、示例配置、CI 配置和历史文档是否包含私有域名、真实账号、Token、密码或公司专属流程。

## 贡献

提交前建议执行：

```bash
go test ./...
go vet ./...
git diff --check
```

代码风格参考 [README_CODING_STANDARDS.md](README_CODING_STANDARDS.md)。涉及仓库架构、生成文件或分层约束的改动，请同时阅读 [AGENTS.md](AGENTS.md)。

## License

本项目使用 [Apache License 2.0](LICENSE)。
