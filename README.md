# shuiye-test

<!-- skillgit:start -->
> 这是 Codex skill **shuiye-test** 的远程仓库，由 `shuiye-skillgit` 管理展示内容。

## 用途

根据功能版本和项目实现设计测试范围，生成可维护的测试用例与自动化脚本，执行测试并维护真实的版本、覆盖和缺陷报告。当用户需要增量生成测试、检查测试环境、运行指定版本或功能测试、查看质量报告时使用。

## 调用方式

```text
$shuiye-test [功能版本]
$shuiye-test generate <功能版本>
$shuiye-test start <功能版本|功能标识> [功能标识]
$shuiye-test env
$shuiye-test report [功能版本|功能标识]
$shuiye-test help
$shuiye-test upgrade <优化想法>
```

## Skill 结构

```text
shuiye-test/
├── SKILL.md
├── agents/ (1 file)
├── references/ (3 files)
└── assets/ (2 files)
```

## 安装

远程仓库包含展示用 `README.md`，安装到 Codex 时不复制该文件：

```bash
tmp_dir="$(mktemp -d)"
git clone git@github.com:shuiye-skills/shuiye-test.git "$tmp_dir/shuiye-test"
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills/shuiye-test"
rsync -a --exclude='.git/' --exclude='README.md' \
  "$tmp_dir/shuiye-test/" \
  "${CODEX_HOME:-$HOME/.codex}/skills/shuiye-test/"
rm -rf "$tmp_dir"
```

安装后入口位于：

```text
${CODEX_HOME:-$HOME/.codex}/skills/shuiye-test/SKILL.md
```
<!-- skillgit:end -->
