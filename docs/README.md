# 文档索引

本目录收集项目使用、环境配置和协作相关文档。首次使用建议先读根目录 README，再按需要进入具体主题。

## 快速入口

| 文档 | 用途 |
| --- | --- |
| [项目 README](../README.md) | 项目介绍、安装方式、快速开始、目录结构、常用命令和发布前注意事项。 |
| [registry 包文档](../registry/README.md) | Consul registry 工具包的定位、API、示例和测试命令。 |
| [Go 编码规范](../README_CODING_STANDARDS.md) | Go 代码风格、惯用写法和维护建议。 |
| [Git 协作流程](../README_GITFLOW.md) | 分支、提交信息和协作流程参考。 |
| [自动化助手规则](../AGENTS.md) | 本仓库分层、生成文件、测试和文档维护规则。 |
| [子模块说明](README_SUBMODULE.md) | Git submodule 的添加、删除和更新命令参考。 |
| [私有包环境说明](README_GO_PRIVATE.md) | Go 私有模块环境变量和认证方式说明；公开发布前需要脱敏审查。 |

## 阅读建议

- 只想使用本项目：阅读 [项目 README](../README.md) 和 [registry 包文档](../registry/README.md)。
- 需要维护代码：再阅读 [Go 编码规范](../README_CODING_STANDARDS.md)、[Git 协作流程](../README_GITFLOW.md) 和 [自动化助手规则](../AGENTS.md)。
- 需要处理环境或依赖：按需阅读 [子模块说明](README_SUBMODULE.md) 和 [私有包环境说明](README_GO_PRIVATE.md)。

## 发布前检查

如果要发布到公开仓库，请检查根目录、`docs/`、示例配置、CI 配置和历史文档，确认没有私有域名、账号、Token、密码、内网地址和公司专属敏感流程。涉及私有模块或内部部署的内容，建议改为通用占位符或迁移到内部文档系统。
