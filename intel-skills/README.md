# Intel CI Skills

这里集中备份 Intel CI 的排障经验和操作步骤。可以直接阅读，也可以把整个
`intel-skills/` 目录复制给同事，不需要 vLLM 源码或符号链接。

## 目录

| Skill | 适用场景 |
| --- | --- |
| [ci-disk-space](./ci-disk-space/SKILL.md) | 磁盘不足（`no space left on device`）：区分 Hugging Face 分区、Docker 构建缓存和 inode 耗尽。 |
| [ci-docker-overlay2](./ci-docker-overlay2/SKILL.md) | 拉取镜像时 `rename` 或 `UtimesNanoAt` 报 `no such file or directory`：确认存储后端，评估是否切换到 `overlay2`，验证或回滚。 |
| [ci-k8s-gpu](./ci-k8s-gpu/SKILL.md) | 优先检查 121、122 的磁盘压力和 Pod 驱逐（Agent 停止、退出码 -1）；查询 GPU 注册与分配、排查排队和 NotReady、整节点下线与恢复、单卡隔离与恢复。 |
| [ci-infra-intel-k8s](./ci-infra-intel-k8s/SKILL.md) | 维护 ci-infra 的 `xiangdong/k8s` 分支：核对 generator 与 selector 版本、对比选测结果、检查 GPU 配置与缓存、分离临时改动。 |

## 使用与维护

- **手动使用**：打开对应的 `SKILL.md`，先确认适用条件，再执行操作。
- **安装到 AI 工具**：此备份目录不自动注册 Skill。将所需的子目录连同附带文件复制到工具支持的技能目录，例如项目的 `.agents/skills/` 或 `.claude/skills/`。
- **新增 Skill**：创建 `<skill-name>/SKILL.md`，在文件开头的 YAML 中填写与目录同名的 `name` 和说明适用场景的 `description`，然后更新上表。附带脚本和资料放在同一子目录下，使用相对路径引用。
