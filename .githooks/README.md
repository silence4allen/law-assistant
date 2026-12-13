# 提交前检查

安装 [Gitleaks](https://github.com/gitleaks/gitleaks/releases) 8.30.1 或兼容版本，在仓库根目录用 Git Bash 或 macOS / Linux 终端运行以下命令。每个新克隆都需要启用一次。

```sh
gitleaks version &&
hooks="$(git rev-parse --git-path hooks)" &&
test -z "$(git config --get core.hooksPath)" &&
test ! -e "$hooks/pre-commit" &&
mkdir -p "$hooks" &&
cp .githooks/pre-commit "$hooks/pre-commit" &&
chmod +x "$hooks/pre-commit" &&
git hook run pre-commit
```

如果已有钩子或自定义钩子路径，请将检查接入原有流程，保留已有逻辑。安装的是本机副本，更新时先对照仓库版本再替换。若 Git 客户端找不到 Gitleaks，可用 `git config --local hooks.gitleaksPath "/absolute/path/to/gitleaks"` 指定可执行文件。

检查仅在本地读取暂存的变更，拒绝常见私钥文件、真实环境文件和疑似凭据。示例文件可以提交空模板，内容仍会扫描。遇到拦截时先用 `git diff --cached --name-only` 确认范围，在本机核对内容，改用环境变量并重新暂存。请勿把含密钥的差异粘贴到工单或聊天中。

网页直接编辑、未启用钩子的其他工作副本和跳过钩子的提交不受此检查保护。扫描规则无法覆盖所有格式，已进入历史的凭据应在对应服务商处撤销或轮换。
